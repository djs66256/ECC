---
paths:
  - "**/nuxt.config.*"
  - "**/app.config.*"
  - "**/app.vue"
  - "**/server/**/*.ts"
  - "**/pages/**"
  - "**/middleware/**"
translated_from: patterns.md
translated_at: "2026-06-22"
---

# Nuxt 模式

> 本文件扩展了 [common/patterns.md](../common/patterns.md)，增加了 Nuxt 特定内容。

## 数据请求选择

至关重要的选择。根据渲染时机选择，而非习惯。

- `useFetch(url)` = 安全性 SSR，以 URL 优先的初始/首屏数据。默认选项。通过 payload 转发服务器结果，因此不会出现水合重复请求。
- `useAsyncData(key, fn)` = 安全性 SSR，自定义异步逻辑（SDK / GraphQL / 组合调用）。显式 key 可在组件间共享结果。
- `$fetch` = 仅限客户端交互（表单提交、按钮点击、POST/PUT/DELETE）。不安全性 SSR，若用于首屏会导致重复请求。
- 规则：`useFetch` / `useAsyncData` 用于首屏渲染的任何内容，`$fetch` 仅用于事件驱动的变更。

## 共享状态

- `useState('key', () => init)` 用于安全性 SSR 的共享状态。值必须是可 JSON 序列化的。
- 切勿在模块作用域内使用 `export const x = ref()`。一个共享实例会在并发 SSR 请求间泄漏并导致内存泄漏。
- 使用 `@pinia/nuxt` 时：Pinia 用于领域状态，`useState` 用于小型跨组件基本数据。
- 异步服务端初始化应放在 `callOnce(async () => {...})` 中，而不是作为 `useAsyncData` 内的副作用。

## Nitro 服务端路由

- `server/api/*.{get,post}.ts` 按路径和方法自动注册。处理器为 `defineEventHandler((event) => ...)`。
- 错误通过 `throw createError({ status, statusText })` 抛出。优先使用 Web-API 的 `status` / `statusText`，而非已弃用的 `statusCode` / `statusMessage`。
- `server/middleware/` 不得返回响应。仅可修改 `event.context` 或设置标头。

## 路由中间件

- `app/middleware/*.ts` 使用 `defineNuxtRouteMiddleware((to, from) => ...)`。
- 使用 `to` / `from` 参数。不要在中间件内部调用 `useRoute()`。
- `.global` 后缀在每个路由上运行。返回 `navigateTo()` 以重定向，返回 `abortNavigation()` 以停止。

## 水合安全渲染

- 根据 `status`（`idle | pending | success | error`）进行路由，用于懒加载请求。
- `useAsyncData` 的 payload 使用 `devalue`（Date/Map/Set/refs 可存活）。`server/api` 响应仅使用 `JSON.stringify`，因此对非 JSON 类型需定义 `toJSON()`。
- 使用 `pick` / `transform` 缩减 payload。这减少序列化大小，但不会跳过请求。

## 参考

- ECC 技能：`nuxt4-patterns`、`vite-patterns`、`frontend-patterns`。
- [Nuxt 数据请求](https://nuxt.com/docs/getting-started/data-fetching)
- [Nuxt 状态管理](https://nuxt.com/docs/getting-started/state-management)
- [Nuxt 服务端引擎 (Nitro)](https://nuxt.com/docs/guide/directory-structure/server)
