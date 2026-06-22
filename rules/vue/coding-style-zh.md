---
paths:
  - "**/*.vue"
translated_from: coding-style.md
translated_at: 2026-06-22
---

# Vue 编码规范

> 本文件以 Vue 特定内容扩展自 [common/coding-style.md](../common/coding-style.md)。

## SFC 结构

- 始终使用组合式 API + `<script setup lang="ts">`。新代码中不使用选项式 API。
- `.vue` 文件内的块顺序：`<script setup>`、`<template>`、`<style scoped>`。每个文件一个组件。
- 命名：组件文件使用 PascalCase（`AuctionCard.vue`），组合式函数使用以 `useXxx` 开头的 camelCase（`useAuctionTimer`）。
- 使用 Prettier 加 ESLint 扁平配置（`eslint-plugin-vue` 的 `vue/vue3-recommended`）进行格式化。使用 `vue-tsc` 进行类型检查。

## 响应式规范

- `ref` 是主要的状态 API。在脚本中通过 `.value` 修改，仅在模板顶层自动解包。
- 数组、`Map` 或 `Set` 中的嵌套 `ref` 仍需 `.value` 才能读取。
- 仅在需要分组对象状态时使用 `reactive`。切勿重新赋值整个 `reactive` 对象。
- 切勿解构 `reactive` 对象或 Pinia store（除非使用 `toRefs`/`storeToRefs`）。直接解构会静默丢失响应性。

## 计算属性和侦听器

- `computed` 的 getter 必须是纯函数：无副作用、无异步操作、无 DOM 访问。
- 3.4+ 版本的 `computed` 仅在返回值发生变化时触发。如果值相等，返回之前不变的对象以跳过下游更新。
- `watch` 是惰性的。传入响应式属性的 getter（`watch(() => x.value, ...)`），而非裸响应式对象。
- `watchEffect` 是立即执行的，并且在第一个 `await` 之后停止跟踪依赖。

## 生命周期与 DOM

- 在 `setup` 中同步注册生命周期钩子（`onMounted`、`onUnmounted`）。
- 在 `onUnmounted` 中清理定时器、监听器和订阅。
- 仅在 `await nextTick()` 之后读取或测量 DOM。

## 宏与模板

- 宏：`defineProps`/`defineEmits`（元组形式 `change: [id: number]`）、`defineModel`（3.4+）用于 `v-model`、`withDefaults` 或 3.5+ 的响应式 props 解构用于默认值、`defineExpose` 用于公开 ref API。
- 在每个 `v-for` 上放置一个 `:key`，使用稳定唯一的原始值。绝不能使用数组索引，绝不能使用对象。
- 切勿在同一元素上同时使用 `v-if` 和 `v-for`。可使用 `<template v-for>` 包裹内层 `v-if`，或预计算过滤后的列表。

```vue
<script setup lang="ts">
const props = defineProps<{ id: number }>()
const emit = defineEmits<{ change: [id: number] }>()
const open = defineModel<boolean>('open', { default: false })
</script>
```

## 参考

- ECC 技能：`frontend-patterns`、`vite-patterns`。
- 文档：<https://vuejs.org/api/sfc-script-setup.html> · <https://vuejs.org/guide/essentials/reactivity-fundamentals.html> · <https://eslint.vuejs.org/>
