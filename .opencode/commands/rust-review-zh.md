---
description: Rust 代码审查：所有权、安全性与惯用模式
agent: everything-claude-code:rust-reviewer
subtask: true
translated_from: rust-review.md
translated_at: 2026-06-21
---

# Rust 审查命令 (Rust Review Command)

审查 Rust 代码的惯用模式与最佳实践：$ARGUMENTS

## 你的任务 (Your Task)

1. **分析 Rust 代码**的惯用法和模式
2. **检查所有权 (ownership)** - 借用、生命周期、不必要的克隆
3. **审查错误处理** - 正确的 `?` 传播，生产环境不使用 unwrap
4. **验证安全性** - unsafe 使用、注入、机密信息

## 审查清单 (Review Checklist)

### 安全性 (CRITICAL)
- [ ] 生产路径中无未检查的 `unwrap()`/`expect()`
- [ ] `unsafe` 块带有 `// SAFETY:` 注释
- [ ] 无 SQL/命令注入
- [ ] 无硬编码的机密信息

### 所有权 (HIGH)
- [ ] 无为了满足借用检查器而进行的不必要 `.clone()`
- [ ] 函数参数中优先使用 `&str` 而非 `String`
- [ ] 函数参数中优先使用 `&[T]` 而非 `Vec<T>`
- [ ] 无过多的生命周期标注（可在生命周期省略 (lifetime elision) 处使用）

### 错误处理 (HIGH)
- [ ] 错误通过 `?` 传播；在 `anyhow`/`eyre` 应用代码中使用 `.context()`
- [ ] 无静默忽略的错误（`let _ = result;`）
- [ ] 库错误使用 `thiserror`，应用错误使用 `anyhow`

### 并发 (HIGH)
- [ ] 异步上下文中无阻塞操作
- [ ] 优先使用有界通道 (bounded channels)
- [ ] 处理 `Mutex` 中毒 (poisoning)
- [ ] `Send`/`Sync` 约束正确

### 代码质量 (MEDIUM)
- [ ] 函数控制在 50 行以内
- [ ] 无深层嵌套（超过 4 层）
- [ ] 业务枚举使用穷尽匹配 (exhaustive matching)
- [ ] 处理 Clippy 警告

## 报告格式 (Report Format)

### 严重问题 (CRITICAL Issues)
- [file:line] 问题描述
  建议：如何修复

### 高优先级问题 (HIGH Issues)
- [file:line] 问题描述
  建议：如何修复

### 中优先级问题 (MEDIUM Issues)
- [file:line] 问题描述
  建议：如何修复

---

**提示 (TIP)**：运行 `cargo clippy -- -D warnings` 和 `cargo fmt --check` 进行自动化检查。
