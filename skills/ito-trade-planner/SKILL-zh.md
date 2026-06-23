---
name: ito-trade-planner
description: 为 Itô 或交易场所工作流构建非建议性的预测市场交易规划工作表。用于检查交易场所、底层资产、约束条件、订单前置条件及手动执行步骤，不执行交易也不推荐头寸。
translated_from: "community"
translated_at: "2026-06-22"
metadata:
  origin: ECC
---

# Itô 交易规划器 (Itô Trade Planner)

当用户需要针对预测市场 (prediction-market) 想法、组合 (basket) 调整、交易场所 (venue) 比较或手动执行计划的结构化工作表时，使用此技能。

该技能有意不执行交易。它生成清单和参数表，供用户手动审查。

## 防护准则 (Guardrails)

- 不得说某笔交易是好、坏、最优或推荐的。
- 不得提供投资建议或头寸规模 (position sizing) 建议。
- 不得下单、撤单、路由或签署订单。
- 不得要求提供私钥 (private keys)、助记词 (seed phrases)、交易所密码或钱包凭证。
- 在任何工作流从研究阶段进入可执行工具阶段之前，要求获得用户的明确批准。

## 规划工作流 (Planning Workflow)

1. 将用户的想法重述为一个中立假设 (neutral hypothesis)。
2. 识别市场、交易场所、底层资产 (underliers)、解析规则 (resolution rules)、费用和数据时效性约束 (data freshness constraints)。
3. 如果 `ITO_API_KEY` 已配置且被请求，读取 Itô 组合 (basket) 元数据。
4. 构建手动工作表：
   - 市场/底层资产
   - 交易场所
   - 数据源
   - 当前可观测价格或状态
   - 解析规则
   - 流动性注意事项 (liquidity caveat)
   - 待定问题
   - 手动操作链接或下一步审查步骤
5. 在讨论自动化、密钥、交易场所认证或资金约束之前，运行 `prediction-market-risk-review`。

## 允许的用语 (Allowed Language)

**使用：**

- "手动规划工作表 (manual planning worksheet)"
- "行动前需回答的问题"
- "可观测的交易场所数据"
- "风险与约束审查"

**避免：**

- "你应该买入/卖出"
- "最佳交易"
- "保证"
- "无风险"
- "最优规模"

## 输出约定 (Output Contract)

每个计划以以下内容结尾：

```text
This is a planning worksheet, not investment or trading advice. Review venue
rules and make any trading decisions yourself.
```
