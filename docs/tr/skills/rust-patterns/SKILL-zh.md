---
name: rust-patterns
description: 惯用的 Rust 模式、所有权、错误处理、trait、并发以及构建安全、高性能应用的最佳实践。
translated_from: SKILL.md
translated_at: 2026-06-22
origin: ECC
---

# Rust 开发模式 (Rust Geliştirme Desenleri)

用于构建安全、高性能且可维护应用的惯用 Rust 模式 (idiomatic Rust patterns) 和最佳实践。

## 何时使用 (Ne Zaman Kullanılır)

- 编写新的 Rust 代码
- 审查 Rust 代码
- 重构现有的 Rust 代码
- 设计 crate 结构和模块组织

## 工作原理 (Nasıl Çalışır)

本技能在六个主要领域强制推行惯用 Rust 规则：通过所有权 (ownership) 和借用 (borrowing) 在编译时防止数据竞争 (data race)；在库中使用 `thiserror`、在应用中使用 `anyhow` 配合 `Result`/`?` 进行错误传播 (error propagation)；使用枚举 (enum) 和全面的模式匹配 (pattern matching) 使非法状态不可表示；使用 trait 和泛型 (generics) 实现零成本抽象 (zero-cost abstraction)；通过 `Arc<Mutex<T>>`、通道 (channel) 和 async/await 实现安全并发 (safe concurrency)；以及按领域 (domain) 组织的最小化 `pub` 接口。

## 核心原则 (Temel İlkeler)

### 1. 所有权和借用 (Ownership ve Borrowing)

Rust 的所有权系统在编译时防止数据竞争和内存错误。

```rust
// 好：不需要所有权时传递引用
fn process(data: &[u8]) -> usize {
    data.len()
}

// 好：需要存储或消费时获取所有权
fn store(data: Vec<u8>) -> Record {
    Record { payload: data }
}

// 差：为绕过借用检查器而进行不必要的 clone
fn process_bad(data: &Vec<u8>) -> usize {
    let cloned = data.clone(); // 浪费——只需借用
    cloned.len()
}
```

### 灵活所有权使用 `Cow`

```rust
use std::borrow::Cow;

fn normalize(input: &str) -> Cow<'_, str> {
    if input.contains(' ') {
        Cow::Owned(input.replace(' ', "_"))
    } else {
        Cow::Borrowed(input) // 无需修改时零成本
    }
}
```

## 错误处理 (Hata İşleme)

### 使用 `Result` 和 `?` —— 生产环境中绝不使用 `unwrap()`

```rust
// 好：携带上下文传播错误
use anyhow::{Context, Result};

fn load_config(path: &str) -> Result<Config> {
    let content = std::fs::read_to_string(path)
        .with_context(|| format!("failed to read config from {path}"))?;
    let config: Config = toml::from_str(&content)
        .with_context(|| format!("failed to parse config from {path}"))?;
    Ok(config)
}

// 差：在错误发生时 panic
fn load_config_bad(path: &str) -> Config {
    let content = std::fs::read_to_string(path).unwrap(); // Panic!
    toml::from_str(&content).unwrap()
}
```

### 库错误使用 `thiserror`，应用错误使用 `anyhow`

```rust
// 库代码：结构化的、带类型信息的错误
use thiserror::Error;

#[derive(Debug, Error)]
pub enum StorageError {
    #[error("record not found: {id}")]
    NotFound { id: String },
    #[error("connection failed")]
    Connection(#[from] std::io::Error),
    #[error("invalid data: {0}")]
    InvalidData(String),
}

// 应用代码：灵活的错误处理
use anyhow::{bail, Result};

fn run() -> Result<()> {
    let config = load_config("app.toml")?;
    if config.workers == 0 {
        bail!("worker count must be > 0");
    }
    Ok(())
}
```

### 使用 `Option` 组合器 (Combinator) 替代嵌套匹配

```rust
// 好：组合器链
fn find_user_email(users: &[User], id: u64) -> Option<String> {
    users.iter()
        .find(|u| u.id == id)
        .map(|u| u.email.clone())
}

// 差：深层嵌套匹配
fn find_user_email_bad(users: &[User], id: u64) -> Option<String> {
    match users.iter().find(|u| u.id == id) {
        Some(user) => match &user.email {
            email => Some(email.clone()),
        },
        None => None,
    }
}
```

## 枚举和模式匹配 (Enum'lar ve Desen Eşleştirme)

### 将状态建模为枚举

```rust
// 好：不可能的状态不可表示
enum ConnectionState {
    Disconnected,
    Connecting { attempt: u32 },
    Connected { session_id: String },
    Failed { reason: String, retries: u32 },
}

fn handle(state: &ConnectionState) {
    match state {
        ConnectionState::Disconnected => connect(),
        ConnectionState::Connecting { attempt } if *attempt > 3 => abort(),
        ConnectionState::Connecting { .. } => wait(),
        ConnectionState::Connected { session_id } => use_session(session_id),
        ConnectionState::Failed { retries, .. } if *retries < 5 => retry(),
        ConnectionState::Failed { reason, .. } => log_failure(reason),
    }
}
```

### 全面匹配 —— 业务逻辑不适用通配符

```rust
// 好：显式处理每个变体
match command {
    Command::Start => start_service(),
    Command::Stop => stop_service(),
    Command::Restart => restart_service(),
    // 添加新变体将在此处强制处理
}

// 差：通配符掩盖了新变体
match command {
    Command::Start => start_service(),
    _ => {} // Stop、Restart 以及未来的变体被静默忽略
}
```

## Trait 和泛型 (Trait'ler ve Generic'ler)

### 接受泛型输入，返回具体类型

```rust
// 好：泛型输入，具体输出
fn read_all(reader: &mut impl Read) -> std::io::Result<Vec<u8>> {
    let mut buf = Vec::new();
    reader.read_to_end(&mut buf)?;
    Ok(buf)
}

// 好：多个约束使用 trait bound
fn process<T: Display + Send + 'static>(item: T) -> String {
    format!("processed: {item}")
}
```

### 动态分发使用 trait 对象 (Trait Object)

```rust
// 适用于需要异构集合或插件系统的场景
trait Handler: Send + Sync {
    fn handle(&self, request: &Request) -> Response;
}

struct Router {
    handlers: Vec<Box<dyn Handler>>,
}

// 需要性能时使用泛型（单态化）
fn fast_process<H: Handler>(handler: &H, request: &Request) -> Response {
    handler.handle(request)
}
```

### 类型安全使用 Newtype 模式 (Newtype Deseni)

```rust
// 好：不同类型防止参数混淆
struct UserId(u64);
struct OrderId(u64);

fn get_order(user: UserId, order: OrderId) -> Result<Order> {
    // 不会意外混淆用户 ID 和订单 ID
    todo!()
}

// 差：参数容易混淆
fn get_order_bad(user_id: u64, order_id: u64) -> Result<Order> {
    todo!()
}
```

## 结构体和数据建模 (Struct'lar ve Veri Modelleme)

### 复杂配置使用 Builder 模式

```rust
struct ServerConfig {
    host: String,
    port: u16,
    max_connections: usize,
}

impl ServerConfig {
    fn builder(host: impl Into<String>, port: u16) -> ServerConfigBuilder {
        ServerConfigBuilder { host: host.into(), port, max_connections: 100 }
    }
}

struct ServerConfigBuilder { host: String, port: u16, max_connections: usize }

impl ServerConfigBuilder {
    fn max_connections(mut self, n: usize) -> Self { self.max_connections = n; self }
    fn build(self) -> ServerConfig {
        ServerConfig { host: self.host, port: self.port, max_connections: self.max_connections }
    }
}

// 使用：ServerConfig::builder("localhost", 8080).max_connections(200).build()
```

## 迭代器和闭包 (Iterator'lar ve Closure'lar)

### 优先使用迭代器链而非手动循环

```rust
// 好：声明式、惰性、可组合
let active_emails: Vec<String> = users.iter()
    .filter(|u| u.is_active)
    .map(|u| u.email.clone())
    .collect();

// 差：命令式累积
let mut active_emails = Vec::new();
for user in &users {
    if user.is_active {
        active_emails.push(user.email.clone());
    }
}
```

### 使用带类型注解的 `collect()`

```rust
// 收集到不同类型
let names: Vec<_> = items.iter().map(|i| &i.name).collect();
let lookup: HashMap<_, _> = items.iter().map(|i| (i.id, i)).collect();
let combined: String = parts.iter().copied().collect();

// 收集 Result — 在第一个错误处短路
let parsed: Result<Vec<i32>, _> = strings.iter().map(|s| s.parse()).collect();
```

## 并发 (Eşzamanlılık)

### 共享可变状态使用 `Arc<Mutex<T>>`

```rust
use std::sync::{Arc, Mutex};

let counter = Arc::new(Mutex::new(0));
let handles: Vec<_> = (0..10).map(|_| {
    let counter = Arc::clone(&counter);
    std::thread::spawn(move || {
        let mut num = counter.lock().expect("mutex poisoned");
        *num += 1;
    })
}).collect();

for handle in handles {
    handle.join().expect("worker thread panicked");
}
```

### 消息传递使用通道 (Channel)

```rust
use std::sync::mpsc;

let (tx, rx) = mpsc::sync_channel(16); // 带背压的有界通道

for i in 0..5 {
    let tx = tx.clone();
    std::thread::spawn(move || {
        tx.send(format!("message {i}")).expect("receiver disconnected");
    });
}
drop(tx); // 关闭发送端，使 rx 迭代器结束

for msg in rx {
    println!("{msg}");
}
```

### 使用 Tokio 的异步编程

```rust
use tokio::time::Duration;

async fn fetch_with_timeout(url: &str) -> Result<String> {
    let response = tokio::time::timeout(
        Duration::from_secs(5),
        reqwest::get(url),
    )
    .await
    .context("request timed out")?
    .context("request failed")?;

    response.text().await.context("failed to read body")
}

// 生成并发任务
async fn fetch_all(urls: Vec<String>) -> Vec<Result<String>> {
    let handles: Vec<_> = urls.into_iter()
        .map(|url| tokio::spawn(async move {
            fetch_with_timeout(&url).await
        }))
        .collect();

    let mut results = Vec::with_capacity(handles.len());
    for handle in handles {
        results.push(handle.await.unwrap_or_else(|e| panic!("spawned task panicked: {e}")));
    }
    results
}
```

## Unsafe 代码 (Unsafe Kod)

### Unsafe 何时可接受

```rust
// 可接受：有文档化不变量的 FFI 边界 (Rust 2024+)
/// # Safety
/// `ptr` 必须是指向已初始化 `Widget` 的有效、对齐的指针。
unsafe fn widget_from_raw<'a>(ptr: *const Widget) -> &'a Widget {
    // SAFETY: 调用者保证 ptr 有效且对齐
    unsafe { &*ptr }
}

// 可接受：有正确性证明的高性能路径
// SAFETY: 循环边界确保 index 始终 < len
unsafe { slice.get_unchecked(index) }
```

### Unsafe 何时不可接受

```rust
// 差：使用 unsafe 绕过借用检查器
// 差：为了方便而使用 unsafe
// 差：没有 safety 注释时使用 unsafe
// 差：在不相关的类型之间进行 transmute
```

## 模块系统和 Crate 结构 (Modül Sistemi ve Crate Yapısı)

### 按领域组织，而非按类型

```text
my_app/
├── src/
│   ├── main.rs
│   ├── lib.rs
│   ├── auth/          # 领域模块
│   │   ├── mod.rs
│   │   ├── token.rs
│   │   └── middleware.rs
│   ├── orders/        # 领域模块
│   │   ├── mod.rs
│   │   ├── model.rs
│   │   └── service.rs
│   └── db/            # 基础设施
│       ├── mod.rs
│       └── pool.rs
├── tests/             # 集成测试
├── benches/           # 基准测试
└── Cargo.toml
```

### 可见性 —— 最小化暴露

```rust
// 好：内部共享使用 pub(crate)
pub(crate) fn validate_input(input: &str) -> bool {
    !input.is_empty()
}

// 好：从 lib.rs 重新导出 public API
pub mod auth;
pub use auth::AuthMiddleware;

// 差：将所有内容设为 pub
pub fn internal_helper() {} // 应为 pub(crate) 或私有
```

## 工具集成 (Araç Entegrasyonu)

### 基本命令

```bash
# 构建和检查
cargo build
cargo check              # 无代码生成，快速类型检查
cargo clippy             # 代码检查和建议
cargo fmt                # 格式化代码

# 测试
cargo test
cargo test -- --nocapture    # 显示 println 输出
cargo test --lib             # 仅单元测试
cargo test --test integration # 仅集成测试

# 依赖管理
cargo audit              # 安全审计
cargo tree               # 依赖树
cargo update             # 更新依赖

# 性能
cargo bench              # 运行基准测试
```

## 快速参考：Rust 惯用模式 (Rust Deyimleri)

| 惯用模式 | 描述 |
|-------|----------|
| Clone 不如借用 | 除非需要所有权，否则传 `&T` 而非 clone |
| 使非法状态不可表示 | 使用枚举仅建模合法状态 |
| 用 `?` 替代 `unwrap()` | 传播错误，库/生产代码中绝不 panic |
| 验证后再解析 | 在边界处将非结构化数据转换为带类型的结构体 |
| 类型安全使用 newtype | 将基本类型包装到 newtype 中防止参数错位 |
| 优先使用迭代器而非循环 | 声明式链更清晰且通常更快 |
| Result 上使用 `#[must_use]` | 确保调用者处理返回值 |
| 灵活所有权使用 `Cow` | 借用足够时避免分配 |
| 全面匹配 | 业务关键枚举不使用通配符 `_` |
| 最小化 `pub` 接口 | 内部 API 使用 `pub(crate)` |

## 应避免的反模式 (Anti-Desenler)

```rust
// 差：生产代码中使用 .unwrap()
let value = map.get("key").unwrap();

// 差：为迎合借用检查器而不加理解的 .clone()
let data = expensive_data.clone();
process(&original, &data);

// 差：在应使用 &str 时使用 String
fn greet(name: String) { /* 应为 &str */ }

// 差：在库中使用 Box<dyn Error>（请改用 thiserror）
fn parse(input: &str) -> Result<Data, Box<dyn std::error::Error>> { todo!() }

// 差：忽略 must_use 警告
let _ = validate(input); // 静默丢弃 Result

// 差：在异步上下文中阻塞
async fn bad_async() {
    std::thread::sleep(Duration::from_secs(1)); // 会阻塞执行器！
    // 应使用：tokio::time::sleep(Duration::from_secs(1)).await;
}
```

**记住**：能编译通过通常意味着正确——但前提是你避免使用 `unwrap()`、最小化 `unsafe`、并让类型系统为你工作。
