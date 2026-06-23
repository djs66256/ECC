---
name: ito-market-intelligence
description: 研究预测市场事件、交易场所、底层资产、流动性和新闻背景，为Itô篮子工作流提供支持。用于只读市场情报、API驱动的Itô探索以及基于来源的预测市场简报，不含投资建议或实时交易。
translated_from: "community"
translated_at: "2026-06-22"
metadata:
  origin: ECC
---

# Itô 市场情报 (Itô Market Intelligence)

当用户需要预测市场 (prediction-market) 背景信息、事件发现、交易场所 (venue) 对比、篮子 (basket) 主题探索或基于 Itô API 的市场简报时，使用本技能。

这是一个公开的预告 (teaser) 技能。默认情况下可与公开来源协作使用。任何基于 Itô 的数据调用都需要通过 `ITO_API_KEY` 获得明确的 API 访问权限。

## 约束准则 (Guardrails)

- 不提供投资、法律、税务或交易建议。
- 不下单、取消、路由或模拟实时订单。
- 除非用户主动提供，否则不推断其财务状况。
- 将 Polymarket、Kalshi、Itô、X、Exa、GitHub 和网络数据视为来源输入，而非绝对真理。
- 区分事实、市场隐含信号以及你自己的解读。

## 工作流 (Workflow)

1. 明确市场主题、交易场所、地域和时间范围。
2. 从交易场所文档/API 或基于来源的研究中收集公开市场数据。
3. 如果 `ITO_API_KEY` 存在且用户明确要求 Itô 数据，仅调用只读端点 (read endpoint)，并说明访问受限。
4. 跨交易场所标准化事件、底层资产 (underlier)、流动性 (liquidity)、费用、裁决 (resolution) 和数据延迟 (data-latency) 等方面的差异。
5. 生成决策简报 (decision brief)：
   - 市场/事件摘要
   - 可用的交易场所和底层资产
   - 流动性和数据质量注意事项
   - 相关的新闻/来源背景
   - 用户采取任何行动前仍需明确的开放问题

## 有用的技能链 (Useful Skill Chains)

- 使用 `deep-research` 或 `exa-search` 进行来源发现。
- 如果配置了 X 访问权限，使用 `x-api` 进行公开社交信号发现。
- 使用 `market-research` 进行市场规模、竞争对手或业务用例分析。
- 在涉及用户资金、投资组合数据或具备执行能力的凭证之前，先使用 `prediction-market-risk-review`。

## 输出约定 (Output Contract)

默认输出为简洁的简报，附带来源链接和明确的免责声明：

```text
This is market intelligence, not investment or trading advice.
```

如果缺少访问权限，则输出：

```text
Itô live basket/API data requires gated access. Request an ITO_API_KEY before
using Itô-backed reads.
```
