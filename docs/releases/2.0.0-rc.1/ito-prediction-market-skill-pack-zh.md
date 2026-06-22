# Itô 预测市场技能包

本 rc.1 记录发布了一个公开的预告技能包，将 ECC 的技能分发循环与 Itô 预测市场工作流连接起来，同时保持两项业务的独立性。

ECC 仍然是开放式的 Agent 工具链（open agent-harness）基础平台，ECC Tools 仍然是托管的 GitHub App / Pro 表现层。Itô 仍然是一个独立的预测市场篮子（prediction-market basket）业务。两者的连接点在于分发：ECC 可以交付可复用的技能，帮助 Agent 更好地研究、比较、解释和规划预测市场篮子。实时的 Itô API 访问仍然保持受限。

## 包含的技能

| 技能 | 用途 |
| --- | --- |
| `ito-market-intelligence` | 基于源的事件、标的物、交易场所、流动性和新闻背景信息 |
| `ito-basket-compare` | 根据知识库、投资组合笔记、金融背景或投资主题比较篮子 |
| `ito-trade-planner` | 构建一份用于市场和交易场所审查的手动、非咨询性质的工作表 |
| `ito-data-atlas-agent` | 设计带有人类编辑节点的后台研究/起草 Agent |
| `prediction-market-oracle-research` | 将预测市场作为数据/预言机（oracle）输入，用于 Agent 和决策智能 |
| `prediction-market-risk-review` | 审查建议、交易场所、安全性、隐私和执行边界 |

## 访问模式

公开技能无需 Itô 凭证即可用于研究和规划。任何基于 Itô 的调用都需要明确的受限访问：

```bash
export ITO_API_KEY=...
```

请勿在公开文档、提示词、提交记录、演示文稿或支持工单中包含实时密钥、账户数据、持仓、私人策略或交易场所凭据。

建议的公开行动号召（CTA）：

> Itô 技能包目前可作为公开的研究/规划工作流使用。如需实时篮子数据，请私信或申请 Itô API 密钥访问权限。

## 非咨询边界

这些技能不提供投资、法律、税务或交易建议。它们不执行交易。它们可以帮助用户：

- 检查市场和标的物；
- 将自己的笔记或约束条件与篮子进行比较；
- 了解结算和交易场所机制；
- 将预测市场信号作为更广泛研究过程的一个输入；
- 起草一份可供用户自行审查的手动工作表。

## 增长循环

关于通用产品集成契约，请参见
[`docs/architecture/platform-value-loop.md`](../../architecture/platform-value-loop.md)。

该循环有意保持简单：

1. ECC 用户发现有用的公开预测市场技能。
2. 构建者使用公开来源运行这些技能，看到 Itô 风格的工作流。
3. 有需求的用户申请受限 API 访问以获取实时 Itô 篮子数据。
4. Itô 的使用产生更多操作模式。
5. 经过脱敏处理的模式可以成为新的 ECC 技能。

这使得 Agent/工具流量流向 Itô，同时不会让 ECC Tools 看起来像 Itô 产品，也不会在业务之间混合订阅所有权。

## 有用的链条

对于完整的工作流，按顺序串联：

`deep-research` -> `x-api` 或 `exa-search` -> `ito-market-intelligence` ->
`ito-basket-compare` -> `prediction-market-risk-review` ->
`ito-trade-planner`

对于企业或行业用例，将交易规划替换为 `prediction-market-oracle-research`，并将输出路由到仪表盘、决策备忘录或 Agent 记忆记录中。
