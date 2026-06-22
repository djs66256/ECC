---
paths:
  - "**/*.tsx"
  - "**/*.jsx"
  - "**/hooks/**/*.ts"
  - "**/hooks/**/*.js"
  - "**/use-*.ts"
  - "**/use-*.tsx"
translated_from: hooks.md
translated_at: 2026-06-22
---
# React Hooks

> 本文档涵盖 **React hooks**（`useState`、`useEffect`、`useMemo`、`useCallback`、自定义 hooks）——而非 Claude Code 的 `hooks/` 运行时系统。命名方式遵循本仓库中按语言区分的约定 `rules/<lang>/hooks.md`。
>
> 扩展自 [typescript/patterns.md](../typescript/patterns.md) 和 [common/patterns.md](../common/patterns.md)。

## Hook 规则 (Rules of Hooks)

启用 `eslint-plugin-react-hooks`，并将 `react-hooks/rules-of-hooks` 设为 error。

1. Hook 只能在函数组件或另一个 hook 的顶层调用
2. 不得在循环、条件语句、嵌套函数或提前 return 之后使用
3. 每次渲染时必须以相同顺序调用
4. 仅在 React 函数组件或自定义 hook（以 `use` 开头的函数）中使用

```tsx
// 错误：条件式使用 hook
function Foo({ enabled }: { enabled: boolean }) {
  if (enabled) {
    const [x, setX] = useState(0); // 违反规则
  }
}

// 正确：hook 无条件调用，条件放在内部
function Foo({ enabled }: { enabled: boolean }) {
  const [x, setX] = useState(0);
  if (!enabled) return null;
  return <span>{x}</span>;
}
```

## `useEffect` —— 何时不应使用

`useEffect` 用于与外部系统同步（订阅、浏览器 API、第三方库）。它**不**是以下场景的正确工具：

- 派生状态（derived state）—— 应在渲染期间计算
- 转换数据以供渲染 —— 应在渲染期间计算
- 当 prop 变化时重置状态 —— 在父组件上使用 `key` 或从 props 派生
- 通知父组件状态变化 —— 在事件处理函数中调用回调
- 初始化应用级单例 —— 在模块侧或 `main.tsx` 中调用函数

```tsx
// 错误：用 effect 处理派生状态
const [fullName, setFullName] = useState("");
useEffect(() => {
  setFullName(`${first} ${last}`);
}, [first, last]);

// 正确：在渲染期间派生
const fullName = `${first} ${last}`;
```

## 依赖数组 (Dependency Arrays)

- 始终将 effect/callback 内引用的每个响应式值包含在依赖数组中
- 启用 `react-hooks/exhaustive-deps` lint 规则 —— 除非有注释说明原因，否则不要将其静默
- 如果依赖数组变得过于庞大，说明 effect 做得太多 —— 请拆分它
- 传入依赖数组的函数要保持稳定的引用：仅在函数本身是另一个 hook 的依赖或传递给记忆化子组件时，才使用 `useCallback` 包裹

## 清理 (Cleanup)

每个订阅、定时器、监听器或进行中的请求都必须进行清理。

```tsx
useEffect(() => {
  const controller = new AbortController();
  fetch(url, { signal: controller.signal }).then(handleResponse);
  return () => controller.abort();
}, [url]);
```

```tsx
useEffect(() => {
  const id = setInterval(tick, 1000);
  return () => clearInterval(id);
}, []);
```

缺少清理会导致依赖变化时的竞态条件，以及组件卸载时的内存泄漏。

## `useMemo` 和 `useCallback` —— 何时值得使用

默认立场：**不要记忆化**。仅在以下情况添加 `useMemo` / `useCallback`：

1. 该值作为 prop 传递给 `React.memo` 包裹的子组件，且引用一致性至关重要
2. 该值是另一个 `useEffect` / `useMemo` / `useCallback` 的依赖
3. 计算开销明显很大（先做性能分析，再下结论）

过早的记忆化会增加代码噪音、隐藏 bug，甚至可能比重计算本身更慢。

## 自定义 Hook (Custom Hooks)

在以下情况提取自定义 hook：

- 相同的 hook 序列（state + effect + computed）出现在 2 个及以上组件中
- 逻辑具有明确的可命名用途（`useDebounce`、`useOnClickOutside`、`useLocalStorage`）
- 希望独立于任何组件测试该逻辑

在以下情况**不要**提取：

- 只有一个调用方 —— 直接内联
- 所谓的"hook"只是换了个名字的 `useState` —— 徒增间接层，没有价值

```tsx
export function useDebounce<T>(value: T, delay: number): T {
  const [debounced, setDebounced] = useState(value);
  useEffect(() => {
    const id = setTimeout(() => setDebounced(value), delay);
    return () => clearTimeout(id);
  }, [value, delay]);
  return debounced;
}
```

## `useState` 模式 (Patterns)

- 仅在挂载时从 prop 初始化状态：当计算开销大时，传入函数 `useState(() => computeInitial(prop))`
- 当新状态依赖于旧状态时使用函数式更新：`setCount(c => c + 1)` —— 在异步或批处理上下文中绝不要使用 `setCount(count + 1)`
- 仅当多个状态总是同时变化时才将它们归为一个对象；否则应拆分为多个 `useState` 调用
- 当状态转换依赖于前一个状态，或存在 3 个以上相关值时，使用 `useReducer`

## `useRef` 模式 (Patterns)

- DOM 引用用于命令式 API（聚焦、滚动、第三方库）
- 不会触发重新渲染的可变容器（定时器 ID、先前值、"已挂载"标志）
- 绝不在渲染期间读取或写入 `ref.current` —— 仅在 effect 或事件处理函数中操作
- `useImperativeHandle` 仅用于向父组件的 ref 暴露子组件 API —— 最后手段的逃生舱

## `useSyncExternalStore`

使用此 hook 订阅任何外部 store（浏览器 API、第三方状态库、自定义事件发射器）。它是使外部状态在并发渲染下安全使用的推荐方式。

```tsx
const isOnline = useSyncExternalStore(
  (cb) => {
    window.addEventListener("online", cb);
    window.addEventListener("offline", cb);
    return () => {
      window.removeEventListener("online", cb);
      window.removeEventListener("offline", cb);
    };
  },
  () => navigator.onLine,
  () => true,
);
```

## React 19 新增内容

- `use()` —— 内联解包 Promise 和 context；可条件式使用（唯一具备此属性的 hook）
- `useFormStatus()` / `useFormState()`（或 `useActionState`）—— 无需 prop 透传即可获取表单提交状态
- `useOptimistic()` —— 在服务端 action 进行中时实现乐观 UI 更新
- `useTransition()` —— 标记非紧急状态更新，让紧急更新保持响应

当项目目标为 React 19+ 时，优先使用以上 API 而非手动实现方案。

## 闭包过期陷阱 (Stale Closure Trap)

异步处理函数和定时器捕获的是它们创建时的渲染值。解决方法：

1. 使用 `setState` 的函数式更新形式
2. 将变化的值放入 `useEffect` 的依赖数组中并重建处理函数
3. 从保持同步的 ref 中读取值

## Lint 配置 (Lint Configuration)

必需的规则：

```json
{
  "rules": {
    "react-hooks/rules-of-hooks": "error",
    "react-hooks/exhaustive-deps": "warn"
  }
}
```

在 CI（持续集成）中，对新代码将 `exhaustive-deps` 警告视为错误。
