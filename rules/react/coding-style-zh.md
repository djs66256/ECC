---
paths:
  - "**/*.tsx"
  - "**/*.jsx"
  - "**/components/**/*.ts"
  - "**/components/**/*.js"
  - "**/hooks/**/*.ts"
  - "**/hooks/**/*.js"
translated_from: coding-style.md
translated_at: 2026-06-22
---
# React 编码风格 (React Coding Style)

> 本文件继承 [typescript/coding-style.md](../typescript/coding-style.md) 和 [common/coding-style.md](../common/coding-style.md)，并补充 React 特定的内容。

## 文件扩展名

- 包含 JSX 的文件（即使是单行片段）均使用 `.tsx`
- 纯逻辑、不含 JSX 的自定义 Hook、类型定义、工具函数使用 `.ts`
- `.test.tsx` / `.test.ts` 与被测试源文件保持一致
- 仅在项目有意不使用 TypeScript 时才使用 `.jsx` —— 审查中需标记每一个未类型化的新 React 文件

## 命名规范

- 组件：符号和文件均使用 `PascalCase`（如 `UserCard.tsx`，默认导出 `UserCard`）
- 自定义 Hook：符号使用 `useCamelCase`，当项目约定使用 kebab-case 时文件命名为 kebab-case（如 `use-debounce.ts` 导出 `useDebounce`）
- Context：符号为 `<Domain>Context`，Provider 组件为 `<Domain>Provider`，消费 Hook 为 `use<Domain>`
- 事件处理函数：组件内部使用 `handleClick`、`handleSubmit`；接收事件的 prop 则命名为 `onClick`、`onSubmit`
- 布尔类型 props：使用 `isLoading`、`hasError`、`canSubmit` —— 切勿单独使用 `loading` 或 `error` 表示布尔值

## 组件结构

```tsx
type Props = {
  user: User;
  onSelect: (id: string) => void;
};

export function UserCard({ user, onSelect }: Props) {
  return (
    <button type="button" onClick={() => onSelect(user.id)}>
      {user.name}
    </button>
  );
}
```

- 对于封闭式的组件 prop 形状，优先使用 `type Props = {}`
- 仅当 prop 类型需要通过声明合并进行扩展，或作为公共 API 扩展点导出时，才使用 `interface`
- 始终在参数列表中解构 props —— 不要在函数体内使用 `props.user` 访问
- 通过 JSX 隐式推导返回类型（仅当函数条件返回且联合类型干扰推导时，才使用 `function Foo(): JSX.Element`）

## JSX

- 无子节点的标签使用自闭合：`<img />`、`<UserCard user={u} />`
- 当不需要 DOM 元素时，使用片段 `<>...</>` 代替包装 `<div>`
- 条件渲染：布尔值使用 `{condition && <Foo />}`，二选一使用三元表达式，守卫子句使用提前返回
- 切勿在多行 JSX 中内联逻辑 —— 将其提取到 return 上方的常量或函数中

```tsx
// 推荐
const greeting = user.isAdmin ? "Welcome, admin" : `Hello ${user.name}`;
return <h1>{greeting}</h1>;

// 不推荐
return <h1>{user.isAdmin ? "Welcome, admin" : `Hello ${user.name}`}</h1>;
```

## 服务端/客户端边界（Next.js App Router, RSC）

- 默认新文件为服务端组件 —— 仅当文件使用了状态（state）、副作用（effects）、引用（refs）、浏览器 API 或事件处理函数时，才添加 `"use client"`
- 将 `"use client"` 指令放在第 1 行，在任何导入之前
- 切勿在 `"use server"` 动作文件中导入客户端组件文件
- 切勿通过客户端模块重新导出仅服务端代码 —— 打包工具会静默地将其包含进来

## 导入规范

- React 导入排在最前：`import { useState } from "react"`
- 然后是第三方库，接着是项目绝对路径导入，最后是相对路径导入
- 仅类型导入：使用 `import type { ReactNode } from "react"` —— 当 ESLint 配置了 `consistent-type-imports` 时，切勿在同一条语句中混合运行时导入和类型导入

## Hooks 使用纪律

完整规则集请参见 [hooks.md](./hooks.md)。风格要点：

- 自定义 Hook 必须以 `use` 开头 —— 由 `eslint-plugin-react-hooks` 强制执行
- 将所有 Hook 调用放在组件顶部，在任何条件逻辑之前
- 避免为单行包装器创建临时 Hook —— 直接内联调用即可

## 状态管理

- 优先使用局部状态（`useState`），仅在需要共享时才提升状态
- Context 适用于被多个组件读取的横切状态（主题、认证、国际化），不适合高频更新的场景
- 当状态需要在路由切换间持久化、跨标签页同步或通过开发者工具调试时，使用外部状态管理库（Zustand（Zustand）、Jotai（Jotai）、Redux Toolkit（Redux Toolkit））
- 切勿复制可通过推导得到的状态 —— 在渲染时计算即可

## 类组件

新代码中禁止使用类组件。在对现有类组件进行非微小改动时，应将其转换为函数组件。

## 每个组件的文件布局

```
components/UserCard/
  UserCard.tsx
  UserCard.module.css   # 或 styled-components，或内联 Tailwind 类
  UserCard.test.tsx
  index.ts              # 仅用于重新导出
```

对于简单的展示型组件，单文件内联也是可以的。
