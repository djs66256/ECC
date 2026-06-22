---
name: exa-search
description: 通过 Exa MCP 进行神经搜索（neural search），用于网络、代码和企业研究。当用户需要网络搜索、代码示例、企业情报、人员查找或使用 Exa 神经搜索引擎进行 AI 驱动的深度研究时使用。
metadata:
  origin: ECC
translated_from: exa-search/SKILL.md
translated_at: 2026-06-22
---

# Exa 搜索

> **易漂移技能（Drift-prone skill）。** Exa MCP 工具名称、参数和账户限制可能会发生变化。在依赖特定的搜索模式（search mode）、分类（category）或实时抓取行为（livecrawl behavior）之前，请确认暴露的工具接口和当前的 Exa 文档。

通过 Exa MCP 服务器对网络内容、代码、企业和人员进行神经搜索（neural search）。

## 何时激活（When to Activate）

- 用户需要当前的网络信息或新闻
- 搜索代码示例、API 文档或技术参考
- 研究企业、竞争对手或市场参与者
- 查找某个领域的专业人员档案或人员
- 为任何开发任务进行背景调研
- 用户说"搜索"、"查找"、"寻找"或"最新的...是什么"

## MCP 要求（MCP Requirement）

必须配置 Exa MCP 服务器。添加到 `~/.claude.json`：

```json
"exa-web-search": {
  "command": "npx",
  "args": ["-y", "exa-mcp-server"],
  "env": { "EXA_API_KEY": "YOUR_EXA_API_KEY_HERE" }
}
```

在 [exa.ai](https://exa.ai) 获取 API 密钥。
本仓库当前的 Exa 配置记录了此处暴露的工具接口：`web_search_exa` 和 `get_code_context_exa`。
如果你的 Exa 服务器暴露了额外的工具，在将其用于文档或提示之前，请验证它们的确切名称。

## 核心工具（Core Tools）

### web_search_exa
用于当前信息、新闻或事实的通用网络搜索。

```
web_search_exa(query: "latest AI developments 2026", numResults: 5)
```

**参数（Parameters）：**

| 参数 | 类型 | 默认值 | 说明 |
|-------|------|---------|-------|
| `query` | string | 必需 | 搜索查询 |
| `numResults` | number | 8 | 结果数量 |
| `type` | string | `auto` | 搜索模式 |
| `livecrawl` | string | `fallback` | 需要时优先使用实时抓取（live crawling） |
| `category` | string | 无 | 可选焦点，如 `company`（公司）或 `research paper`（研究论文） |

### get_code_context_exa
从 GitHub、Stack Overflow 和文档站点查找代码示例和文档。

```
get_code_context_exa(query: "Python asyncio patterns", tokensNum: 3000)
```

**参数（Parameters）：**

| 参数 | 类型 | 默认值 | 说明 |
|-------|------|---------|-------|
| `query` | string | 必需 | 代码或 API 搜索查询 |
| `tokensNum` | number | 5000 | 内容令牌数（1000-50000） |

## 使用模式（Usage Patterns）

### 快速查找（Quick Lookup）
```
web_search_exa(query: "Node.js 22 new features", numResults: 3)
```

### 代码研究（Code Research）
```
get_code_context_exa(query: "Rust error handling patterns Result type", tokensNum: 3000)
```

### 企业或人员研究（Company or People Research）
```
web_search_exa(query: "Vercel funding valuation 2026", numResults: 3, category: "company")
web_search_exa(query: "site:linkedin.com/in AI safety researchers Anthropic", numResults: 5)
```

### 技术深度探索（Technical Deep Dive）
```
web_search_exa(query: "WebAssembly component model status and adoption", numResults: 5)
get_code_context_exa(query: "WebAssembly component model examples", tokensNum: 4000)
```

## 提示（Tips）

- 使用 `web_search_exa` 进行当前信息查询、企业查找和广泛探索
- 使用搜索运算符如 `site:`、引号短语和 `intitle:` 来缩小结果范围
- 对于聚焦的代码片段，降低 `tokensNum`（1000-2000）；对于全面的上下文，提高 `tokensNum`（5000+）
- 当你需要 API 用法或代码示例而非一般网页时，使用 `get_code_context_exa`

## 相关技能（Related Skills）

- `deep-research` — 结合使用 firecrawl 和 exa 的完整研究工作流
- `market-research` — 面向商业的研究方法，包含决策框架（decision frameworks）
