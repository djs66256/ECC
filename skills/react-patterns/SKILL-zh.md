---
name: react-patterns
description: React 18/19 模式，包含 Hooks 规范、服务端/客户端组件边界、Suspense + 错误边界、表单操作、数据获取、状态管理决策树以及无障碍优先的组合方式。在编写或审查 React 组件时使用。
metadata:
  origin: ECC
translated_from: en
translated_at: 2026-06-22
---

# React 模式 (React Patterns)

用于构建健壮、无障碍、高性能组件树的 React 18/19 习惯用法模式。

## 何时激活

- 编写或修改 React 函数组件、自定义 Hooks 或组件树时
- 审查 JSX/TSX 文件时
- 设计状态结构或组件组合时
- 迁移类组件或较旧的 `forwardRef`/`useEffect` 密集型代码时
- 在局部状态、提升状态、上下文和外部存储之间做选择时
- 使用服务端组件 (Server Components) / 客户端组件 (Client Components)（Next.js App Router、RSC）时
- 使用 React 19 操作或受控输入实现表单时
- 使用 TanStack Query / SWR / RSC 进行数据获取时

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

在 `useEffect` 中计算派生状态会增加一次渲染周期、可能导致不同步，并掩盖数据流向。

### 2. 副作用在渲染之外

副作用、修改操作、网络调用和订阅应放在事件处理函数或 `useEffect` 中——绝不能放在渲染主体中。

### 3. 组合优于继承

React 没有组件的继承模型。使用 `children`、渲染属性 (render props) 或组件属性 (component props) 进行组合。

## Hooks 规范

完整的规则集请参见 [rules/react/hooks.md](../../rules/react/hooks.md)。要点如下：

- 仅在最顶层调用，永远不要放在条件语句中
- 清理所有的订阅、定时器、监听器
- 当新状态依赖于旧状态时，使用函数式更新器（`setX(prev => prev + 1)`）
- 默认策略：不要进行记忆化——只有在性能分析工具或依赖链证明有必要时，才添加 `useMemo`/`useCallback`
- 仅当相同的 Hook 序列出现在 2 个或更多组件中时，才提取出自定义 Hook

## 状态位置决策树

```
仅一个组件使用？
  -> 在该组件内使用 useState

父组件和少量后代使用？
  -> 提升到最近的共同祖先

跨遥远分支使用且读取频率低（主题、认证、语言环境）？
  -> 使用 React 上下文 (React Context)

跨组件树高频更新共享？
  -> 使用外部存储 (External Store)（Zustand、Jotai、Redux Toolkit）

由服务端派生而来？
  -> 使用服务端状态库（TanStack Query、SWR、RSC fetch）
```

大多数页面不需要上下文或全局存储。在重复提升变得痛苦之前，克制抽象的冲动。

## 服务端 / 客户端组件 (RSC)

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

边界：

- 服务端 -> 客户端：传递可序列化的属性或 `children`
- 客户端 -> 服务端：通过 `<form action={...}>` 或从事件处理函数中命令式地调用服务端操作 (Server Actions)
- 永远不要从客户端组件文件 `import` 服务端组件——而是通过 `children` 进行组合

## Suspense + 错误边界 (Error Boundaries)

```tsx
<ErrorBoundary fallback={<ErrorView />}>
  <Suspense fallback={<UserSkeleton />}>
    <UserDetail id={id} />
  </Suspense>
</ErrorBoundary>
```

- 将 Suspense 边界放置在数据附近，而不是路由根节点——逐步展示内容
- 错误边界仍然是基于 class 的 API；使用 `react-error-boundary` 获得对 Hook 友好的包装
- 错误边界捕获在其子组件的渲染、生命周期和构造函数中抛出的错误——而不包括事件处理函数或异步代码中的错误

## 表单

### React 19 表单操作（新代码推荐使用）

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

### 受控输入 (Controlled Inputs)

当输入值驱动其他 UI、在每次按键时格式化或实现实时验证时，使用受控输入。

### 复杂表单

对于多步骤表单、动态字段数组或跨字段验证：使用库（React Hook Form、TanStack Form）。在超出简单复杂度的表单中，自行管理状态是一个维护陷阱。

## 数据获取决策矩阵

| 需求 | 工具 |
|---|---|
| Next.js App Router 中每请求的数据 | RSC `await fetch()` |
| 客户端缓存 + 变更 + 失效 | TanStack Query |
| 轻量级客户端缓存 + 重新验证 | SWR |
| 实时订阅 | 服务端推送事件 (SSE)、WebSocket 或对应库的订阅 API |
| 一次性的发送即忘 | 事件处理函数中的 `fetch()` |

避免使用 `useEffect` + `fetch` 处理应用数据——存在竞态条件、无缓存、无重试、无 Suspense 集成。

## 组合模式

### 通过 `children` 实现的插槽

```tsx
<Layout>
  <Header />
  <Main>{content}</Main>
</Layout>
```

### 具名插槽 (Named Slots)

```tsx
<Page header={<Nav />} sidebar={<Filters />}>
  <Results />
</Page>
```

### 复合组件 (Compound Components)（通过 Context 共享状态）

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

### 渲染属性 (Render Props) / 函数作为子元素

当父组件需要向渲染输出传递参数时非常有用：

```tsx
<DataLoader id={id}>
  {({ data, isLoading }) => isLoading ? <Spinner /> : <UserCard user={data} />}
</DataLoader>
```

现代替代方案：返回相同结构的 Hook（`useData(id)`）——通常更简洁。

## 性能

### `React.memo` 真正有用的情况

仅在以下条件全部满足时，将组件包裹在 `React.memo` 中：

1. 组件频繁重新渲染
2. 组件在渲染之间属性通常相同
3. 组件的渲染开销可测量地昂贵

`React.memo` 在每次渲染时都会增加一次相等性检查。如果大多数渲染属性都不同，那么这次检查就是纯粹的开销。

### 避免渲染级联

- 尽可能将状态下移而不是上移
- 拆分上下文：每个关注点使用一个上下文，这样 `themeContext` 的变化不会导致认证消费者 (auth consumers) 重新渲染
- 对于外部状态库使用 `useSyncExternalStore`——这是安全并发渲染所必需的

### 列表

- 提供稳定的 `key` 属性（数据库 id，而非数组索引）
- 当可见条目数超过约 50 个且行内容不简单时，使用 `@tanstack/react-virtual` 或 `react-window` 对长列表进行虚拟化

## 无障碍优先的组合方式

- 在诉诸 `role` 属性之前，始终优先使用语义化 HTML（`<button>`、`<a>`、`<nav>`、`<main>`）
- 每个交互元素必须可通过键盘访问
- 表单输入需要标签——如果视觉上由图标标记，使用 `<label htmlFor>` 或 `aria-label`
- 在路由变更和模态框打开/关闭时管理焦点
- 在组件测试中运行 `axe`（参见 [skills/react-testing](../react-testing/SKILL.md)）
- 交叉链接：[skills/accessibility/SKILL.md](../accessibility/SKILL.md) 涵盖 WCAG 标准和模式库

## 路由

本技能与路由无关。上述模式适用于 React Router、TanStack Router、Next.js App Router、Remix Router。路由特定的模式（loaders、actions、嵌套布局）请遵循对应路由的文档——这些是框架层面的关注点，建立在 React 核心之上。

## 范围之外（指向说明）

- **Next.js 特定内容**：App Router 数据加载、路由处理器 (Route Handlers)、中间件 (Middleware)、并行路由 (Parallel Routes)——这是独立的关注点，请参考 Next.js 文档
- **React Native**：平台特定的模式差异足够大，需要单独的 `react-native-patterns` 技能（目前尚未存在）
- **Remix**：Loader/Action 约定与 RSC 有重叠，但请遵循 Remix 文档

## 相关资源

- 规则：[rules/react/](../../rules/react/)——编码风格、Hooks、模式、安全性、测试
- 技能：[react-performance](../react-performance/SKILL.md) 获取源自 Vercel 的性能规则集、[frontend-patterns](../frontend-patterns/SKILL.md) 获取跨框架 UI 关注点、[accessibility](../accessibility/SKILL.md)、[angular-developer](../angular-developer/SKILL.md) 获取框架对比
- 代理：`react-reviewer` 用于代码审查，`react-build-resolver` 用于构建/打包错误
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

### 使用 React 19 `useOptimistic` 实现乐观更新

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

### 拆分上下文以避免渲染级联

```tsx
// Two contexts: one rarely changes, one frequently
const ThemeContext = createContext<Theme>("light");
const NotificationsContext = createContext<Notification[]>([]);

// A component that only consumes ThemeContext does NOT re-render when notifications change
```
