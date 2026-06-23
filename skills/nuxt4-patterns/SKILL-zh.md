---
name: nuxt4-patterns
description: 用于水合安全、性能、路由规则、懒加载以及使用 useFetch 和 useAsyncData 进行 SSR 安全数据获取的 Nuxt 4 应用模式。
translated_from: "community"
translated_at: "2026-06-22"
metadata:
  origin: ECC
---

# Nuxt 4 模式

在构建或调试使用 SSR、混合渲染、路由规则或页面级数据获取的 Nuxt 4 应用时使用。

## 何时激活

- 服务器 HTML 与客户端状态之间的水合不匹配
- 路由级渲染决策，如预渲染 (prerender)、SWR、ISR 或纯客户端区域
- 围绕懒加载、懒水合或有效负载大小的性能优化
- 使用 `useFetch`、`useAsyncData` 或 `$fetch` 进行页面或组件数据获取
- 与路由参数、中间件或 SSR/客户端差异相关的 Nuxt 路由问题

## 水合安全

- 保持首次渲染的确定性。不要将 `Date.now()`、`Math.random()`、仅浏览器 API 或存储读取直接放入 SSR 渲染的模板状态中。
- 当服务器无法生成相同标记时，将仅浏览器逻辑移至 `onMounted()`、`import.meta.client`、`ClientOnly` 或 `.client.vue` 组件之后。
- 使用 Nuxt 的 `useRoute()` 组合式函数，而不是 `vue-router` 的那个。
- 不要使用 `route.fullPath` 驱动 SSR 渲染的标记。URL 片段 (URL fragment) 仅限客户端使用，这可能会导致水合不匹配。
- 将 `ssr: false` 视为真正仅浏览器区域的应急出口，而不是解决不匹配问题的默认方案。

## 数据获取

- 在页面和组件中优先使用 `await useFetch()` 进行 SSR 安全的数据获取。它会将服务器获取的数据转发到 Nuxt 有效负载中，避免在水合时进行第二次请求。
- 当获取器不是简单的 `$fetch()` 调用、需要自定义键 (custom key) 或组合多个异步数据源时，使用 `useAsyncData()`。
- 为 `useAsyncData()` 提供稳定的键，以实现缓存复用和可预测的刷新行为。
- 保持 `useAsyncData()` 处理程序无副作用。它们可能在 SSR 和水合期间运行。
- 使用 `$fetch()` 处理用户触发的写入操作或仅客户端行为，而不是处理应从 SSR 水合的顶级页面数据。
- 对于不应阻塞导航的非关键数据，使用 `lazy: true`、`useLazyFetch()` 或 `useLazyAsyncData()`。在 UI 中处理 `status === 'pending'` 状态。
- 仅在数据不需要用于 SEO 或首次绘制时才使用 `server: false`。
- 使用 `pick` 修剪有效负载大小，并在不需要深层响应式时优先使用较浅的有效负载。

```ts
const route = useRoute()

const { data: article, status, error, refresh } = await useAsyncData(
  () => `article:${route.params.slug}`,
  () => $fetch(`/api/articles/${route.params.slug}`),
)

const { data: comments } = await useFetch(`/api/articles/${route.params.slug}/comments`, {
  lazy: true,
  server: false,
})
```

## 路由规则

优先在 `nuxt.config.ts` 中使用 `routeRules` 配置渲染和缓存策略：

```ts
export default defineNuxtConfig({
  routeRules: {
    '/': { prerender: true },
    '/products/**': { swr: 3600 },
    '/blog/**': { isr: true },
    '/admin/**': { ssr: false },
    '/api/**': { cache: { maxAge: 60 * 60 } },
  },
})
```

- `prerender`：构建时生成静态 HTML
- `swr`：提供缓存内容并在后台重新验证
- `isr`：在支持的平台上进行增量静态再生成
- `ssr: false`：客户端渲染路由
- `cache` 或 `redirect`：Nitro 级别的响应行为

按路由组选择路由规则，而不是全局统一设置。营销页面、目录、仪表盘和 API 通常需要不同的策略。

## 懒加载与性能

- Nuxt 已按路由对页面进行代码分割。在微优化组件分割之前，先确保路由边界有意义。
- 使用 `Lazy` 前缀动态导入非关键组件。
- 使用 `v-if` 条件性地渲染懒加载组件，以便仅在 UI 实际需要时才加载代码块。
- 对首屏以下或非关键的交互式 UI 使用懒水合。

```vue
<template>
  <LazyRecommendations v-if="showRecommendations" />
  <LazyProductGallery hydrate-on-visible />
</template>
```

- 对于自定义策略，使用带有可见性 (visibility) 或空闲 (idle) 策略的 `defineLazyHydrationComponent()`。
- Nuxt 的懒水合适用于单文件组件。向懒水合组件传递新属性会立即触发水合。
- 使用 `NuxtLink` 进行内部导航，以便 Nuxt 可以预取路由组件和生成的有效负载。

## 审查清单

- 首次 SSR 渲染与水合后的客户端渲染生成相同的标记
- 页面数据使用 `useFetch` 或 `useAsyncData`，而非顶层 `$fetch`
- 非关键数据使用懒加载并具有明确的加载 UI
- 路由规则符合页面的 SEO 和内容新鲜度要求
- 重的交互式组件岛已进行懒加载或懒水合
