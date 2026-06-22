---
paths:
  - "**/*.rs"
translated_from: security.md
translated_at: 2026-06-22
---

# Rust 安全 (Rust Security)

> 本文以 Rust 特定内容扩展了 [common/security.md](../common/security.md)。

## 密钥管理 (Secrets Management)

- 切勿在源代码中硬编码 API 密钥、令牌或凭证
- 使用环境变量：`std::env::var("API_KEY")`
- 启动时若缺少必需密钥，应快速失败
- 将 `.env` 文件加入 `.gitignore`

```rust
// BAD
const API_KEY: &str = "sk-abc123...";

// GOOD — environment variable with early validation
fn load_api_key() -> anyhow::Result<String> {
    std::env::var("PAYMENT_API_KEY")
        .context("PAYMENT_API_KEY must be set")
}
```

## SQL 注入防护 (SQL Injection Prevention)

- 始终使用参数化查询 — 切勿将用户输入格式化为 SQL 字符串
- 使用查询构建器或 ORM（sqlx、diesel、sea-orm）配合绑定参数

```rust
// BAD — SQL injection via format string
let query = format!("SELECT * FROM users WHERE name = '{name}'");
sqlx::query(&query).fetch_one(&pool).await?;

// GOOD — parameterized query with sqlx
// Placeholder syntax varies by backend: Postgres: $1  |  MySQL: ?  |  SQLite: $1
sqlx::query("SELECT * FROM users WHERE name = $1")
    .bind(&name)
    .fetch_one(&pool)
    .await?;
```

## 输入验证 (Input Validation)

- 在系统边界对所有用户输入进行验证，然后再处理
- 利用类型系统强制保证不变量（newtype 模式）
- 解析而非验证 — 在边界处将非结构化数据转换为类型化结构体
- 拒绝无效输入并给出清晰的错误信息

```rust
// Parse, don't validate — invalid states are unrepresentable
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
        // For production use, prefer a validated email crate (e.g., `email_address`)
        Ok(Self(trimmed.to_string()))
    }

    pub fn as_str(&self) -> &str {
        &self.0
    }
}
```

## 不安全代码 (Unsafe Code)

- 尽量减少 `unsafe` 块 — 优先使用安全抽象
- 每个 `unsafe` 块必须附带 `// SAFETY:` 注释，解释其不变量
- 切勿为了便利而使用 `unsafe` 绕过借用检查器
- 审查时审计所有 `unsafe` 代码 — 若无合理理由，它是一个危险信号
- 优先使用安全的 FFI 封装来调用 C 库

```rust
// GOOD — safety comment documents ALL required invariants
let widget: &Widget = {
    // SAFETY: `ptr` is non-null, aligned, points to an initialized Widget,
    // and no mutable references or mutations exist for its lifetime.
    unsafe { &*ptr }
};

// BAD — no safety justification
unsafe { &*ptr }
```

## 依赖安全 (Dependency Security)

- 运行 `cargo audit` 扫描依赖中的已知 CVE 漏洞
- 运行 `cargo deny check` 检查许可和公告合规性
- 使用 `cargo tree` 审计传递性依赖
- 保持依赖更新 — 配置 Dependabot 或 Renovate
- 尽量减少依赖数量 — 添加新 crate 前先评估

```bash
# Security audit
cargo audit

# Deny advisories, duplicate versions, and restricted licenses
cargo deny check

# Inspect dependency tree
cargo tree
cargo tree -d  # Show duplicates only
```

## 错误信息 (Error Messages)

- 切勿在 API 响应中暴露内部路径、堆栈跟踪或数据库错误
- 在服务端记录详细错误；向客户端返回通用信息
- 使用 `tracing` 或 `log` 进行结构化服务端日志记录

```rust
// Map errors to appropriate status codes and generic messages
// (Example uses axum; adapt the response type to your framework)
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

## 参考资料 (References)

详见技能：`rust-patterns` 了解不安全代码指南和所有权模式。
详见技能：`security-review` 了解通用安全检查清单。
