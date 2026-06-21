---
paths:
  - "**/*.rs"
  - "**/Cargo.toml"
translated_from: hooks.md
translated_at: 2026-06-21
---
# Rust 钩子

> 此文件使用 Rust 特定的内容扩展了 [common/hooks.md](../common/hooks.md)。

## PostToolUse 钩子

在 `~/.claude/settings.json` 中配置：

- **cargo fmt**: 在编辑 `.rs` 文件后自动格式化
- **cargo clippy**: 在编辑 Rust 文件后执行 lint 检查
- **cargo check**: 在变更后验证编译（比 `cargo build` 更快）
