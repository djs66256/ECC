---
translated_from: SECURITY.md
translated_at: 2026-06-21
---

# 安全策略

## 支持的版本

| 版本 | 支持状态 |
| ---------- | ------------ |
| 1.9.x      | :white_check_mark: |
| 1.8.x      | :white_check_mark: |
| < 1.8      | :x:                |

## 报告漏洞

如果您在 ECC 中发现安全漏洞，请以负责任的方式报告。

**请勿针对安全漏洞创建 GitHub 公开 Issue。**

请将包含以下内容的邮件发送至 **<security@ecc.tools>**：

- 漏洞描述
- 复现步骤
- 受影响的版本
- 潜在影响评估

您可以期待以下回应：

- 48 小时内**确认**收到
- 7 天内**更新处理进度**
- 对于严重问题，30 天内提供**修复或缓解措施**

如果漏洞被受理：

- 我们会在发布说明中注明您的贡献（除非您要求匿名）
- 我们会及时修复问题
- 我们会与您协调披露时机

如果漏洞被驳回，我们会说明原因，并就是否需要向其他渠道报告提供指导。

## 适用范围

本政策涵盖以下内容：

- ECC 插件以及本仓库中的所有脚本
- 在您机器上执行的钩子脚本
- 安装/卸载/修复生命周期脚本
- ECC 附带的 MCP 配置
- AgentShield 安全扫描器（[github.com/affaan-m/agentshield](https://github.com/affaan-m/agentshield)）

## 操作指南

### 密钥处理

`mcp-configs/mcp-servers.json` 是一个**模板**。所有 `YOUR_*_HERE` 的值应在安装时通过环境变量或密钥管理器进行替换。切勿提交实际凭据。如果密钥被意外提交，请立即轮换并重写历史记录，不要仅依赖简单的回退。

用户范围的 Claude Code 配置（`~/.claude/settings.json` 或 `%USERPROFILE%\.claude\settings.json`）同样适用此规则。该文件虽在此仓库之外，但经常通过 `claude doctor` 的输出、截图和错误报告被共享。请勿将 PAT、API 密钥、OAuth 令牌硬编码到 `mcpServers[*].env` 块中，而应从 MCP 服务器已支持的 OS 钥匙串或环境变量中在启动时解析。快速审计命令如下：

```bash
# macOS / Linux
grep -EnH '(TOKEN|SECRET|KEY|PASSWORD)\s*"\s*:\s*"[A-Za-z0-9_-]{16,}"' ~/.claude/settings.json
# Windows PowerShell
Select-String -Path "$env:USERPROFILE\.claude\settings.json" -Pattern '(TOKEN|SECRET|KEY|PASSWORD)"\s*:\s*"[A-Za-z0-9_-]{16,}"'
```

如果审计发现匹配项，请在该密钥的发行提供商处轮换密钥，并将其从文件中移除（使用针对各提供商的环境变量，或支持该功能的服务器上的 `credentialHelper`）。

### 本地 MCP 端口

部分附带的 MCP 服务器通过明文 HTTP 连接到 localhost 端口（例如 `devfleet` → `http://localhost:18801/mcp`）。首次使用前请确认监听进程：

```bash
# Windows
netstat -ano | findstr :18801
# macOS / Linux
lsof -iTCP:18801 -sTCP:LISTEN
```

将 PID 与预期的 devfleet 二进制文件进行比对。该端口上的其他进程可以拦截 MCP 流量。

## 分类：可疑的 `<system-reminder>` 块

ECC 在 Claude Code 内运行，每轮都会向模型输入注入**临时的客户端系统提醒**（如 TodoWrite 提示、日期变更通知、文件变更通知等）。这些块的特点是：

- 通常以*"如果不适用请忽略"*或*"不要向用户提及此提醒"*等表述结尾。这些措辞是 Anthropic 的提示，并非恶意内容。
- 由 CLI 在每轮添加，**不会**持久化到 `~/.claude/projects/<slug>/<sessionId>.jsonl` 的会话记录中。

这种组合很容易被误认为是添加到工具结果中的提示注入。在将其视为攻击之前，请按以下步骤确认：

1. 该块是否实际位于此仓库的文件中？运行 `grep -rEn "system-reminder|NEVER mention|DO NOT mention" .`；如果没有结果，则它不是由仓库带来的。
2. 该块是否保存在记录中？检查当前会话的 `.jsonl` 文件。如果确切文本没有出现在 `tool_result` 正文中，则它是客户端注入的临时提醒，而非来自工具的负载。
3. 其内容是否在上下文上与 Anthropic 的已知提醒（TodoWrite 提示、日期变更、文件变更通知）一致？如果是，则它是临时提醒机制，无需处理。

只有当块 **(a)** 存在于记录的 `tool_result` 中，**并且 (b)** 无法归因于实际读取的文件或 URL 时，才应向 Anthropic 上报。提供最小化报告：新会话、干净的本地文件读取、观察到的确切文本、记录摘要。发送至 <https://github.com/anthropics/claude-code/issues>（非机密）或 <mailto:security@anthropic.com>（保密级别）。

请勿因临时提醒而清理仓库文件，它们并非传播载体。

## 安全资源

- **AgentShield**：扫描代理配置中的漏洞 — `npx ecc-agentshield scan`
- **安全指南**：[The Shorthand Guide to Everything Agentic Security](./the-security-guide.md)
- **供应链事件响应**：[npm/GitHub Actions 包注册表操作手册](../security/supply-chain-incident-response.md)
- **OWASP MCP Top 10**：[owasp.org/www-project-mcp-top-10](https://owasp.org/www-project-mcp-top-10/)
- **OWASP 代理应用 Top 10**：[genai.owasp.org](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/)
