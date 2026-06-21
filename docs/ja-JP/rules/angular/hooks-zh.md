---
translated_from: hooks.md
translated_at: 2026-06-21
paths:
  - "**/*.component.ts"
  - "**/*.component.html"
  - "**/*.service.ts"
  - "**/*.directive.ts"
  - "**/*.pipe.ts"
  - "**/*.spec.ts"
---

# Angular 钩子

> 此文件使用 Angular 特有的内容扩展了 [common/hooks.md](../common/hooks.md)。

## PostToolUse 钩子

请在 `~/.claude/settings.json` 中进行设置：

- **Prettier**：编辑后自动格式化 `.ts` 和 `.html` 文件
- **ESLint / ng lint**：编辑 Angular 源文件后运行 `ng lint`，检测装饰器误用、模板错误和样式违规
- **TypeScript 检查**：编辑 `.ts` 文件后运行 `tsc --noEmit`
- **构建检查**：生成或大幅修改 Angular 代码后运行 `ng build`，尽早检测模板和类型错误

## Stop 钩子

- **Lint 审计**：会话结束前对所有已更改的文件运行 `ng lint`，检测未解决的违规
