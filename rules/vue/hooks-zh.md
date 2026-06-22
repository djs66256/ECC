---
paths:
  - "**/*.vue"
  - "**/*.ts"
  - "**/*.tsx"
translated_from: hooks.md
translated_at: 2026-06-22
---

# Vue 钩子 (Vue Hooks)

> 本文件以 Vue 特定的内容扩展了 [common/hooks.md](../common/hooks.md)。

## PostToolUse 目标

在编辑后针对 `*.vue`、`*.ts` 和 `*.tsx` 文件执行。尽可能将范围限定于已变更的文件。

## 类型检查 (Typecheck)

- 对 SFC (Single File Component) 加 TypeScript 检查使用 `vue-tsc --noEmit`。普通的 `tsc` 无法读取 `.vue` 单文件组件，因此不能将其作为本项目的类型检查钩子。
- 类型检查是项目级的。应当进行去抖或限定范围，避免每次按键保存的循环拖慢编辑器。

## 代码检查与格式化 (Lint and Format)

- `eslint --fix` 配合 `eslint-plugin-vue`（扁平配置 `vue/vue3-recommended`）可兼顾模板和脚本的检查。
- 使用 `prettier --write` 进行格式化。更推荐通过 ESLint 调用 Prettier，而非单独运行 Prettier 通道，以避免双重格式化和冲突循环。

## 架构边界 (Architecture Boundaries)

- 可选：使用 `@feature-sliced/steiger` 或 `eslint-plugin-boundaries` 强制 Feature-Sliced Design 的切片边界，阻止深层的跨切片导入。

## 执行顺序 (Sequencing)

```bash
# 仅变更的文件
eslint --fix "$FILE"
prettier --write "$FILE"
# 项目级，带去抖
vue-tsc --noEmit
```

- 先对每个文件逐一执行 lint 和 format，最后执行项目级的类型检查，这样类型错误能反映格式化后的源码。

## 参考 (Reference)

- ECC 技能：`frontend-patterns`、`vite-patterns`。
- 文档：<https://github.com/vuejs/language-tools> (vue-tsc) · <https://eslint.vuejs.org/> · <https://github.com/feature-sliced/steiger>
