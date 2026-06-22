---
paths:
  - "**/*.vue"
translated_from: testing.md
translated_at: 2026-06-22
---

# Vue 测试

> 本文档以 Vue 特定内容扩展了 [common/testing.md](../common/testing.md)。

## 技术栈

- Vitest（Vite 原生运行器）加 `@vue/test-utils`。`create-vue` 会生成 `@vitejs/plugin-vue` 脚手架。
- 通过 `happy-dom` 或 `jsdom` 提供 DOM 环境，在 `vite.config.ts` 的 `test.environment` 下设置。

## 渲染与异步

- `mount` 用于完整渲染。`shallowMount` 用于将所有子组件存根（stub）。
- `trigger` 和 `setValue` 返回 promise，请使用 `await`。
- `flushPromises` 刷新已解决的 promise 处理器。`nextTick` 在状态变更后确认 DOM 更新完毕。

## 测试内容

- 仅测试公共接口：props、emit 事件、插槽（slots）、渲染输出。
- 不要断言私有状态或内部方法，也不要仅依赖快照测试。

## 组合式函数

- 仅使用响应式 API 的组合式函数可以直接进行单元测试：调用函数，对返回的 ref 进行断言。
- 使用生命周期钩子或 `inject` 的组合式函数必须通过宿主组件进行测试。

## Pinia

- 在组件中：通过 `global.plugins` 传入 `@pinia/testing` 的 `createTestingPinia()`。默认情况下 actions 会被存根（stub），设置 `stubActions: false` 即可实际执行。在 Vitest 下需要使用 `createSpy: vi.fn`（不支持 Jest 全局变量）。
- 隔离测试：`beforeEach(() => setActivePinia(createPinia()))` 为每个测试提供全新的 store，防止状态泄漏。

## 挂载配置

- `global.plugins`、`global.stubs`（默认存根 `Transition` / `TransitionGroup`）、`global.mocks`（例如 `$router`）、`global.provide`（用于 `inject`，支持 Symbol 作为键）。
- `RouterLinkStub` 存根 `router-link`，无需挂载完整路由器。

```ts
const wrapper = mount(AuctionCard, {
  props: { id: 1 },
  global: { plugins: [createTestingPinia({ createSpy: vi.fn })] },
})
await wrapper.find('button').trigger('click')
expect(wrapper.emitted('bid')).toBeTruthy()
```

## 参考

- ECC 技能：`frontend-patterns`、`vite-patterns`。
- 文档：<https://test-utils.vuejs.org/api/> · <https://pinia.vuejs.org/cookbook/testing.html> · <https://vitest.dev/>
