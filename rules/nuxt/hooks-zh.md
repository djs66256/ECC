---
paths:
  - "**/nuxt.config.*"
  - "**/app.config.*"
  - "**/server/**/*.ts"
  - "**/*.vue"
translated_from: hooks.md
translated_at: 2026-06-22
---

# Nuxt 钩子 (Nuxt Hooks)

> 本文在 [common/hooks.md](../common/hooks.md) 基础上增加了 Nuxt 特定内容。

以下是为 Nuxt 工作提供的 Claude Code 编排钩子 (harness hooks)。它们通过编排系统运行，而非 Claude。

## 类型检查

- `nuxi typecheck` 是对 `vue-tsc` 的封装。需要 `vue-tsc` + `typescript` 作为开发依赖。
- 在 `.vue` / `.ts` 文件的编辑或预提交时运行。类型检查是项目级的，因此需要进行防抖处理并设置超时（参考 `web/hooks.md`，例如 `timeout 60 nuxi typecheck`），以便在快速编辑时终止挂起的类型检查，避免任务堆积。

## 代码检查

- 使用 `@nuxt/eslint` 模块（扁平配置、项目感知、生成 `.nuxt/eslint.config.mjs`）。
- 运行 `eslint .` 或 `eslint --fix`。这是 Nuxt 官方的 ESLint 集成，优先于手动编写的配置。

## 格式化

- 使用 `prettier --write`，或在 `@nuxt/eslint` 中启用风格规则以避免 Prettier/ESLint 冲突。
- 选择一种格式化工具。不要同时运行 Prettier 和 ESLint 风格规则。

## 建议的 PostToolUse 链

- 在编辑 `app/**` 和 `server/**` 时：先运行 `eslint --fix`，然后执行 `timeout 60 nuxi typecheck`。
- 顺序很重要：先进行 lint 修复（修改文件），再执行带超时的类型检查（验证结果）。防抖规则仍然适用。

## 参考

- ECC 技能：`nuxt4-patterns`、`vite-patterns`。
- [@nuxt/eslint 模块](https://eslint.nuxt.com/)
- [nuxi typecheck](https://nuxt.com/docs/api/commands/typecheck)
