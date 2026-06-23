---
name: prediction-market-oracle-research
description: 研究预测市场 (prediction markets) 作为产品、代理、仪表盘和企业决策智能的数据源或预言机 (oracle) 信号。用于基于来源的市场隐含概率、注意事项和集成模式分析，不提供投资建议。
metadata:
  origin: ECC
translated_from: en
translated_at: 2026-06-22
---

# 预测市场预言机研究 (Prediction Market Oracle Research)

当预测市场 (prediction markets) 被考虑作为数据源、预测输入、类预言机信号或决策智能层时，使用此技能。

## 防护准则 (Guardrails)

- 不要将市场价格视为客观真理。
- 不提供投资建议或交易推荐。
- 将场所机制、流动性 (liquidity)、激励机制 (incentives) 和解析规则 (resolution rules) 与隐含信号 (signal) 分开考量。
- 指出操纵 (manipulation)、流动性不足 (thin liquidity)、过时市场 (stale markets) 和模糊结果 (ambiguous outcomes)。
- 对于链上或执行关联系统，在授予任何写入权限 (write authority) 之前，先运行 `llm-trading-agent-security`。

## 研究工作流程 (Research Workflow)

1. 定义该信号所要辅助的决策。
2. 查找相关的市场、事件、标签和场所。
3. 记录市场隐含概率，附带时间戳和来源链接。
4. 评估信号质量：
   - 流动性 (liquidity)
   - 价差 (spread)
   - 市场存续时间 (market age)
   - 交易者/激励集中度（如已知）
   - 解析权威方 (resolution authority)
   - 地域或账户限制
5. 与非市场来源进行比较，如监管文件、新闻、民意调查、研究、客户数据或内部关键绩效指标 (KPIs)。
6. 建议该信号对于所述决策是可用的、较弱的或不合适的。

## 集成模式 (Integration Patterns)

- 研究助手 (Research assistant)：为人类分析师提供基于来源的背景信息。
- 仪表盘信号 (Dashboard signal)：市场隐含概率与内部指标并列展示。
- 代理记忆输入 (Agent memory input)：带有时间戳的信号，可后续检索。
- 警报输入 (Alerting input)：当概率、价差或流动性超过阈值时通知。
- 情景规划 (Scenario planning)：比较多个事件结果，无需自动化交易。

## 输出契约 (Output Contract)

使用以下内容：

1. 决策背景 (decision context)
2. 市场来源 (market sources)
3. 信号质量 (signal quality)
4. 比较来源 (comparison sources)
5. 集成建议 (integration recommendation)
6. 注意事项 (caveats)

结尾处加上：

```text
Prediction-market signals are informational inputs, not investment advice.
```
