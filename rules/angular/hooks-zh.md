---
paths:
  - "**/*.component.ts"
  - "**/*.component.html"
  - "**/*.service.ts"
  - "**/*.directive.ts"
  - "**/*.pipe.ts"
  - "**/*.spec.ts"
translated_from: hooks.md
translated_at: 2026-06-22
---
# Angular 钩子 (Angular Hooks)

> 此文件在 [common/hooks.md](../common/hooks.md) 的基础上补充 Angular 特定内容。

## PostToolUse 钩子 (PostToolUse Hooks)

在 `~/.claude/settings.json` 中配置：

- **Prettier**：编辑后自动格式化 `.ts` 和 `.html` 文件
- **ESLint / ng lint**：编辑 Angular 源文件后运行 `ng lint`，以捕获装饰器误用、模板错误和样式违规
- **TypeScript 检查**：编辑 `.ts` 文件后运行 `tsc --noEmit`
- **构建检查**：生成或大幅修改 Angular 代码后运行 `ng build`，尽早捕获模板和类型错误

## Stop 钩子 (Stop Hooks)

- **代码检查审计**：在会话结束前对修改过的文件运行 `ng lint`，以捕获任何未解决的违规问题
