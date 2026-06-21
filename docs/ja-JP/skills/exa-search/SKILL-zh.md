---
name: exa-search
description: 通过 Exa MCP 进行网络、代码和企业研究的神经搜索。当用户需要网络搜索、代码示例、企业信息、人物搜索或使用 Exa 的神经搜索引擎进行 AI 驱动的深度研究时使用。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# Exa 搜索

> **快速变化的技能。** Exa MCP 的工具名称、参数和账户限制可能会发生变化。在依赖特定搜索模式、类别或实时爬取行为之前，请检查公开的工具列表和最新的 Exa 文档。

通过 Exa MCP 服务器对网络内容、代码、企业和人物进行神经搜索。

## 何时激活

- 当用户需要最新的网络信息或新闻时
- 搜索代码示例、API 文档或技术参考资料时
- 调研企业、竞争对手或市场参与者时
- 搜索特定领域的专家资料或人物时
- 进行开发任务的背景调查时
- 当用户说 "search for"、"look up"、"find"、"what's the latest on" 时

## MCP 要求

需要配置 Exa MCP 服务器。请将其添加到 `~/.claude.json` 中:

```json
"exa-web-search": {
  "command": "npx",
  "args": ["-y", "exa-mcp-server"],
  "env": { "EXA_API_KEY": "YOUR_EXA_API_KEY_HERE" }
}
```

API 密钥请在 [exa.ai](https://exa.ai) 获取。
本仓库当前的 Exa 配置记录了公开的工具有: `web_search_exa` 和 `get_code_context_exa`。
如果 Exa 服务器公开了额外的工具，请在依赖文档或提示之前确认准确的名称。

## 核心工具

### web_search_exa
用于获取最新信息、新闻或事实的通用网络搜索。

```
web_search_exa(query: "latest AI developments 2026", numResults: 5)
```

**参数:**

| 参数 | 类型 | 默认值 | 说明 |
|-------|------|---------|-------|
| `query` | string | 必需 | 搜索查询 |
| `numResults` | number | 8 | 结果数量 |
| `type` | string | `auto` | 搜索模式 |
| `livecrawl` | string | `fallback` | 根据需要优先实时爬取 |
| `category` | string | 无 | 可选聚焦，如 `company` 或 `research paper` |

### get_code_context_exa
从 GitHub、Stack Overflow、文档站点搜索代码示例和文档。

```
get_code_context_exa(query: "Python asyncio patterns", tokensNum: 3000)
```

**参数:**

| 参数 | 类型 | 默认值 | 说明 |
|-------|------|---------|-------|
| `query` | string | 必需 | 代码或 API 搜索查询 |
| `tokensNum` | number | 5000 | 内容的 token 数量（1000-50000） |

## 使用模式

### 快速搜索
```
web_search_exa(query: "Node.js 22 new features", numResults: 3)
```

### 代码调研
```
get_code_context_exa(query: "Rust error handling patterns Result type", tokensNum: 3000)
```

### 企业与人脉调研
```
web_search_exa(query: "Vercel funding valuation 2026", numResults: 3, category: "company")
web_search_exa(query: "site:linkedin.com/in AI safety researchers Anthropic", numResults: 5)
```

### 技术深度调研
```
web_search_exa(query: "WebAssembly component model status and adoption", numResults: 5)
get_code_context_exa(query: "WebAssembly component model examples", tokensNum: 4000)
```

## 提示

- 对于最新信息、企业搜索和广泛发现，使用 `web_search_exa`
- 使用 `site:`、引号短语、`intitle:` 等搜索运算符来缩小结果范围
- 对于精确的代码片段使用较低的 `tokensNum`（1000-2000），对于全面上下文使用较高的值（5000+）
- 当需要 API 用法或代码示例而非普通网页时，使用 `get_code_context_exa`

## 相关技能

- `deep-research` — 结合 firecrawl + exa 的完整调研工作流
- `market-research` — 包含决策框架的商业导向调研
