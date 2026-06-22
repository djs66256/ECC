---
paths:
  - "**/*.test.tsx"
  - "**/*.test.jsx"
  - "**/*.spec.tsx"
  - "**/*.spec.jsx"
  - "**/__tests__/**/*.ts"
  - "**/__tests__/**/*.tsx"
translated_from: testing.md
translated_at: 2026-06-22
---
# React Testing（React 测试）

> 本文件在 [typescript/testing.md](../typescript/testing.md) 和 [common/testing.md](../common/testing.md) 的基础上增加了 React 特定的内容。

## 库的选择（Library Choice）

- **React Testing Library (RTL)** — 组件测试的标准。通过渲染后的 DOM 测试行为。
- **Vitest** — 新 Vite 项目的首选运行器。比 Jest 更快，原生 ESM，API 相同。
- **Jest** — 仍是 Next.js / CRA 项目的默认选择。RTL 的使用方式完全一致。
- **Playwright 组件测试（Playwright Component Testing）** — 当组件测试需要真实浏览器引擎时使用（动画、布局、复杂事件）。
- **Cypress 组件测试（Cypress Component Testing）** — 另一种真实浏览器组件运行器。

每个项目选择一个组件测试运行器 — 不要在同一仓库中混用 RTL 和 Playwright CT。

## 核心原则（Core Principle）

测试用户所见和所做，而非实现细节。

- 优先使用无障碍角色（accessible role）查询，其次是标签，再其次是文本 — 仅在其他方式都不适用时才回退到 `data-testid`
- 绝不断言内部状态、传递给子组件的 props 或调用了哪些 hooks
- 重构时不破坏测试 = 测试在测试行为；这就是目标

## 查询优先级（Query Priority）

RTL 提供了三种查询族。按以下优先级自上而下使用：

1. **对所有人可访问**
   - `getByRole(role, { name })` — 首选
   - `getByLabelText` — 用于表单输入
   - `getByPlaceholderText` — 当没有 label 时使用（并添加一个 label）
   - `getByText` — 用于非交互文本
   - `getByDisplayValue` — 用于有当前值的表单字段

2. **语义查询**
   - `getByAltText` — 用于图片
   - `getByTitle` — 最后手段，无障碍价值较低

3. **测试 ID**
   - `getByTestId("some-id")` — 仅作为逃生舱，当以上所有方式都不适用时使用

`getBy*` 在无匹配时抛出异常。`queryBy*` 返回 null（用于断言不存在）。`findBy*` 返回 Promise（用于异步场景）。

## 用户交互（User Interaction）

优先使用 `userEvent` 而非 `fireEvent`。`userEvent` 模拟真实的浏览器事件序列（focus、keydown、beforeinput、input、keyup）— `fireEvent` 仅分发一个合成事件。

```tsx
import userEvent from "@testing-library/user-event";

test("提交表单", async () => {
  const user = userEvent.setup();
  render(<UserForm onSubmit={handleSubmit} />);

  await user.type(screen.getByLabelText("Email"), "user@example.com");
  await user.click(screen.getByRole("button", { name: /save/i }));

  expect(handleSubmit).toHaveBeenCalledWith({ email: "user@example.com" });
});
```

- 始终 `await` `userEvent` 调用 — 它们是异步的
- 在每个测试顶部调用一次 `userEvent.setup()`，然后复用返回的 `user` 对象

## 异步断言（Async Assertions）

```tsx
// 错误：对异步渲染的内容使用同步查询
expect(screen.getByText("Loaded")).toBeInTheDocument();   // 抛出异常 — 尚未在 DOM 中

// 正确：使用 findBy*（返回 Promise，会重试）
expect(await screen.findByText("Loaded")).toBeInTheDocument();

// 正确：对非元素断言使用 waitFor
await waitFor(() => expect(saveSpy).toHaveBeenCalled());
```

- `findBy*` 用于异步元素出现
- `waitFor` 用于对副作用或其他匹配器的异步期望
- 绝不使用 `setTimeout` + 断言 — 不稳定

## 使用 MSW 进行网络模拟（Network Mocking with MSW）

对于任何涉及网络边界的测试，使用 Mock Service Worker。MSW 在网络层运行，因此组件、hooks 和 fetch 库的行为都与生产环境一致。

```tsx
// 测试设置
import { setupServer } from "msw/node";
import { http, HttpResponse } from "msw";

const server = setupServer(
  http.get("/api/users/:id", ({ params }) =>
    HttpResponse.json({ id: params.id, name: "Alice" }),
  ),
);

beforeAll(() => server.listen());
afterEach(() => server.resetHandlers());
afterAll(() => server.close());
```

单个测试覆盖：

```tsx
test("在 500 错误时渲染错误信息", async () => {
  server.use(http.get("/api/users/:id", () => new HttpResponse(null, { status: 500 })));
  render(<UserPage id="1" />);
  expect(await screen.findByText(/something went wrong/i)).toBeInTheDocument();
});
```

## 避免对组件使用快照测试（Avoid Snapshot Tests for Components）

渲染输出的快照脆弱、难以审查，且审阅者往往不经细看就通过。仅在以下场景使用：

- 纯数据序列化（例如，产生稳定字符串的转换器）
- 捕获非视觉输出中的意外回归

对于组件视觉回归，使用 Playwright / Cypress / Percy 截图 — 实际的视觉差异，而非 DOM 差异。

## 测试设置辅助工具（Test Setup Helpers）

一次性包装 provider：

```tsx
function renderWithProviders(ui: React.ReactElement) {
  return render(
    <QueryClientProvider client={new QueryClient()}>
      <ThemeProvider theme={lightTheme}>
        <Router>{ui}</Router>
      </ThemeProvider>
    </QueryClientProvider>,
  );
}
```

从 `test-utils.tsx` 导出并在各处使用。

## 自定义 Hook 测试（Custom Hook Testing）

使用 RTL 的 `renderHook`：

```tsx
import { renderHook, act } from "@testing-library/react";

test("useCounter 递增", () => {
  const { result } = renderHook(() => useCounter());
  act(() => result.current.increment());
  expect(result.current.count).toBe(1);
});
```

- 始终将状态变更调用包裹在 `act` 中
- 始终通过公开的 hook API 测试，而非内部实现

## 可访问性断言（Accessibility Assertions）

```tsx
import { axe } from "vitest-axe";   // 或 jest-axe

test("UserCard 没有可访问性违规", async () => {
  const { container } = render(<UserCard user={mockUser} />);
  expect(await axe(container)).toHaveNoViolations();
});
```

在组件测试中运行 axe 断言 — 可捕获缺失的标签、ARIA 误用、颜色对比度问题（有限）。

## 何时使用 Playwright / Cypress（When to Reach for Playwright / Cypress）

基于 RTL + JSDOM 的组件测试无法：

- 测试真实布局（flexbox、grid、视口相关渲染）
- 测试滚动、拖放、从剪贴板粘贴
- 测试浏览器原生动画、CSS 过渡
- 测试跨框架交互（iframe、弹窗）

对于这些情况，使用 Playwright 组件测试或端到端的 Playwright/Cypress 运行。参见 [e2e-testing skill（e2e 测试技能）](../../skills/e2e-testing/SKILL.md)。

## 覆盖率目标（Coverage Targets）

| 层次 | 目标 |
|---|---|
| 纯工具函数 | ≥90% |
| 自定义 hooks | ≥85% |
| 组件（展示型） | ≥80% — 衡量行为，而非代码行数 |
| 容器型组件 | ≥70% — 主流程 + 错误状态 |
| 页面（E2E 单独覆盖） | 每条路由至少冒烟测试 |

## 反模式（Anti-Patterns）

- 断言 `container.querySelector` — 绕过了可访问性查询
- 断言渲染次数 — 实现细节
- 模拟 React hooks（`jest.mock("react", ...)`）— 改为重构组件
- 默认模拟子组件 — 测试集成而非独立测试父组件
- 忽略手动的 `act()` 警告 — 它们表明存在真正的 bug

## 技能参考（Skill Reference）

参见 `skills/react-testing/SKILL.md` 了解端到端测试示例、MSW 模式和可访问性测试脚手架。
