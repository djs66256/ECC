---
paths:
  - "**/*.ts"
  - "**/*.tsx"
  - "**/*.js"
  - "**/*.jsx"
translated_from: hooks.md
translated_at: 2026-06-22
---
# TypeScript/JavaScript Hooks（钩子）

> 此文件以 TypeScript/JavaScript 特定的内容扩展了 [common/hooks.md](../common/hooks.md)。

## PostToolUse Hooks（工具后钩子）

在 `~/.claude/settings.json` 中配置：

- **Prettier**：编辑后在 JS/TS 文件上自动格式化
- **TypeScript check**：编辑 `.ts`/`.tsx` 文件后运行 `tsc`
- **console.log warning（控制台日志警告）**：在已编辑文件中警告 `console.log` 的使用

## Stop Hooks（停止钩子）

- **console.log audit（控制台日志审计）**：在 session（会话）结束前检查所有已修改文件中的 `console.log`
