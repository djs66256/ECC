---
paths:
  - "**/*.pl"
  - "**/*.pm"
  - "**/*.t"
  - "**/*.psgi"
  - "**/*.cgi"
translated_from: hooks.md
translated_at: 2026-06-22
---
# Perl 钩子 (Perl Hooks)

> 本文档是对 [common/hooks.md](../common/hooks.md) 的扩展，补充了 Perl 特有的内容。

## PostToolUse 钩子 (PostToolUse Hooks)

在 `~/.claude/settings.json` 中配置：

- **perltidy**：编辑后自动格式化 `.pl` 和 `.pm` 文件
- **perlcritic**：编辑 `.pm` 文件后运行代码检查

## 警告 (Warnings)

- 在非脚本的 `.pm` 文件中谨慎使用 `print` —— 推荐使用 `say` 或日志模块（例如 `Log::Any`）
