---
name: ito-data-atlas-agent
description: 设计用于伊藤（Itô）篮子研究、市场发现、参数草拟和人机协同编辑的数据图谱（Data Atlas）型代理。适用于架构和工作流规划，不涉及实时订单执行。
translated_from: "community"
translated_at: "2026-06-22"
metadata:
  origin: ECC
---

# 伊藤数据图谱代理 (Itô Data Atlas Agent)

使用此技能设计一个能够监控数据源、构建候选预测市场篮子、草拟参数变更并将结果交由人工审核的代理。

本技能描述架构和工作流程。不涉及实时交易。

## 防护准则 (Guardrails)

- 将所有执行操作置于明确的人工批准之后。
- 仅将 `ITO_API_KEY` 用于只读的伊藤（Itô）数据访问，除非单独的私有实现明确添加了执行控制。
- 除非目标仓库已有存储契约且用户提出要求，否则不持久化存储私人用户数据。
- 不要在公开文档中暴露私有策略逻辑、交易场所凭证或本地路径。

## 架构模式 (Architecture Pattern)

使用四个通道：

1. 研究收集器 (Research collector)：公共网络、X、GitHub、交易场所文档、API 元数据，以及在存在门控访问时的伊藤（Itô）只读端点。
2. 篮子草拟器 (Basket drafter)：将数据源转化为候选标的、权重、规则和问题。
3. 风险审查器 (Risk reviewer)：检查数据新鲜度、交易场所限制、解析歧义、合规说明以及提示注入风险。
4. 人工编辑 (Human editor)：打开一个聊天或 UI 界面，让用户可以批准、拒绝、调整或要求更多调研。

## 工作流 (Workflow)

1. 定义用户目标及排除的操作。
2. 列出数据源和访问要求。
3. 草拟一份篮子规范，并为每个标的提供来源追踪。
4. 生成可编辑的参数，而非可执行的订单。
5. 存储审计轨迹：输入、模型输出、数据源和人工决策。

## 有用的技能链 (Useful Skill Chains)

- `deep-research` 用于数据源收集。
- `x-api` 用于获取当前的社交或事件信号。
- `ito-market-intelligence` 用于获取交易场所和标的上下文。
- `ito-basket-compare` 用于用户知识库匹配。
- `prediction-market-risk-review` 用于任何可执行集成之前的风险审查。

## 输出契约 (Output Contract)

返回一份可直接实现的工作流规范，包含：

- 数据源 (data sources)
- 访问门控 (access gates)
- 代理角色 (agent roles)
- 人工批准节点 (human approval points)
- 存储与审计边界 (storage/audit boundary)
- 非目标 (non-goals)
