---
paths:
  - "**/*.ts"
  - "**/*.tsx"
  - "**/*.js"
  - "**/*.jsx"
translated_from: hooks.md
translated_at: 2026-06-22
---
# TypeScript/JavaScript 钩子

> 此文件以 TypeScript/JavaScript 专属内容扩展了 [common/hooks.md](../common/hooks.md)。

## PostToolUse 钩子

在 `~/.claude/settings.json` 中配置：

- **Prettier**：编辑后自动格式化 JS/TS 文件
- **TypeScript 检查**：编辑 `.ts`/`.tsx` 文件后运行 `tsc`
- **console.log 警告**：在编辑过的文件中对 `console.log` 发出警告

## Stop 钩子

- **console.log 审计**：在会话结束前检查所有修改过的文件中是否存在 `console.log`
