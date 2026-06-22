---
paths:
  - "**/*.tsx"
  - "**/*.jsx"
  - "**/components/**/*.ts"
  - "**/components/**/*.js"
  - "**/app/**/*.tsx"
  - "**/pages/**/*.tsx"
translated_from: patterns.md
translated_at: 2026-06-22
---
# React 模式

> 本文档以 React 特定内容扩展了 [typescript/patterns.md](../typescript/patterns.md) 和 [common/patterns.md](../common/patterns.md)。关于 Hook 的规则请参见 [hooks.md](./hooks.md)。

## 容器/展示组件拆分 (Container / Presentational Split)

容器组件 (Container) 负责数据获取、状态管理和副作用。展示组件 (Presentational) 接收 props 并渲染——不进行服务调用，不使用超出本地 UI 状态之外的 Hook。

```tsx
// Container — 负责数据
export function UserPage({ userId }: { userId: string }) {
  const { data: user, isLoading } = useUser(userId);
  if (isLoading) return <Spinner />;
  if (!user) return <NotFound />;
  return <UserCard user={user} onSelect={handleSelect} />;
}

// Presentational — 纯展示
export function UserCard({ user, onSelect }: { user: User; onSelect: (id: string) => void }) {
  return <button onClick={() => onSelect(user.id)}>{user.name}</button>;
}
```

## 状态位置决策树 (State Location Decision Tree)

1. 仅一个组件使用 → 在该组件内使用 `useState`
2. 父组件 + 少数子组件使用 → 提升到最近的公共祖先，通过 props 传递
3. 跨远程分支使用 → React Context，**仅用于低频读取**（主题、认证、本地化）
4. 跨组件树共享的高频更新 → 外部状态库 (Zustand、Jotai、Redux Toolkit)
5. 服务端衍生数据 → 服务端状态库 (TanStack Query、SWR、RSC fetch)——不属于应用状态

将 Context 误用于频繁变化的值会导致所有消费者在每次更新时重新渲染。

## 服务端/客户端组件边界 (Server / Client Component Boundary, RSC、Next.js App Router)

- 服务端组件 (Server Component) 是默认选项——它们在服务端运行，不发送到客户端，且可以直接使用 `await`
- 客户端组件 (Client Component) 通过在文件顶部添加 `"use client"` 来选择加入
- 数据向下流动：服务端组件可以渲染客户端组件并传递可序列化的 props
- 客户端组件不能导入服务端组件，但可以通过 `children` 或具名插槽接收服务端组件

```tsx
// Server（默认）
export default async function Page() {
  const user = await fetchUser();
  return <UserClient user={user} />;
}

// Client
"use client";
export function UserClient({ user }: { user: User }) {
  const [tab, setTab] = useState("profile");
  return <Tabs value={tab} onChange={setTab}>{user.name}</Tabs>;
}
```

- 绝不要在客户端组件文件中导入 `"server-only"` 包（数据库客户端、密钥）——将其封装在服务端组件或 Server Action 中
- 使用 `import "server-only"` 标记敏感模块，这样如果客户端文件导入它们，打包工具会报错

## Suspense + 错误边界 (Suspense + Error Boundaries)

每个 Suspense 边界上方都需要一个错误边界 (Error Boundary)。这一组合处理两种状态。

```tsx
<ErrorBoundary fallback={<ErrorView />}>
  <Suspense fallback={<Skeleton />}>
    <UserDetails id={id} />
  </Suspense>
</ErrorBoundary>
```

- 将 Suspense 边界放置在靠近数据需要的位置，而非路由根节点
- 多个更小范围的边界能够渐进式地展示已加载的内容
- 错误边界必须是类组件 (Class Component)（React 19 尚无可用的函数式等价方案），或者使用诸如 `react-error-boundary` 之类的库封装

## 表单 (Forms)

### 非受控 (Uncontrolled, React 19 + form actions)

当表单具有明确的提交步骤时，优先使用带 form action 的非受控输入。浏览器拥有值的所有权；React 在提交时通过 `FormData` 读取值。

```tsx
async function action(formData: FormData) {
  "use server";
  await saveUser({ name: String(formData.get("name")) });
}

export function UserForm() {
  return (
    <form action={action}>
      <input name="name" required />
      <button type="submit">Save</button>
    </form>
  );
}
```

### 受控 (Controlled)

当输入值驱动其他 UI、需要实时验证或格式化时，使用受控输入。

```tsx
const [email, setEmail] = useState("");
return <input value={email} onChange={(e) => setEmail(e.target.value)} />;
```

### 表单库 (Form Libraries)

对于复杂表单（多步骤、动态字段数组、跨字段验证），使用表单库：

- React Hook Form — 最小化重新渲染，以非受控为优先
- TanStack Form — 类型安全，框架无关
- Final Form — 当基于订阅的重新渲染很重要时

## 数据获取 (Data Fetching)

| 策略 | 适用场景 |
|---|---|
| RSC fetch（在服务端组件中使用 `await`） | Next.js App Router 中按请求获取数据，不需要客户端缓存 |
| TanStack Query | 客户端缓存、变更操作、乐观更新、轮询 |
| SWR | 轻量级缓存 + 重新验证，比 TanStack Query 更简单 |
| 在 `useEffect` 中使用 `fetch` | 避免使用——竞态条件、无缓存、无重试。仅对一次性"发后即忘"的场景可接受 |

当有可用的缓存库时，绝不要在 `useEffect` 中进行数据获取——这些库会处理去重、缓存失效、错误重试和 Suspense 集成。

## 列表与 Keys (Lists and Keys)

- `key` 必须在多次渲染之间保持稳定——对于可能重新排序、插入或删除的列表，**永远不要**使用 `index`
- `key` 在兄弟节点之间必须唯一，而非全局唯一
- 使用索引作为 key 的重新排序列表会导致子组件中的状态附加到错误的行

## 组合优于继承 (Composition over Inheritance)

- 通过 `children` 实现插槽式组合
- 通过 render-prop 函数实现参数化渲染
- 通过传递组件类型实现可插拔点：`renderItem={UserRow}`
- 绝不要继承组件类来实现行为的特化

## 复合组件 (Compound Components)

对于关联控件（如 Tabs、Accordion、Menu），使用通过 Context 共享状态的复合组件：

```tsx
<Tabs defaultValue="profile">
  <Tabs.List>
    <Tabs.Trigger value="profile">Profile</Tabs.Trigger>
    <Tabs.Trigger value="settings">Settings</Tabs.Trigger>
  </Tabs.List>
  <Tabs.Panel value="profile"><ProfileForm /></Tabs.Panel>
  <Tabs.Panel value="settings"><SettingsForm /></Tabs.Panel>
</Tabs>
```

## Portal

使用 `createPortal` 实现模态框、工具提示、Toast 容器——任何需要脱离父元素 `overflow: hidden` 或 `z-index` 层叠上下文的内容。渲染到挂载在 `index.html` 中的稳定 DOM 节点上。

## Ref 与转发 (Refs and Forwarding, React 19+)

React 19 允许函数组件将 `ref` 作为常规 prop 接收——不再需要 `forwardRef`。

```tsx
export function Input({ ref, ...rest }: { ref?: React.Ref<HTMLInputElement> } & InputProps) {
  return <input ref={ref} {...rest} />;
}
```

旧版代码库在 React 18 上仍然需要使用 `forwardRef`。

## 范围外 (Out of Scope, 指引章节)

### Next.js (App Router)

- Server Action、Route Handler、Middleware、并行/拦截路由、流式 Metadata
- 视为独立的框架关注点——当需要添加深度的 Next 特定模式时，建议创建专用的 `rules/nextjs/` 目录
- 目前请遵循 Next.js 官方文档了解 App Router 的具体细节

### React Native

- 平台特定导入（`Platform.OS`、`.ios.tsx` / `.android.tsx`）、`StyleSheet`、导航库（React Navigation、Expo Router）
- 视为独立方向——目前尚无 `rules/react-native/` 目录
- 本文档中的 React 核心 Hook/模式仍然适用

## 技能参考 (Skill Reference)

关于 React 特定深度内容，请参见 `skills/react-patterns/SKILL.md`。关于跨框架前端关注点，请参见 `skills/frontend-patterns/SKILL.md`。关于无障碍性，请参见 `skills/accessibility/SKILL.md`。
