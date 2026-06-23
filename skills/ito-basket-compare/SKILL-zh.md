---
name: ito-basket-compare
description: 将伊藤 (Itô) 预测市场篮子与用户的知识库、投资组合笔记、财务背景、关注列表或研究主题进行比较。仅用于只读篮子比较和差距分析，不提供投资建议或实时交易。
translated_from: "community"
translated_at: "2026-06-22"
metadata:
  origin: ECC
---

# 伊藤篮子比较 (Itô Basket Compare)

使用此技能将篮子、主题或市场组合与用户的知识库、投资组合笔记、研究备忘录、客户关系管理 (CRM) 背景或陈述的主题进行比较。

此技能为只读操作。它不推荐交易。它帮助用户在决定行动之前审查适配性、敞口、假设和缺失的上下文。

## 防护准则 (Guardrails)

- 不提供投资建议，也不告知用户买入、卖出、持有、对冲、加杠杆或调整仓位规模。
- 不执行、准备或提交订单。
- 除非用户明确指定，否则不使用私人文档。
- 仅在用户明确请求后，使用 `ITO_API_KEY` 获取只读的伊藤 (Itô) 篮子/市场数据。
- 如果与财务信息进行比较，请保护隐私，仅汇总比较所需的字段。

## 比较模式 (Comparison Modes)

### 篮子 vs 知识库 (Basket vs Knowledge Base)

1. 识别篮子主题及其底层资产 (underliers)。
2. 检索用户的相关笔记、文档或记忆片段。
3. 将每个底层资产映射到对应的声明、来源、不确定性和过时假设。
4. 返回一致的信号、冲突的信号以及缺失的研究。

### 篮子 vs 投资组合笔记 (Basket vs Portfolio Notes)

1. 解析用户的关注列表、持仓摘要或敞口笔记。
2. 比较主题、地域、时间跨度和事件结果。
3. 标记集中度、相关性以及重复的叙事敞口。
4. 避免给出建议；输出内容以审查和提问的形式呈现。

### 篮子 vs 财务背景 (Basket vs Financial Context)

1. 仅接受用户提供或明确选择的财务背景信息。
2. 识别流动性、回撤 (drawdown)、时间跨度 (time-horizon) 和约束条件的不匹配。
3. 主动询问缺失的约束条件，而非自行猜测。

## 输出约定 (Output Contract)

使用以下结构：

1. 篮子摘要 (Basket summary)
2. 比较目标 (Comparison target)
3. 匹配项 (Matches)
4. 冲突或过时假设 (Conflicts or stale assumptions)
5. 缺失上下文 (Missing context)
6. 用户操作清单 (User-action checklist)

以以下内容结尾：

```text
This comparison is informational and not investment or trading advice.
```
