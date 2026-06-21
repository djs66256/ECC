---
paths:
  - "**/*.ts"
  - "**/*.tsx"
  - "**/*.js"
  - "**/*.jsx"
translated_from: hooks.md
translated_at: 2026-06-21
---

# TypeScript/JavaScript 钩子

> 此文件扩展了 [common/hooks.md](../common/hooks.md)，包含 TypeScript/JavaScript 特定的内容。

## PostToolUse 钩子

在 `~/.claude/settings.json` 中配置：

- **Prettier**：在编辑后自动格式化 JS/TS 文件
- **TypeScript 检查**：在编辑 `.ts`/`.tsx` 文件后运行 `tsc`
- **console.log 警告**：对编辑文件中包含的 `console.log` 发出警告

## Stop 钩子

- **console.log 审计**：在会话结束前检查所有已修改文件中是否包含 `console.log`
