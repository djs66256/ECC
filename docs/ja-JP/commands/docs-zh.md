---
description: 使用 Context7 搜索库或主题的最新文档。
translated_from: docs.md
translated_at: 2026-06-21
---

# /docs

## 目的

搜索库、框架或 API 的最新文档，并返回包含相关代码片段的摘要回答。由于使用 Context7 MCP（resolve-library-id 和 query-docs），回答反映的是最新文档而非训练数据。

## 使用方法

```
/docs [library name] [question]
```

对于由多个单词组成的参数，请使用引号使其被解析为单个 token。示例：`/docs "Next.js" "How do I configure middleware?"`

如果省略了库名或问题，将提示用户输入：

1. 库名或产品名称（例如：Next.js、Prisma、Supabase）。
2. 具体的问题或任务（例如："如何配置中间件？"、"认证方法"）。

## 工作流程

1. **解析库 ID** — 使用 Context7 工具 `resolve-library-id`，传入库名和用户的问题，获取 Context7 兼容的库 ID（例如：`/vercel/next.js`）。
2. **查询文档** — 使用该库 ID 和用户的问题调用 `query-docs`。
3. **总结** — 返回简洁的回答，包含从获取的文档中提取的相关代码示例。提及库名（如适用，也包括版本）。

## 输出

用户将收到基于最新文档的简洁准确的回答以及有用的代码片段。如果 Context7 不可用，将说明这一情况，并基于训练数据进行回答，但会注明文档可能已过时。
