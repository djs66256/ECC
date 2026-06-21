---
name: react-patterns
description: React 18/19 模式，涵盖 Hooks 规范、服务器/客户端组件边界、Suspense + 错误边界（Error Boundaries）、表单操作（Form Actions）、数据获取、状态管理决策树及无障碍优先的组合方式。在编写或审查 React 组件时使用。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# React 模式

构建健壮、可访问、高性能组件树的 React 18/19 惯用模式。

## 何时启用

- 编写或修改 React 函数组件、自定义 Hook 或组件树
- 审查 JSX/TSX 文件
- 设计状态结构或组件组合方式
- 迁移类组件或大量使用 `forwardRef`/`useEffect` 的旧代码
- 在局部状态、提升状态、Context 和外部存储之间做选择
- 使用服务器组件 / 客户端组件（Next.js App Router、RSC）
- 使用 React 19 Actions 或受控输入实现表单
- 配合 TanStack Query / SWR / RSC 接入数据获取

## 核心原则

### 1. 渲染是 Props 和 State 的纯函数

```tsx
// Good: derive during render
function Cart({ items }: { items: CartItem[] }) {
  const total = items.reduce((sum, i) => sum + i.price * i.qty, 0);
  return <span>{formatMoney(total)}</span>;
}

// Bad: derived state stored separately
function Cart({ items }: { items: CartItem[] }) {
  const [total, setTotal] = useState(0);
  useEffect(() => {
    setTotal(items.reduce((sum, i) => sum + i.price * i.qty, 0));
  }, [items]);
  return <span>{formatMoney(total)}</span>;
}
```

在 `useEffect` 中管理派生状态会增加一次渲染周期，可能导致数据不同步，并且使数据流变得不清晰。

### 2. 副作用放在渲染之外

副作用、修改操作、网络调用和订阅应放在事件处理函数或 `useEffect` 中——绝不能放在渲染函数体内。

### 3. 组合优于继承

React 没有组件的继承模型。应通过 `children`、Render Props 或组件 Props 进行组合。

## Hooks 规范

完整规则集请参见 [rules/react/hooks.md](../../rules/react/hooks.md)。要点如下：

- 仅在顶层调用，切勿条件性使用
- 清理每一个订阅、定时器和监听器
- 当新状态依赖于旧状态时使用函数式更新（`setX(prev => prev + 1)`）
- 默认不进行记忆化——仅在性能分析器或依赖链证明有必要时才添加 `useMemo`/`useCallback`
- 仅当相同的 Hook 序列出现在 2 个以上组件时才提取为自定义 Hook

## 状态位置决策树

```
Used by one component?
  -> useState inside it

Used by parent + a few descendants?
  -> lift to nearest common ancestor

Used across distant branches AND low-frequency reads (theme, auth, locale)?
  -> React Context

High-frequency updates shared across the tree?
  -> external store (Zustand, Jotai, Redux Toolkit)

Derived from a server?
  -> server-state library (TanStack Query, SWR, RSC fetch)
```

```
仅由一个组件使用？
  -> 在该组件内部使用 useState

由父组件及少数后代组件使用？
  -> 提升到最近的共同祖先

在相隔较远的分支间使用且读取频率低（主题、认证、地区）？
  -> React Context

在组件树中共享高频更新的状态？
  -> 外部存储（Zustand、Jotai、Redux Toolkit）

从服务端派生？
  -> 服务端状态库（TanStack Query、SWR、RSC fetch）
```

大多数页面并不需要 Context 或全局存储。在重复的提升操作变得难以忍受之前，请抵制抽象化的冲动。

## 服务器/客户端组件（RSC）

```tsx
// Server Component - default, async, never ships JS for itself
export default async function ProductPage({ params }: { params: { id: string } }) {
  const product = await db.product.findUnique({ where: { id: params.id } });
  if (!product) notFound();
  return <ProductView product={product} />;
}

// Client Component - opt in with "use client"
"use client";
export function AddToCartButton({ productId }: { productId: string }) {
  const [pending, startTransition] = useTransition();
  return (
    <button
      disabled={pending}
      onClick={() => startTransition(() => addToCart(productId))}
    >
      {pending ? "Adding..." : "Add to cart"}
    </button>
  );
}
```

边界规则：

- 服务器 -> 客户端：传递可序列化的 Props 或 `children`
- 客户端 -> 服务器：通过 `<form action={...}>` 或在事件处理函数中以命令式方式调用服务器操作（Server Actions）
- 绝不要在客户端组件文件中 `import` 服务器组件——应通过 `children` 组合它们

## Suspense + 错误边界

```tsx
<ErrorBoundary fallback={<ErrorView />}>
  <Suspense fallback={<UserSkeleton />}>
    <UserDetail id={id} />
  </Suspense>
</ErrorBoundary>
```

- 将 Suspense 边界放在靠近数据的位置，而不是路由根节点——逐步展示内容
- 错误边界（Error Boundary）仍然是类 API；可使用 `react-error-boundary` 获得更友好的 Hook 封装
- 错误边界捕获在其子组件的渲染、生命周期和构造函数中抛出的错误——而不是事件处理函数或异步代码中

## 表单

### React 19 表单 Actions（新代码推荐）

> **React 19+**：此示例使用 `useActionState`。如果是 React 18，请改用 `react-dom` 中的 `useFormState`。

```tsx
"use client";
import { useActionState } from "react";

const initial = { error: null as string | null };

async function updateUserAction(_prev: typeof initial, formData: FormData) {
  "use server";
  const parsed = UserSchema.safeParse(Object.fromEntries(formData));
  if (!parsed.success) return { error: "Invalid input" };
  await db.user.update({ where: { id: parsed.data.id }, data: parsed.data });
  return { error: null };
}

export function UserForm() {
  const [state, formAction, pending] = useActionState(updateUserAction, initial);
  return (
    <form action={formAction}>
      <input name="name" required />
      <button type="submit" disabled={pending}>Save</button>
      {state.error && <p role="alert">{state.error}</p>}
    </form>
  );
}
```

### 受控输入

当输入值驱动其他 UI、每次按键都需要格式化、或需要实时验证时，使用受控输入。

### 复杂表单

对于多步骤表单、动态字段数组或跨字段验证：请使用库（React Hook Form、TanStack Form）。对于超过简单复杂度的表单，自行管理状态是一个维护陷阱。

## 数据获取决策矩阵

| 需求 | 工具 |
|---|---|
| Next.js App Router 中按请求获取数据 | RSC `await fetch()` |
| 客户端缓存 + 修改 + 失效 | TanStack Query |
| 轻量级客户端缓存 + 重新验证 | SWR |
| 实时订阅 | 服务器推送事件（Server-Sent Events）、WebSockets 或库的订阅 API |
| 一次性触发后遗忘 | 事件处理函数中的 `fetch()` |

避免在应用数据中使用 `useEffect` + `fetch`——会导致竞态条件、无缓存、无重试、无 Suspense 集成。

## 组合模式

### 通过 `children` 插槽

```tsx
<Layout>
  <Header />
  <Main>{content}</Main>
</Layout>
```

### 命名插槽

```tsx
<Page header={<Nav />} sidebar={<Filters />}>
  <Results />
</Page>
```

### 复合组件（通过 Context 共享状态）

```tsx
<Tabs defaultValue="profile">
  <Tabs.List>
    <Tabs.Trigger value="profile">Profile</Tabs.Trigger>
    <Tabs.Trigger value="settings">Settings</Tabs.Trigger>
  </Tabs.List>
  <Tabs.Panel value="profile"><Profile /></Tabs.Panel>
  <Tabs.Panel value="settings"><Settings /></Tabs.Panel>
</Tabs>
```

### Render Prop / 函数作为子元素

当父组件需要向渲染输出传递参数时很有用：

```tsx
<DataLoader id={id}>
  {({ data, isLoading }) => isLoading ? <Spinner /> : <UserCard user={data} />}
</DataLoader>
```

现代替代方案：使用返回相同结构的 Hook（`useData(id)`）——通常更简洁。

## 性能

### `React.memo` 何时真正有用

仅在以下情况下使用 `React.memo` 包裹组件：

1. 它频繁重新渲染
2. 其 Props 在渲染之间通常不变
3. 其渲染开销确实很大

`React.memo` 在每次渲染时都会进行一次相等性检查。如果 Props 在大多数渲染中都不相同，那么这次检查就是纯粹的额外开销。

### 避免渲染级联

- 尽可能将状态向下而非向上提升
- 拆分 Context：每个关注点一个 Context，这样 `themeContext` 的变化不会重新渲染认证（Auth）消费者
- 对外部状态库使用 `useSyncExternalStore`——这是安全并发渲染的必要条件

### 列表

- 提供稳定的 `key` prop（使用数据库 ID，而非数组索引）
- 当可见条目数超过约 50 条且行内容不简单时，使用 `@tanstack/react-virtual` 或 `react-window` 对长列表进行虚拟化

## 无障碍优先的组合方式

- 在考虑使用 `role` 属性之前，始终优先渲染语义化 HTML（`<button>`、`<a>`、`<nav>`、`<main>`）
- 每个交互元素都必须可通过键盘访问
- 表单输入需要标签——使用 `<label htmlFor>`，如果视觉上由图标标示则使用 `aria-label`
- 在路由变化和模态框打开/关闭时管理焦点
- 在组件测试中运行 `axe`（参见 [skills/react-testing](../react-testing/SKILL.md)）
- 交叉链接：[skills/accessibility/SKILL.md](../accessibility/SKILL.md) 涵盖了 WCAG 标准和模式库

## 路由

本 Skill 与路由库无关。上述模式适用于 React Router、TanStack Router、Next.js App Router、Remix Router。路由特定的模式（Loaders、Actions、嵌套布局）请遵循相应路由库的文档——这些是在 React 核心之上叠加的框架层面问题。

## 非涵盖范围（指引章节）

- **Next.js 特定内容**：App Router 数据加载、路由处理（Route Handlers）、中间件（Middleware）、并行路由（Parallel Routes）——独立关注点，请参考 Next.js 文档
- **React Native**：平台特定模式差异较大，需要单独的 `react-native-patterns` Skill（尚未创建）
- **Remix**：Loader/Action 约定与 RSC 有重叠，但请遵循 Remix 文档

## 相关资源

- 规则：[rules/react/](../../rules/react/) — 代码风格、Hooks、模式、安全性、测试
- Skill：[react-performance](../react-performance/SKILL.md)（基于 Vercel 的性能规则集）、[frontend-patterns](../frontend-patterns/SKILL.md)（跨框架 UI 关注点）、[accessibility](../accessibility/SKILL.md)、[angular-developer](../angular-developer/SKILL.md)（框架对比）
- Agent：`react-reviewer`（用于代码审查）、`react-build-resolver`（用于构建/打包错误）
- 命令：`/react-review`、`/react-build`、`/react-test`

## 示例

### 防抖搜索的自定义 Hook

```tsx
function useDebounce<T>(value: T, delay = 300): T {
  const [debounced, setDebounced] = useState(value);
  useEffect(() => {
    const id = setTimeout(() => setDebounced(value), delay);
    return () => clearTimeout(id);
  }, [value, delay]);
  return debounced;
}

function SearchBox() {
  const [query, setQuery] = useState("");
  const debounced = useDebounce(query, 300);
  const { data } = useQuery({
    queryKey: ["search", debounced],
    queryFn: () => searchApi(debounced),
    enabled: debounced.length > 0,
  });
  return (
    <>
      <input value={query} onChange={(e) => setQuery(e.target.value)} />
      <Results items={data ?? []} />
    </>
  );
}
```

### 使用 React 19 `useOptimistic` 的乐观 UI

```tsx
"use client";
import { useOptimistic } from "react";

export function MessageList({ messages }: { messages: Message[] }) {
  const [optimistic, addOptimistic] = useOptimistic(
    messages,
    (state, newMessage: Message) => [...state, newMessage],
  );

  async function send(formData: FormData) {
    const text = String(formData.get("text"));
    addOptimistic({ id: "pending", text, sender: "me" });
    await saveMessage(text);
  }

  return (
    <>
      <ul>{optimistic.map((m) => <li key={m.id}>{m.text}</li>)}</ul>
      <form action={send}>
        <input name="text" />
        <button type="submit">Send</button>
      </form>
    </>
  );
}
```

### 拆分 Context 以避免渲染级联

```tsx
// Two contexts: one rarely changes, one frequently
const ThemeContext = createContext<Theme>("light");
const NotificationsContext = createContext<Notification[]>([]);

// A component that only consumes ThemeContext does NOT re-render when notifications change
```
