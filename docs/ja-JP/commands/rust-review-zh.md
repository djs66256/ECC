---
description: 对 Rust 代码的所有权、生命周期、错误处理、unsafe 使用及惯用模式进行全面的代码审查。调用 rust-reviewer 代理。
translated_from: rust-review.md
translated_at: 2026-06-21
---

# Rust 代码审查

此命令调用 **rust-reviewer** 代理，执行 Rust 特有的全面代码审查。

## 此命令的工作方式

1. **验证自动检查**: 运行 `cargo check`、`cargo clippy -- -D warnings`、`cargo fmt --check`、`cargo test` — 任一失败则停止
2. **识别 Rust 变更**: 通过 `git diff HEAD~1`（在 PR 中为 `git diff main...HEAD`）检测变更的 `.rs` 文件
3. **执行安全审计**: 可用时运行 `cargo audit`
4. **安全性扫描**: 检查 unsafe 使用、命令注入、硬编码密钥
5. **所有权审查**: 分析不必要的 clone、生命周期问题、借用模式
6. **生成报告**: 按严重性对问题进行分类

## 何时使用

在以下情况下使用 `/rust-review`:
- 编写或修改 Rust 代码之后
- 提交 Rust 变更之前
- 审查包含 Rust 代码的拉取请求时
- 新加入 Rust 代码库时
- 学习惯用的 Rust 模式时

## 审查类别

### CRITICAL（必须修复）
- 生产代码路径中未检查的 `unwrap()`/`expect()`
- 缺少 `// SAFETY:` 注释的 `unsafe`（需记录不变性条件）
- 查询中使用字符串插值导致 SQL 注入
- `std::process::Command` 中使用未验证输入导致命令注入
- 硬编码的凭据
- 通过裸指针导致的 use-after-free

### HIGH（应修复）
- 为满足借用检查器而进行的不必要的 `.clone()`
- 使用 `&str` 或 `impl AsRef<str>` 即可时却使用 `String` 参数
- 在异步上下文中进行阻塞操作（`std::thread::sleep`、`std::fs`）
- 共享类型缺少 `Send`/`Sync` 约束
- 关键业务枚举中使用通配符 `_ =>` 匹配
- 过大的函数（超过 50 行）

### MEDIUM（应考虑）
- 热点路径中的不必要分配
- 当大小已知时缺少 `with_capacity`
- 无正当理由而抑制的 clippy 警告
- 缺少 `///` 文档的公开 API
- 对非 `must_use` 返回值类型考虑添加 `#[must_use]`（忽略返回值易导致 bug）

## 运行的自动检查

```bash
# 构建门控（审查前需通过）
cargo check

# 代码检查与建议
cargo clippy -- -D warnings

# 格式化
cargo fmt --check

# 测试
cargo test

# 安全审计（可用时）
if command -v cargo-audit >/dev/null; then cargo audit; else echo "cargo-audit not installed"; fi
```

## 使用示例

````text
User: /rust-review

Agent:
# Rust 代码审查报告

## 审查的文件
- src/service/user.rs（变更）
- src/handler/api.rs（变更）

## 静态分析结果
- 构建: 成功
- Clippy: 无警告
- 格式化: 通过
- 测试: 全部通过

## 检测到的问题

[CRITICAL] 生产路径中的未检查 unwrap
File: src/service/user.rs:28
Issue: 对数据库查询结果使用 `.unwrap()`
```rust
let user = db.find_by_id(id).unwrap();  // 用户未找到时 panic
```
Fix: 携带上下文传播错误
```rust
let user = db.find_by_id(id)
    .context("failed to fetch user")?;
```

[HIGH] 不必要的 Clone
File: src/handler/api.rs:45
Issue: 为满足借用检查器而克隆 String
```rust
let name = user.name.clone();
process(&user, &name);
```
Fix: 重构以避免 clone
```rust
let result = process_name(&user.name);
use_user(&user, result);
```

## 摘要
- CRITICAL: 1
- HIGH: 1
- MEDIUM: 0

建议: 在 CRITICAL 问题修复前阻止合并
````

## 批准标准

| 状态 | 条件 |
|-----------|------|
| 批准 | 没有 CRITICAL 或 HIGH 的问题 |
| 警告 | 仅 MEDIUM 问题（谨慎合并） |
| 阻止 | 检测到 CRITICAL 或 HIGH 的问题 |

## 与其他命令的集成

- 首先使用 `/rust-test` 确保测试通过
- 构建出错时使用 `/rust-build` 修复
- 在提交前使用 `/rust-review`
- 非 Rust 特有的问题使用 `/code-review`

## 相关

- 代理: `agents/rust-reviewer.md`
- 技能: `skills/rust-patterns/`、`skills/rust-testing/`
