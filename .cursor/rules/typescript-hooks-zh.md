---
description: "TypeScript 钩子规则，扩展通用规则"
globs: ["**/*.ts", "**/*.tsx", "**/*.js", "**/*.jsx"]
alwaysApply: false
translated_from: typescript-hooks.md
translated_at: 2026-06-21
---
# TypeScript/JavaScript 钩子规则

> 此文件扩展了通用钩子规则，包含 TypeScript/JavaScript 特定的内容。

## PostToolUse 钩子

在 `~/.claude/settings.json` 中配置：

- **Prettier**：编辑后自动格式化 JS/TS 文件
- **TypeScript 检查 (TypeScript check)**：编辑 `.ts`/`.tsx` 文件后运行 `tsc`
- **console.log 警告 (console.log warning)**：在编辑的文件中提醒 `console.log`

## Stop 钩子

- **console.log 审计 (console.log audit)**：在会话结束前检查所有修改过的文件中是否包含 `console.log`
