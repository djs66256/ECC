---
name: research-ops
description: 面向 ECC 的、以证据为先的当前状态研究工作流。当用户希望基于当前的公开证据以及提供的本地上下文获取最新事实、进行比较、信息丰富或获得推荐时使用。
metadata:
  origin: ECC
translated_from: "skills/research-ops/SKILL.md"
translated_at: "2026-06-22"
---

# 研究运维 (Research Ops)

当用户要求调研某个当前话题、比较选项、丰富人员或公司的信息，或将重复性查询转化为受监控的工作流时使用。

本技能是仓库中研究能力栈的操作封装。它不替代 `deep-research`、`exa-search` 或 `market-research`；而是告知你何时以及如何使用它们。

## 技能栈 (Skill Stack)

在相关的情况下，将以下 ECC 原生技能引入工作流：

- `exa-search` 用于快速的当前网络发现
- `deep-research` 用于附带引用的多来源综合分析
- `market-research` 当最终结果应为推荐或排名决策时使用
- `lead-intelligence` 当任务是人员/公司定向而非通用调研时使用
- `knowledge-ops` 当结果应在之后存储到持久上下文中时使用

## 何时使用 (When to Use)

- 用户说"调研"、"查一下"、"比较"、"我该和谁聊"或"最新情况如何"
- 答案依赖于当前的公开信息
- 用户已提供了证据，并希望将其纳入一个新的推荐中
- 该任务可能具有足够的重复性，应转化为监控而非一次性查询

## 防护准则 (Guardrails)

- 在可进行廉价搜索时，不要用陈旧的记忆回答当前问题
- 区分以下内容：
  - 有来源的事实
  - 用户提供的证据
  - 推断
  - 推荐
- 如果答案已存在于本地代码或文档中，不要启动重量的研究流程

## 工作流 (Workflow)

### 1. 从用户已提供的信息出发

将用户提供的材料规范化为：

- 已有证据支持的事实
- 需要验证的内容
- 未解决的问题

如果用户已经构建了部分分析模型，不要从零重新开始。

### 2. 对请求进行分类

在搜索之前选择正确的处理路径：

- 快速的事实性回答
- 比较或决策备忘录
- 线索搜集/信息丰富处理
- 重复性监控候选

### 3. 优先采用最轻量的有效证据路径

- 使用 `exa-search` 进行快速发现
- 当需要综合分析或多个来源时，升级到 `deep-research`
- 当结果应以推荐收尾时，使用 `market-research`
- 当实际需求是目标排名或暖路径发现时，移交给 `lead-intelligence`

### 4. 报告时明确证据边界

对于重要声明，说明其属于：

- 有来源的事实
- 用户提供的上下文
- 推断
- 推荐

对时效性敏感的答案应包含具体日期。

### 5. 判断任务是否应保持手动

如果用户可能反复问同一个研究问题，应明确说明，并建议采用监控或工作流层，而非永远重复相同的手动搜索。

## 输出格式 (Output Format)

```text
QUESTION TYPE
- factual / comparison / enrichment / monitoring

EVIDENCE
- sourced facts
- user-provided context

INFERENCE
- what follows from the evidence

RECOMMENDATION
- answer or next move
- whether this should become a monitor
```

## 常见陷阱 (Pitfalls)

- 不要将推断混入有来源的事实中而不加标注
- 不要忽略用户提供的证据
- 不要使用重量的研究路径回答本地仓库上下文即可解决的问题
- 不要在未注明日期的情况下给出时效性敏感的答案

## 验证 (Verification)

- 重要声明需标明证据类型
- 时效性敏感的输出包含日期
- 最终推荐与实际使用的研究模式相匹配
