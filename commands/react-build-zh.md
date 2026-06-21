---
description: 增量式修复 React 构建失败（Vite、webpack、Next.js、CRA、Parcel、esbuild、Bun）—— JSX/TSX 编译错误、水合不匹配、服务端/客户端组件边界失败、缺少类型。调用 react-build-resolver agent 进行最小化的精准修复。
translated_from: react-build.md
translated_at: 2026-06-21
---

# React Build and Fix (React 构建与修复)

该命令调用 **react-build-resolver** agent，以最小化变更增量式修复 React 构建错误。

## 该命令的功能

1. **检测构建系统**：识别 Vite、webpack、Next.js、CRA、Parcel、esbuild 或 Bun
2. **运行构建**：执行项目的构建脚本
3. **解析错误**：按层级分组（TypeScript / 打包器配置 / 运行时 / 水合）
4. **增量修复**：每次修复一个错误，每次变更后重新运行构建
5. **报告摘要**：显示已修复的内容和剩余问题

## 何时使用

在以下情况下使用 `/react-build`：

- `npm run build`（或 pnpm/yarn/bun 等效命令）失败
- TypeScript 或 React 升级后出现 JSX/TSX 编译错误
- Next.js 运行时出现水合不匹配错误
- App Router 中出现服务端/客户端组件边界错误
- 安装或升级了 `react`、`react-dom`、`@types/react` 或打包器之后
- 涉及 React 的缺少类型或"模块未找到"错误

## 适用范围

该命令负责 **React 构建/打包器/运行时水合**失败。对于纯 TypeScript 类型错误且不涉及 React 的情况，请改用 `/build-fix`（通用构建修复）。

## 执行的诊断命令

```bash
# 项目构建脚本（首选）
npm run build --if-present
pnpm build 2>/dev/null
yarn build 2>/dev/null
bun run build 2>/dev/null

# 独立类型检查
npm run typecheck --if-present
tsc --noEmit -p tsconfig.json

# 打包器特定回退
next build                          # Next.js
vite build                          # Vite
react-scripts build                 # CRA
webpack --mode=production           # webpack
parcel build src/index.html         # Parcel
bun build ./src/index.tsx --outdir=dist
```

## 示例会话

````text
User: /react-build

Agent:
# React Build Resolution (React 构建解决方案)

## Build System Detected (检测到的构建系统)
Vite (vite.config.ts present, @vitejs/plugin-react in deps)

## Initial Diagnostics (初始诊断)

```bash
$ npm run build
> tsc -b && vite build

src/components/UserCard.tsx:1:8 - error TS6133: 'React' is declared but its value is never read.
src/components/Modal.tsx:12:15 - error TS7016: Could not find a declaration file for module 'react-portal'.
src/pages/Home.tsx:42:5 - error: 'useState' is not defined
```

找到错误：3 个

## Fix 1: Old JSX transform leftover (修复 1：旧的 JSX 转换残留)

文件：src/components/UserCard.tsx:1
原因：`tsconfig.json` 已使用 `"jsx": "react-jsx"`；显式的 `import React` 未被使用。

```tsx
// 已删除
- import React from 'react';
```

```bash
$ npm run build
# 剩余 2 个错误
```

## Fix 2: Missing types (修复 2：缺少类型)

文件：src/components/Modal.tsx
原因：`@types/react-portal` 未安装。

```bash
$ npm i -D @types/react-portal
added 1 package
```

```bash
$ npm run build
# 剩余 1 个错误
```

## Fix 3: Missing hook import (修复 3：缺少 Hook 导入)

文件：src/pages/Home.tsx
原因：`useState` 被引用但未导入。

```tsx
- import { useEffect } from "react";
+ import { useEffect, useState } from "react";
```

```bash
$ npm run build
# 构建成功！
```

## Final Verification (最终验证)

```bash
$ npm run build
✓ built in 2.34s

$ npm test
✓ 47 tests passed
```

## Summary (摘要)

| Metric (指标) | Count (数量) |
|--------|-------|
| Build errors fixed (构建错误已修复) | 3 |
| Files modified (已修改文件) | 2 |
| Dependencies added (已添加依赖) | 1 (@types/react-portal) |
| Remaining issues (剩余问题) | 0 |

Build Status: PASS: SUCCESS
````

## 常见错误修复

| 错误 | 典型修复 |
|---|---|
| `'React' is not defined` | 在 tsconfig 中设置 `"jsx": "react-jsx"`（React 17+） |
| 缺少 `@types/react` | `npm i -D @types/react @types/react-dom` |
| `Unexpected token '<'` | 添加 `@vitejs/plugin-react` / `babel-loader` |
| `You're importing a component that needs useState` (Next.js) | 添加 `"use client"` 或将 Hook 移至客户端组件子项 |
| `Module not found: Can't resolve 'fs'` (Next.js) | 移除 `fs` 导入或将逻辑移至服务端组件 / API 路由 |
| `Hydration failed because the initial UI does not match` | 将 `Date.now()`/`Math.random()`/`window.*` 移至 `useEffect` |
| `Invalid hook call` | 多个 React 副本 — 通过 `resolutions`/`overrides` 去重 |
| `Element type is invalid` | 默认导出与具名导出不匹配 |

## 修复策略

1. **先处理编译错误** — 代码必须能构建
2. **再处理水合错误** — 影响生产环境的正确性
3. **处理打包器配置** — 恢复插件/加载器的正确性
4. **每次修复一个** — 验证每次变更
5. **最小化变更** — 绝不无解释地使用 `// @ts-ignore`
6. **每次修复后重新运行** — 立即暴露新错误

## 停止条件

Agent 将在以下情况下停止并报告：

- 同一错误在 3 次尝试后仍然存在
- 修复引入的错误比解决的还多
- 需要超出构建解决范围之外的架构变更（例如重新设计 RSC 边界）
- 打包器版本不再支持已安装的 React 主版本

## 相关命令

- `/react-test` — 构建通过后运行测试
- `/react-review` — 构建成功后审查代码质量
- `/build-fix` — 通用构建修复（非 React）
- `verification-loop` skill — 完整验证循环

## 相关资源

- Agent：`agents/react-build-resolver.md`
- Skills：`skills/react-patterns/`、`skills/frontend-patterns/`
- Rules：`rules/react/coding-style.md`、`rules/react/patterns.md`
