---
name: prediction-market-risk-review
description: 审查预测市场、交易篮子（basket）、预言机（oracle）及交易代理（trading-agent）工作流的合规性、安全性、数据质量、隐私与执行风险。在任何工作流处理交易场所认证、用户投资组合数据、API 密钥或交易规划之前使用。
metadata:
  origin: ECC
translated_from: en
translated_at: 2026-06-22
---

# 预测市场风险审查 (Prediction Market Risk Review)

在预测市场工作流接触用户财务上下文、交易场所认证、投资组合数据、自动化或具备执行能力的工具之前，使用此技能。

## 审查关卡 (Review Gates)

### 建议边界 (Advice Boundary)

- 确认输出仅为信息参考。
- 移除买入/卖出/持有/仓位规模建议。
- 确保人工决策节点明确。

### 交易场所与监管边界 (Venue And Regulatory Boundary)

- 识别交易场所条款、地域限制、账户限额及 API 规则。
- 在相关情况下，标记博彩、衍生品、证券或商品的模糊地带以供法律审查。
- 不得绕过交易场所限制或速率限制。

### 数据质量 (Data Quality)

- 检查市场流动性、价差、解析规则、过时价格及数据源时间戳。
- 将公开交易场所数据与 Itô 门控数据分开。
- 未经标注不得混合公开与私有数据源。

### 安全 (Security)

- 不得请求或存储私钥、助记词或密码。
- 确保 `ITO_API_KEY` 及交易场所 API 密钥不出现在日志和文档中。
- 默认使用只读权限范围。
- 在任何私有实现添加执行能力之前，要求配备断路器、支出限制、试运行及人工审批。

### 隐私 (Privacy)

- 最小化用户投资组合、财务及知识库数据。
- 在公开产物中隐去私有数据源。
- 仅保留审查所需的字段。

## 输出契约 (Output Contract)

返回：

1. 审查范围 (scope reviewed)
2. 通过/警告/失败发现项 (pass/warn/fail findings)
3. 被阻止的操作 (blocked actions)
4. 所需的缓解措施 (required mitigations)
5. 安全下一步 (safe next step)

如果请求了任何具备执行能力的步骤，需要单独的实施计划及明确的人工审批。
