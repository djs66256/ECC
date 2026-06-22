---
paths:
  - "**/*.rs"
translated_from: coding-style.md
translated_at: 2026-06-22
---

# Rust 编码风格 (Rust Coding Style)

> 本文件以 Rust 特有内容扩展 [common/coding-style.md](../common/coding-style.md)。

## 格式化 (Formatting)

- **rustfmt** 用于格式执行 — 提交前始终运行 `cargo fmt`
- **clippy** 用于代码检查 — `cargo clippy -- -D warnings`（将警告视为错误）
- 4 空格缩进（rustfmt 默认）
- 最大行宽：100 字符（rustfmt 默认）

## 不可变性 (Immutability)

Rust 变量默认不可变 — 请遵从这一特性：

- 默认使用 `let`；仅在需要可变性时使用 `let mut`
- 优先返回新值而非原地修改
- 当函数可能或可能不需要分配时使用 `Cow<'_, T>`

```rust
use std::borrow::Cow;

// 良好 — 默认不可变，返回新值
fn normalize(input: &str) -> Cow<'_, str> {
    if input.contains(' ') {
        Cow::Owned(input.replace(' ', "_"))
    } else {
        Cow::Borrowed(input)
    }
}

// 不佳 — 不必要的可变性
fn normalize_bad(input: &mut String) {
    *input = input.replace(' ', "_");
}
```

## 命名 (Naming)

遵循标准 Rust 命名约定：
- 函数、方法、变量、模块、crate 使用 `snake_case`
- 类型、trait、枚举、类型参数使用 `PascalCase`（UpperCamelCase）
- 常量和静态变量使用 `SCREAMING_SNAKE_CASE`
- 生命周期：简短小写（`'a`、`'de`）— 复杂情况使用描述性名称（`'input`）

## 所有权与借用 (Ownership and Borrowing)

- 默认借用（`&T`）；仅在需要存储或消费时获取所有权
- 切勿在未理解根本原因的情况下使用 clone 来满足借用检查器
- 函数参数优先接受 `&str` 而非 `String`，`&[T]` 而非 `Vec<T>`
- 对于需要拥有 `String` 的构造函数，使用 `impl Into<String>`

```rust
// 良好 — 无需所有权时使用借用
fn word_count(text: &str) -> usize {
    text.split_whitespace().count()
}

// 良好 — 通过 Into 在构造函数中获取所有权
fn new(name: impl Into<String>) -> Self {
    Self { name: name.into() }
}

// 不佳 — 接受 String 而 &str 已足够
fn word_count_bad(text: String) -> usize {
    text.split_whitespace().count()
}
```

## 错误处理 (Error Handling)

- 使用 `Result<T, E>` 和 `?` 进行传播 — 生产代码中绝不使用 `unwrap()`
- **库 (Library)**：使用 `thiserror` 定义类型化错误
- **应用 (Application)**：使用 `anyhow` 提供灵活的错误上下文
- 使用 `.with_context(|| format!("failed to ..."))?` 添加上下文
- 仅将 `unwrap()` / `expect()` 保留给测试和真正不可达的状态

```rust
// 良好 — 使用 thiserror 的库错误
#[derive(Debug, thiserror::Error)]
pub enum ConfigError {
    #[error("无法读取配置: {0}")]
    Io(#[from] std::io::Error),
    #[error("配置格式无效: {0}")]
    Parse(String),
}

// 良好 — 使用 anyhow 的应用错误
use anyhow::Context;

fn load_config(path: &str) -> anyhow::Result<Config> {
    let content = std::fs::read_to_string(path)
        .with_context(|| format!("failed to read {path}"))?;
    toml::from_str(&content)
        .with_context(|| format!("failed to parse {path}"))
}
```

## 迭代器优先于循环 (Iterators Over Loops)

对于数据转换优先使用迭代器链；对于复杂控制流使用循环：

```rust
// 良好 — 声明式且可组合
let active_emails: Vec<&str> = users.iter()
    .filter(|u| u.is_active)
    .map(|u| u.email.as_str())
    .collect();

// 良好 — 包含提前返回的复杂逻辑使用循环
for user in &users {
    if let Some(verified) = verify_email(&user.email)? {
        send_welcome(&verified)?;
    }
}
```

## 模块组织 (Module Organization)

按领域组织，而非按类型：

```text
src/
├── main.rs
├── lib.rs
├── auth/           # 领域模块
│   ├── mod.rs
│   ├── token.rs
│   └── middleware.rs
├── orders/         # 领域模块
│   ├── mod.rs
│   ├── model.rs
│   └── service.rs
└── db/             # 基础设施
    ├── mod.rs
    └── pool.rs
```

## 可见性 (Visibility)

- 默认私有；内部共享使用 `pub(crate)`
- 仅将 crate 公开 API 的部分标记为 `pub`
- 从 `lib.rs` 重新导出公开 API

## 参考 (References)

请参阅 skill：`rust-patterns` 了解全面的 Rust 习语和模式。
