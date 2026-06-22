---
name: deep-research
description: 使用 firecrawl 和 exa MCP 工具进行多源深度研究。搜索网络、综合发现，并提供带有来源归因和引用的研究报告。当用户希望就任何主题进行带证据和引用的深入调研时使用。
metadata:
  origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-22
---

# Deep Research (深度研究)

> **易偏离技能。** Firecrawl/Exa MCP 工具名称、配额和结果格式会发生变化。在承诺覆盖范围或引用实时来源数量之前，请先验证已配置的 MCP 工具和当前的 API 文档。

使用 firecrawl 和 exa MCP 工具，从多个网络来源生成详尽且有引用的研究报告。

## 何时激活 (When to Activate)

- 用户要求深入调研任何主题
- 竞品分析、技术评估或市场规模估算
- 对公司、投资者或技术的尽职调查
- 任何需要综合多个来源信息的问题
- 用户提到"研究"、"深入挖掘"、"调查"或"当前状态"

## MCP 要求 (MCP Requirements)

至少需要以下之一：
- **firecrawl** — `firecrawl_search`、`firecrawl_scrape`、`firecrawl_crawl`
- **exa** — `web_search_exa`、`web_search_advanced_exa`、`crawling_exa`

两者同时使用可提供最佳覆盖。在 `~/.claude.json` 或 `~/.codex/config.toml` 中配置。

## 工作流 (Workflow)

### 第 1 步：理解目标 (Understand the Goal)

快速提出 1-2 个澄清性问题：
- "您的目标是什么——学习、做决策，还是撰写内容？"
- "您希望侧重某个特定角度或达到怎样的深度？"

如果用户说"直接研究吧"——使用合理的默认设置直接开始。

### 第 2 步：规划研究 (Plan the Research)

将主题拆分为 3-5 个研究子问题。示例：
- 主题："人工智能对医疗保健的影响"
  - 当前医疗保健领域的主要 AI 应用有哪些？
  - 已经测量到哪些临床效果？
  - 存在哪些监管挑战？
  - 哪些公司在这一领域处于领先地位？
  - 市场规模和增长轨迹如何？

### 第 3 步：执行多源搜索 (Execute Multi-Source Search)

针对**每个**子问题，使用可用的 MCP 工具进行搜索：

**使用 firecrawl：**
```
firecrawl_search(query: "<sub-question keywords>", limit: 8)
```

**使用 exa：**
```
web_search_exa(query: "<sub-question keywords>", numResults: 8)
web_search_advanced_exa(query: "<keywords>", numResults: 5, startPublishedDate: "2025-01-01")
```

**搜索策略：**
- 每个子问题使用 2-3 种不同的关键词变体
- 混合使用通用搜索和新闻聚焦查询
- 目标总计 15-30 个独立来源
- 优先级排序：学术、官方、知名新闻 > 博客 > 论坛

### 第 4 步：深度阅读关键来源 (Deep-Read Key Sources)

对于最有价值的 URL，获取完整内容：

**使用 firecrawl：**
```
firecrawl_scrape(url: "<url>")
```

**使用 exa：**
```
crawling_exa(url: "<url>", tokensNum: 5000)
```

完整阅读 3-5 个关键来源以获取深度。不要仅依赖搜索摘要片段。

### 第 5 步：综合并撰写报告 (Synthesize and Write Report)

报告结构：

```markdown
# [Topic]: Research Report
*Generated: [date] | Sources: [N] | Confidence: [High/Medium/Low]*

## Executive Summary
[3-5 sentence overview of key findings]

## 1. [First Major Theme]
[Findings with inline citations]
- Key point ([Source Name](url))
- Supporting data ([Source Name](url))

## 2. [Second Major Theme]
...

## 3. [Third Major Theme]
...

## Key Takeaways
- [Actionable insight 1]
- [Actionable insight 2]
- [Actionable insight 3]

## Sources
1. [Title](url) — [one-line summary]
2. ...

## Methodology
Searched [N] queries across web and news. Analyzed [M] sources.
Sub-questions investigated: [list]
```

### 第 6 步：交付 (Deliver)

- **简短主题**：直接在聊天中发布完整报告
- **长报告**：发布执行摘要 + 关键结论，将完整报告保存到文件中

## 使用子智能体进行并行研究 (Parallel Research with Subagents)

对于宽泛的主题，使用 Claude Code 的 Task 工具进行并行处理：

```
Launch 3 research agents in parallel:
1. Agent 1: Research sub-questions 1-2
2. Agent 2: Research sub-questions 3-4
3. Agent 3: Research sub-question 5 + cross-cutting themes
```

每个智能体独立搜索、阅读来源并返回发现。主会话将其综合为最终报告。

## 质量标准 (Quality Rules)

1. **每个主张都需要来源。** 不允许无来源的断言。
2. **交叉验证。** 如果只有一个来源提及，标记为未验证。
3. **时效性很重要。** 优先使用过去 12 个月内的来源。
4. **承认缺口。** 如果某个子问题没有找到好的信息，如实说明。
5. **禁止幻觉。** 如果不确定，说明"未找到足够数据"。
6. **区分事实与推断。** 清晰标注估计值、预测和观点。

## 示例 (Examples)

```
"Research the current state of nuclear fusion energy"
"Deep dive into Rust vs Go for backend services in 2026"
"Research the best strategies for bootstrapping a SaaS business"
"What's happening with the US housing market right now?"
"Investigate the competitive landscape for AI code editors"
```
