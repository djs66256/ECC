---
description: 全面的 Rust 代码审查，涵盖所有权、生命周期、错误处理、unsafe 用法和惯用模式。调用 rust-reviewer agent。
translated_from: rust-review.md
translated_at: 2026-06-21
---

# Rust 代码审查

此命令调用 **rust-reviewer** agent 执行全面的 Rust 代码审查。

## 功能介绍

1. **验证自动化检查**：运行 `cargo check`、`cargo clippy -- -D warnings`、`cargo fmt --check` 和 `cargo test` — 如有失败则停止
2. **识别 Rust 变更**：通过 `git diff HEAD~1`（或在 PR 中使用 `git diff main...HEAD`）查找修改过的 `.rs` 文件
3. **运行安全审计**：如果可用则执行 `cargo audit`
4. **安全扫描**：检查 unsafe 用法、命令注入 (command injection)、硬编码密钥
5. **所有权审查**：分析不必要的克隆、生命周期 (lifetime) 问题、借用模式
6. **生成报告**：按严重程度对问题分类

## 何时使用

在以下情况使用 `/rust-review`：

- 编写或修改 Rust 代码后
- 提交 Rust 变更前
- 审查包含 Rust 代码的拉取请求时
- 接手新的 Rust 代码库时
- 学习惯用的 Rust 模式时

## 审查类别

### 严重（必须修复）

- 生产代码路径中未检查的 `unwrap()`/`expect()`
- 缺少 `// SAFETY:` 注释记录不变量的 `unsafe`
- 通过字符串插值构造查询导致的 SQL 注入 (SQL injection)
- 通过未验证输入在 `std::process::Command` 中导致的命令注入 (command injection)
- 硬编码的凭证
- 通过原始指针导致的释放后使用 (use-after-free)

### 高（应修复）

- 为满足借用检查器而进行不必要的 `.clone()`
- 参数类型为 `String` 而 `&str` 或 `impl AsRef<str>` 已足够
- 在异步上下文中阻塞（`std::thread::sleep`、`std::fs`）
- 共享类型缺少 `Send`/`Sync` 约束
- 对业务关键型枚举使用通配符 `_ =>` 匹配
- 过长的函数（超过 50 行）

### 中（建议考虑）

- 热路径中的不必要分配
- 已知大小时未使用 `with_capacity`
- 无故抑制 clippy 警告
- 公开 API 缺少 `///` 文档
- 考虑在非 `must_use` 的返回类型上使用 `#[must_use]`，当忽略返回值可能是一个 bug 时

## 运行的自动化检查

```bash
# Build gate (must pass before review)
cargo check

# Lints and suggestions
cargo clippy -- -D warnings

# Formatting
cargo fmt --check

# Tests
cargo test

# Security audit (if available)
if command -v cargo-audit >/dev/null; then cargo audit; else echo "cargo-audit not installed"; fi
```

## 使用示例

````text
User: /rust-review

Agent:
# Rust Code Review Report

## Files Reviewed
- src/service/user.rs (modified)
- src/handler/api.rs (modified)

## Static Analysis Results
- Build: Successful
- Clippy: No warnings
- Formatting: Passed
- Tests: All passing

## Issues Found

[CRITICAL] Unchecked unwrap in Production Path
File: src/service/user.rs:28
Issue: Using `.unwrap()` on database query result
```rust
let user = db.find_by_id(id).unwrap();  // Panics on missing user
```
Fix: Propagate error with context
```rust
let user = db.find_by_id(id)
    .context("failed to fetch user")?;
```

[HIGH] Unnecessary Clone
File: src/handler/api.rs:45
Issue: Cloning String to satisfy borrow checker
```rust
let name = user.name.clone();
process(&user, &name);
```
Fix: Restructure to avoid clone
```rust
let result = process_name(&user.name);
use_user(&user, result);
```

## Summary
- CRITICAL: 1
- HIGH: 1
- MEDIUM: 0

Recommendation: Block merge until CRITICAL issue is fixed
````

## 批准标准

| 状态 | 条件 |
|------|------|
| 批准 | 无严重或高优先级问题 |
| 警告 | 仅存在中等问题（谨慎合并） |
| 阻止 | 发现严重或高优先级问题 |

## 与其他命令的集成

- 先使用 `/rust-test` 确保测试通过
- 如果出现构建错误，使用 `/rust-build`
- 在提交前使用 `/rust-review`
- 对非 Rust 相关问题使用 `/code-review`

## 相关资源

- Agent：`agents/rust-reviewer.md`
- Skills：`skills/rust-patterns/`、`skills/rust-testing/`
