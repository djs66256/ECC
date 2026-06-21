---
name: hipaa-compliance
description: HIPAA合规实现、安全措施、审计日志及数据保护策略。
origin: ECC direct-port adaptation
version: "1.0.0"
translated_from: SKILL.md
translated_at: 2026-06-21
---

# HIPAA Compliance

本技能作为 HIPAA 特定的入口点，在任务明确涉及美国医疗合规性时使用。本技能有意保持简洁和规范：

- `healthcare-phi-compliance` 仍是处理 PHI（受保护健康信息，Protected Health Information）/PII、数据分类、审计日志、加密和泄漏防护的主要实现技能。
- 当代码、架构或产品行为需要具备医疗感知的二次审查时，`healthcare-reviewer` 仍是专门的审阅技能。
- `security-review` 仍适用于通用认证、输入处理、密钥管理、API 及部署加固。

## 使用时机 (When to Use)

- 请求明确提及 HIPAA、PHI、覆盖实体（covered entities）、业务伙伴（business associates）或 BAA（业务伙伴协议，Business Associate Agreement）
- 构建或审查存储、处理、导出或传输 PHI 的美国医疗软件
- 评估日志记录、分析、LLM 提示词、存储或支持工作流是否产生 HIPAA 风险敞口
- 设计面向患者或面向临床医生的系统，且最小必要访问（minimum necessary access）和可审计性至关重要

## 工作原理 (How It Works)

将 HIPAA 视为更广泛的医疗隐私技能之上的覆盖层：

1. 从 `healthcare-phi-compliance` 开始，获取具体的实施规则。
2. 应用 HIPAA 特定的决策关卡：
   - 这些数据是否为 PHI？
   - 该行为者是否为覆盖实体或业务伙伴？
   - 供应商或模型提供商在接触数据前是否需要 BAA？
   - 访问权限是否限制在最小必要范围内？
   - 读写/导出事件是否可审计？
3. 如果任务影响患者安全、临床工作流或受监管的生产架构，则升级到 `healthcare-reviewer`。

## HIPAA 特定防护准则 (HIPAA-Specific Guardrails)

- 绝不要将 PHI 放置在日志、分析事件、崩溃报告、提示词或客户端可见的错误字符串中。
- 绝不要将 PHI 暴露在 URL、浏览器存储、屏幕截图或复制的示例负载中。
- 对 PHI 的读写要求经过身份验证的访问、限定范围的授权和审计追踪。
- 将第三方 SaaS、可观测性、支持工具和 LLM 提供商默认为阻断状态，除非 BAA 状态和数据边界明确。
- 遵循最小必要访问原则：正确的用户只能看到完成任务所需的最小 PHI 部分。
- 优先使用不透明的内部 ID，而非姓名、病历号（MRN）、电话号码、地址或其他标识符。

## 示例 (Examples)

### 示例 1：以 HIPAA 为目标的产品请求

用户请求：

> 在临床医生仪表板中增加 AI 生成的就诊摘要。我们服务于美国诊所，需要保持 HIPAA 合规。

响应模式：

- 激活 `hipaa-compliance`
- 使用 `healthcare-phi-compliance` 审查 PHI 流动、日志记录、存储和提示词边界
- 在发送任何 PHI 之前，验证摘要生成提供商是否已签署 BAA
- 如果摘要影响临床决策，升级到 `healthcare-reviewer`

### 示例 2：供应商/工具决策

用户请求：

> 我们可以将支持对话记录和患者消息发送到分析平台中吗？

响应模式：

- 假设这些消息可能包含 PHI
- 除非分析供应商已获批准用于 HIPAA 工作负载且数据路径已最小化，否则阻止该设计
- 尽可能要求进行脱敏处理或采用非 PHI 事件模型

## 相关技能 (Related Skills)

- `healthcare-phi-compliance`
- `healthcare-reviewer`
- `healthcare-emr-patterns`
- `healthcare-eval-harness`
- `security-review`
