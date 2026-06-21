---
paths:
  - "**/*.rs"
translated_from: security.md
translated_at: 2026-06-21
---
# Rust 安全 (Rust Security)

> 此文件扩展了 [common/security.md](../common/security.md) 中 Rust 特有的内容。

## 密钥管理 (Secret Management)

- 不要将 API 密钥、令牌、凭据硬编码到源代码中
- 使用环境变量：`std::env::var("API_KEY")`
- 如果启动时缺少必要的密钥，应立即失败
- 将 `.env` 文件添加到 `.gitignore` 中

```rust
// 错误示例
const API_KEY: &str = "sk-abc123...";

// 正确示例 — 带早期验证的环境变量
fn load_api_key() -> anyhow::Result<String> {
    std::env::var("PAYMENT_API_KEY")
        .context("PAYMENT_API_KEY must be set")
}
```

## SQL 注入防护 (SQL Injection Prevention)

- 始终使用参数化查询 — 不要将用户输入格式化到 SQL 字符串中
- 使用带绑定参数的查询构建器或 ORM（sqlx、diesel、sea-orm）

```rust
// 错误示例 — 通过格式化字符串导致的 SQL 注入
let query = format!("SELECT * FROM users WHERE name = '{name}'");
sqlx::query(&query).fetch_one(&pool).await?;

// 正确示例 — 使用 sqlx 进行参数化查询
// 占位符语法因后端而异: Postgres: $1  |  MySQL: ?  |  SQLite: $1
sqlx::query("SELECT * FROM users WHERE name = $1")
    .bind(&name)
    .fetch_one(&pool)
    .await?;
```

## 输入验证 (Input Validation)

- 在处理前，在系统边界验证所有用户输入
- 使用类型系统强制不变性条件（newtype 模式）
- 优先解析而非验证 — 在边界将非结构化数据转换为类型化结构体
- 以清晰的错误消息拒绝无效输入

```rust
// 优先解析而非验证 — 无效状态不可表达
pub struct Email(String);

impl Email {
    pub fn parse(input: &str) -> Result<Self, ValidationError> {
        let trimmed = input.trim();
        let at_pos = trimmed.find('@')
            .filter(|&p| p > 0 && p < trimmed.len() - 1)
            .ok_or_else(|| ValidationError::InvalidEmail(input.to_string()))?;
        let domain = &trimmed[at_pos + 1..];
        if trimmed.len() > 254 || !domain.contains('.') {
            return Err(ValidationError::InvalidEmail(input.to_string()));
        }
        // 生产环境中建议使用已验证的邮件 crate（例如 `email_address`）
        Ok(Self(trimmed.to_string()))
    }

    pub fn as_str(&self) -> &str {
        &self.0
    }
}
```

## 不安全代码 (Unsafe Code)

- 尽量减少 `unsafe` 块 — 优先使用安全抽象
- 所有 `unsafe` 块必须附带 `// SAFETY:` 注释，说明不变性条件
- 不要为了便利而使用 `unsafe` 绕过借用检查器
- 审查时审计所有 `unsafe` 代码 — 没有正当理由就使用是不安全的信号
- 对 C 库优先使用安全的 FFI 包装器

```rust
// 正确示例 — safety 注释记录了所有必要的不变性条件
let widget: &Widget = {
    // SAFETY: `ptr` 指向 non-null、已对齐、已初始化的 Widget，
    // 在其生命周期内不存在可变引用或修改。
    unsafe { &*ptr }
};

// 错误示例 — 没有 safety 的正当理由
unsafe { &*ptr }
```

## 依赖项安全 (Dependency Security)

- 运行 `cargo audit` 扫描依赖项中已知的 CVE
- 使用 `cargo deny check` 检查许可和 advisory 合规性
- 使用 `cargo tree` 审计传递依赖项
- 保持依赖项最新 — 配置 Dependabot 或 Renovate
- 尽量减少依赖项数量 — 在添加新 crate 前先进行评估

```bash
# 安全审计
cargo audit

# 拒绝 advisory、重复版本、受限许可
cargo deny check

# 检查依赖树
cargo tree
cargo tree -d  # 仅显示重复项
```

## 错误消息 (Error Messages)

- 不要在 API 响应中暴露内部路径、堆栈跟踪、数据库错误
- 详细错误应在服务器端记录日志。向客户端返回通用消息
- 使用 `tracing` 或 `log` 进行结构化的服务器端日志记录

```rust
// 将错误映射到适当的状态码和通用消息
// （示例中使用 axum。响应类型请根据框架调整）
match order_service.find_by_id(id) {
    Ok(order) => Ok((StatusCode::OK, Json(order))),
    Err(ServiceError::NotFound(_)) => {
        tracing::info!(order_id = id, "order not found");
        Err((StatusCode::NOT_FOUND, "Resource not found"))
    }
    Err(e) => {
        tracing::error!(order_id = id, error = %e, "unexpected error");
        Err((StatusCode::INTERNAL_SERVER_ERROR, "Internal server error"))
    }
}
```

## 参考 (References)

关于不安全代码的指南和所有权模式，请参考技能: `rust-patterns`。
关于通用安全检查清单，请参考技能: `security-review`。
