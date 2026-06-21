---
name: react-testing
description: 使用 React Testing Library、Vitest/Jest、MSW 进行网络模拟、axe 进行无障碍断言的 React 组件测试，以及组件测试与 Playwright/Cypress 端到端测试之间的决策边界。在编写或修复 React 组件、钩子或页面的测试时使用。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# React 测试 (React Testing)

面向行为的组件测试、自定义钩子测试、无障碍断言和网络级模拟的综合 React 测试模式。

## 何时启用 (When to Activate)

- 为 React 组件、自定义钩子或页面编写测试
- 为遗留的未测试组件添加测试覆盖
- 从 Enzyme 或 class 组件时代的模式迁移到 React Testing Library
- 为新 React 项目搭建 Vitest 或 Jest
- 在测试中模拟 HTTP 请求
- 断言无障碍违规
- 决定哪些测试属于 RTL、Playwright 组件测试或完整 E2E

## 核心原则 (Core Principle)

测试用户能看到和能操作的内容，而非实现细节。

一个测试应该：

- 使用与生产环境相同的 Provider 渲染组件
- 通过可访问的查询方式（role、label）和 `userEvent` 与其交互
- 断言可见的输出和可观察的副作用（回调被触发、请求已发送）

一个测试不应该：

- 检查组件的 state、传递给子组件的 props 或哪些钩子被调用
- 模拟 React 本身或框架钩子
- 断言渲染次数或超出用户影响的 DOM 结构

## 库的选择 (Library Choice)

| 运行器 | 何时使用 | 备注 |
|---|---|---|
| **Vitest** | Vite、Remix、现代项目 | 更快，原生 ESM，兼容 Jest API |
| **Jest** | Next.js、CRA、已有仓库 | 许多 React 项目的默认选择 |
| **Playwright 组件测试** | 需要真实浏览器引擎 | 当 JSDOM 缺少所需功能时使用 |
| **Cypress 组件测试** | 真实浏览器，已在使用 Cypress | Playwright CT 的替代方案 |

选择其一。除非有清晰的领域分离，否则不要在同一个仓库中同时运行 RTL + Vitest 和 Playwright CT。

## 查询优先级 (Query Priority)

React Testing Library 提供三种层级的查询方式——按从上到下的优先级使用：

1. **所有人可访问**：`getByRole`、`getByLabelText`、`getByPlaceholderText`、`getByText`、`getByDisplayValue`
2. **语义化**：`getByAltText`、`getByTitle`
3. **测试 ID（逃生口）**：`getByTestId`

```tsx
// 最佳
screen.getByRole("button", { name: /save/i });

// 输入框可接受
screen.getByLabelText("Email");

// 最后手段
screen.getByTestId("save-btn");
```

变体：

- `getBy*` — 无匹配时抛出异常
- `queryBy*` — 返回 `null`（用于"断言不存在"）
- `findBy*` — 异步，返回 Promise（用于异步工作后出现的元素）

## 使用 `userEvent` 进行用户交互 (User Interaction with `userEvent`)

```tsx
import userEvent from "@testing-library/user-event";

test("submits the form", async () => {
  const user = userEvent.setup();
  const onSubmit = vi.fn();
  render(<UserForm onSubmit={onSubmit} />);

  await user.type(screen.getByLabelText("Email"), "user@example.com");
  await user.click(screen.getByRole("button", { name: /save/i }));

  expect(onSubmit).toHaveBeenCalledWith({ email: "user@example.com" });
});
```

- 始终 `await` userEvent 调用
- 每次测试调用一次 `userEvent.setup()`，复用一个 `user` 实例
- `userEvent` 模拟真实的浏览器操作序列；`fireEvent` 仅派发单个合成事件——优先使用 `userEvent`

## 异步模式 (Async Patterns)

```tsx
// 异步工作后出现的元素
expect(await screen.findByText("Loaded")).toBeInTheDocument();

// 副作用断言
await waitFor(() => expect(saveSpy).toHaveBeenCalled());

// 应该消失的元素
await waitForElementToBeRemoved(() => screen.queryByText("Loading"));
```

永远不要使用 `setTimeout` + 断言——会导致不稳定。请使用上述匹配器。

## 使用 MSW 进行网络模拟 (Network Mocking with MSW)

Mock Service Worker (MSW) 在网络层进行模拟。组件、钩子和 fetch 库的行为与生产环境完全一致。

### 初始化设置 (Setup)

```ts
// test/setup.ts
import { setupServer } from "msw/node";
import { http, HttpResponse } from "msw";

export const handlers = [
  http.get("/api/users/:id", ({ params }) =>
    HttpResponse.json({ id: params.id, name: "Alice" }),
  ),
  http.post("/api/users", async ({ request }) => {
    const body = await request.json();
    return HttpResponse.json({ id: "new-id", ...body }, { status: 201 });
  }),
];

export const server = setupServer(...handlers);

beforeAll(() => server.listen({ onUnhandledRequest: "error" }));
afterEach(() => server.resetHandlers());
afterAll(() => server.close());
```

将 `onUnhandledRequest` 配置为 `"error"`，这样任何未模拟的请求都会在测试中明确失败——静默通过比红色错误更糟糕。

### 每个测试单独覆盖 (Per-test override)

```tsx
test("renders error on 500", async () => {
  server.use(
    http.get("/api/users/:id", () => new HttpResponse(null, { status: 500 })),
  );
  render(<UserPage id="1" />);
  expect(await screen.findByText(/something went wrong/i)).toBeInTheDocument();
});
```

## Provider 封装 (Provider Wrapping)

在 `test-utils.tsx` 中一次性封装所有 Provider：

```tsx
// test-utils.tsx
import { render, RenderOptions } from "@testing-library/react";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";

export function renderWithProviders(
  ui: React.ReactElement,
  options?: RenderOptions,
) {
  const queryClient = new QueryClient({
    defaultOptions: { queries: { retry: false } },
  });

  return render(
    <QueryClientProvider client={queryClient}>
      <ThemeProvider theme={lightTheme}>
        <MemoryRouter>{ui}</MemoryRouter>
      </ThemeProvider>
    </QueryClientProvider>,
    options,
  );
}

export * from "@testing-library/react";
```

然后在每个测试文件中使用 `import { renderWithProviders, screen } from "test-utils"`。

## 自定义钩子测试 (Custom Hook Testing)

```tsx
import { renderHook, act } from "@testing-library/react";

test("useCounter increments and decrements", () => {
  const { result } = renderHook(() => useCounter(0));

  expect(result.current.count).toBe(0);

  act(() => result.current.increment());
  expect(result.current.count).toBe(1);

  act(() => result.current.decrement());
  expect(result.current.count).toBe(0);
});

test("useCounter accepts initial value", () => {
  const { result } = renderHook(() => useCounter(10));
  expect(result.current.count).toBe(10);
});

test("useUser fetches user data", async () => {
  // 在测试外部一次性实例化 QueryClient，使其在重渲染时保持存活。
  // 如果在 wrapper 闭包内创建，每次渲染都会重置缓存状态，导致测试不稳定。
  const queryClient = new QueryClient({
    defaultOptions: { queries: { retry: false } },
  });
  const wrapper = ({ children }: { children: React.ReactNode }) => (
    <QueryClientProvider client={queryClient}>{children}</QueryClientProvider>
  );

  const { result } = renderHook(() => useUser("1"), { wrapper });

  await waitFor(() => expect(result.current.isSuccess).toBe(true));
  expect(result.current.data).toEqual({ id: "1", name: "Alice" });
});
```

- 将修改状态的调用包裹在 `act` 中
- 仅通过钩子的公开 API 进行测试
- 对于使用上下文的钩子，传入 `wrapper`

## 无障碍断言 (Accessibility Assertions)

```tsx
import { axe, toHaveNoViolations } from "jest-axe"; // or vitest-axe
expect.extend(toHaveNoViolations);

test("UserCard has no a11y violations", async () => {
  const { container } = render(<UserCard user={mockUser} />);
  expect(await axe(container)).toHaveNoViolations();
});
```

在每个交互式组件的组件测试中运行 axe。可捕获：

- 表单输入缺少标签
- 无效的 ARIA 使用
- 颜色对比度差（有限制——JSDOM 没有真正的 CSS 引擎，因此仅适用于内联样式；视觉对比度应放在 Playwright 中）
- 图片缺少替代文本
- 标题顺序违规

交叉链接：[skills/accessibility/SKILL.md](../accessibility/SKILL.md) 获取更全面的无障碍测试手册。

## 何时不使用快照测试 (When NOT to Use Snapshot Tests)

渲染输出的快照：

- 每次样式变更都会失败
- 在审查时容易被草草批准
- 测试的是实现细节（DOM 结构），而非行为

可接受的快照使用场景：

- 纯数据序列化函数（`formatInvoice(invoice)` -> 稳定的字符串）
- 生成的配置文件（例如 webpack 配置输出）

对于组件的视觉回归，使用 Playwright/Cypress 截图或 Percy/Chromatic——真正的视觉差异对比，而非 DOM 字符串。

## 何时使用 Playwright / Cypress (When to Reach for Playwright / Cypress)

JSDOM（Vitest/Jest 使用）无法做到：

- 渲染真实的布局（flexbox、grid、视口查询）
- 运行原生浏览器动画、CSS 过渡
- 测试滚动行为、拖放、从剪贴板粘贴
- 处理 iframe、弹窗、下载、跨域流程
- 在有完整 DevTools 支持的受控环境中运行真实网络

对于以上任何情况，请使用 Playwright 组件测试（在真实浏览器中的组件测试）或完整的 E2E 测试。参见 [e2e-testing skill](../e2e-testing/SKILL.md)。

决策边界：

- 钩子、表现型组件、带有逻辑的表单 -> RTL
- 布局重要或使用了 JSDOM 中没有的浏览器 API 的组件 -> Playwright CT
- 跨多个页面的完整用户流程 -> Playwright/Cypress E2E

## 覆盖目标 (Coverage Targets)

| 层级 | 目标 |
|---|---|
| 纯工具函数 | >=90% |
| 自定义钩子 | >=85% |
| 表现型组件 | >=80% — 按行为，而非行数 |
| 容器型组件 | >=70% — 主流程 + 错误状态 |
| 页面 | E2E 单独覆盖；至少基础冒烟测试 |

通过 `vitest.config.ts` / `jest.config.js` 配置：

```ts
// vitest.config.ts
test: {
  coverage: {
    provider: "v8",
    reporter: ["text", "html", "lcov"],
    thresholds: {
      lines: 80,
      functions: 80,
      branches: 70,
      statements: 80,
    },
  },
}
```

## 反模式 (Anti-Patterns)

- `container.querySelector("...")` — 绕过了无障碍查询，让测试在真实用户无法操作时仍然通过
- 对渲染次数进行断言 — 属于实现细节
- `jest.mock("react", ...)` — 永远不要模拟 React。应重构组件
- 默认模拟子组件 — 测试的是集成，而非隔离。仅在子组件有重型副作用时才进行模拟
- 忽略 `act()` 警告 — 它们标志着真正的 bug（卸载后状态更新、缺少异步包裹）
- 跨测试共享可变状态 — 当测试顺序变化时会导致不稳定
- 移除了 `it.skip()` 后能通过的测试 — 你的测试实际上并没有断言你认为的内容

## TDD 工作流 (TDD Workflow)

```
RED     -> 为下一个需求编写失败的测试
GREEN   -> 编写最简组件代码使其通过
REFACTOR -> 改进组件，测试保持绿色
REPEAT  -> 下一个需求
```

对于新组件：

1. 定义组件的 prop 类型和签名
2. 为最简单的情况编写第一个测试
3. 验证它因正确的原因失败
4. 实现刚足以通过的代码
5. 添加下一个测试用例
6. 当第三个相似测试揭示出模式时进行重构

## 测试命令 (Test Commands)

```bash
# Vitest
vitest                            # 监视模式
vitest run                        # 单次运行
vitest run --coverage             # 带覆盖率
vitest run path/to/file.test.tsx  # 单个文件

# Jest
jest --watch
jest --coverage
jest path/to/file.test.tsx

# CI 模式
CI=true vitest run --coverage
```

## 相关资源 (Related)

- 规则：[rules/react/testing.md](../../rules/react/testing.md)
- 技能：[react-patterns](../react-patterns/SKILL.md)、[accessibility](../accessibility/SKILL.md)、[e2e-testing](../e2e-testing/SKILL.md)、[tdd-workflow](../tdd-workflow/SKILL.md)
- Agent：`react-reviewer`（在代码审查中检查测试质量）、`tdd-guide`（强制执行 TDD 流程）
- 命令：`/react-test`、`/react-review`

## 示例 (Examples)

### 使用 MSW 和 userEvent 进行表单提交 (Form submission with MSW and userEvent)

```tsx
test("submits user form and shows success", async () => {
  server.use(
    http.post("/api/users", () =>
      HttpResponse.json({ id: "1", name: "Alice" }, { status: 201 }),
    ),
  );

  const user = userEvent.setup();
  renderWithProviders(<UserForm />);

  await user.type(screen.getByLabelText("Name"), "Alice");
  await user.type(screen.getByLabelText("Email"), "alice@example.com");
  await user.click(screen.getByRole("button", { name: /save/i }));

  expect(await screen.findByText(/saved successfully/i)).toBeInTheDocument();
});
```

### 测试错误边界 (Testing an error boundary)

```tsx
function Broken() {
  throw new Error("boom");
}

test("error boundary renders fallback", () => {
  // 抑制 React 对预期抛出的 console.error 输出，然后恢复，
  // 以防止 spy 泄漏到其他测试中并隐藏真正的错误。
  const errorSpy = vi.spyOn(console, "error").mockImplementation(() => {});
  try {
    render(
      <ErrorBoundary fallback={<div>Something went wrong</div>}>
        <Broken />
      </ErrorBoundary>,
    );

    expect(screen.getByText("Something went wrong")).toBeInTheDocument();
  } finally {
    errorSpy.mockRestore();
  }
});
```

### 测试 Suspense 边界 (Testing a Suspense boundary)

```tsx
test("shows loading then content", async () => {
  renderWithProviders(
    <Suspense fallback={<div>Loading...</div>}>
      <UserDetail id="1" />
    </Suspense>,
  );

  expect(screen.getByText("Loading...")).toBeInTheDocument();
  expect(await screen.findByText("Alice")).toBeInTheDocument();
});
```
