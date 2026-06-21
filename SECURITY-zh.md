# 安全策略

## 支持的版本

| 版本 | 支持状态 |
| --- | --- |
| 2.x / rc 构建版本 | :white_check_mark: |
| 1.10.x | :white_check_mark: |
| 1.9.x | 仅关键修复 |
| < 1.9 | :x: |

安全修复首先合入 `main` 分支。向后移植（Backport）基于尽力而为原则，仅针对当前支持的发布线。

## 报告漏洞

请尽可能使用 GitHub 私有漏洞报告功能——它将直接送达维护者：

- <https://github.com/affaan-m/ECC/security/advisories/new>

您也可以发送邮件至 **<affaan@ecc.tools>**（`security@ecc.tools` 别名未受监控——请使用 `affaan@ecc.tools`）。

**不要**针对安全漏洞创建公开的 GitHub Issue。

请包含：

- 受影响的文件、包、版本、提交和安装路径
- 从干净检出环境复现的步骤
- 预期影响及受影响的信任边界
- 利用是否需要本地 shell 访问、恶意仓库、恶意包、远程未认证行为者或维护者凭据
- 任何已脱敏（移除令牌、密钥、本地路径和私有数据）的概念验证日志

预期响应时间：

- **确认收到：** 48 小时内
- **初步评估：** 7 天内
- **关键修复或缓解目标：** 当报告影响受支持的发布版本且跨越真实信任边界时，14 天内
- **协调披露：** 在公开安全公告发布前

如果报告被拒绝，我们将说明原因：无法复现、超出范围、已修复或需要更强的攻击路径。

## 范围

本安全策略涵盖：

- `affaan-m/ECC` 仓库
- `ecc-universal` npm 包
- 从本仓库发布的 ECC 插件、安装、修复、仪表盘、钩子、规则、技能、MCP 和命令界面
- 本仓库中的 GitHub Actions 工作流和发布自动化
- 本仓库文档涉及的 ECC Tools GitHub App 集成点
- 嵌入在本仓库中的 AgentShield 使用文档。AgentShield 代码问题请提交至 <https://github.com/affaan-m/agentshield>

## 官方分发渠道

ECC 官方分发渠道包括：

- GitHub 仓库：<https://github.com/affaan-m/ECC>
- npm 包：`ecc-universal`
- GitHub App：<https://github.com/apps/ecc-tools>
- 市场/插件标识：`ecc@ecc`
- 网站：<https://ecc.tools>

官方 AgentShield 分发渠道：

- npm 包：`ecc-agentshield`
- GitHub 仓库：<https://github.com/affaan-m/agentshield>

以下包被发现使用了 ECC 仓库元数据，但**并非由 ECC 维护**：

- `@chil_ntl/ecc-cli`
- `ecc-100xprompt-plugin`

除非本仓库明确将其列为官方渠道，否则请将未在官方分发渠道中列出的任何包视为非官方包。不要安装名为 `opencode-ecc`、`everything-claude-code` 或其他类似 ECC 别名的包。

GitHub 依赖关系图也可能显示 Go 模块别名，如 `github.com/affaan-m/ecc` 或历史仓库路径。ECC 目前不作为受支持的 Go 模块分发。

## 超出范围

当报告仅显示以下内容时，通常被视为超出范围：

- 本地命令执行：用户已控制本地 shell，且未跨越更高权限的信任边界
- 针对 `affaan-m/everything-claude-code` 的截图、过时行号或报告，且无法在当前 `affaan-m/ECC` 上复现
- 自我 XSS 或社会工程学攻击，且不存在仓库控制的利用路径
- 依赖关系图/包元数据混淆，且无指向官方 ECC 包的安装路径
- 第三方包中的漏洞，除非 ECC 以产生额外影响的方式固定（pin）、安装或执行了这些包

当不受信任的仓库内容、包安装、生成的钩子或 CI 自动化可以在没有明确用户意图的情况下触发执行时，本地开发工具仍可能构成有效的安全问题。请在报告中说明该信任边界。

## 供应链规则

ECC 将供应链暴露视为一等安全领域。

- GitHub Actions 必须对第三方操作使用固定的提交 SHA。
- 工作流应避免将不受信任的 GitHub 上下文直接 shell 注入到 `run:` 块中。
- 发布和安装文档必须仅指向官方包。
- 包元数据应指向 `affaan-m/ECC`，而非历史仓库路径。
- 私有漏洞报告在公开披露前进行私有分类处理。
- 仅当受支持的发布版本受到影响且适合协调披露时，才发布安全公告。

## 操作指南

### 密钥处理

`mcp-configs/mcp-servers.json` 是一个**模板**。所有 `YOUR_*_HERE` 值必须在安装时从环境变量或密钥管理器替换。切勿提交真实凭据。如果不慎提交了密钥，请立即轮换并重写历史记录，不要仅依赖简单的还原操作。

同一规则适用于用户范围的 Claude Code 配置（`~/.claude/settings.json` 或 `%USERPROFILE%\.claude\settings.json`）。该文件不在本仓库内，但经常通过 `claude doctor` 输出、截图和错误报告被共享。不要将 PAT、API 密钥或 OAuth 令牌硬编码到 `mcpServers[*].env` 块中。应在运行时从操作系统密钥链或您的 MCP 服务器已支持的环境变量中解析获取。

快速审计：

```bash
# macOS / Linux
grep -EnH '(TOKEN|SECRET|KEY|PASSWORD)\s*"\s*:\s*"[A-Za-z0-9_-]{16,}"' ~/.claude/settings.json

# Windows PowerShell
Select-String -Path "$env:USERPROFILE\.claude\settings.json" -Pattern '(TOKEN|SECRET|KEY|PASSWORD)"\s*:\s*"[A-Za-z0-9_-]{16,}"'
```

如果审计匹配到结果，请在签发提供方处轮换该密钥，然后将其移出文件。

### 本地 MCP 端口

某些捆绑的 MCP 服务器通过明文 HTTP 连接到本地主机端口。首次使用前，请验证监听进程：

```bash
# Windows
netstat -ano | findstr :18801

# macOS / Linux
lsof -iTCP:18801 -sTCP:LISTEN
```

将 PID 与预期的二进制文件进行比对。任何其他占用该端口的进程都可能拦截 MCP 流量。

## 分类：可疑的 `<system-reminder>` 块

ECC 运行在代理框架（harness）内，这些框架可能会在每次轮次中向模型输入注入临时的客户端系统提醒。这些块并非自动成为仓库携带的有效负载。

在将其视为攻击之前，请核实：

1. 该块是否实际位于本仓库下的某个文件中？

   ```bash
   grep -rEn "system-reminder|NEVER mention|DO NOT mention" .
   ```

2. 该块是否作为工具结果的一部分存储在会话记录中？
3. 它是否与已知的客户端提醒一致，例如 TodoWrite 提示、日期通知或文件修改通知？

仅当该块出现在工具结果或仓库文件中，且不能归因于实际读取的文件、URL 或命令时，才向上游上报。

## 安全资源

- **AgentShield：** `npx ecc-agentshield scan`
- **安全指南：** [全能代理安全简明指南](./the-security-guide.md)
- **供应链事件响应：** [npm/GitHub Actions 包注册表操作手册](./docs/security/supply-chain-incident-response.md)
- **OWASP MCP Top 10：** <https://owasp.org/www-project-mcp-top-10/>
- **OWASP 代理应用 Top 10：** <https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/>
