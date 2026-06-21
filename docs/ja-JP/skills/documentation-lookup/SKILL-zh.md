---
name: documentation-lookup
description: 通过 Context7 MCP 使用最新库和框架文档，替代训练数据。在用户提出搭建问题、API 参考、代码示例或提及框架（如 React、Next.js、Prisma）时激活。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# 文档查找 (Documentation Lookup / Context7)

当用户询问库、框架或 API 时，不依赖于训练数据，而是通过 Context7 MCP（工具 `resolve-library-id` 和 `query-docs`）获取最新文档。

## 核心概念

- **Context7**：一个提供实时文档的 MCP 服务器（MCP Server）；用于替代库和 API 的训练数据。
- **resolve-library-id**：根据库名和查询返回 Context7 兼容的库 ID（例如 `/vercel/next.js`）。
- **query-docs**：根据指定的库 ID 和问题获取文档及代码片段。必须先调用 resolve-library-id 获取有效的库 ID。

## 使用时机

在以下情况下激活此 skill：

- 用户提出搭建或配置问题（例如："如何配置 Next.js 中间件？"）
- 用户请求依赖于库的代码（"写一个 Prisma 查询..."）
- 用户需要 API 或参考信息（"Supabase 有哪些身份验证方法？"）
- 用户提到了特定框架或库（React、Vue、Svelte、Express、Tailwind、Prisma、Supabase 等）

当请求内容依赖于库、框架或 API 的准确且最新的行为时，始终使用此 skill。Context7 MCP 适用于所有配置了该服务的工具链（例如 Claude Code、Cursor、Codex）。

## 工作原理

### 步骤 1：解析库 ID

调用 **resolve-library-id** MCP 工具，传入以下参数：

- **libraryName**：从用户问题中提取的库或产品名称（例如 `Next.js`、`Prisma`、`Supabase`）。
- **query**：用户的完整问题，用于改善结果的相关性排名。

在调用查询文档之前，必须先获取 Context7 兼容的库 ID（格式为 `/org/project` 或 `/org/project/version`）。在没有从此步骤获得有效库 ID 的情况下，不得调用 query-docs。

### 步骤 2：选择最佳匹配

从解析结果中，按照以下标准选择一个结果：

- **名称匹配**：优先选择与用户所问内容精确或最接近的匹配。
- **基准评分 (Benchmark Score)**：分数越高表示文档质量越好（100 分为最高）。
- **来源声誉**：尽可能选择声誉等级为 High（高）或 Medium（中）的来源。
- **版本**：如果用户指定了版本（例如 "React 19"、"Next.js 15"），优先选择带版本号的库 ID（例如 `/org/project/v1.2.0`）。

### 步骤 3：获取文档

调用 **query-docs** MCP 工具，传入以下参数：

- **libraryId**：从步骤 2 中选择的 Context7 库 ID（例如 `/vercel/next.js`）。
- **query**：用户的特定问题或任务。请尽量具体，以便获取相关代码片段。

限制：每个问题调用 query-docs（或 resolve-library-id）不得超过 3 次。如果在 3 次调用后答案仍不明确，应如实说明不确定性，使用最佳已有信息而非进行猜测。

### 步骤 4：使用文档

- 使用获取到的最新信息回答用户的问题。
- 如有帮助，可包含文档中的相关代码示例。
- 在必要时注明库或版本号（例如："在 Next.js 15 中..."）。

## 示例

### 示例：Next.js 中间件

1. 调用 **resolve-library-id**，参数为 `libraryName: "Next.js"`、`query: "如何配置 Next.js 中间件？"`
2. 从结果中，根据名称和基准评分选择最佳匹配（例如 `/vercel/next.js`）。
3. 调用 **query-docs**，参数为 `libraryId: "/vercel/next.js"`、`query: "如何配置 Next.js 中间件？"`
4. 使用返回的片段和文本作答，并在相关时包含文档中的最小 `middleware.ts` 示例。

### 示例：Prisma 查询

1. 调用 **resolve-library-id**，参数为 `libraryName: "Prisma"`、`query: "如何查询关联关系？"`
2. 选择官方 Prisma 库 ID（例如 `/prisma/prisma`）。
3. 使用该 `libraryId` 和查询调用 **query-docs**。
4. 返回 Prisma Client 模式（如 `include` 或 `select`）以及文档中的简短代码片段。
