---
paths:
  - "**/nuxt.config.*"
  - "**/app.config.*"
  - "**/app.vue"
  - "**/pages/**"
  - "**/layouts/**"
  - "**/middleware/**"
translated_from: coding-style.md
translated_at: 2026-06-22
---

# Nuxt 编码规范 (Nuxt Coding Style)

> 本文件在 [common/coding-style.md](../common/coding-style.md) 的基础上扩展了 Nuxt 特定的内容。

## 目录布局 (Directory layout)

- 默认 `srcDir` 为 `app/`。框架文件位于 `app/pages/`、`app/layouts/`、`app/middleware/`、`app/plugins/`、`app/app.config.ts`。`nuxt.config.ts` 和 `server/` 保留在项目根目录。
- 部分项目会将 `srcDir` 覆盖为 `src/` 以采用 Feature-Sliced Design 布局，重新映射 `dir.pages`（例如映射到 `src/app/routes`）、`dir.layouts` 以及 `@`/`~` 别名。在假设路径之前，务必检查 `nuxt.config.ts`。

## 自动导入规范 (Auto-imports discipline)

- `app/composables/` 和 `server/utils/` 中的组合式函数 (Composables) 会自动导入。请勿手动导入 Nuxt 组合式函数（`useFetch`、`useState`、`navigateTo`）或 `defineStore` / `storeToRefs`。
- 请勿添加独立的 `vue-router` 依赖（Nuxt 已内置 v5），也不要手动挂载 `createApp` / `createPinia` / `createRouter`。框架会自动处理这些逻辑。

## 编译器宏 (Compiler macros)

- `definePageMeta` 是一个编译时宏。仅支持静态值，内部不得包含响应式数据或副作用调用。
- 通过 `declare module '#app'` 增强带类型的 `PageMeta`，而非使用类型断言。

## 配置文件分离 (Config file separation)

三个独立的文件，切勿混为一谈。

- `nuxt.config.ts` = 仅构建时配置（`routeRules`、`modules`、`nitro`、`ssr` 标志）。不具有响应性。
- `runtimeConfig`（位于 nuxt.config 内部）= 按环境的运行时值，可通过 `NUXT_*` 环境变量覆盖。根键仅服务端可见，`public` 键客户端可见。
- `app/app.config.ts` = 公开的、构建时固定的响应式设置（主题令牌、功能开关）。不支持环境变量覆盖。绝不存放机密信息。

## 头部与元数据 (Head and meta)

- `nuxt.config.ts` 中的 `app.head` 仅接受静态值。
- 响应式元数据应通过组件 setup 中的 `useHead` / `useSeoMeta` 设置，切勿使用 `app.head`。

## 参考 (Reference)

- ECC 技能: `nuxt4-patterns`、`vite-patterns`、`frontend-patterns`。
- [Nuxt 目录结构](https://nuxt.com/docs/guide/directory-structure/app)
- [Nuxt 配置](https://nuxt.com/docs/api/nuxt-config)
