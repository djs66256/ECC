---
description: 增量修复 Rust 构建错误、借用检查器问题和依赖问题。调用 rust-build-resolver Agent 进行最小化精确修复。
translated_from: rust-build.md
translated_at: 2026-06-21
---

# Rust 构建与修复 (Rust Build and Fix)

本命令调用 **rust-build-resolver** Agent，以最小改动增量修复 Rust 构建错误。

## 本命令的功能 (What This Command Does)

1. **运行诊断**：执行 `cargo check`、`cargo clippy`、`cargo fmt --check`
2. **解析错误**：识别错误码及受影响文件
3. **增量修复**：每次修复一个错误
4. **验证每次修复**：每次更改后重新运行 `cargo check`
5. **报告汇总**：显示已修复及剩余的问题

## 何时使用 (When to Use)

在以下情况下使用 `/rust-build`：

- `cargo build` 或 `cargo check` 失败并报错
- `cargo clippy` 报告警告
- 借用检查器 (borrow checker) 或生命周期 (lifetime) 错误阻塞编译
- Cargo 依赖解析失败
- 拉取导致构建失败的变更后

## 运行的诊断命令 (Diagnostic Commands Run)

```bash
# Primary build check
cargo check 2>&1

# Lints and suggestions
cargo clippy -- -D warnings 2>&1

# Formatting check
cargo fmt --check 2>&1

# Dependency issues
cargo tree --duplicates

# Security audit (if available)
if command -v cargo-audit >/dev/null; then cargo audit; else echo "cargo-audit not installed"; fi
```

## 示例会话 (Example Session)

````text
User: /rust-build

Agent:
# Rust 构建修复 (Rust Build Resolution)

## 初始诊断 (Initial Diagnostics)

```bash
$ cargo check
error[E0502]: cannot borrow `map` as mutable because it is also borrowed as immutable
  --> src/service/cache.rs:25:5
error[E0308]: mismatched types
  --> src/handler/api.rs:42:12
error[E0425]: cannot find value `db` in this scope
  --> src/handler/api.rs:58:9
```

发现错误数：3

## 修复 1：借用检查器错误 (Borrow Checker Error)

文件：src/service/cache.rs:25
错误：E0502 — 不能将 `map` 作为可变引用借用，因为其已被不可变引用借用
原因：在可变插入操作期间不可变借用仍然有效

```rust
// Changed: restructured to end immutable borrow before mutable access
if !map.contains_key("key") {
    map.insert("key".into(), default);
}
```

```bash
$ cargo check
# 2 errors remaining
```

## 修复 2：类型不匹配 (Type Mismatch)

文件：src/handler/api.rs:42
错误：E0308 — 类型不匹配：期望 `usize`，发现 `&str`

```rust
// Changed
let count = params.get("count");
// To
let count: usize = params.get("count")
    .and_then(|s| s.parse().ok())
    .unwrap_or(0);
```

```bash
$ cargo check
# 1 error remaining
```

## 修复 3：未解析的名称 (Unresolved Name)

文件：src/handler/api.rs:58
错误：E0425 — 在此作用域中找不到值 `db`
原因：缺少导入

```rust
// Added
use crate::db;
```

```bash
$ cargo check
# Build successful!
```

## 最终验证 (Final Verification)

```bash
$ cargo clippy -- -D warnings
# No warnings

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

## 汇总 (Summary)

| 指标 | 数量 |
|--------|-------|
| 修复的构建错误 | 3 |
| 修复的 Clippy 警告 | 0 |
| 修改的文件 | 2 |
| 剩余问题 | 0 |

构建状态：成功
````

## 常见错误修复 (Common Errors Fixed)

| 错误 | 典型修复方案 |
|-------|-------------|
| `cannot borrow as mutable` | 重新组织代码以先结束不可变借用；仅在必要时 clone |
| `does not live long enough` | 使用拥有所有权的类型或添加生命周期标注 |
| `cannot move out of` | 重新组织以获取所有权；clone 仅作为最后手段 |
| `mismatched types` | 添加 `.into()`、`as` 或显式类型转换 |
| `trait X not implemented` | 添加 `#[derive(Trait)]` 或手动实现 |
| `unresolved import` | 添加到 Cargo.toml 或修复 `use` 路径 |
| `cannot find value` | 添加导入或修复路径 |

## 修复策略 (Fix Strategy)

1. **优先构建错误** — 代码必须能编译
2. **其次 Clippy 警告** — 修复可疑结构
3. **再次格式化** — 符合 `cargo fmt`
4. **每次修复一个** — 每次变更后验证
5. **最小改动** — 不要重构，仅修复

## 停止条件 (Stop Conditions)

Agent 将在以下情况下停止并报告：

- 同一错误在 3 次尝试后仍然存在
- 修复引入了更多错误
- 需要架构级变更
- 借用检查器错误需要重新设计数据所有权

## 相关命令 (Related Commands)

- `/rust-test` — 构建成功后运行测试
- `/rust-review` — 审查代码质量
- `verification-loop` skill — 完整验证循环

## 相关内容 (Related)

- Agent：`agents/rust-build-resolver.md`
- Skill：`skills/rust-patterns/`
