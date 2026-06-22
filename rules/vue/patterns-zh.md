---
paths:
  - "**/*.vue"
translated_from: patterns.md
translated_at: 2026-06-22
---

# Vue 模式 (Vue Patterns)

> 本文是对 [common/patterns.md](../common/patterns.md) 的 Vue 特定内容扩展。

## 组合式函数 (Composables)

- 组合式函数 (`useXxx`) 是可复用逻辑单元。在 Feature-Sliced Design 中，它位于切片 (slice) 的 `model` 分段中。
- 接受 `MaybeRefOrGetter<T>` 类型的输入，并使用 `toValue` 进行归一化，以便调用方可以传递 ref、getter 或原始值。
- 返回 `toRefs(reactive(...))`，使消费者可以解构而不丢失响应性。
- 使用了生命周期钩子或 `provide` / `inject` 的组合式函数必须在组件 `setup` 内部调用，不可延迟或条件调用。

## Props、Emits 与 v-model

- 使用基于类型的 `defineProps<Props>()` 和元组形式的 `defineEmits<{ change: [id: number] }>()`。
- 使用 `defineModel<T>('name', { default })` 实现双向绑定。它会编译为一个 prop 加上 `update:*` emit。

## Provide / Inject

- 使用 `provide` / `inject` 实现树作用域内的数据传递，避免 prop 逐层透传。
- 类型安全的防冲突键：`const key = Symbol() as InjectionKey<T>`。
- 提供方 (provider) 拥有修改权。暴露 `readonly` ref 加显式的更新函数，绝不暴露原始的可变 ref。

## Pinia（FSD model 分段）

- 优先使用 setup store：`ref` 为状态 (state)，`computed` 为 getter，`function` 为 action。
- Setup store 不会自动获得 `$reset` 方法。请自行定义。
- 使用 `storeToRefs` 获取状态和 getter。直接从 store 解构 action。
- 切勿将原始认证令牌持久化到 `localStorage`。

## vue-router

- 使用动态 `import()` 懒加载路由组件。
- 全局 `beforeEach` 认证守卫通过 `meta.requiresAuth` 控制。守卫返回 `false`（取消）、路由地址（重定向）或 `undefined` / `true`（继续）。
- 监听 `() => route.params.id`，而非整个 `route` 对象。

## vue-query（服务端缓存）

- `@tanstack/vue-query` 管理服务端缓存状态。Pinia 管理客户端状态。
- 将请求函数和 `queryOptions` 工厂方法放在 FSD 的 `api` 分段中。
- 关键：在查询键中传入 ref 或 computed **本身**，而非 `.value`。传入 `.value` 会冻结键值并破坏响应式重取。

```ts
useQuery({ queryKey: ['auction', id], queryFn: () => fetchAuction(toValue(id)) })
// after a mutation
queryClient.invalidateQueries({ queryKey: ['auction', id] })
```

## 参考

- ECC 技能 (skills)：`frontend-patterns`、`vite-patterns`。
- 文档：<https://pinia.vuejs.org/> · <https://router.vuejs.org/> · <https://tanstack.com/query/latest/docs/framework/vue/overview> · <https://vuejs.org/guide/reusability/composables.html>
