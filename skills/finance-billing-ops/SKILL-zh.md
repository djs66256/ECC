---
name: finance-billing-ops
description: ECC 基于证据的收入、定价、退款、团队计费和计费模型事实核查工作流。当用户需要销售快照、定价比较、重复收费诊断或基于代码的计费实情（而非泛泛的支付建议）时使用。
metadata:
  origin: ECC
translated_from: finance-billing-ops/SKILL.md
translated_at: 2026-06-22
---

# Finance Billing Ops

当用户希望了解资金、定价、退款、团队席位逻辑，或者产品实际行为是否与网站和营销文案所述一致时，使用此技能。

此技能范围比 `customer-billing-ops` 更广。后者用于客户补救（customer remediation），而本技能用于运营者的真实情况：收入状态、定价决策、团队计费以及基于代码的计费行为。

## 技能栈

根据需要在工作流中引入以下 ECC 原生技能：

- `customer-billing-ops` —— 针对具体客户的补救与跟进
- `research-ops` —— 当竞争对手定价或当前市场证据相关时
- `market-research` —— 当答案需要以定价建议收尾时
- `github-ops` —— 当计费实情依赖于兄弟仓库中的代码、待办事项（backlog）或发布状态时
- `verification-loop` —— 当答案需要验证结账（checkout）、席位处理或权限（entitlement）行为时

## 何时使用

- 用户询问 Stripe 销售额、退款、MRR（月经常性收入，Monthly Recurring Revenue）或近期客户活动
- 用户询问团队计费（team billing）、按席位计费（per-seat billing）或配额叠加（quota stacking）在代码中是否真实存在
- 用户希望进行竞争对手定价比较或定价模型基准测试
- 问题同时涉及收入事实和产品实现实情

## 防护准则

- 区分实时数据与已保存的快照（snapshot）
- 分别讨论：
  - 收入事实
  - 客户影响
  - 基于代码的产品实情
  - 建议
- 除非实际权限路径确实强制执行，否则不要说"按席位"
- 不要假设重复订阅（duplicate subscriptions）意味着重复价值

## 工作流

### 1. 从最新的计费证据开始

优先使用实时计费数据。如果数据不是实时的，请明确说明快照时间戳。

整理整体情况：

- 已付款的销售
- 有效的订阅
- 失败或不完整的结账
- 退款
- 争议
- 重复订阅

### 2. 区分客户事件与产品实情

如果问题是针对特定客户的，首先进行分类：

- 重复结账
- 真实的团队意图
- 自助控制功能异常
- 产品价值未满足
- 支付失败或设置不完整

然后将其与更广泛的产品问题区分开来：

- 团队计费是否真实存在？
- 席位是否真的被统计？
- 结账数量是否改变权限？
- 网站是否夸大了当前行为？

### 3. 审查基于代码的计费行为

如果答案依赖于实现实情，请检查代码路径：

- 结账流程
- 定价页面
- 权限计算
- 席位或配额处理
- 安装量统计与用户使用量统计的逻辑区分
- 计费门户（billing portal）或自助管理支持

### 4. 以决策和产品差距收尾

报告内容：

- 销售快照
- 问题诊断
- 产品实情
- 推荐运营操作
- 产品或待办事项差距

## 输出格式

```text
SNAPSHOT
- timestamp
- revenue / subscriptions / anomalies

CUSTOMER IMPACT
- who is affected
- what happened

PRODUCT TRUTH
- what the code actually does
- what the website or sales copy claims

DECISION
- refund / preserve / convert / no-op

PRODUCT GAP
- exact follow-up item to build or fix
```

## 常见陷阱

- 不要将失败的尝试与净收入混为一谈
- 不要仅凭营销语言推断团队计费的存在
- 在有当前证据可用时，不要凭记忆比较竞争对手定价
- 不要未经分类直接从诊断跳到退款

## 验证

- 答案包含实时数据声明或快照时间戳
- 产品实情声明有代码依据
- 客户影响与更广泛的定价/产品结论清晰分离
