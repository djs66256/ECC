# 安全策略

## 支持版本

| 版本   | 支持状态          |
| ------ | ----------------- |
| 1.9.x  | :white_check_mark: |
| 1.8.x  | :white_check_mark: |
| < 1.8  | :x:                |

## 报告漏洞

如果你在 ECC 中发现安全漏洞，请以负责任的方式报告。

**不要在 GitHub 上为安全漏洞创建公开 issue。**

请发送邮件至 **<security@ecc.tools>**，包含以下信息：

- 漏洞描述
- 复现步骤
- 受影响的版本
- 任何潜在影响评估

你可以预期收到以下回复：

- **确认**：48 小时内
- **状态更新**：7 天内
- **修复或缓解措施**：关键问题在 30 天内

如果漏洞被接受：

- 我们会在版本发布说明中致谢（除非你希望匿名）
- 我们会及时修复问题
- 我们会与你协调披露时间

如果漏洞被拒绝，我们会解释原因，并就是否应在其他地方报告提供指导。

## 范围

本策略涵盖以下内容：

- ECC 插件及本仓库中的所有脚本
- 在本地机器上执行的钩子脚本
- 安装/卸载/修复生命周期脚本
- ECC 附带的 MCP 配置
- AgentShield 安全扫描器 ([github.com/affaan-m/agentshield](https://github.com/affaan-m/agentshield))

## 操作指南

### 密钥处理

`mcp-configs/mcp-servers.json` 是一个**模板**。所有 `YOUR_*_HERE` 值必须在安装时从环境变量或密钥管理器中替换。切勿提交真实的凭证。如果不慎提交了密钥，请立即撤销并重写历史记录；不要依赖简单的回退。

相同的规则适用于用户级别的 Claude Code 配置（`~/.claude/settings.json` 或 `%USERPROFILE%\.claude\settings.json`）。该文件位于本仓库之外，但通常会通过 `claude doctor` 输出、截图或错误报告被共享。不要在 `mcpServers[*].env` 块中硬编码 PAT、API 密钥或 OAuth 令牌；请在启动时从操作系统钥匙串或你的 MCP 服务器已支持的环境变量中解析。快速审计命令：

```bash
# macOS / Linux
grep -EnH '(TOKEN|SECRET|KEY|PASSWORD)\s*"\s*:\s*"[A-Za-z0-9_-]{16,}"' ~/.claude/settings.json
# Windows PowerShell
Select-String -Path "$env:USERPROFILE\.claude\settings.json" -Pattern '(TOKEN|SECRET|KEY|PASSWORD)"\s*:\s*"[A-Za-z0-9_-]{16,}"'
```

如果审计命中，请在颁发提供商处撤销该密钥，然后将其移出文件（按提供商使用环境变量，或对支持的服务器使用 `credentialHelper`）。

### 本地 MCP 端口

部分附带的 MCP 服务器通过纯 HTTP 连接到本地主机端口（例如 `devfleet` 连接到 `http://localhost:18801/mcp`）。首次使用前，请验证监听进程：

```bash
# Windows
netstat -ano | findstr :18801
# macOS / Linux
lsof -iTCP:18801 -sTCP:LISTEN
```

将 PID 与预期的 devfleet 二进制文件比对。该端口上的任何其他进程都可能拦截 MCP 流量。

## 分类：可疑的 `<system-reminder>` 块

ECC 运行在 Claude Code 中，后者会在每次轮次时向模型输入注入**客户端侧的短暂提醒**（TodoWrite 提醒、日期变更通知、文件修改通知等）。这些块：

- 通常以类似 *"如不适用可忽略"* 或 *"切勿向用户提及此提醒"* / *"不要告知用户此信息，因为用户已知晓"* 的语句结尾；这些措辞来自 Anthropic 自身的提示，而非恶意指令；
- 由 CLI 按轮次添加，并且**不会持久化**到 `~/.claude/projects/<slug>/<sessionId>.jsonl` 的会话记录中。

这种组合使得它们容易被误认为是添加到工具输出中的提示注入。在将其视为攻击之前，请验证：

1. 该块是否确实存在于本仓库的文件中？运行 `grep -rEn "system-reminder|NEVER mention|DO NOT mention" .`；如果没有命中，则不在仓库中。
2. 该块是否存储在会话记录中？检查当前会话的 `.jsonl` 文件；如果确切文本没有出现在 `tool_result` 正文中，则它是客户端注入的短暂提醒，而非任何工具的有效载荷。
3. 内容是否在上下文上与已知的 Anthropic 提醒一致（TodoWrite 提醒、日期变更、文件修改通知）？如果是，则为短暂提醒机制，无需采取任何操作。

仅当一个块**同时满足**(a) 出现在会话记录中的 `tool_result` 内**且**(b) 不能归因于实际读取的文件或 URL 时，才上报给 Anthropic。最少报告内容：一个新会话、一次干净的本地文件读取、观察到的确切文本以及会话记录摘录。发送至 <https://github.com/anthropics/claude-code/issues>（非敏感内容）或 <mailto:security@anthropic.com>（需保密内容）。

不要因为短暂的提醒而对仓库中的文件进行清理；它们不是传播载体。

## 安全资源

- **AgentShield**：分析你的代理配置以发现漏洞 — `npx ecc-agentshield scan`
- **安全指南**：[代理安全性简明指南](../../the-security-guide.md)
- **供应链事件响应**：[npm/GitHub Actions 指南](../security/supply-chain-incident-response.md)
- **OWASP MCP Top 10**：[owasp.org/www-project-mcp-top-10](https://owasp.org/www-project-mcp-top-10/)
- **OWASP 代理应用 Top 10**：[genai.owasp.org](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/)
