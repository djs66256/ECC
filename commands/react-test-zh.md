---
description: 对 React 强制执行 TDD 工作流。先编写 React Testing Library 测试（行为驱动、无障碍优先），再实现组件。自动检测 Vitest 或 Jest 并验证覆盖率目标。
translated_from: react-test.md
translated_at: 2026-06-21
---

# React TDD 命令

本命令通过 React Testing Library 配合 Vitest 或 Jest（运行时自动检测），强制执行 React 的测试驱动开发。

## 功能说明

1. **定义组件签名**：搭建组件、属性类型和导出结构
2. **先编写行为测试**：使用 RTL role 优先查询、`userEvent`、MSW 模拟网络——RED（红）
3. **运行测试**：验证测试因正确原因而失败
4. **实现最小代码**：刚刚足够通过测试——GREEN（绿）
5. **重构**：在保持测试通过的前提下优化代码
6. **检查覆盖率**：达到 [rules/react/testing.md](../rules/react/testing.md) 中设定的目标

## 何时使用

在以下场景使用 `/react-test`：

- 实现新的 React 组件或自定义 Hook
- 为未经测试的组件增加测试覆盖
- 修复 Bug（先编写可复现问题的失败测试）
- 构建表单、状态机或无障碍关键的 UI
- 上手 RTL + Vitest/Jest 工作流

## TDD 循环

```
RED      -> 为下一个行为编写失败的测试
GREEN    -> 实现最小组件代码来通过测试
REFACTOR -> 优化组件，测试保持通过
REPEAT   -> 进入下一个行为
```

## 测试运行器检测

```bash
test -f vitest.config.ts -o -f vitest.config.js -o -f vite.config.ts   # Vitest
grep -l '"jest"' package.json                                          # Jest
```

新项目优先使用 Vitest（基于 Vite）；现有项目沿用 Jest。

## 示例会话

````text
用户: /react-test 我需要一个带防抖搜索的 SearchInput 组件

Agent:
# TDD 会话：SearchInput

## 第 1 步：定义签名

```tsx
// src/components/SearchInput.tsx
type Props = {
  onSearch: (query: string) => void;
  placeholder?: string;
  debounceMs?: number;
};

export function SearchInput({ onSearch, placeholder, debounceMs }: Props) {
  throw new Error("not implemented");
}
```

## 第 2 步：编写行为测试 (RED)

```tsx
// src/components/SearchInput.test.tsx
import { describe, expect, test, vi } from "vitest";
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { SearchInput } from "./SearchInput";

describe("SearchInput", () => {
  test("renders with placeholder", () => {
    render(<SearchInput onSearch={() => {}} placeholder="Search users" />);
    expect(screen.getByPlaceholderText("Search users")).toBeInTheDocument();
  });

  test("calls onSearch after typing", async () => {
    vi.useFakeTimers();
    const user = userEvent.setup({ advanceTimers: vi.advanceTimersByTime });
    const onSearch = vi.fn();
    render(<SearchInput onSearch={onSearch} debounceMs={300} />);

    await user.type(screen.getByRole("textbox"), "alice");

    expect(onSearch).not.toHaveBeenCalled();        // before debounce
    vi.advanceTimersByTime(300);
    expect(onSearch).toHaveBeenCalledWith("alice"); // after debounce

    vi.useRealTimers();
  });

  test("does not call onSearch when typing pauses then continues", async () => {
    vi.useFakeTimers();
    const user = userEvent.setup({ advanceTimers: vi.advanceTimersByTime });
    const onSearch = vi.fn();
    render(<SearchInput onSearch={onSearch} debounceMs={300} />);

    await user.type(screen.getByRole("textbox"), "ali");
    vi.advanceTimersByTime(200);                    // mid-debounce
    await user.type(screen.getByRole("textbox"), "ce");
    vi.advanceTimersByTime(300);

    expect(onSearch).toHaveBeenCalledTimes(1);
    expect(onSearch).toHaveBeenCalledWith("alice");

    vi.useRealTimers();
  });

  test("is keyboard reachable and accessible", () => {
    render(<SearchInput onSearch={() => {}} />);
    const input = screen.getByRole("textbox");
    input.focus();
    expect(input).toHaveFocus();
  });
});
```

## 第 3 步：运行测试 — 验证失败

```bash
$ vitest run src/components/SearchInput.test.tsx

× src/components/SearchInput.test.tsx (4 tests) ✘ Error: not implemented
```

✓ 测试按预期失败。

## 第 4 步：实现最小代码 (GREEN)

```tsx
import { useEffect, useState } from "react";

export function SearchInput({ onSearch, placeholder, debounceMs = 300 }: Props) {
  const [query, setQuery] = useState("");

  useEffect(() => {
    const id = setTimeout(() => onSearch(query), debounceMs);
    return () => clearTimeout(id);
  }, [query, onSearch, debounceMs]);

  return (
    <input
      type="text"
      value={query}
      placeholder={placeholder}
      onChange={(e) => setQuery(e.target.value)}
    />
  );
}
```

## 第 5 步：运行测试 — 验证通过

```bash
$ vitest run src/components/SearchInput.test.tsx

✓ src/components/SearchInput.test.tsx (4 tests) 47ms
```

## 第 6 步：覆盖率

```bash
$ vitest run --coverage src/components/SearchInput.test.tsx

% Stmts: 100  % Branch: 100  % Funcs: 100  % Lines: 100
```

## TDD 完成！
````

## 测试模式

### 测试行为，而非实现

使用 `getByRole`、`getByLabelText`、`getByText`。避免使用 `container.querySelector` 以及对组件状态进行断言。

### 每个测试使用 `userEvent.setup()`

```tsx
const user = userEvent.setup();
await user.click(screen.getByRole("button", { name: /save/i }));
```

### 使用 MSW 模拟网络请求

```tsx
beforeAll(() => server.listen({ onUnhandledRequest: "error" }));
afterEach(() => server.resetHandlers());
afterAll(() => server.close());

server.use(http.post("/api/users", () => HttpResponse.json({ id: "1" }, { status: 201 })));
```

### 自定义 Hook

```tsx
const { result } = renderHook(() => useCounter(0));
act(() => result.current.increment());
expect(result.current.count).toBe(1);
```

### 无障碍检测

```tsx
import { axe } from "vitest-axe";
expect(await axe(container)).toHaveNoViolations();
```

## 覆盖率目标

| 层级 | 目标 |
|---|---|
| 纯工具函数 | >=90% |
| 自定义 Hook | >=85% |
| 展示型组件 | >=80% |
| 容器型组件 | >=70% |
| 页面 | 由 E2E 测试单独覆盖 |

在 `vitest.config.ts` / `jest.config.js` 中配置以在 CI 中强制执行阈值。

## 应避免的反模式

- `container.querySelector(...)` — 绕过了无障碍查询
- 对渲染次数进行断言
- 模拟 `react` 本身（`jest.mock("react", ...)`）
- 默认模拟子组件（仅当子组件含有较重副作用时才模拟）
- 忽略 `act()` 警告——它们暗示着真实的 Bug
- 对渲染组件进行快照测试（脆弱且容易被盖章通过）——改用 Playwright/Cypress 视觉对比

## 测试命令

```bash
# Vitest
vitest                              # watch 模式
vitest run                          # 单次运行
vitest run --coverage               # 带覆盖率
vitest run path/to/file.test.tsx    # 单个文件

# Jest
jest --watch
jest --coverage
jest path/to/file.test.tsx

# CI 模式
CI=true vitest run --coverage
```

## 相关命令

- `/react-build` — 在运行测试前修复构建错误
- `/react-review` — 实现后进行审查
- `verification-loop` skill — 完整验证循环

## 相关资源

- Skills：`skills/react-testing/`、`skills/tdd-workflow/`、`skills/accessibility/`、`skills/e2e-testing/`
- Rules：`rules/react/testing.md`
- Agents：`react-reviewer`（审查测试质量）、`tdd-guide`（强制执行 TDD 流程）
