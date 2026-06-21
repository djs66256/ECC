---
description: 全面的 React/JSX 代码审查，涵盖钩子正确性、渲染性能、服务端/客户端组件边界、可访问性和 React 特定安全问题。调用 react-reviewer agent（以及在 TSX/JSX 变更时同时调用 typescript-reviewer）。
translated_from: react-review.md
translated_at: 2026-06-21
---

# React 代码审查 (React Code Review)

该命令调用 **react-reviewer** agent 执行 React 特定的代码审查。对于涉及 `.tsx`/`.jsx` 文件的拉取请求，应同时运行 `react-reviewer` 和 `typescript-reviewer`——各自负责不同的审查领域。

## 本命令的功能 (What This Command Does)

1. **识别 React 变更**：通过 `git diff` 查找修改过的 `.tsx`/`.jsx` 文件（以及包含 React 代码的 `.ts`/`.js` 文件）
2. **运行 Lint**：使用 `eslint-plugin-react-hooks` 和 `eslint-plugin-jsx-a11y` 执行 `eslint`
3. **类型检查**：运行 `tsc --noEmit` 或项目的标准类型检查命令
4. **仅审查 React 相关领域**：钩子规则、RSC 边界、可访问性、渲染性能、React 特定安全问题
5. **生成报告**：按严重程度对问题进行分类（CRITICAL / HIGH / MEDIUM）

## 何时使用 (When to Use)

在以下情况使用 `/react-review`：

- PR 或提交涉及 `.tsx`/`.jsx` 文件
- 编写或修改 React 组件、自定义钩子或页面之后
- 合并 React 代码之前
- 审计 UI 组件的可访问性
- 审查新钩子的钩子规则（Rules of Hooks）和依赖项正确性
- 审计 Next.js App Router 的服务端/客户端组件边界

对于纯 `.ts`/`.js` 变更（不包含 React 导入），请使用 `/code-review`（通用）或直接调用 `typescript-reviewer`。

## 与 `/code-review` 和 TypeScript 审查的职责范围

| 工具 | 职责范围 |
|---|---|
| `react-reviewer`（本命令） | 钩子规则、JSX、RSC、可访问性、React 特定安全、渲染性能 |
| `typescript-reviewer` | 通用 TS/JS——`any` 滥用、异步正确性、Node 安全 |
| `security-reviewer` | 项目级安全审计 |
| `/code-review` | 通用未提交变更或 PR 审查 |

对于 TSX/JSX 的 PR，应同时调用 `react-reviewer` 和 `typescript-reviewer`。两者的发现结果在设计上互不重叠。

## 审查类别 (Review Categories)

### CRITICAL（必须修复）

- 使用 `dangerouslySetInnerHTML` 且输入未经净化
- `href`/`src` 包含未经验证的用户 URL（`javascript:`、`data:`）
- Server Action 未进行输入验证
- 客户端包中包含密钥（`NEXT_PUBLIC_*`、`VITE_*`、`REACT_APP_*`）
- 使用 `localStorage`/`sessionStorage` 存储会话令牌
- 条件性调用钩子（违反钩子规则 Rules of Hooks）
- 直接修改状态
- 在组件或自定义钩子外部调用钩子

### HIGH（应修复）

- `useEffect`/`useMemo`/`useCallback` 缺少依赖项（未经正当理由禁用 `exhaustive-deps`）
- 使用 Effect 推导状态
- Effect 缺少清理函数
- 处理函数/定时器中的陈旧闭包 (Stale Closures)
- 在客户端组件中导入仅限服务端的模块
- 通过 props 向客户端组件泄漏敏感数据
- Server Actions 缺少身份验证检查
- 可访问性违规（缺少标签、非语义化交互元素、ARIA 误用）
- 在动态列表中使用 `key={index}`
- 重复的状态、useEffect 链

### MEDIUM（建议考虑）

- 过度记忆化但未测量到实际性能提升
- 将内联新对象/函数作为 prop 传递给记忆化的子组件
- 仅在路由根节点使用 Suspense（无渐进式展示）
- 长列表未使用虚拟化
- 通过 `useContext` 传递高频变更的值
- 在非简单表单中自行实现验证逻辑
- prop 透传超过 3 层
- 组件超过 200 行
- 在新代码中使用类组件

## 运行的自动化检查 (Automated Checks Run)

```bash
# Lint（任何有意义的审查都需要）
npx eslint . --ext .tsx,.jsx,.ts,.js

# 类型检查（纯 JS 项目可干净跳过）
npm run typecheck --if-present
[ -f tsconfig.json ] && tsc --noEmit -p tsconfig.json

# 针对性 a11y 规则
npx eslint . --rule 'jsx-a11y/alt-text: error' \
              --rule 'jsx-a11y/anchor-is-valid: error' \
              --rule 'jsx-a11y/click-events-have-key-events: error'

# 供应链安全检查
npm audit
```

如果未配置 `eslint-plugin-react-hooks` 或 `eslint-plugin-jsx-a11y`，审查会将此缺口标记为 HIGH 级别的配置问题并继续执行。

## 使用示例 (Example Usage)

````text
User: /react-review

Agent:
# React 代码审查报告 (React Code Review Report)

## 审查的文件 (Files Reviewed)
- src/components/UserCard.tsx（已修改）
- src/hooks/useUser.ts（新增）

## Lint 结果 (Lint Results)
PASS: eslint 通过
PASS: 类型检查通过

## 发现的问题 (Issues Found)

[CRITICAL] 未净化的 dangerouslySetInnerHTML
文件: src/components/UserCard.tsx:42
问题: 用户控制的个人简介以原始 HTML 渲染。
原因: 用户输入中的存储型脚本标签可能导致 XSS。
修复: 使用 DOMPurify 净化或改为文本渲染：
```tsx
import DOMPurify from "isomorphic-dompurify";
<div dangerouslySetInnerHTML={{ __html: DOMPurify.sanitize(user.bio) }} />
```

[HIGH] Effect 缺少清理函数
文件: src/hooks/useUser.ts:18
问题: `fetch` 调用未使用 AbortController；可能导致在已卸载的组件上调用 setState。
修复: 添加 AbortController 和清理函数：
```ts
useEffect(() => {
  const ac = new AbortController();
  fetch(`/api/users/${id}`, { signal: ac.signal })
    .then(r => r.json())
    .then(setUser);
  return () => ac.abort();
}, [id]);
```

## 总结 (Summary)
- CRITICAL（严重）: 1
- HIGH（高）: 1
- MEDIUM（中）: 0

建议: FAIL: 阻止合并，直到 CRITICAL 问题修复
````

## 审批标准 (Approval Criteria)

| 状态 | 条件 |
|---|---|
| PASS: 批准 | 无 CRITICAL 或 HIGH 级别问题 |
| WARNING: 警告 | 仅存在 MEDIUM 级别问题（谨慎合并） |
| FAIL: 阻止 | 发现 CRITICAL 或 HIGH 级别问题 |

## 与其他命令的集成 (Integration with Other Commands)

- 如果构建出错，先运行 `/react-build`
- 运行 `/react-test` 确保组件测试通过
- 合并前运行 `/react-review`
- 对于同一 PR 中的非 React 相关问题，使用 `/code-review`

## 相关文档 (Related)

- Agent（代理）：`agents/react-reviewer.md`
- 配套 agent：`agents/typescript-reviewer.md`（在 TSX/JSX 的 PR 中一并运行）
- Skills（技能）：`skills/react-patterns/`、`skills/react-testing/`、`skills/accessibility/`
- Rules（规则）：`rules/react/`
