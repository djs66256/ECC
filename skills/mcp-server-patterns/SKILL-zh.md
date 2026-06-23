---
name: mcp-server-patterns
description: "使用 Node/TypeScript SDK 构建 MCP（模型上下文协议）服务器 —— 工具、资源、提示词、Zod（模式验证库）验证、stdio 与流式 HTTP。查阅 Context7 或官方 MCP 文档以获取最新 API。"
translated_from: "community"
translated_at: "2026-06-22"
metadata:
  origin: ECC
---

# MCP 服务器模式

模型上下文协议（MCP）允许 AI 助手调用您服务器上的工具、读取资源和使用提示词。在构建或维护 MCP 服务器时使用本技能。SDK（软件开发工具包）API 会不断演进；请查阅 Context7（查询文档 "MCP"）或官方 MCP 文档以获取当前方法名称和签名。

关于能力应如何分配为规则、技能、MCP 或普通 CLI/API 工作流的更广泛路由决策，请参阅 [docs/capability-surface-selection.md](../../docs/capability-surface-selection.md)。

## 何时使用

在以下场景使用：实现新的 MCP 服务器、添加工具或资源、选择 stdio 与 HTTP、升级 SDK、或调试 MCP 注册与传输问题。

## 工作原理

### 核心概念

- **工具（Tools）**：模型可以调用的操作（例如搜索、运行命令）。根据 SDK 版本使用 `registerTool()` 或 `tool()` 进行注册。
- **资源（Resources）**：模型可以获取的只读数据（例如文件内容、API 响应）。使用 `registerResource()` 或 `resource()` 进行注册。处理函数通常接收一个 `uri` 参数。
- **提示词（Prompts）**：可重用的参数化提示词模板，客户端可以将其展示给用户（例如在 Claude Desktop 中）。使用 `registerPrompt()` 或等效方法进行注册。
- **传输层（Transport）**：本地客户端（例如 Claude Desktop）使用 stdio；远程客户端（Cursor、云端）推荐使用流式 HTTP。传统 HTTP/SSE 仅用于向后兼容。

Node/TypeScript SDK 可能提供 `tool()` / `resource()` 或 `registerTool()` / `registerResource()` 接口；官方 SDK 随时间有所变化。请始终对照当前的 [MCP 文档](https://modelcontextprotocol.io) 或 Context7 进行验证。

### 使用 stdio 连接

对于本地客户端，创建 stdio 传输层并将其传递给服务器的 connect 方法。具体 API 因 SDK 版本而异（例如构造函数 vs 工厂方法）。请查阅官方 MCP 文档或通过 Context7 查询 "MCP stdio server" 以获取当前模式。

保持服务器逻辑（工具 + 资源）独立于传输层，以便在入口点中接入 stdio 或 HTTP。

### 远程连接（流式 HTTP）

对于 Cursor、云端或其他远程客户端，使用**流式 HTTP**（根据当前规范，单个 MCP HTTP 端点）。仅在需要向后兼容时才支持传统 HTTP/SSE。

## 示例

### 安装与服务器设置

```bash
npm install @modelcontextprotocol/sdk zod
```

```typescript
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { z } from "zod";

const server = new McpServer({ name: "my-server", version: "1.0.0" });
```

根据您的 SDK 版本提供的 API 注册工具和资源：某些版本使用 `server.tool(name, description, schema, handler)`（位置参数），其他版本使用 `server.tool({ name, description, inputSchema }, handler)` 或 `registerTool()`。资源同理 —— 在 API 提供时于处理函数中包含 `uri`。请查阅官方 MCP 文档或 Context7 以获取当前 `@modelcontextprotocol/sdk` 的签名，避免复制粘贴错误。

使用 **Zod（模式验证库）**（或 SDK 偏好的模式格式）进行输入验证。

## 最佳实践

- **模式优先**：为每个工具定义输入模式；记录参数和返回格式。
- **错误处理**：返回模型可解释的结构化错误或消息；避免原始堆栈跟踪。
- **幂等性**：尽可能使用幂等工具，以确保重试安全。
- **速率与成本**：对于调用外部 API 的工具，考虑速率限制和成本；在工具描述中进行说明。
- **版本管理**：在 package.json 中固定 SDK 版本；升级时查阅发布说明。

## 官方 SDK 与文档

- **JavaScript/TypeScript**：`@modelcontextprotocol/sdk`（npm）。使用库名 "MCP" 的 Context7 查询当前注册和传输模式。
- **Go**：GitHub 上的官方 Go SDK（`modelcontextprotocol/go-sdk`）。
- **C#**：适用于 .NET 的官方 C# SDK。
