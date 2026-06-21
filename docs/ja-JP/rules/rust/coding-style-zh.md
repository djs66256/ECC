---
paths:
  - "**/*.rs"
translated_from: coding-style.md
translated_at: 2026-06-21
---
# Rust 编码风格 (Rust Coding Style)

> 此文件在 [common/coding-style.md](../common/coding-style.md) 的基础上扩展了 Rust 特有的内容。

## 格式化 (Format)

- 强制使用 **rustfmt** — 提交前务必执行 `cargo fmt`
- 代码检查使用 **clippy** — `cargo clippy -- -D warnings`（将警告视为错误）
- 4 空格缩进（rustfmt 默认）
- 最大行宽：100 字符（rustfmt 默认）

## 不可变性 (Immutability)

Rust 的变量默认不可变 — 善用这一特性：

- 默认使用 `let`。只有在需要可变性时才使用 `let mut`
- 优先返回新值，而非原地修改
- 不确定函数是否需要分配时，使用 `Cow<'_, T>`

```rust
use std::borrow::Cow;

// 好的做法 — 默认不可变，返回新值
fn normalize(input: &str) -> Cow<'_, str> {
    if input.contains(' ') {
        Cow::Owned(input.replace(' ', "_"))
    } else {
        Cow::Borrowed(input)
    }
}

// 坏的做法 — 不必要的可变性
fn normalize_bad(input: &mut String) {
    *input = input.replace(' ', "_");
}
```

## 命名 (Naming)

遵循标准的 Rust 命名规范：
- 函数、方法、变量、模块、crate 使用 `snake_case`
- 类型、trait、枚举、类型参数使用 `PascalCase`（UpperCamelCase）
- 常量和静态变量使用 `SCREAMING_SNAKE_CASE`
- 生命周期：简短的小写字母（`'a`、`'de`）— 复杂情况使用描述性名称（`'input`）

## 所有权与借用 (Ownership and Borrowing)

- 默认借用（`&T`）。仅在需要存储或消费时才获取所有权
- 不要为了满足借用检查器而克隆，需理解根本原因
- 函数参数优先接受 `&str` 而非 `String`，优先接受 `&[T]` 而非 `Vec<T>`
- 需要持有 `String` 的构造函数使用 `impl Into<String>`

```rust
// 好的做法 — 不需要所有权时借用
fn word_count(text: &str) -> usize {
    text.split_whitespace().count()
}

// 好的做法 — 使用 Into 在构造函数中获取所有权
fn new(name: impl Into<String>) -> Self {
    Self { name: name.into() }
}

// 坏的做法 — &str 已足够却获取 String
fn word_count_bad(text: String) -> usize {
    text.split_whitespace().count()
}
```

## 错误处理 (Error Handling)

- 使用 `Result<T, E>` 和 `?` 进行传播 — 生产代码中不使用 `unwrap()`
- **库代码**：使用 `thiserror` 定义类型化错误
- **应用代码**：使用 `anyhow` 处理灵活的错误上下文
- 使用 `.with_context(|| format!("failed to ..."))?` 添加上下文
- `unwrap()` / `expect()` 仅用于测试和真正不可达的状态

```rust
// 好的做法 — 使用 thiserror 的库错误
#[derive(Debug, thiserror::Error)]
pub enum ConfigError {
    #[error("failed to read config: {0}")]
    Io(#[from] std::io::Error),
    #[error("invalid config format: {0}")]
    Parse(String),
}

// 好的做法 — 使用 anyhow 的应用错误
use anyhow::Context;

fn load_config(path: &str) -> anyhow::Result<Config> {
    let content = std::fs::read_to_string(path)
        .with_context(|| format!("failed to read {path}"))?;
    toml::from_str(&content)
        .with_context(|| format!("failed to parse {path}"))
}
```

## 优先使用迭代器而非循环 (Iterators over Loops)

优先使用迭代器链进行数据转换。复杂控制流使用循环：

```rust
// 好的做法 — 声明式、可组合
let active_emails: Vec<&str> = users.iter()
    .filter(|u| u.is_active)
    .map(|u| u.email.as_str())
    .collect();

// 好的做法 — 需提前返回的复杂逻辑使用循环
for user in &users {
    if let Some(verified) = verify_email(&user.email)? {
        send_welcome(&verified)?;
    }
}
```

## 模块组织 (Module Organization)

按领域而非按类型组织：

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

- 默认为私有。内部共享使用 `pub(crate)`
- 仅对 crate 公共 API 的一部分使用 `pub`
- 从 `lib.rs` 重新导出公共 API

## 参考 (References)

完整的 Rust 惯用写法与模式请参考技能: `rust-patterns`。
