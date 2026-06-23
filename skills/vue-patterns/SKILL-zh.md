---
name: vue-patterns
description: Vue.js 3 组合式 API 模式、组件架构、响应式最佳实践、Pinia 状态管理、Vue Router 导航和 Nuxt SSR 模式。适用于 Vue、Nuxt、Vite 或 Pinia 项目。
origin: ECC
translated_from: en
translated_at: 2026-06-22
---

# Vue.js 模式与最佳实践

使用组合式 API（`<script setup>`）进行 Vue.js 3 开发的全面指南，涵盖组件设计、响应式、状态管理、路由、测试和 SSR 模式。包含与原生 Vue 存在差异的 Nuxt 特定指导。

## 何时激活

在以下情况下激活此技能：
- 项目使用 Vue.js（任何版本）、Nuxt、Vite + Vue 或 Pinia。
- 用户询问 Vue 组件架构、组合式函数 (composables)、响应式或状态管理。
- 审查 Vue 单文件组件（`.vue` 文件）。
- 设置 Vue Router、Pinia 存储或 Vite/Vitest 配置。
- 讨论 Vue 特定的性能、安全或 SSR 模式。

---

## 1. 项目结构

### 推荐布局（功能优先）

```
src/
├── api/              # API 客户端和端点定义
├── assets/           # 静态资源（图片、字体、图标）
├── components/       # 共享/可复用组件
│   ├── base/         # 基础 UI 组件（Button、Input、Modal）
│   └── features/     # 功能特定的共享组件
├── composables/      # 可复用的组合式 API 逻辑
├── layouts/          # 页面布局（可选）
├── pages/            # 路由级别的页面组件
├── router/           # Vue Router 配置
├── stores/           # Pinia 存储
├── types/            # TypeScript 类型定义
├── utils/            # 纯工具函数
└── App.vue           # 根组件
```

### 文件命名

| 约定 | 何时使用 |
|-----------|-------------|
| `PascalCase.vue` | 所有组件（由 `vue/multi-word-component-names` 强制要求） |
| `useCamelCase.ts` | 组合式函数 (Composables) |
| `camelCase.ts` | 工具函数、API 客户端、类型定义 |
| `kebab-case` 目录 | 路由段、功能文件夹 |

---

## 2. 组件架构

### 单文件组件顺序

```vue
<script setup lang="ts">
// 1. 导入（vue → 生态系统 → 绝对路径 → 相对路径）
// 2. Props、Emits 和 Slots
// 3. 组合式函数 (Composables)
// 4. 本地状态（ref/reactive）
// 5. 计算属性
// 6. 方法
// 7. 侦听器
// 8. 生命周期钩子
</script>

<template>
  <!-- 模板内容 -->
</template>

<style scoped>
  /* 作用域样式 */
</style>
```

### 展示组件 vs 容器组件

- **容器组件 (Container components)**：拥有数据获取、状态和副作用。渲染展示组件。
- **展示组件 (Presentational components)**：接收属性 (props)，触发事件。不进行 API 调用，不访问存储。纯渲染。

### Props 最佳实践

```ts
// 基于类型的 props，带默认值
interface Props {
  label: string;
  variant?: "primary" | "secondary";
  disabled?: boolean;
  items: Item[];
}

const props = withDefaults(defineProps<Props>(), {
  variant: "primary",
  disabled: false,
});
```

- 始终提供 `type`，并适当提供 `required`/`default`。
- 布尔类型属性：使用 `isXxx`、`hasXxx`、`canXxx`。
- 绝不要修改属性 (props) — 而是触发事件 (emit)。
- 对于 v-model 绑定，使用 `defineModel()`（Vue 3.4+）或 `modelValue` + `update:modelValue`。

### 事件

```ts
const emit = defineEmits<{
  submit: [];
  "update:modelValue": [value: string];
  select: [id: string, index: number];
}>();
```

- 在模板中使用 kebab-case（`@update:model-value`）。
- 在脚本中使用 camelCase（`emit("update:modelValue", val)`）。

---

## 3. 组合式函数（可复用逻辑）

### 结构

```ts
// composables/useDebounce.ts
export function useDebounce<T>(value: MaybeRef<T>, delay: number): Ref<T> {
  const debounced = ref(toValue(value)) as Ref<T>;

  let timer: ReturnType<typeof setTimeout>;
  watch(
    () => toValue(value),
    (newVal) => {
      clearTimeout(timer);
      timer = setTimeout(() => { debounced.value = newVal; }, delay);
    }
  );

  onUnmounted(() => clearTimeout(timer));
  return readonly(debounced);
}
```

### 规则

- 必须以 `use` 前缀开头。
- 返回响应式值（`ref`、`computed`、`reactive`），绝不返回普通原始值。
- 通过 `MaybeRef` / `toRef()` / `toValue()` 接受响应式输入。
- 在 `onUnmounted` 或侦听器 `onCleanup` 中清理副作用。
- 没有模块级别的副作用。

### vs Mixins

组合式函数完全替代了 Vue 2 的混入 (mixins)：
- **混入 (Mixins)**：数据流不透明、数据源冲突、命名冲突。
- **组合式函数 (Composables)**：显式导入、返回值清晰、可组合且支持 tree-shaking。

---

## 4. 状态管理

### 何时使用何种方式

| 模式 | 使用场景 |
|---------|----------|
| `ref()` / `reactive()` | 本地组件状态 |
| Props + Emits | 父子组件通信 |
| Provide / Inject | 主题、配置、插件 API |
| Pinia store | 全局、共享、复杂状态 |
| 服务端状态组合式函数 | 带缓存的 API 数据（封装 `fetch`/TanStack Query） |

### Pinia Setup Store（推荐）

```ts
// stores/useCartStore.ts
export const useCartStore = defineStore("cart", () => {
  const items = ref<CartItem[]>([]);
  const isLoading = ref(false);

  const totalPrice = computed(() =>
    items.value.reduce((sum, i) => sum + i.price * i.quantity, 0)
  );
  const itemCount = computed(() =>
    items.value.reduce((sum, i) => sum + i.quantity, 0)
  );

  async function addItem(productId: string) {
    isLoading.value = true;
    try {
      const item = await fetchProduct(productId);
      const existing = items.value.find(i => i.id === item.id);
      if (existing) existing.quantity++;
      else items.value.push({ ...item, quantity: 1 });
    } finally {
      isLoading.value = false;
    }
  }

  return { items, isLoading, totalPrice, itemCount, addItem };
});
```

- 使用 Setup Store 语法（而非 Options Store）。
- 优先使用 actions 进行业务级别的变更，使用 `$patch()` 进行批量更新。
- 每个异步 action：处理加载 + 成功 + 错误。

---

## 5. Vue Router

### 路由定义

```ts
const routes = [
  {
    path: "/users/:id",
    name: "user-detail",
    component: () => import("@/pages/UserDetail.vue"), // 懒加载
    props: true, // 将参数作为 props 传递
    meta: { requiresAuth: true },
  },
];
```

### 导航守卫

```ts
router.beforeEach((to, from) => {
  const { isLoggedIn } = useAuthStore();
  if (to.meta.requiresAuth && !isLoggedIn) {
    return { name: "login", query: { redirect: to.fullPath } };
  }
});
```

### 响应式路由参数

当组件保持挂载但路由参数发生变化时：

```ts
const route = useRoute();
const id = computed(() => route.params.id as string);
watch(id, (newId) => fetchItem(newId));
```

---

## 6. 模板模式

### 模板语法

```vue
<!-- v-if/v-else-if/v-else -->
<div v-if="isLoading">加载中...</div>
<div v-else-if="error">错误：{{ error }}</div>
<div v-else>{{ content }}</div>

<!-- v-show 用于频繁切换 -->
<div v-show="isOpen">切换的内容</div>

<!-- v-for 使用稳定的 key -->
<div v-for="item in items" :key="item.id">{{ item.name }}</div>

<!-- 使用计算属性过滤列表（不在同一元素上使用 v-if + v-for） -->
<div v-for="item in activeItems" :key="item.id">{{ item.name }}</div>

<!-- 事件处理 -->
<form @submit.prevent="handleSubmit">
  <button type="submit">保存</button>
</form>

<!-- v-model -->
<input v-model="name" />
<CustomInput v-model="value" v-model:title="title" />
```

---

## 7. 性能

| 技术 | 使用时机 |
|-----------|-------------|
| `v-memo` | 很少变化的列表项 |
| `v-once` | 仅渲染一次且永远静态的内容 |
| `shallowRef()` | 整体替换的大型数据结构 |
| `shallowReactive()` | 仅顶层属性需要响应式 |
| 使用 `v-show` 代替 `v-if` | 频繁的可见性切换 |
| `<KeepAlive :max="10">` | 缓存切换的视图 |
| 懒加载路由 | 非关键路由使用 `() => import(...)` |
| `Suspense` | 带后备内容的异步组件加载 |

---

## 8. 测试

### 技术栈

- **Vitest** 用于单元测试和组件测试
- **Vue Test Utils** 用于挂载和交互
- **@pinia/testing** 用于 store 模拟
- **Playwright** 用于端到端 (E2E) 测试

### 组件测试模式

```ts
import { mount } from "@vue/test-utils";
import { createPinia, setActivePinia } from "pinia";
import UserCard from "./UserCard.vue";

beforeEach(() => { setActivePinia(createPinia()); });

it("renders and emits", async () => {
  const wrapper = mount(UserCard, {
    props: { user: { id: "1", name: "Alice" } },
  });
  expect(wrapper.text()).toContain("Alice");
  await wrapper.find("button").trigger("click");
  expect(wrapper.emitted("select")![0]).toEqual(["1"]);
});
```

---

## 9. Nuxt 特定模式

### 自动导入

Nuxt 自动导入 `ref`、`computed`、`watch`、`useFetch`、`useAsyncData` 等。直接使用它们，无需导入。对于非 Nuxt 项目，始终显式导入。

### useAsyncData / useFetch

```ts
const { data: user, pending, error, refresh } = await useAsyncData(
  "user", // 用于缓存的唯一键
  () => $fetch(`/api/users/${id}`),
);

const { data: posts } = await useFetch("/api/posts", {
  query: { page: 1 },
  key: "posts-page-1", // 去重请求
});
```

### 服务端路由

```ts
// server/api/users/[id].ts
export default defineEventHandler(async (event) => {
  const { id } = await getValidatedRouterParams(event, z.object({
    id: z.string().uuid(),
  }).parse);
  // ... 获取并返回数据
});
```

### 运行时配置

```ts
// nuxt.config.ts
export default defineNuxtConfig({
  runtimeConfig: {
    // 仅服务端
    apiSecret: "",
    // 公开（暴露给客户端）
    public: {
      apiBase: "https://api.example.com",
    },
  },
});
```

---

## 10. Vue 3.5+ 新 API

### 响应式 Props 解构

Vue 3.5 稳定了响应式 props 解构 — 从 `defineProps()` 解构的变量会自动变为响应式：

```ts
// Vue 3.5+：解构后的 props 是响应式的（无需 toRefs）
const { count = 0, msg = "hello" } = defineProps<{
  count?: number;
  msg?: string;
}>();

// 限制：不能直接侦听解构后的 prop
watch(() => count, (newVal) => { ... }); // 通过 getter 是必需的
```

### `useTemplateRef()`

使用 `useTemplateRef()` 替代名称匹配的普通 ref 来获取模板引用：

```ts
import { useTemplateRef } from "vue";
const inputEl = useTemplateRef<HTMLInputElement>("input");
// "input" 匹配模板中的 ref="input" 属性，而非变量名
```

支持动态 ref ID：`useTemplateRef(dynamicRefId)`。

### `onWatcherCleanup()`

全局可导入的侦听器清理 API（Vue 3.5+）。必须在侦听器回调内部同步调用：

```ts
import { watch, onWatcherCleanup } from "vue";

watch(userId, async (newId) => {
  const controller = new AbortController();
  onWatcherCleanup(() => controller.abort());
  // ... 使用信号进行 fetch
});
```

### `useId()`

用于表单元素和可访问性 (accessibility) 的 SSR 稳定的唯一 ID 生成：

```ts
import { useId } from "vue";
const id = useId();
```

### `defer` Teleport

`<Teleport defer>` 允许传送到在同一渲染周期中渲染的目标：

```vue
<Teleport defer to="#container">内容</Teleport>
<div id="container"></div>
```

### 懒加载水合（SSR）

`defineAsyncComponent()` 现在支持 `hydrate` 策略：

```ts
import { defineAsyncComponent, hydrateOnVisible } from "vue";
const AsyncComp = defineAsyncComponent({
  loader: () => import("./Comp.vue"),
  hydrate: hydrateOnVisible(),
});
```

---

## 反模式

| 反模式 | 错误原因 | 修正方法 |
|-------------|---------------|---------|
| 解构 `defineProps()`（Vue < 3.5） | 捕获快照，丢失响应性 | 通过 `props.xxx` 访问或使用 `toRefs()` |
| 在（Vue 3.5+）解构的 prop 上使用 `watch()` | 编译时错误 — 解构后的 props 无法直接侦听 | 使用 getter 包装：`watch(() => count, ...)` |
| 在同一元素上使用 `v-if` + `v-for` | 执行顺序不明确 | 使用计算属性过滤数组 |
| `v-for` key = index | 重新排序时状态损坏 | 使用稳定的数据库 ID |
| 修改属性 (mutating props) | 违反单向数据流 | 触发事件或使用 `v-model` |
| 使用 `v-html` 处理用户内容 | XSS 漏洞 | 使用 DOMPurify 进行清理 |
| 在 Vue 3 中使用 Mixins | 不透明、容易冲突 | 替换为组合式函数 (composables) |
| 组合式函数中的模块级副作用 | 在实例之间共享 | 限定在 `onMounted` + `onUnmounted` 中 |
| 对可替换状态使用 `reactive()` | 替换会破坏响应性 | 改用 `ref()` |
| 没有清理的侦听器 | 内存泄漏、竞态条件 | 使用 `onCleanup` 或 `onWatcherCleanup()`（Vue 3.5+） |
| 在新 Vue 3 代码中使用 Options API | 生态系统已转向组合式 API | 使用 `<script setup>` |
| 使用普通 ref 进行模板引用 | 不支持动态 ref，名称匹配脆弱 | 使用 `useTemplateRef()`（Vue 3.5+） |

## 相关技能

- `accessibility` — ARIA、语义化 HTML、焦点管理
- `frontend-patterns` — 跨框架前端架构
- `typescript` — 适用于 Vue 项目的 TypeScript 最佳实践
- `coding-standards` — 通用代码质量标准
