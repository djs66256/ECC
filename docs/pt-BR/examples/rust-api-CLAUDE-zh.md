# Rust API 服务 — 项目 CLAUDE.md

> 使用 Axum、PostgreSQL 和 Docker 构建的 Rust API 服务真实示例。
> 复制到项目根目录并根据你的服务进行自定义。

## 项目概览

**技术栈：** Rust 1.78+, Axum (web framework), SQLx (异步数据库), PostgreSQL, Tokio (异步运行时), Docker

**架构：** 分层架构，分离 handler → service → repository。Axum 用于 HTTP，SQLx 用于编译时验证的 SQL，Tower middleware 用于横切关注点。

## 关键规则

### Rust 约定

- 库错误使用 `thiserror`，`anyhow` 仅用于二进制 crate 或测试
- 生产代码中不要使用 `.unwrap()` 或 `.expect()` — 使用 `?` 传播错误
- 函数参数优先使用 `&str` 而非 `String`；当需要转移所有权时返回 `String`
- 使用 `clippy` 配合 `#![deny(clippy::all, clippy::pedantic)]` — 修复所有警告
- 在所有公开类型上派生 `Debug`；仅在必要时派生 `Clone`、`PartialEq`
- 不允许无注释说明的 `unsafe` 块 — 必须添加 `// SAFETY:` 注释

### 数据库

- 所有查询使用 SQLx 宏 `query!` 或 `query_as!` — 在编译时对照 schema 验证
- 迁移文件放在 `migrations/` 中，使用 `sqlx migrate` — 绝不直接修改数据库
- 使用 `sqlx::Pool<Postgres>` 作为共享状态 — 绝不按请求创建连接
- 所有查询使用参数化占位符（`$1`、`$2`）— 绝不使用字符串格式化

```rust
// 错误做法：字符串插值（SQL 注入风险）
let q = format!("SELECT * FROM users WHERE id = '{}'", id);

// 正确做法：参数化查询，编译时检查
let user = sqlx::query_as!(User, "SELECT * FROM users WHERE id = $1", id)
    .fetch_optional(&pool)
    .await?;
```

### 错误处理

- 每个模块使用 `thiserror` 定义领域错误枚举
- 通过 `IntoResponse` 将错误映射为 HTTP 响应 — 绝不暴露内部细节
- 使用 `tracing` 进行结构化日志记录 — 绝不使用 `println!` 或 `eprintln!`

```rust
use thiserror::Error;

#[derive(Debug, Error)]
pub enum AppError {
    #[error("Resource not found")]
    NotFound,
    #[error("Validation failed: {0}")]
    Validation(String),
    #[error("Unauthorized")]
    Unauthorized,
    #[error(transparent)]
    Internal(#[from] anyhow::Error),
}

impl IntoResponse for AppError {
    fn into_response(self) -> Response {
        let (status, message) = match &self {
            Self::NotFound => (StatusCode::NOT_FOUND, self.to_string()),
            Self::Validation(msg) => (StatusCode::BAD_REQUEST, msg.clone()),
            Self::Unauthorized => (StatusCode::UNAUTHORIZED, self.to_string()),
            Self::Internal(err) => {
                tracing::error!(?err, "internal error");
                (StatusCode::INTERNAL_SERVER_ERROR, "Internal error".into())
            }
        };
        (status, Json(json!({ "error": message }))).into_response()
    }
}
```

### 测试

- 单元测试放在每个源文件内的 `#[cfg(test)]` 模块中
- 集成测试放在 `tests/` 目录中，使用真实 PostgreSQL（Testcontainers 或 Docker）
- 使用 `#[sqlx::test]` 进行数据库测试，支持自动迁移和回滚
- 使用 `mockall` 或 `wiremock` 模拟外部服务

### 代码风格

- 最大行长度：100 个字符（由 rustfmt 强制执行）
- 导入分组：`std`、外部 crate、`crate`/`super` — 之间用空行分隔
- 模块：每个模块一个文件，`mod.rs` 仅用于重新导出
- 类型：PascalCase，函数/变量：snake_case，常量：UPPER_SNAKE_CASE

## 文件结构

```
src/
  main.rs              # 入口点，服务器设置，优雅关闭
  lib.rs               # 为集成测试提供重新导出
  config.rs            # 使用 envy 或 figment 的环境配置
  router.rs            # 包含所有路由的 Axum router
  middleware/
    auth.rs            # JWT 提取和验证
    logging.rs         # 请求/响应追踪
  handlers/
    mod.rs             # 路由处理器（薄层 — 委托给 services）
    users.rs
    orders.rs
  services/
    mod.rs             # 业务逻辑
    users.rs
    orders.rs
  repositories/
    mod.rs             # 数据库访问（SQLx 查询）
    users.rs
    orders.rs
  domain/
    mod.rs             # 领域类型，错误枚举
    user.rs
    order.rs
migrations/
  001_create_users.sql
  002_create_orders.sql
tests/
  common/mod.rs        # 共享测试辅助函数，测试服务器设置
  api_users.rs         # 用户端点的集成测试
  api_orders.rs        # 订单端点的集成测试
```

## 关键模式

### Handler（薄层）

```rust
async fn create_user(
    State(ctx): State<AppState>,
    Json(payload): Json<CreateUserRequest>,
) -> Result<(StatusCode, Json<UserResponse>), AppError> {
    let user = ctx.user_service.create(payload).await?;
    Ok((StatusCode::CREATED, Json(UserResponse::from(user))))
}
```

### Service（业务逻辑）

```rust
impl UserService {
    pub async fn create(&self, req: CreateUserRequest) -> Result<User, AppError> {
        if self.repo.find_by_email(&req.email).await?.is_some() {
            return Err(AppError::Validation("Email already registered".into()));
        }

        let password_hash = hash_password(&req.password)?;
        let user = self.repo.insert(&req.email, &req.name, &password_hash).await?;

        Ok(user)
    }
}
```

### Repository（数据访问）

```rust
impl UserRepository {
    pub async fn find_by_email(&self, email: &str) -> Result<Option<User>, sqlx::Error> {
        sqlx::query_as!(User, "SELECT * FROM users WHERE email = $1", email)
            .fetch_optional(&self.pool)
            .await
    }

    pub async fn insert(
        &self,
        email: &str,
        name: &str,
        password_hash: &str,
    ) -> Result<User, sqlx::Error> {
        sqlx::query_as!(
            User,
            r#"INSERT INTO users (email, name, password_hash)
               VALUES ($1, $2, $3) RETURNING *"#,
            email, name, password_hash,
        )
        .fetch_one(&self.pool)
        .await
    }
}
```

### 集成测试

```rust
#[tokio::test]
async fn test_create_user() {
    let app = spawn_test_app().await;

    let response = app
        .client
        .post(&format!("{}/api/v1/users", app.address))
        .json(&json!({
            "email": "alice@example.com",
            "name": "Alice",
            "password": "securepassword123"
        }))
        .send()
        .await
        .expect("Failed to send request");

    assert_eq!(response.status(), StatusCode::CREATED);
    let body: serde_json::Value = response.json().await.unwrap();
    assert_eq!(body["email"], "alice@example.com");
}

#[tokio::test]
async fn test_create_user_duplicate_email() {
    let app = spawn_test_app().await;
    // Create first user
    create_test_user(&app, "alice@example.com").await;
    // Attempt duplicate
    let response = create_user_request(&app, "alice@example.com").await;
    assert_eq!(response.status(), StatusCode::BAD_REQUEST);
}
```

## 环境变量

```bash
# Server
HOST=0.0.0.0
PORT=8080
RUST_LOG=info,tower_http=debug

# Database
DATABASE_URL=postgres://user:pass@localhost:5432/myapp

# Auth
JWT_SECRET=your-secret-key-min-32-chars
JWT_EXPIRY_HOURS=24

# Optional
CORS_ALLOWED_ORIGINS=http://localhost:3000
```

## 测试策略

```bash
# 运行所有测试
cargo test

# 带输出运行
cargo test -- --nocapture

# 运行特定测试模块
cargo test api_users

# 检查覆盖率（需要 cargo-llvm-cov）
cargo llvm-cov --html
open target/llvm-cov/html/index.html

# 代码检查
cargo clippy -- -D warnings

# 格式检查
cargo fmt -- --check
```

## ECC 工作流

```bash
# 规划
/plan "Add order fulfillment with Stripe payment"

# 基于 TDD 的开发
/tdd                    # 基于 cargo test 的 TDD 工作流

# 审查
/code-review            # Rust 特定的代码审查
/security-scan          # 依赖审计 + unsafe 扫描

# 验证
/verify                 # 构建、clippy、测试、安全扫描
```

## Git 流程

- `feat:` 新功能，`fix:` 错误修复，`refactor:` 代码重构
- 从 `main` 创建功能分支，必须通过 PR 合并
- CI：`cargo fmt --check`、`cargo clippy`、`cargo test`、`cargo audit`
- 部署：基于 `scratch` 或 `distroless` 基础镜像的 Docker 多阶段构建
