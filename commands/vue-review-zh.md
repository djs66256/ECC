---
description: 对 Vue.js Composition API 正确性、响应式、composable 模式、模板安全性、可访问性及 Vue 特定性能进行全面代码审查。调用 vue-reviewer agent（在 .vue/.ts 变更时同时调用 typescript-reviewer）。
translated_from: vue-review.md
translated_at: 2026-06-21
---

# Vue 代码审查

此命令调用 **vue-reviewer** agent 进行 Vue 特定代码审查。对于涉及 `.vue` 文件或包含 Vue 内容的 `.ts`/`.js` 文件的拉取请求，`vue-reviewer` 和 `typescript-reviewer` 应同时运行——各自负责独立的审查领域。

## 此命令的功能

1. **识别 Vue 变更**：通过 `git diff` 查找修改的 `.vue` 文件及 Vue 相关的 `.ts`/`.js` 文件
2. **运行 Lint**：使用 `eslint-plugin-vue` 执行 `eslint`
3. **类型检查**：运行 `vue-tsc --noEmit` 或项目的标准类型检查命令
4. **仅审查 Vue 相关领域**：响应式、composable、模板安全性、可访问性、Vue 特定性能
5. **生成报告**：按严重级别分类问题（CRITICAL / HIGH / MEDIUM）

## 何时使用

在以下情况使用 `/vue-review`：

- PR 或提交涉及 `.vue` 文件
- 编写或修改 Vue 组件、composable 或 Pinia store 之后
- 合并 Vue 代码之前
- 审计模板安全性（`v-html`、URL 绑定）
- 审查新的 composable 的正确性
- 审计 Vue Router 守卫和导航
- 审查 Nuxt 服务端路由或 SSR 专属代码

对于不包含 Vue 导入的纯 `.ts`/`.js` 变更，请使用 `/code-review`（通用）或直接调用 `typescript-reviewer`。

## 与 `/code-review` 和 TypeScript 审查的范围划分

| 工具 | 范围 |
|---|---|
| `vue-reviewer`（本命令） | 响应式、composable、模板安全性、a11y、Vue 性能、Pinia/Router |
| `typescript-reviewer` | 通用 TS/JS — `any` 滥用、异步正确性、Node 安全性 |
| `security-reviewer` | 项目级安全审计 |
| `/code-review` | 通用未提交变更或 PR 审查 |

在处理 `.vue` / Vue 相关的 PR 时，同时调用 `vue-reviewer` 和 `typescript-reviewer`。两者发现的问题设计上互不重叠。

## 审查分类

### CRITICAL（必须修复）

- `v-html` 使用未经过滤的输入
- `:href`/`:src` 使用未经验证的用户 URL（`javascript:`、`data:`）
- 客户端包中包含密钥（`VITE_*`、Nuxt `public` runtimeConfig）
- 服务端端点缺少输入验证（Nuxt Nitro）
- 使用 `localStorage`/`sessionStorage` 存储会话令牌
- 在 Vue < 3.5 中对响应式 props 进行解构（破坏响应性）
- 替换 `reactive()` 对象（破坏 watcher）
- Watcher 追踪 ref 对象而非 `.value`

### HIGH（建议修复）

- Composable 中存在模块级副作用
- Composable 中缺少清理操作（watcher、interval、listener）
- `v-for` 缺少 `:key` 或使用 `key={index}`
- 同一元素上同时使用 `v-if` + `v-for`
- 修改 props
- 缺少 prop 验证
- 路由守卫返回 false 但未提供重定向
- 在顶层解构 `useRoute().params`（快照值）
- `v-model` 绑定到缺少 setter 的 computed 属性
- 可访问性问题（缺少标签、非语义化交互元素）
- 在 actions 外部直接修改 store 属性

### MEDIUM（可考虑）

- 在新的 Vue 3 代码中使用 Options API
- 组件超过 300 行
- `v-show` 更适合使用 `v-if` 的场景（或反之）
- `<KeepAlive>` 缺少 `:max`
- 大型替换数据未使用 `shallowRef`
- 自定义验证而非使用经过验证的表单库
- `defineExpose` 暴露了不必要的内容
- 使用 `v-bind="$attrs"` 时未禁用 `inheritAttrs`

## 自动执行的检查

```bash
# Lint（必需）
npx eslint . --ext .vue,.ts,.js

# Vue 特定类型检查
vue-tsc --noEmit

# 针对性的安全规则
npx eslint . --rule 'vue/no-v-html: warn' \
              --rule 'vue/no-template-target-blank: error'

# 供应链检查
npm audit
```

如果未配置 `eslint-plugin-vue` 或 `vue-tsc`，审查会将此缺口标记为 HIGH 级别的配置问题并继续执行。

## 使用示例

````text
用户：/vue-review

Agent：
# Vue 代码审查报告

## 审查的文件
- src/components/UserCard.vue（已修改）
- src/composables/useUser.ts（新增）
- src/stores/useUserStore.ts（已修改）

## Lint 结果
通过：eslint 干净
通过：vue-tsc 干净

## 发现的问题

[CRITICAL] 未过滤的 v-html
文件：src/components/UserCard.vue:15
问题：用户控制的个人简介通过 v-html 以原始 HTML 形式渲染。
原因：用户输入中的存储脚本标签导致 XSS 攻击。
修复：使用 DOMPurify 过滤或渲染为文本：
```vue
<script setup>
import DOMPurify from "dompurify";
const safeBio = computed(() => DOMPurify.sanitize(user.bio));
</script>
<template>
  <div v-html="safeBio" />
</template>
```

[HIGH] Composable 中的 watcher 缺少清理操作
文件：src/composables/useUser.ts:22
问题：`watch` 回调触发 fetch 时未使用 AbortController；过时的响应可能覆盖更新的数据。
修复：使用 onCleanup 终止请求：
```ts
watch(userId, async (newId, _old, onCleanup) => {
  const controller = new AbortController();
  onCleanup(() => controller.abort());
  const data = await fetch(`/api/users/${newId}`, { signal: controller.signal });
  user.value = await data.json();
});
```

## 总结
- CRITICAL：1
- HIGH：1
- MEDIUM：0

建议：不通过——在 CRITICAL 问题修复前阻止合并
````

## 审批标准

| 状态 | 条件 |
|---|---|
| 通过：批准 | 无 CRITICAL 或 HIGH 级别问题 |
| 警告：提醒 | 仅有 MEDIUM 级别问题（谨慎合并） |
| 不通过：阻止 | 发现 CRITICAL 或 HIGH 级别问题 |

## 与其他命令的集成

- 如果构建已损坏，请先运行项目的构建命令
- 运行测试以确保组件测试通过
- 在合并 Vue 代码前运行 `/vue-review`
- 在同一 PR 上使用 `/code-review` 处理非 Vue 特定问题

## 相关

- Agent：`agents/vue-reviewer.md`
- 配套 Agent：`agents/typescript-reviewer.md`（在 Vue 相关的 TS/JS 变更时同时运行）
- Skills：`skills/vue-patterns/`
- Rules：`rules/vue/`
