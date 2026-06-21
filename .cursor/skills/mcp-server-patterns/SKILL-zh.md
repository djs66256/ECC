---
name: mcp-server-patterns
description: 使用 Node/TypeScript SDK 构建 MCP 服务器——工具、资源、提示、Zod 验证、stdio 与 Streamable HTTP。查阅 Context7 或官方 MCP 文档以获取最新 API。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# MCP 服务器模式 (MCP Server Patterns)

模型上下文协议 (Model Context Protocol, MCP) 允许 AI 助手调用你服务器上的工具、读取资源和使用提示。在构建或维护 MCP 服务器时使用本技能。SDK API 会不断演进；请查阅 Context7（针对 "MCP" 查询文档）或官方 MCP 文档以获取当前的方法名和签名。

## 何时使用 (When to Use)

在以下场景使用：实现新的 MCP 服务器、添加工具或资源、选择 stdio 还是 HTTP、升级 SDK、或调试 MCP 注册和传输层问题。

## 工作原理 (How It Works)

### 核心概念 (Core concepts)

- **工具 (Tools)**：模型可以调用的操作（例如搜索、运行命令）。根据 SDK 版本使用 `registerTool()` 或 `tool()` 进行注册。
- **资源 (Resources)**：模型可以获取的只读数据（例如文件内容、API 响应）。使用 `registerResource()` 或 `resource()` 进行注册。处理程序通常会接收一个 `uri` 参数。
- **提示 (Prompts)**：客户端可以呈现的可重用、参数化的提示模板（例如在 Claude Desktop 中）。使用 `registerPrompt()` 或等效方法进行注册。
- **传输层 (Transport)**：对于本地客户端（如 Claude Desktop）使用 stdio；对于远程客户端（Cursor、云端）推荐使用 Streamable HTTP。传统的 HTTP/SSE 仅用于向后兼容。

Node/TypeScript SDK 可能提供 `tool()` / `resource()` 或 `registerTool()` / `registerResource()`；官方 SDK 随时间的推移已发生变化。请始终对照当前 [MCP 文档](https://modelcontextprotocol.io) 或 Context7 进行验证。

### 通过 stdio 连接 (Connecting with stdio)

对于本地客户端，创建一个 stdio 传输层并将其传递给服务器的 connect 方法。确切的 API 因 SDK 版本而异（例如构造函数与工厂模式）。请查阅官方 MCP 文档或查询 Context7 中的 "MCP stdio server" 以获取当前模式。

保持服务器逻辑（工具 + 资源）与传输层无关，这样你就可以在入口点灵活接入 stdio 或 HTTP。

### 远程连接（Streamable HTTP）(Remote (Streamable HTTP))

对于 Cursor、云端或其他远程客户端，使用 **Streamable HTTP**（根据当前规范使用单个 MCP HTTP 端点）。仅在需要向后兼容时支持传统的 HTTP/SSE。

## 示例 (Examples)

### 安装和服务器设置 (Install and server setup)

```bash
npm install @modelcontextprotocol/sdk zod
```

```typescript
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { z } from "zod";

const server = new McpServer({ name: "my-server", version: "1.0.0" });
```

根据你的 SDK 版本提供的 API 注册工具和资源：某些版本使用 `server.tool(name, description, schema, handler)`（位置参数），其他版本使用 `server.tool({ name, description, inputSchema }, handler)` 或 `registerTool()`。资源同理——当 API 提供 `uri` 时，在处理程序中包含它。请查阅官方 MCP 文档或 Context7 以获取当前 `@modelcontextprotocol/sdk` 的签名，以避免复制粘贴错误。

使用 **Zod**（或 SDK 偏好的模式格式）进行输入验证。

## 最佳实践 (Best Practices)

- **模式优先 (Schema first)**：为每个工具定义输入模式；记录参数和返回结构。
- **错误处理 (Errors)**：返回模型可以解释的结构化错误或消息；避免原始堆栈跟踪。
- **幂等性 (Idempotency)**：尽可能优先使用幂等工具，以确保重试安全。
- **速率与成本 (Rate and cost)**：对于调用外部 API 的工具，考虑速率限制和成本；在工具描述中进行说明。
- **版本管理 (Versioning)**：在 package.json 中锁定 SDK 版本；升级时查看发布说明。

## 官方 SDK 和文档 (Official SDKs and Docs)

- **JavaScript/TypeScript**：`@modelcontextprotocol/sdk`（npm）。使用 Context7 并以 "MCP" 作为库名查询当前的注册和传输模式。
- **Go**：GitHub 上的官方 Go SDK（`modelcontextprotocol/go-sdk`）。
- **C#**：适用于 .NET 的官方 C# SDK。
