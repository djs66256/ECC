---
paths:
  - "**/*.pl"
  - "**/*.pm"
  - "**/*.t"
  - "**/*.psgi"
  - "**/*.cgi"
translated_from: hooks.md
translated_at: 2026-06-21
---

# Perl 钩子 (Perl Hooks)

> 此文件使用 Perl 特有的内容扩展了 [common/hooks.md](../common/hooks.md)。

## PostToolUse 钩子

在 `~/.claude/settings.json` 中配置：

- **perltidy**: 编辑后自动格式化 `.pl` 和 `.pm` 文件
- **perlcritic**: 编辑 `.pm` 文件后执行 lint 检查

## 警告

- 警告在非脚本的 `.pm` 文件中使用 `print` — 应使用 `say` 或日志模块（例如 `Log::Any`）
