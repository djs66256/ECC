---
name: nuxt4-patterns
description: 面向 Nuxt 4 应用的水合安全性、性能、路由规则、懒加载以及使用 useFetch 和 useAsyncData 进行 SSR 安全数据获取的模式。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# Nuxt 4 模式 (Nuxt 4 Patterns)

在使用 SSR、混合渲染、路由规则或页面级数据获取构建或调试 Nuxt 4 应用时使用。

## 何时激活

- 服务器 HTML 与客户端状态之间的水合不一致 (hydration mismatch)
- 预渲染 (prerendering)、SWR、ISR 或仅客户端区域等路由级渲染决策
- 涉及懒加载 (lazy loading)、懒水合 (lazy hydration) 或载荷大小的性能工作
- 使用 `useFetch`、`useAsyncData` 或 `$fetch` 进行页面或组件的数据获取
- 与路由参数、中间件或 SSR/客户端差异相关的 Nuxt 路由问题

## 水合安全性 (Hydration Safety)

- 保持首次渲染的确定性。不要将 `Date.now()`、`Math.random()`、浏览器专属 API 或存储读取直接放入 SSR 渲染模板的状态中。
- 如果服务器无法生成相同的标记，将仅浏览器逻辑移至 `onMounted()`、`import.meta.client`、`ClientOnly` 或 `.client.vue` 组件中。
- 使用 Nuxt 的 `useRoute()` 组合式函数，而非 `vue-router` 的。
- 不要使用 `route.fullPath` 来驱动 SSR 渲染的标记。URL 片段 (URL fragment) 仅存在于客户端，可能导致水合不一致。
- 将 `ssr: false` 视为真正仅浏览器区域的逃生舱口 (escape hatch)，而不是作为不一致的默认修复手段。

## 数据获取 (Data Fetching)

- 在页面和组件中进行 SSR 安全的 API 读取时，优先使用 `await useFetch()`。它将服务器端获取的数据传输到 Nuxt 载荷 (payload) 中，避免水合时的二次获取。
- 当获取器不是简单的 `$fetch()` 调用、需要自定义键、或需要组合多个异步来源时，使用 `useAsyncData()`。
- 为 `useAsyncData()` 提供稳定的键 (stable key)，以实现缓存复用和可预测的刷新行为。
- 保持 `useAsyncData()` 处理程序无副作用。它可能在 SSR 和水合期间执行。
- `$fetch()` 用于用户触发的写入或仅客户端操作，不应用于应从 SSR 水合的顶级页面数据。
- 对于不应阻塞导航的非关键数据，使用 `lazy: true`、`useLazyFetch()` 或 `useLazyAsyncData()`。在 UI 中处理 `status === 'pending'`。
- `server: false` 仅用于 SEO 或首次绘制中不需要的数据。
- 使用 `pick` 减小载荷大小，并在不需要深层响应性时优先使用较浅的载荷。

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

## 路由规则 (Route Rules)

渲染和缓存策略优先使用 `nuxt.config.ts` 中的 `routeRules`：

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

- `prerender`: 构建时的静态 HTML
- `swr`: 提供缓存内容的同时在后台重新验证
- `isr`: 在支持的平台上进行增量静态再生 (Incremental Static Regeneration)
- `ssr: false`: 客户端渲染路由
- `cache` 或 `redirect`: Nitro 级别的响应行为

按路由组而非全局选择路由规则。营销页面、目录、仪表板和 API 通常需要不同的策略。

## 懒加载与性能 (Lazy Loading and Performance)

- Nuxt 已经按路由对页面进行了代码分割。在过度优化组件分割之前，确保路由边界是合理的。
- 使用 `Lazy` 前缀动态导入非关键组件。
- 使用 `v-if` 条件渲染懒加载组件，确保在 UI 实际需要之前不会加载代码块。
- 对首屏以下或非关键的交互式 UI 使用懒水合 (lazy hydration)。

```vue
<template>
  <LazyRecommendations v-if="showRecommendations" />
  <LazyProductGallery hydrate-on-visible />
</template>
```

- 对于自定义策略，使用带有可见性或空闲策略的 `defineLazyHydrationComponent()`。
- Nuxt 的懒水合在单文件组件中有效。向懒水合组件传递新的 props 会立即触发水合。
- 使用 `NuxtLink` 进行内部导航，以便 Nuxt 可以预取路由组件和生成的载荷。

## 审查清单 (Review Checklist)

- 初始 SSR 渲染与水合后的客户端渲染生成相同的标记
- 页面数据使用 `useFetch` 或 `useAsyncData`，而非顶层的 `$fetch`
- 非关键数据已标记为懒加载，并有明确的加载 UI
- 路由规则与页面的 SEO 和新鲜度要求相匹配
- 重型交互孤岛已懒加载或懒水合
