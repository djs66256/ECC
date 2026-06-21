---
name: documentation-lookup
description: 通过 Context7 MCP 使用最新的库和框架文档，而非依赖训练数据。适用于安装配置问题、API 参考、代码示例，或当用户提及某个框架（如 React、Next.js、Prisma）时激活。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# 文档查询 (Documentation Lookup / Context7)

当用户询问关于库、框架或 API 的问题时，通过 Context7 MCP（工具 `resolve-library-id` 和 `query-docs`）获取当前文档，而非依赖训练数据。

## 核心概念

- **Context7**：提供实时文档的 MCP 服务器；用于库和 API 时应优先于训练数据。
- **resolve-library-id**：根据库名称和查询返回 Context7 兼容的库 ID（例如 `/vercel/next.js`）。
- **query-docs**：根据给定的库 ID 和问题获取文档及代码片段。务必先调用 resolve-library-id 以获取有效的库 ID。

## 何时使用

当用户出现以下情况时激活：

- 提出安装或配置问题（例如"如何配置 Next.js 中间件？"）
- 请求依赖于某个库的代码（"写一条 Prisma 查询……"）
- 需要 API 或参考信息（"Supabase 有哪些认证方法？"）
- 提及特定的框架或库（React、Vue、Svelte、Express、Tailwind、Prisma、Supabase 等）

只要请求依赖于某个库、框架或 API 的准确、最新行为，都应使用本 skill。适用于已配置 Context7 MCP 的工具集（如 Claude Code、Cursor、Codex）。

## 工作原理

### 第一步：解析库 ID

调用 **resolve-library-id** MCP 工具，参数如下：

- **libraryName**：从用户问题中提取的库或产品名称（例如 `Next.js`、`Prisma`、`Supabase`）。
- **query**：用户的完整问题。这有助于提升结果的相关性排名。

在查询文档之前，必须先获取一个 Context7 兼容的库 ID（格式为 `/org/project` 或 `/org/project/version`）。未获取有效库 ID 之前，请勿调用 query-docs。

### 第二步：选择最佳匹配

从解析结果中选择一个结果，依据如下：

- **名称匹配**：优先选择与用户需求完全匹配或最接近的结果。
- **基准评分**：评分越高表示文档质量越好（100 分为最高）。
- **来源信誉**：优先选择信誉等级为高（High）或中（Medium）的来源。
- **版本**：如果用户指定了版本（例如"React 19"、"Next.js 15"），优先选择列出的特定版本库 ID（例如 `/org/project/v1.2.0`）。

### 第三步：获取文档

调用 **query-docs** MCP 工具，参数如下：

- **libraryId**：第二步选中的 Context7 库 ID（例如 `/vercel/next.js`）。
- **query**：用户的具体问题或任务。越具体越好，以便获取相关代码片段。

限制：每个问题调用 query-docs（或 resolve-library-id）不超过 3 次。如果 3 次调用后答案仍不清晰，请说明不确定性并使用已有的最佳信息，而非猜测。

### 第四步：使用文档

- 使用获取到的最新信息回答用户的问题。
- 在必要时包含文档中的相关代码示例。
- 在关键处标明库或版本（例如"在 Next.js 15 中……"）。

## 示例

### 示例：Next.js 中间件

1. 调用 **resolve-library-id**，参数为 `libraryName: "Next.js"`、`query: "How do I set up Next.js middleware?"`。
2. 从结果中根据名称和基准评分选择最佳匹配（例如 `/vercel/next.js`）。
3. 调用 **query-docs**，参数为 `libraryId: "/vercel/next.js"`、`query: "How do I set up Next.js middleware?"`。
4. 使用返回的代码片段和文本来回答；如相关，可包含文档中的最小化 `middleware.ts` 示例。

### 示例：Prisma 查询

1. 调用 **resolve-library-id**，参数为 `libraryName: "Prisma"`、`query: "How do I query with relations?"`。
2. 选择官方的 Prisma 库 ID（例如 `/prisma/prisma`）。
3. 使用该 `libraryId` 和查询内容调用 **query-docs**。
4. 返回 Prisma Client 模式（例如 `include` 或 `select`）及文档中的简短代码片段。

### 示例：Supabase 认证方法

1. 调用 **resolve-library-id**，参数为 `libraryName: "Supabase"`、`query: "What are the auth methods?"`。
2. 选择 Supabase 文档库 ID。
3. 调用 **query-docs**；总结认证方法并从获取到的文档中展示最小化示例。

## 最佳实践

- **具体明确**：尽可能使用用户的完整问题作为查询，以获得更好的相关性。
- **版本感知**：当用户提及版本时，优先使用解析步骤中获取的特定版本库 ID。
- **优先官方来源**：当存在多个匹配结果时，优先选择官方或主要包，而非社区分支。
- **勿泄露敏感数据**：从发送给 Context7 的任何查询中移除 API 密钥、密码、令牌及其他机密信息。在将用户问题传递给 resolve-library-id 或 query-docs 之前，假定其中可能包含机密内容。
