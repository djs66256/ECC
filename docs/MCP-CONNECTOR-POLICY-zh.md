---
translated_from: MCP-CONNECTOR-POLICY.md
translated_at: 2026-06-21
---

# MCP 连接器策略 (MCP Connector Policy)

ECC 默认仅提供一个 MCP 连接器。除此之外的所有功能，要么是包装 CLI 或 REST API 的 skill，要么是 `mcp-configs/mcp-servers.json` 中的可选条目。

## 规则

一个默认连接器只有在同时满足以下两个条件时才能获得其位置：

1. **通用性 (Universal)** — 它适用于编码 agent 的几乎所有用户，涵盖 ECC 目标的所有 harness。
2. **MCP 优于 skill 封装的 CLI/API** — 该任务确实需要 MCP 提供的特性：交互式会话状态、流式传输、认证握手或结构化浏览。无状态的请求/响应工作应交由 skill，而非 server。工具 schema 会加载到每个会话中；每个默认连接器都会占用每个用户的上下文窗口，无论他们是否使用。

默认集合保持在十个以下。实际上，在 2026 年，主流 harness 的默认设置为零到两个连接器，外加原生内置功能。

## 当前默认集合

| Server | 为何通过 |
|---|---|
| `chrome-devtools` | Google 官方的 DevTools MCP。交互式 CDP 会话 — 在有状态浏览器上进行实时调试、性能追踪、控制台和网络检查。这是 MCP 优于 CLI 的典型案例：其价值在于保持打开的会话，而非一次性命令。无需密钥。 |

## 被取代的六个连接器 (2026 年 6 月审计)

| 原默认连接器 | 裁决 | 替代方案 |
|---|---|---|
| `github` | 降级为 skill | 通过 `github-ops` skill 使用 `gh` CLI。`gh` 已包含在每种模型的训练数据中，通过一次性命令组合完成操作，令牌开销极低，并通过 `gh auth login` 一次完成认证。MCP 服务器的约 30 个工具 schema 使每个会话负担过重。 |
| `context7` | 降级为 skill | 针对 Context7 公共 REST API（`/api/v2/libs/search`、`/api/v2/context`）的 `documentation-lookup` skill。两次无状态调用加一个 bearer key — 无需会话状态，不值得启用一个 server。 |
| `exa` | 降级为 skill | 默认使用 harness 原生搜索（Claude Code WebSearch、Codex web_search、Cursor @Web）；`exa-search` skill 仍面向持有 API key 的用户保留。同时需要 API key，这不符合默认连接器的通用性要求。 |
| `memory` | 完全移除 | Harness 原生记忆功能（Claude Code auto-memory 目录、Cursor memories、AGENTS.md 约定），加上 ECC 的 instinct/持续学习系统。知识图谱服务器解决的是 2024 年的问题，如今 harness 已自行吸收该能力。 |
| `playwright` | 降级为 skill | Microsoft 自己的 `@playwright/cli` agent 接口 — 厂商自身已将 agent 工作流从 MCP 迁移出来，因为每步返回完整的无障碍树会消耗过多上下文。ECC 的 e2e skill 已能驱动 CLI。浏览器*调试*（即交互式场景）由 `chrome-devtools` 覆盖。 |
| `sequential-thinking` | 完全移除 | 每个现代 harness 都已具备原生扩展思考能力。该 server 未封装任何外部系统 — 只是一个披着连接器外衣的提示模式。 |

所有六个连接器仍可作为 `mcp-configs/mcp-servers.json` 中的可选条目供有需要的用户使用。

## 选择性禁用

`ECC_DISABLED_MCPS` 可在安装/同步时过滤 ECC 生成的 MCP 配置：

```bash
export ECC_DISABLED_MCPS="chrome-devtools"
```

## 添加连接器

提交 PR 时应明确论证规则的两个方面。"流行"不是论据；"该任务是有状态的且具有通用性"才是。
