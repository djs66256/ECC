---
name: deep-research
description: 使用 firecrawl 和 exa MCP 的多源深度研究工具。搜索网络，综合研究发现，并提供带引用的报告及来源归属。当用户希望对任意主题进行附带证据和引用的透彻研究时使用。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# 深度研究 (Deep Research)

> **容易偏离的技能。** Firecrawl/Exa MCP 工具名称、配额和结果
> 格式会发生变化。在承诺覆盖范围或引用实时来源数量之前，
> 请先验证已配置的 MCP 工具和最新的 API 文档。

使用 firecrawl 和 exa MCP 工具，从多个网络来源生成详尽且附带引用的研究报告。

## 何时激活 (When to Activate)

- 用户要求深入调研任意主题
- 竞品分析、技术评估或市场规模估算
- 对公司、投资者或技术的尽职调查
- 任何需要综合多个来源来回答的问题
- 用户提到"调研"、"深度挖掘"、"调查"或"当前状态"

## MCP 要求 (MCP Requirements)

至少具备以下之一：
- **firecrawl** — `firecrawl_search`、`firecrawl_scrape`、`firecrawl_crawl`
- **exa** — `web_search_exa`、`web_search_advanced_exa`、`crawling_exa`

两者同时使用效果最佳。在 `~/.claude.json` 或 `~/.codex/config.toml` 中配置。

## 工作流 (Workflow)

### 第一步：理解目标 (Step 1: Understand the Goal)

提出 1-2 个快速澄清问题：
- "你的目标是学习、做决策，还是撰写内容？"
- "你有什么特定的角度或深度要求吗？"

如果用户说"直接调研就行"——跳过提问，采用合理的默认设置继续。

### 第二步：规划研究 (Step 2: Plan the Research)

将主题拆解为 3-5 个研究子问题。示例：
- 主题："人工智能对医疗的影响"
  - 当前医疗领域的主要 AI 应用有哪些？
  - 已经测量到哪些临床结果？
  - 存在哪些监管挑战？
  - 哪些公司在该领域处于领先地位？
  - 市场规模和增长轨迹如何？

### 第三步：执行多源搜索 (Step 3: Execute Multi-Source Search)

针对**每个**子问题，使用可用的 MCP 工具进行搜索：

**使用 firecrawl：**
```
firecrawl_search(query: "<子问题关键词>", limit: 8)
```

**使用 exa：**
```
web_search_exa(query: "<子问题关键词>", numResults: 8)
web_search_advanced_exa(query: "<关键词>", numResults: 5, startPublishedDate: "2025-01-01")
```

**搜索策略：**
- 每个子问题使用 2-3 组不同的关键词变体
- 混合使用通用搜索和新闻类搜索
- 目标总共 15-30 个独立来源
- 优先级：学术、官方、可信新闻 > 博客 > 论坛

### 第四步：深度阅读关键来源 (Step 4: Deep-Read Key Sources)

对于最有价值的 URL，获取完整内容：

**使用 firecrawl：**
```
firecrawl_scrape(url: "<url>")
```

**使用 exa：**
```
crawling_exa(url: "<url>", tokensNum: 5000)
```

完整阅读 3-5 个关键来源以获取深度信息。不要仅依赖搜索摘要。

### 第五步：综合并撰写报告 (Step 5: Synthesize and Write Report)

报告结构：

```markdown
# [主题]：研究报告
*生成日期：[日期] | 来源数：[N] | 可信度：[高/中/低]*

## 执行摘要 (Executive Summary)
[3-5 句话概述关键发现]

## 1. [第一个主要主题]
[发现及行内引用]
- 关键点 ([来源名称](url))
- 支撑数据 ([来源名称](url))

## 2. [第二个主要主题]
...

## 3. [第三个主要主题]
...

## 关键结论 (Key Takeaways)
- [可操作的见解 1]
- [可操作的见解 2]
- [可操作的见解 3]

## 来源 (Sources)
1. [标题](url) — [一句话摘要]
2. ...

## 方法 (Methodology)
共执行 [N] 次搜索（网络+新闻）。分析了 [M] 个来源。
调查的子问题：[列表]
```

### 第六步：交付 (Step 6: Deliver)

- **简短主题**：在聊天中直接发布完整报告
- **长篇报告**：发布执行摘要 + 关键结论，将完整报告保存到文件

## 使用子代理进行并行研究 (Parallel Research with Subagents)

对于宽泛的主题，使用 Claude Code 的 Task 工具来并行处理：

```
同时启动 3 个研究代理：
1. 代理 1：研究子问题 1-2
2. 代理 2：研究子问题 3-4
3. 代理 3：研究子问题 5 + 跨领域主题
```

每个代理搜索、阅读来源并返回研究发现。主会话综合所有结果形成最终报告。

## 质量标准 (Quality Rules)

1. **每个论断都需要来源。** 没有无源的主张。
2. **交叉验证。** 如果只有一个来源提及，标记为未经核实。
3. **时效性很重要。** 优先使用过去 12 个月内的来源。
4. **承认不足。** 如果某个子问题找不到好的信息，如实说明。
5. **禁止幻觉。** 如果不知道，就说"未找到足够数据"。
6. **区分事实与推断。** 清晰标注估算、预测和观点。

## 示例 (Examples)

```
"调研核聚变能源的当前状态"
"深入对比 Rust 与 Go 在后端服务中的表现（2026）"
"研究启动 SaaS 业务的最佳策略"
"美国房地产市场目前的情况如何？"
"调查 AI 代码编辑器的竞争格局"
```
