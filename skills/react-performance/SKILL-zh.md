---
name: react-performance
description: React 和 Next.js 性能优化模式，改编自 Vercel Engineering 的 React 最佳实践 (https://github.com/vercel-labs/agent-skills)。将 70+ 条规则组织为 8 个优先级类别——瀑布请求 (waterfalls)、包体积 (bundle size)、服务端 (server-side)、客户端数据获取 (client fetching)、重渲染 (re-render)、渲染 (rendering)、JavaScript 微性能 (JS micro-perf)、高级模式 (advanced)。在编写、审查或重构 React/Next.js 代码的性能时使用。
metadata:
  origin: ECC
translated_from: en
translated_at: 2026-06-22
---

# React 性能

React 18/19 和 Next.js 的性能优化模式，改编自 [Vercel Labs `react-best-practices`](https://github.com/vercel-labs/agent-skills/tree/main/skills/react-best-practices) (MIT, v1.0.0)。本技能按优先级组织规则，并提供决策树指导，用于主动的代码审查和重构。

## 何时激活

- 编写或审查 React/Next.js 代码的性能
- 诊断页面加载缓慢、交互迟缓或客户端高 CPU 问题
- 审计包体积 (bundle size) 或 Lighthouse Core Web Vitals 的回归
- 消除 Server Components / API routes 中的瀑布请求 (waterfalls)
- 减少客户端重渲染 (re-renders)
- 优化长列表、动画或 hydration（水合）
- 审计影响 `app/`、`pages/`、`components/` 或数据层的 PR 中的优化选择

## 优先级索引

| 优先级 | 类别 | 前缀 | 适用时机 |
|---|---|---|---|
| 1 — 关键 (CRITICAL) | 消除瀑布请求 (Eliminating Waterfalls) | `async-` | 当 `await` 后紧跟独立 `await` 时 |
| 2 — 关键 (CRITICAL) | 包体积优化 (Bundle Size Optimization) | `bundle-` | 首次加载 JS、路由级导入、第三方库 |
| 3 — 高 (HIGH) | 服务端性能 (Server-Side Performance) | `server-` | RSC、Server Actions、API routes、SSR |
| 4 — 中高 (MEDIUM-HIGH) | 客户端数据获取 (Client-Side Data Fetching) | `client-` | SWR / TanStack Query / hooks 中的原始 `fetch` |
| 5 — 中 (MEDIUM) | 重渲染优化 (Re-render Optimization) | `rerender-` | 高频状态更新、父子扇出 (fan-out) |
| 6 — 中 (MEDIUM) | 渲染性能 (Rendering Performance) | `rendering-` | 长列表、动画、hydration（水合） |
| 7 — 低中 (LOW-MEDIUM) | JavaScript 性能 (JavaScript Performance) | `js-` | 热循环 (hot loops)、频繁分配 |
| 8 — 低 (LOW) | 高级模式 (Advanced Patterns) | `advanced-` | Effect-event 集成、稳定 refs |

## 1. 消除瀑布请求（关键）

> "瀑布请求是头号性能杀手" —— 每次串行的 `await` 都会增加完整的网络延迟。

### await 之前先做廉价条件判断

在等待远程数据之前，先检查同步条件（props、环境变量、硬编码标志）。

```ts
// INCORRECT
async function Page({ id }: { id: string }) {
  const flag = await getFlag("show-page");
  if (!flag || !id) return null;
  const data = await getData(id);
  // ...
}

// CORRECT — short-circuit on cheap sync condition first
async function Page({ id }: { id: string }) {
  if (!id) return null;
  const flag = await getFlag("show-page");
  if (!flag) return null;
  const data = await getData(id);
}
```

### 延迟 await 直到实际使用时

将 `await` 移到使用它的分支中。

```ts
// INCORRECT — awaits before deciding it needs the data
const user = await getUser(id);
if (mode === "guest") return renderGuest();
return renderUser(user);

// CORRECT
if (mode === "guest") return renderGuest();
const user = await getUser(id);
return renderUser(user);
```

### 对独立工作使用 Promise.all

```ts
// INCORRECT — sequential
const user = await getUser(id);
const posts = await getPosts(id);
const followers = await getFollowers(id);

// CORRECT — parallel
const [user, posts, followers] = await Promise.all([
  getUser(id),
  getPosts(id),
  getFollowers(id),
]);
```

### 部分依赖——尽早发起，延迟等待

```ts
// CORRECT — kick off all promises, await only when each result is needed
const userP = getUser(id);
const postsP = getPosts(id);
const profile = await getProfile(id);
if (profile.private) return null;
const [user, posts] = await Promise.all([userP, postsP]);
```

### 使用 Suspense 实现流式渲染

将 `<Suspense>` 边界推近到数据层，这样页面可以先渲染已就绪的部分，而较慢的子树以流式方式加载。代价是：内容到达时可能发生布局偏移 (layout shift) ——需预留空间（骨架屏或 `min-height`）。

### Server Components：通过组合实现并行

```tsx
// INCORRECT — sibling awaits run sequentially inside one component
export default async function Page() {
  const user = await getUser();
  const cart = await getCart();
  return <View user={user} cart={cart} />;
}

// CORRECT — split into children, React runs them in parallel
export default async function Page() {
  return (
    <View>
      <UserSection />
      <CartSection />
    </View>
  );
}
```

## 2. 包体积优化（关键）

### 直接导入，而非 barrel 文件

Barrel 文件（`index.ts`）会强制打包器遍历整个模块图，即使 tree-shaking（树摇）去掉了大部分内容。直接导入在许多实际应用中可节省 200-800ms 的首次加载 JS 时间。

```ts
// INCORRECT
import { Button, Card, Modal } from "@/components";

// CORRECT
import { Button } from "@/components/Button";
import { Card } from "@/components/Card";
import { Modal } from "@/components/Modal";
```

Next.js 13.5+ 提供了 [Optimize Package Imports](https://nextjs.org/docs/app/api-reference/next-config-js/optimizePackageImports) 功能，可自动为已列出的包执行此优化——请使用它；未列出的库仍需手动直接导入。

### 可静态分析的路径

```ts
// INCORRECT — defeats bundler/trace analysis
const mod = await import(`./pages/${name}`);

// CORRECT — explicit per branch
const mod = name === "home" ? await import("./pages/home") : await import("./pages/about");
```

### 对重型组件使用动态导入

```tsx
import dynamic from "next/dynamic";

const HeavyChart = dynamic(() => import("./HeavyChart"), {
  loading: () => <Skeleton />,
  ssr: false, // when client-only
});
```

### 延迟加载第三方脚本

在 hydration（水合）之后加载分析、日志记录、支持小部件。使用 `next/script` 搭配 `strategy="afterInteractive"`（默认）或 `"lazyOnload"`。

### 条件性模块加载

```tsx
if (user.role === "admin") {
  const { AdminPanel } = await import("./admin/AdminPanel");
  // ...
}
```

### 在悬停/聚焦时预加载

在悬停时触发 `<link rel="preload">` 或 `import()`，使得在用户点击时包已在缓存中。

## 3. 服务端性能（高）

### 像 API 路由一样认证 Server Actions

每个 `"use server"` 函数都是一个公共端点。在 action 内部进行身份验证 (authenticate) 和授权 (authorize) ——绝不要依赖调用方 Client Component（客户端组件）的门控。

```ts
"use server";
export async function deleteUser(formData: FormData) {
  const session = await getSession();
  if (!session?.user) throw new Error("Unauthorized");
  const targetId = String(formData.get("id"));
  if (session.user.role !== "admin" && session.user.id !== targetId) {
    throw new Error("Forbidden");
  }
  await db.user.delete({ where: { id: targetId } });
}
```

### `React.cache()` 实现单请求去重

```ts
import { cache } from "react";

export const getUser = cache(async (id: string) => {
  return db.user.findUnique({ where: { id } });
});
```

`React.cache` 在单个请求内进行去重。从三个 Server Components 中调用 `getUser("1")`，同一次渲染中只执行一次数据库查询。

### 跨请求数据的 LRU 缓存

对于不会随请求变化的数据（配置、查找表），使用 LRU 缓存或 `unstable_cache` 在 React 外部进行缓存。

### 避免 RSC props 中的重复序列化

当 Server Component 将相同数据渲染到多个 Client Component 时，数据会被序列化多次。将 Client Component 上移，改为传递 children。

### 将静态 I/O 提升到模块作用域

```ts
// CORRECT — runs once at module load
const fontData = readFileSync(fontPath);

export async function Page() {
  return <Banner font={fontData} />;
}
```

### 不在 RSC/SSR 中使用可变模块级状态

服务器上的模块状态在所有请求间共享——会导致用户之间的竞态条件 (race condition)。请使用请求作用域存储（`headers()`、`cookies()`、异步上下文）。

### 最小化传递给 Client Component 的数据

只序列化 Client 真正需要的内容。在数据库层裁剪字段、分页、投影列。

### 使用 Promise.all 对每个条目并行化嵌套获取

```ts
const users = await getUsers();
const enriched = await Promise.all(
  users.map(async (u) => ({ ...u, posts: await getPostsFor(u.id) })),
);
```

### 使用 `after()` 处理非阻塞工作

Next.js 15 的 `after()` 在响应发送后执行工作——日志记录、缓存预热、分析。

```ts
import { after } from "next/server";
export async function GET() {
  const data = await getData();
  after(() => logAnalytics(data));
  return Response.json(data);
}
```

## 4. 客户端数据获取（中高）

### 使用 SWR / TanStack Query 进行去重

多个组件调用 `useUser(id)` 应共享一个网络请求和一个缓存条目。使用 SWR 或 TanStack Query——绝不要自己实现 `useEffect` + `fetch` 来获取共享数据。

### 去重全局事件监听器

```tsx
// INCORRECT — every component adds its own
useEffect(() => {
  window.addEventListener("scroll", handler);
  return () => window.removeEventListener("scroll", handler);
}, []);

// CORRECT — single shared listener via a hook + global subject
const useScroll = createScrollHook(); // singleton subject under the hood
```

### 滚动事件的被动监听器

```ts
window.addEventListener("scroll", handler, { passive: true });
```

提高滚动流畅度；此监听器不能调用 `preventDefault()`。

### localStorage：版本控制 + 最小化

- 始终存储一个 `version` 字段；在 schema 变更时升级版本号，并迁移或丢弃旧数据
- 保持数据量小——`localStorage` 是同步操作，会阻塞主线程

## 5. 重渲染优化（中）

### 不要订阅仅在回调中使用的状态

```tsx
// INCORRECT — re-renders every time count changes
const count = useStore((s) => s.count);
const handler = () => doSomething(count);

// CORRECT — read once on call
const handler = () => {
  const count = useStore.getState().count;
  doSomething(count);
};
```

### 将昂贵计算提取到 memoized 组件中

```tsx
// CORRECT — child re-renders only when `items` changes
const Heavy = memo(function Heavy({ items }: { items: Item[] }) {
  return <Chart data={transform(items)} />;
});
```

### 提升默认的非原始 props

```tsx
// INCORRECT — new array each render breaks memo
<List items={items ?? []} />

// CORRECT
const EMPTY: Item[] = [];
<List items={items ?? EMPTY} />
```

### Effect 中使用原始类型依赖

```tsx
// INCORRECT — new object identity every render
useEffect(() => {}, [{ id, name }]);

// CORRECT — primitives
useEffect(() => {}, [id, name]);
```

### 订阅导出的布尔值，而非原始值

```tsx
// INCORRECT — re-renders for any cart change
const cart = useStore((s) => s.cart);
const hasItems = cart.length > 0;

// CORRECT — re-renders only when emptiness flips
const hasItems = useStore((s) => s.cart.length > 0);
```

### 在渲染期间派生值，绝不使用 useEffect

```tsx
// INCORRECT
const [full, setFull] = useState("");
useEffect(() => setFull(`${first} ${last}`), [first, last]);

// CORRECT
const full = `${first} ${last}`;
```

### 使用函数式 setState 实现稳定回调

```tsx
// CORRECT
const increment = useCallback(() => setCount((c) => c + 1), []);
```

### 对昂贵值使用惰性状态初始化

```tsx
const [tree] = useState(() => parseTree(largeInput));
```

### 避免对简单原始类型使用 memo

`useMemo(() => x + 1, [x])` 是额外开销。Memo 在对象标识和昂贵计算场景下才值得使用。

### 拆分具有独立依赖的 hooks

```tsx
// INCORRECT — both selectors re-run if either source changes
const { a, b } = useSomething(source1, source2);

// CORRECT
const a = useA(source1);
const b = useB(source2);
```

### 将交互逻辑移到事件处理器中

事件处理器仅在用户操作时执行——`useEffect` 在依赖项变化时就会重新运行。

### 非紧急更新使用 `startTransition`

```tsx
const [pending, startTransition] = useTransition();
startTransition(() => setFilters(newFilters));
```

### 昂贵渲染使用 `useDeferredValue`

```tsx
const deferredQuery = useDeferredValue(query);
const results = useMemo(() => expensiveSearch(deferredQuery), [deferredQuery]);
```

### 瞬态高频值使用 `useRef`

适用于频繁变化但不应触发重渲染的值（时间戳、最后按键、累加器）。

### 不要在组件内部定义组件

```tsx
// INCORRECT — Inner is a new component on every Outer render
function Outer() {
  const Inner = () => <span />;
  return <Inner />;
}
```

每次渲染都会创建一个新的 `Inner` 类型，破坏了协调机制并导致子组件卸载。

## 6. 渲染性能（中）

### 动画作用于包装器，而非 SVG 本身

对 SVG 周围的 `<div>` 包装器进行变换 (transforming) 是 GPU 加速的；对 SVG 本身进行变换会触发重绘 (paint)。

### 长列表使用 `content-visibility: auto`

```css
.row { content-visibility: auto; contain-intrinsic-size: auto 80px; }
```

浏览器跳过屏幕外渲染——对于包含数百行的列表来说是一个重大优化。

### 提升静态 JSX

```tsx
const STATIC_HEADER = <h1>Title</h1>;
function Page() {
  return <>{STATIC_HEADER}<Body /></>;
}
```

### SVG：降低坐标精度

`d="M10.123456,20.654321"` → `d="M10.12,20.65"`。每个字符都占用字节；视觉差异在亚像素级别。

### 通过内联脚本实现 hydration 无闪烁

对于 hydration 前就需要的值（主题、语言区域），内联一个 `<script>`，在 React 挂载前设置 `document.documentElement.dataset.*`。

### 精确抑制预期的 hydration 不匹配

```tsx
<time suppressHydrationWarning>{new Date().toLocaleString()}</time>
```

仅用于已知会分叉的叶子节点——绝不要在包含其他子节点的树上使用。

### 使用 `<Activity>` 实现显示/隐藏而非挂载/卸载

React 19 的 `<Activity mode="visible|hidden">` 保持树的挂载状态和 effect 但隐藏 UI——对于标签页和手风琴组件来说比卸载再重新挂载更廉价。

### 条件渲染使用三元运算符而非 `&&`

```tsx
// INCORRECT — `0` renders as text node
{count && <Badge>{count}</Badge>}

// CORRECT
{count > 0 ? <Badge>{count}</Badge> : null}
```

### 加载状态使用 `useTransition`

将 `startTransition` 与 action 配对使用；React 在计算下一个状态时，将 `isPending` 状态的先前 UI 保持显示。

### React DOM 资源提示

```tsx
import { preload, preconnect } from "react-dom";
preload("/api/critical", { as: "fetch" });
preconnect("https://api.example.com");
```

### `<script>` 标签使用 `defer` / `async`

`defer` 用于在 DOMContentLoaded 后按顺序执行；`async` 用于即发即弃。

## 7. JavaScript 性能（低中）

- **批量处理 DOM/CSS 变更**——通过 class 切换或 `cssText` 来应用，而非逐属性修改
- **重复查找使用 `Map`**——`O(1)` 对比 `O(n)` 线性扫描
- **在循环中缓存属性访问**——`const len = arr.length`
- **记忆化纯函数**——模块级 `Map<key, result>`
- **缓存 `localStorage` 读取**——同步 API；每次渲染只读一次
- **将 `filter().map()` 合并为一次遍历**——`flatMap` 或单次 `for` 循环
- **先检查数组长度**，再进行昂贵的比较
- **函数中尽早返回 (early return)**
- **将 RegExp 提升到循环外部**——编译开销不小
- **使用循环求最值**代替 `sort()`——`O(n)` 对比 `O(n log n)`
- **成员检查使用 `Set`/`Map`**——`O(1)` 对比 `Array.includes` 的 `O(n)`
- **在需要不可变性时使用 `toSorted()`** 而非原地修改
- **使用 `flatMap` 在一次遍历中完成 map 和 filter**
- **非关键工作使用 `requestIdleCallback`**

## 8. 高级模式（低）

### `useEffectEvent` 依赖

来自 `useEffectEvent` 的值是稳定的——不要将它们添加到 effect 依赖中。

### 事件处理器 refs

用于传递给记忆化子组件的稳定回调：

```tsx
const handlerRef = useRef(handler);
useEffect(() => { handlerRef.current = handler; });
const stable = useCallback((arg) => handlerRef.current(arg), []);
```

### 每次应用加载初始化一次

对于模块级单例（遥测、日志记录），使用模块作用域标志进行防护——而非 `useEffect`。

### 使用 `useLatest` 实现稳定回调 refs

```tsx
function useLatest<T>(value: T) {
  const ref = useRef(value);
  ref.current = value;
  return ref;
}
```

## 自动化工具

以下许多规则现已实现自动化：

- **Next.js 13.5+ Optimize Package Imports**——barrel 导入优化
- **React Compiler**（RFC，canary 阶段）——自动记忆化
- **Turbopack**——更快的构建，更好的 tree-shaking
- **Bundle Analyzer**（`@next/bundle-analyzer`）——可视化首次加载 JS

当项目启用 React Compiler 后，将 `rerender-*` 手动记忆化规则降级为"仅审查"——编译器会处理它们。手动的 `useMemo`/`useCallback` 将变成不必要的噪音。

## Lighthouse / Web Vitals 映射

| 指标 | 最相关的类别 |
|---|---|
| **LCP**（最大内容绘制 Largest Contentful Paint） | 瀑布请求 (Waterfalls)、包体积 (Bundle Size)、资源提示 (Resource Hints) |
| **INP**（交互到下次绘制 Interaction to Next Paint） | 重渲染 (Re-render)、渲染 (Rendering)、JavaScript |
| **CLS**（累积布局偏移 Cumulative Layout Shift） | 渲染（Suspense 放置位置、图片尺寸） |
| **TBT**（总阻塞时间 Total Blocking Time） | 包体积 (Bundle Size)、JavaScript、延迟第三方 (Defer Third-Party) |
| **FID**（首次输入延迟，已废弃） | 包体积 (Bundle Size)、hydration |

## 相关

- 技能 (Skills)：[react-patterns](../react-patterns/SKILL.md)、[react-testing](../react-testing/SKILL.md)、[frontend-patterns](../frontend-patterns/SKILL.md)、[accessibility](../accessibility/SKILL.md)、[nextjs-turbopack](../nextjs-turbopack/SKILL.md)
- 规则 (Rules)：[rules/react/](../../rules/react/)
- 代理 (Agents)：`react-reviewer` 在代码审查中强制执行这些规则；`react-build-resolver` 处理相关构建失败
- 命令 (Commands)：`/react-review`、`/react-build`、`/react-test`

## 归属声明

改编自 Vercel Labs `react-best-practices` 技能（MIT 许可证，版权所有 Vercel Engineering，v1.0.0，2026 年 1 月）。来源：[https://github.com/vercel-labs/agent-skills/tree/main/skills/react-best-practices](https://github.com/vercel-labs/agent-skills/tree/main/skills/react-best-practices)。

本技能将原始 70 条规则目录重构和改编为一个可导航的单一参考文档。如需完整的原始规则集及扩展示例，请参见上游仓库。
