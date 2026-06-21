---
name: rust-patterns
description: Rust 语言习惯用法、所有权、错误处理、trait、并发以及构建安全高效应用的最佳实践。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# Rust 开发模式 (Patrones de Desarrollo Rust)

用于构建安全、高效且可维护应用的 Rust 语言习惯用法和最佳实践。

## 何时使用 (Cuando Usar)

- 编写新的 Rust 代码
- 审查 Rust 代码
- 重构现有的 Rust 代码
- 设计 crate 结构和模块组织

## 工作原理 (Como Funciona)

本 skill 在六个关键领域强化 Rust 语言习惯约定：所有权和借用（ownership and borrowing）以在编译时防止数据竞争；使用 `Result`/`?` 传播错误，库中使用 `thiserror`、应用中使用 `anyhow`；使用枚举（enum）和穷尽模式匹配（exhaustive pattern matching）使非法状态无法表示；使用 trait 和泛型（generics）实现零成本抽象；使用 `Arc<Mutex<T>>`、通道（channels）和 async/await 实现安全并发；以及按领域组织的最小 `pub` 表面。

## 基本原则 (Principios Fundamentales)

### 1. 所有权和借用 (Ownership y Borrowing)

Rust 的所有权系统在编译时防止数据竞争和内存错误。

```rust
// 好：不需要所有权时传递引用
fn process(data: &[u8]) -> usize {
    data.len()
}

// 好：仅在需要存储或消费时获取所有权
fn store(data: Vec<u8>) -> Record {
    Record { payload: data }
}

// 差：不必要地克隆以绕过借用检查器
fn process_bad(data: &Vec<u8>) -> usize {
    let cloned = data.clone(); // 开销大——只需借用
    cloned.len()
}
```

### 使用 `Cow` 实现灵活的所有权

```rust
use std::borrow::Cow;

fn normalize(input: &str) -> Cow<'_, str> {
    if input.contains(' ') {
        Cow::Owned(input.replace(' ', "_"))
    } else {
        Cow::Borrowed(input) // 不需要修改时零成本
    }
}
```

## 错误处理 (Manejo de Errores)

### 使用 `Result` 和 `?` —— 生产环境中绝不使用 `unwrap()`

```rust
// 好：带上下文传播错误
use anyhow::{Context, Result};

fn load_config(path: &str) -> Result<Config> {
    let content = std::fs::read_to_string(path)
        .with_context(|| format!("failed to read config from {path}"))?;
    let config: Config = toml::from_str(&content)
        .with_context(|| format!("failed to parse config from {path}"))?;
    Ok(config)
}

// 差：出错时导致 panic
fn load_config_bad(path: &str) -> Config {
    let content = std::fs::read_to_string(path).unwrap(); // 崩溃！
    toml::from_str(&content).unwrap()
}
```

### 库错误用 `thiserror`，应用错误用 `anyhow`

```rust
// 库代码：结构化、类型化的错误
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

### 使用 `Option` 组合器替代嵌套匹配

```rust
// 好：组合器链
fn find_user_email(users: &[User], id: u64) -> Option<String> {
    users.iter()
        .find(|u| u.id == id)
        .map(|u| u.email.clone())
}

// 差：深度嵌套的匹配
fn find_user_email_bad(users: &[User], id: u64) -> Option<String> {
    match users.iter().find(|u| u.id == id) {
        Some(user) => match &user.email {
            email => Some(email.clone()),
        },
        None => None,
    }
}
```

## 枚举和模式匹配 (Enums y Pattern Matching)

### 使用枚举建模状态

```rust
// 好：不可能的状态无法表示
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

### 穷尽匹配 (Matching Exhaustivo) —— 业务逻辑中不使用通配符

```rust
// 好：显式处理每个变体
match command {
    Command::Start => start_service(),
    Command::Stop => stop_service(),
    Command::Restart => restart_service(),
    // 添加新变体会强制在这里处理
}

// 差：通配符隐藏了新变体
match command {
    Command::Start => start_service(),
    _ => {} // 静默忽略 Stop、Restart 和未来的变体
}
```

## Trait 和泛型 (Traits y Genericos)

### 接受泛型，返回具体类型

```rust
// 好：泛型输入，具体输出
fn read_all(reader: &mut impl Read) -> std::io::Result<Vec<u8>> {
    let mut buf = Vec::new();
    reader.read_to_end(&mut buf)?;
    Ok(buf)
}

// 好：trait bound 用于多重约束
fn process<T: Display + Send + 'static>(item: T) -> String {
    format!("processed: {item}")
}
```

### 使用 Trait 对象实现动态派发

```rust
// 当需要异构集合或插件系统时使用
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

### Newtype 模式实现类型安全

```rust
// 好：不同的类型防止参数混淆
struct UserId(u64);
struct OrderId(u64);

fn get_order(user: UserId, order: OrderId) -> Result<Order> {
    // 不会意外交换 user ID 和 order ID
    todo!()
}

// 差：容易混淆参数
fn get_order_bad(user_id: u64, order_id: u64) -> Result<Order> {
    todo!()
}
```

## 结构体和数据建模 (Structs y Modelado de Datos)

### 复杂构造的 Builder 模式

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

## 迭代器和闭包 (Iteradores y Closures)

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
// 收集到不同类型中
let names: Vec<_> = items.iter().map(|i| &i.name).collect();
let lookup: HashMap<_, _> = items.iter().map(|i| (i.id, i)).collect();
let combined: String = parts.iter().copied().collect();

// 收集 Results —— 遇到第一个错误时短路
let parsed: Result<Vec<i32>, _> = strings.iter().map(|s| s.parse()).collect();
```

## 并发 (Concurrencia)

### `Arc<Mutex<T>>` 用于可变共享状态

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

### 通道用于消息传递

```rust
use std::sync::mpsc;

let (tx, rx) = mpsc::sync_channel(16); // 带背压的有界通道

for i in 0..5 {
    let tx = tx.clone();
    std::thread::spawn(move || {
        tx.send(format!("message {i}")).expect("receiver disconnected");
    });
}
drop(tx); // 关闭发送端以使 rx 迭代器终止

for msg in rx {
    println!("{msg}");
}
```

### 使用 Tokio 实现异步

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

// 启动并发任务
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

## Unsafe 代码 (Codigo Unsafe)

### 何时使用 Unsafe 是可接受的

```rust
// 可接受：带有文档化不变量的 FFI 边界（Rust 2024+）
/// # Safety
/// `ptr` must be a valid, aligned pointer to an initialized `Widget`.
unsafe fn widget_from_raw<'a>(ptr: *const Widget) -> &'a Widget {
    // SAFETY: 调用者保证 ptr 是有效且对齐的
    unsafe { &*ptr }
}

// 可接受：带正确性验证的性能关键路径
// SAFETY: index 由于循环边界始终 < len
unsafe { slice.get_unchecked(index) }
```

### 何时 Unsafe 不可接受

```rust
// 差：使用 unsafe 绕过借用检查器
// 差：为方便而使用 unsafe
// 差：使用 unsafe 但没有 Safety 注释
// 差：在不相关的类型之间进行 transmute
```

## 模块系统和 Crate 结构 (Sistema de Modulos y Estructura de Crates)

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

### 可见性 —— 暴露最小接口

```rust
// 好：pub(crate) 用于内部共享
pub(crate) fn validate_input(input: &str) -> bool {
    !input.is_empty()
}

// 好：从 lib.rs 重新导出公共 API
pub mod auth;
pub use auth::AuthMiddleware;

// 差：把所有东西都设为 pub
pub fn internal_helper() {} // 应该是 pub(crate) 或私有的
```

## 工具集成 (Integracion con Herramientas)

### 基本命令

```bash
# 构建和验证
cargo build
cargo check              # 快速类型检查，无需代码生成
cargo clippy             # lint 检查和建议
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

## 快速参考：Rust 惯用法

| 惯用法 (Modismo) | 说明 |
|---------|-------------|
| 借用而非克隆 | 传递 `&T` 而非克隆，除非需要所有权 |
| 使非法状态无法表示 | 使用枚举仅对有效状态建模 |
| 用 `?` 代替 `unwrap()` | 传播错误，绝不在库/生产环境中导致 panic |
| 解析而非验证 | 在边界处将非结构化数据转换为类型化结构体 |
| Newtype 实现类型安全 | 将基本类型包装在 newtype 中以防止参数混淆 |
| 优先使用迭代器而非循环 | 声明式链更清晰且通常更快 |
| 在 Result 上使用 `#[must_use]` | 确保调用者处理返回值 |
| 使用 `Cow` 实现灵活所有权 | 当借用已足够时避免分配 |
| 穷尽匹配 | 对关键业务枚举不使用通配符 `_` |
| 最小 `pub` 表面 | 对内部 API 使用 `pub(crate)` |

## 应避免的反模式

```rust
// 差：在生产代码中使用 .unwrap()
let value = map.get("key").unwrap();

// 差：使用 .clone() 满足借用检查器而不理解原因
let data = expensive_data.clone();
process(&original, &data);

// 差：在 &str 就足够时使用 String
fn greet(name: String) { /* 应为 &str */ }

// 差：在库中使用 Box<dyn Error>（应使用 thiserror）
fn parse(input: &str) -> Result<Data, Box<dyn std::error::Error>> { todo!() }

// 差：忽略 must_use 警告
let _ = validate(input); // 静默丢弃了一个 Result

// 差：在异步上下文中阻塞
async fn bad_async() {
    std::thread::sleep(Duration::from_secs(1)); // 阻塞执行器！
    // 应使用：tokio::time::sleep(Duration::from_secs(1)).await;
}
```

**记住**：如果能编译通过，通常就是正确的——但前提是你避免使用 `unwrap()`，将 `unsafe` 降到最低，并让类型系统为你工作。
