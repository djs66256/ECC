---
inclusion: fileMatch
fileMatchPattern: "*.rs"
description: Rust 特有模式：所有权、生命周期、错误处理及最佳实践。
translated_from: rust-patterns.md
translated_at: 2026-06-21
---

# Rust 模式 (Rust Patterns)

> 本文件在通用模式之上扩展了 Rust 专属内容。

## 格式化和代码检查 (Formatting & Linting)

- 在提交前运行 `cargo fmt`
- 运行 `cargo clippy -- -D warnings`（将警告视为错误）

## 不可变性与所有权 (Immutability & Ownership)

- 默认使用 `let`；仅在需要可变性时使用 `let mut`
- 默认使用借用 (`&T`)；仅在需要存储或消费时获取所有权
- 函数参数中优先使用 `&str` 而非 `String`，`&[T]` 而非 `Vec<T>`
- 不要在不理解根本原因的情况下，仅仅为了满足借用检查器而进行克隆

```rust
// 好 — 所有权不需要时使用借用
fn word_count(text: &str) -> usize {
    text.split_whitespace().count()
}

// 好 — 在构造函数中通过 Into 获取所有权
fn new(name: impl Into<String>) -> Self {
    Self { name: name.into() }
}
```

## 错误处理 (Error Handling)

- 使用 `Result<T, E>` 和 `?` 进行传播 — 生产代码中绝不使用 `unwrap()`
- 库代码：使用 `thiserror` 定义类型化错误
- 应用程序：使用 `anyhow` 提供灵活的错误上下文
- `unwrap()` / `expect()` 仅保留给测试和真正不可达的状态

```rust
#[derive(Debug, thiserror::Error)]
pub enum ConfigError {
    #[error("读取配置失败: {0}")]
    Io(#[from] std::io::Error),
    #[error("配置格式无效: {0}")]
    Parse(String),
}
```

## 新类型模式 (Newtype Pattern)

使用不同的包装类型防止参数混淆：

```rust
struct UserId(u64);
struct OrderId(u64);

fn get_order(user: UserId, order: OrderId) -> anyhow::Result<Order> {
    todo!()
}
```

## 枚举状态机 (Enum State Machines)

将状态建模为枚举 — 使非法状态不可表示：

```rust
enum ConnectionState {
    Disconnected,
    Connecting { attempt: u32 },
    Connected { session_id: String },
    Failed { reason: String, retries: u32 },
}
```

始终进行穷尽匹配 — 对于业务关键型枚举，不使用通配符 `_`。

## 基于特征 (Trait) 的仓储模式 (Repository Pattern with Traits)

```rust
pub trait OrderRepository: Send + Sync {
    fn find_by_id(&self, id: u64) -> Result<Option<Order>, StorageError>;
    fn save(&self, order: &Order) -> Result<Order, StorageError>;
    fn delete(&self, id: u64) -> Result<(), StorageError>;
}
```

## 安全 (Security)

- 绝不硬编码机密 — 使用 `std::env::var("API_KEY")`
- 始终使用参数化查询（sqlx、diesel、sea-orm）
- 尽量减少 `unsafe` 代码块；每个 `unsafe` 必须附带 `// SAFETY:` 注释
- 在 CI 中运行 `cargo audit` 和 `cargo deny check`

## 测试 (Testing)

- 单元测试放在同一文件的 `#[cfg(test)]` 模块中
- 集成测试放在 `tests/` 目录下
- 使用 `rstest` 进行参数化测试，使用 `mockall` 进行特征模拟
- 通过 `cargo llvm-cov` 达成 80% 以上的覆盖率

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn creates_user_with_valid_email() {
        let user = User::new("Alice", "alice@example.com").unwrap();
        assert_eq!(user.name, "Alice");
    }
}
```

## 模块组织 (Module Organization)

按领域组织，而非按类型。默认使用私有可见性；内部共享使用 `pub(crate)`。

## 参考 (Reference)

参见代理：`rust-reviewer`、`rust-build-resolver` 以获取 Rust 专属的审查和构建错误解决帮助。
