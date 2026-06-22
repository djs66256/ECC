---
paths:
  - "**/nuxt.config.*"
  - "**/app.config.*"
  - "**/server/**/*.ts"
translated_from: security.md
translated_at: 2026-06-22
---

# Nuxt 安全性

> 本文档在 [common/security.md](../common/security.md) 基础上扩展了 Nuxt 特定的安全内容。

## runtimeConfig 公开与私有

- 根级 `runtimeConfig` 的键仅在服务端可用。`runtimeConfig.public` 的内容会序列化到每个页面的负载中（客户端可见）。
- 机密信息只能放在根级。切勿将机密信息放在 `app.config.ts` 或 `runtimeConfig.public` 中，两者都会打包到客户端代码中。
- 官方警告："注意不要通过渲染或将 runtimeConfig 的键传递给 `useState` 而将其暴露给客户端。"

## 服务端路由输入验证

- 使用 h3 验证读取器。不要信任原始的 `readBody` / `getQuery` / `getRouterParam`。
  - `readValidatedBody(event, schema)` 验证请求体。
  - `getValidatedQuery(event, schema)` 验证查询参数。
  - `getValidatedRouterParams(event, schema)` 验证路由参数。
- 以上方法均接受一个验证函数或 Zod 模式，并在验证失败时抛出异常。

## SSR 负载泄漏 (SSR Payload Leakage)

- `useState`、`useFetch` / `useAsyncData` 的结果以及 `runtimeConfig.public` 中的任何内容都会序列化到客户端负载中。切勿将机密信息写入其中。
- 使用 `useServerSeoMeta` 来处理仅服务端的元数据，无需客户端开销。

## SSR 中的 Cookie 与认证透传

- Nuxt 不会自动将传入用户的 Cookie 附加到服务端发起的 `$fetch` 请求中。
- 使用 `useRequestFetch()`（最干净的方式，预绑定了请求头）或 `useRequestHeaders(['cookie'])` 显式转发。
- 通过 `$fetch.raw` 配合 `appendResponseHeader(event, 'set-cookie', ...)` 将后端的 `Set-Cookie` 转发到浏览器。
- socket.io 仅用于客户端（`.client.ts` 插件），不要在服务端渲染（SSR）中使用。

## 服务端 $fetch 的 SSRF 防护 (SSRF)

- 服务端路由具有完整的网络出口权限。切勿将用户控制的输入直接传入服务端 `$fetch` 的 URL 或主机地址。
- 首先使用上述 h3 工具验证参数，对目标进行白名单限制，固定到 `runtimeConfig.public.apiBase`，拒绝用户提供的绝对 URL。
- 仅对以下路由自动触发 `/security-review`：发起外部网络请求（服务端 `$fetch`）、处理认证令牌或凭证、执行敏感变更或授权检查的路由。例如：易受 SSRF 攻击的代理端点、令牌交换或密码重置、管理员操作。跳过仅接受已验证查询参数的只读无害路由。

## 参考

- ECC 技能：`security-review`、`nuxt4-patterns`。
- [Nuxt 运行时配置](https://nuxt.com/docs/guide/going-further/runtime-config)
- [h3 请求工具函数](https://v1.h3.dev/utils/request)
