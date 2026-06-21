---
description: 增量式修复 Rust 构建错误、借用检查器问题及依赖问题。调用 rust-build-resolver 代理进行最小化的精准修复。
translated_from: rust-build.md
translated_at: 2026-06-21
---

# Rust 构建与修复 (Rust Build & Fix)

此命令调用 **rust-build-resolver** 代理，以最小改动增量式修复 Rust 构建错误。

## 该命令的工作方式

1. **执行诊断**: 运行 `cargo check`、`cargo clippy`、`cargo fmt --check`
2. **分析错误**: 识别错误代码和受影响的文件
3. **增量式修复**: 每次只修复一个错误
4. **验证每次修复**: 每次更改后重新运行 `cargo check`
5. **报告摘要**: 显示已修复和剩余的问题

## 使用时机

在以下情况下使用 `/rust-build`:
- `cargo build` 或 `cargo check` 因错误而失败
- `cargo clippy` 报告警告
- 借用检查器或生命周期错误阻止编译
- Cargo 依赖解析失败
- 拉取了破坏构建的更改之后

## 执行的诊断命令

```bash
# 主构建检查
cargo check 2>&1

# lint 和建议
cargo clippy -- -D warnings 2>&1

# 格式检查
cargo fmt --check 2>&1

# 依赖问题
cargo tree --duplicates

# 安全审计（如可用）
if command -v cargo-audit >/dev/null; then cargo audit; else echo "cargo-audit not installed"; fi
```

## 会话示例

````text
User: /rust-build

Agent:
# Rust 构建解决 (Rust Build Resolution)

## 初始诊断

```bash
$ cargo check
error[E0502]: cannot borrow `map` as mutable because it is also borrowed as immutable
  --> src/service/cache.rs:25:5
error[E0308]: mismatched types
  --> src/handler/api.rs:42:12
error[E0425]: cannot find value `db` in this scope
  --> src/handler/api.rs:58:9
```

检测到错误: 3

## 修复 1: 借用检查器错误 (Borrow Checker Error)

File: src/service/cache.rs:25
Error: E0502 — 不能将 `map` 作为可变引用借用，因为它也被作为不可变引用借用
Cause: 在可变插入期间，不可变借用仍处于活跃状态

```rust
// 变更: 重构以在可变访问前结束不可变借用
if !map.contains_key("key") {
    map.insert("key".into(), default);
}
```

```bash
$ cargo check
# 剩余错误: 2
```

## 修复 2: 类型不匹配 (Type Mismatch)

File: src/handler/api.rs:42
Error: E0308 — mismatched types: expected `usize`, found `&str`

```rust
// 变更前
let count = params.get("count");
// 变更后
let count: usize = params.get("count")
    .and_then(|s| s.parse().ok())
    .unwrap_or(0);
```

```bash
$ cargo check
# 剩余错误: 1
```

## 修复 3: 未解析的名称 (Unresolved Name)

File: src/handler/api.rs:58
Error: E0425 — cannot find value `db` in this scope
Cause: 缺少 import

```rust
// 添加
use crate::db;
```

```bash
$ cargo check
# 构建成功！
```

## 最终验证

```bash
$ cargo clippy -- -D warnings
# 无警告

$ cargo test
running 6 tests
test service::cache::tests::test_insert ... ok
test service::cache::tests::test_get ... ok
test handler::api::tests::test_parse_count ... ok
test handler::api::tests::test_missing_count ... ok
test handler::api::tests::test_db_import ... ok
test handler::api::tests::test_response ... ok

test result: ok. 6 passed; 0 failed; 0 ignored
```

## 摘要

| 指标 | 数量 |
|-----------|------|
| 修复的构建错误 | 3 |
| 修复的 Clippy 警告 | 0 |
| 更改的文件 | 2 |
| 剩余问题 | 0 |

构建状态: SUCCESS
````

## 常见修复的错误

| 错误 | 典型修复 |
|--------|-------------|
| `cannot borrow as mutable` | 重构以先结束不可变借用。仅在合理的情况下使用 clone |
| `does not live long enough` | 使用所有权类型或添加生命周期注解 |
| `cannot move out of` | 重构为获取所有权。clone 仅作为最后手段 |
| `mismatched types` | 添加 `.into()`、`as` 或显式转换 |
| `trait X not implemented` | 添加 `#[derive(Trait)]` 或手动实现 |
| `unresolved import` | 添加到 Cargo.toml 或修正 `use` 路径 |
| `cannot find value` | 添加 import 或修正路径 |

## 修复策略

1. **先处理构建错误** — 代码必须能编译
2. **其次处理 Clippy 警告** — 修复可疑结构
3. **第三处理格式** — 符合 `cargo fmt`
4. **每次只修复一个** — 验证每个更改
5. **最小化改动** — 只修复，不重构

## 停止条件

代理在以下情况下停止并报告:
- 同一错误在 3 次尝试后仍然存在
- 修复引入了更多错误
- 需要架构变更
- 借用检查器错误需要重新设计数据所有权

## 相关命令

- `/rust-test` — 构建成功后运行测试
- `/rust-review` — 审查代码质量
- `verification-loop` 技能 — 完整验证循环

## 相关

- 代理: `agents/rust-build-resolver.md`
- 技能: `skills/rust-patterns/`
