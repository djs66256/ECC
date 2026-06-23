---
name: hipaa-compliance
description: HIPAA 特定入口点，用于医疗隐私和安全相关工作。当任务明确围绕 HIPAA、PHI 处理、覆盖实体、BAA、违规态势或美国医疗合规要求时使用。
metadata:
  origin: ECC direct-port adaptation
version: "1.0.0"
translated_from: SKILL.md
translated_at: 2026-06-22
---

# HIPAA 合规 (HIPAA Compliance)

当任务明确涉及美国医疗合规时，将其作为 HIPAA 特定入口点使用。此技能特意保持精简和规范：

- `healthcare-phi-compliance` 仍是 PHI/PII 处理、数据分类、审计日志、加密和泄漏预防的主要实施技能。
- `healthcare-reviewer` 仍是代码、架构或产品行为需要医疗感知二次审查时的专门审查者。
- `security-review` 仍适用于通用认证、输入处理、机密、API 和部署加固。

## 何时使用 (When to Use)

- 请求明确提及 HIPAA、PHI、覆盖实体 (covered entities)、业务伙伴 (business associates) 或 BAA
- 构建或审查存储、处理、导出或传输 PHI 的美国医疗软件
- 评估日志记录、分析、LLM 提示、存储或支持工作流是否产生 HIPAA 暴露风险
- 设计面向患者或面向临床医生的系统，其中最小必要访问 (minimum necessary access) 和可审计性至关重要

## 工作原理 (How It Works)

将 HIPAA 视为覆盖在更广泛的医疗隐私技能之上的叠加层：

1. 从 `healthcare-phi-compliance` 开始，获取具体实施规则。
2. 应用 HIPAA 特定的决策门控：
   - 这些数据是否为 PHI？
   - 该行为者是否为覆盖实体或业务伙伴？
   - 供应商或模型提供商在接触数据前是否需要 BAA？
   - 访问是否限制在最小必要范围内？
   - 读/写/导出事件是否可审计？
3. 如果任务涉及患者安全、临床工作流或受监管的生产架构，升级到 `healthcare-reviewer`。

## HIPAA 特定防护准则 (HIPAA-Specific Guardrails)

- 绝不在日志、分析事件、崩溃报告、提示或客户端可见的错误字符串中放置 PHI。
- 绝不在 URL、浏览器存储、截图或复制的示例负载中暴露 PHI。
- 要求经过身份验证的访问、范围限定的授权以及 PHI 读写的审计追踪。
- 将第三方 SaaS、可观测性、支持工具和 LLM 提供商视为默认阻止，直到 BAA 状态和数据边界明确。
- 遵循最小必要访问原则：正确的用户只应看到完成任务所需的最少 PHI 数据。
- 优先使用不透明的内部 ID，而非姓名、病历号 (MRN)、电话号码、地址或其他标识符。

## 示例 (Examples)

### 示例 1：以 HIPAA 为框架的产品需求

用户请求：

> 为我们的临床医生仪表板添加 AI 生成的就诊摘要。我们服务美国诊所，需要保持 HIPAA 合规。

响应模式：

- 激活 `hipaa-compliance`
- 使用 `healthcare-phi-compliance` 审查 PHI 流动、日志记录、存储和提示边界
- 在发送任何 PHI 之前，验证摘要生成提供商是否受 BAA 覆盖
- 如果摘要影响临床决策，升级到 `healthcare-reviewer`

### 示例 2：供应商/工具决策

用户请求：

> 我们可以将支持对话记录和患者消息发送到我们的分析平台吗？

响应模式：

- 假设这些消息可能包含 PHI
- 除非分析供应商已获批准用于 HIPAA 约束的工作负载且数据路径已最小化，否则阻止该设计
- 尽可能要求脱敏处理或非 PHI 事件模型

## 相关技能 (Related Skills)

- `healthcare-phi-compliance`
- `healthcare-reviewer`
- `healthcare-emr-patterns`
- `healthcare-eval-harness`
- `security-review`
