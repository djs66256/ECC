# 安全策略

## 支持的版本

| 版本   | 是否支持            |
| ------- | ------------------ |
| 1.9.x   | :white_check_mark: |
| 1.8.x   | :white_check_mark: |
| < 1.8   | :x:                |

## 安全漏洞报告

如果您在 ECC 中发现安全漏洞，请以负责任的方式报告。

**请勿为安全漏洞公开创建 GitHub issue。**

请将以下信息通过电子邮件发送至 **<security@ecc.tools>**：

- 漏洞描述
- 复现步骤
- 受影响版本
- 潜在影响评估

您的预期时间线：

- 48 小时内 **确认**
- 7 天内 **状态更新**
- 关键问题 30 天内 **修复或缓解**

如果漏洞被接受：

- 我们将在发布说明中感谢您（除非您选择匿名）
- 我们会及时修复问题
- 我们将与您协调披露时间

如果漏洞被拒绝，我们将解释原因，并提供是否需要向其他渠道报告的指导。

## 范围

本政策涵盖以下内容：

- ECC 插件及本仓库中的所有脚本 (script)
- 在您机器上运行的钩子脚本 (hook script)
- 安装/卸载/修复生命周期脚本
- ECC 附带的 MCP 配置
- AgentShield 安全扫描器 ([github.com/affaan-m/agentshield](https://github.com/affaan-m/agentshield))

## 安全资源

- **AgentShield**：扫描您的 Agent 配置中的安全漏洞 — `npx ecc-agentshield scan`
- **安全指南**：[The Shorthand Guide to Everything Agentic Security](./the-security-guide.md)
- **OWASP MCP Top 10**：[owasp.org/www-project-mcp-top-10](https://owasp.org/www-project-mcp-top-10/)
- **OWASP Agentic Applications Top 10**：[genai.owasp.org](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/)
