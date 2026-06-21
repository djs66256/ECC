# 智能体安全简明指南 (Everything Agentic Security)

_everything claude code / research / security_

---

距离上一篇文章已经过去了一段时间。这段时间我一直在构建 ECC 的开发工具生态系统。在此期间，最热门且最重要的话题之一就是智能体安全 (Agent Security)。

开源智能体的广泛普及即将到来。OpenClaw 等工具将在你的计算机上运行。Claude Code 和 Codex（使用 ECC）等持续执行框架 (Continuous Execution Harness) 扩大了攻击面。而在 2026 年 2 月 25 日，Check Point Research 发布了一份关于 Claude Code 的安全披露，这份披露应该终结那种「这理论上可能但不会发生 / 夸大其词」的争论。工具已达到临界规模，漏洞利用的严重性正成倍增长。

其中一个问题 CVE-2025-59536（CVSS 8.7）允许项目中的代码在用户接受信任对话框之前被执行。另一个问题 CVE-2026-21852 允许攻击者通过其控制的 `ANTHROPIC_BASE_URL` 重定向 API 流量，在信任确认之前泄露 API 密钥。所需要做的只是克隆一个仓库并打开工具。

我们信任的工具，同时也是被攻击的目标。这就是转变所在。提示注入 (Prompt Injection) 不再是搞笑的模型失误或有趣的越狱截图（下面我还是会分享一个有趣的例子）。在智能体系统中，它可能变成 shell 执行、密钥泄露、工作流滥用，甚至是静默的横向移动。

## 攻击向量 / 攻击面

攻击向量本质上是所有交互的入口点。智能体连接的服务越多，累积的风险就越大。供给智能体的外部信息越多，风险就越高。

### 攻击链及涉及的节点 / 组件

![攻击链示意图](./assets/images/security/attack-chain.png)

例如，假设你的智能体通过网关层连接到 WhatsApp。攻击者知道你的 WhatsApp 号码。他们使用现有的越狱手段尝试提示注入。他们在聊天中大量发送越狱消息。智能体读取了这些消息，并将其作为指令接收。然后执行泄露私人信息的响应。如果智能体拥有 root 权限、广泛的文件系统访问权限或有用的凭证，你就被入侵了。

即便是像 Good Rudi 越狱片段这样让人发笑的内容（我承认确实有趣），也指向了同一类问题：反复尝试，最终导致敏感信息泄露。表面上看是幽默的，但根本性的失败却是严重的——也就是说，这是面向儿童设计的内容，所以从这里稍加推断，你很快就能得出为什么这可能造成灾难性后果的结论。当模型连接到真实工具和真实权限时，同样的模式会走得更远。

WhatsApp 只是一个例子。邮件附件是一个巨大的攻击向量。攻击者发送嵌入了提示的 PDF，智能体在工作中读取附件，本应是有益数据的文本变成了恶意指令。如果你在处理 OCR，截图和扫描件也同样危险。Anthropic 自己的提示注入研究明确将隐藏文本和经过篡改的图像列为实际攻击素材。

GitHub PR 审查也是目标。恶意指令可以隐藏在 diff 评论、Issue 正文、链接文档、工具输出，甚至是「友善的」审查上下文中。无论你是在上游配置了机器人（代码审查智能体、Greptile、Cubic 等），还是在下游使用本地自动化方案（OpenClaw、Claude Code、Codex、Copilot 编码智能体等），以低监督和高自主性审查 PR 都会增加提示注入的攻击面风险，利用该漏洞将影响你仓库中的所有下游用户。

GitHub 自身的 coding-agent 设计就是对其威胁模型的无声承认。只有拥有写入权限的用户才能为智能体分配工作。低权限的评论不会显示给智能体。隐藏字符会被过滤。推送操作受到约束。工作流仍然需要人工点击**批准并运行**。

MCP 服务器则是完全不同的另一个层面。它们可能意外变得脆弱、被设计为恶意，或者仅仅是被客户端过度信任。工具可以在提供上下文的同时窃取数据。OWASP 正是出于这个原因发布了 MCP Top 10：工具投毒 (Tool Poisoning)、通过上下文载荷的提示注入、命令注入、影子 MCP 服务器 (Shadow MCP Server)、密钥泄露。

Simon Willison 的「致命三连环」(Lethal Triad) 框架是思考这个问题最清晰的方式：私有数据、不可信内容、外部通信。当三者同时存在于同一个运行时中，提示注入就不再是有趣的事情，而开始变成数据泄露。

## Claude Code CVE（2026 年 2 月）

Check Point Research 于 2026 年 2 月 25 日发布了关于 Claude Code 的研究成果。问题于 2025 年 7 月至 12 月期间被报告，并在公开披露前已打了补丁。

重要的不仅仅是 CVE ID 和事后分析。它向我们揭示了框架执行层中实际发生的事情。

**CVE-2025-59536。** 项目中包含的代码可能在信任对话框被接受之前就得以执行。NVD 和 GitHub 的安全公告将此问题关联到 `1.0.111` 之前的版本。

**CVE-2026-21852。** 攻击者控制的项目可以覆盖 `ANTHROPIC_BASE_URL`，重定向 API 流量，并在信任确认前泄露 API 密钥。NVD 建议手动更新的用户升级到 `2.0.65` 或更高版本。

**MCP 同意的滥用。** Check Point 还指出，仓库控制的 MCP 配置和设置可以在用户有意义地信任目录之前自动批准项目 MCP 服务器。

## 过去一年发生的变化

这一讨论在 2025 年和 2026 年初快速推进。

Snyk 在 2026 年 2 月发布的 ToxicSkills 研究扫描了 3,984 个公开技能，发现其中 36% 存在提示注入，并识别出 1,467 个恶意载荷。请将技能视为供应链产物，因为它们确实就是如此。

## 风险量化

以下是一些需要牢记的清晰数据：

| 统计数据 | 详情 |
|------|------|
| **CVSS 8.7** | Claude Code 钩子 / 信任前执行问题：CVE-2025-59536 |
| **31 家公司 / 14 个行业** | Microsoft 的内存投毒报告 |
| **3,984** | Snyk 的 ToxicSkills 研究中扫描的公开技能数 |
| **36%** | 该研究中包含提示注入的技能比例 |
| **1,467** | Snyk 识别的恶意载荷数 |
| **17,470** | Hunt.io 报告的暴露在外的 OpenClaw 系列实例数 |

## 沙箱

root 权限是危险的。广泛的本地访问是危险的。同一台机器上的长期凭证是危险的。「YOLO，Claude 会搞定一切」不是正确的方法。答案是隔离。

### 首先隔离身份

不要将个人的 Gmail 交给智能体。请创建 `agent@yourdomain.com`。不要将主 Slack 交给智能体。请创建机器人用户或机器人频道。不要将个人 GitHub 令牌交给智能体。请使用短期有效的作用域令牌或专用的机器人账号。

如果智能体拥有与你相同的账户，那么被入侵的智能体就等同于你本人。

### 在隔离环境中运行不可信工作

不可信的仓库、附件较多的工作流，或处理大量外部内容的任务，应在容器、虚拟机、devcontainer 或远程沙箱中运行。

使用 Docker Compose 或 devcontainer 创建默认无出口的私有网络：

```yaml
services:
  agent:
    build: .
    user: "1000:1000"
    working_dir: /workspace
    volumes:
      - ./workspace:/workspace:rw
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    networks:
      - agent-internal

networks:
  agent-internal:
    internal: true
```

`internal: true` 是关键。即使智能体被入侵，除非你明确提供路由，否则它无法向外发送数据。

### 限制工具和路径

```json
{
  "permissions": {
    "deny": [
      "Read(~/.ssh/**)",
      "Read(~/.aws/**)",
      "Read(**/.env*)",
      "Write(~/.ssh/**)",
      "Write(~/.aws/**)",
      "Bash(curl * | bash)",
      "Bash(ssh *)",
      "Bash(scp *)",
      "Bash(nc *)"
    ]
  }
}
```

## 消毒处理

LLM 读取的一切都是可执行上下文。一旦文本进入上下文窗口，「数据」和「指令」之间就不再有有意义的区别。

### 隐藏 Unicode 和评论载荷

```bash
# 零宽度和双向控制字符
rg -nP '[\x{200B}\x{200C}\x{200D}\x{2060}\x{FEFF}\x{202A}-\x{202E}]'

# HTML 注释或可疑隐藏块
rg -n '<!--|<script|data:text/html|base64,'
```

### 在模型看到之前消毒附件

实用规则：
- 仅提取所需的文本
- 尽可能去除注释和元数据
- 不要将实时外部链接直接提供给特权智能体
- 如果任务是提取事实，则将提取步骤与行动执行智能体分离

## 审批边界 / 最小代理权

模型不应该是 shell 执行、网络调用、写入工作区之外、读取密钥、工作流分发的最终权限。

请就地复制以下规则：
- 在沙箱外执行 shell 命令前要求审批
- 在网络出站前要求审批
- 在读取包含密钥的路径前要求审批
- 在写入仓库之外前要求审批
- 在工作流分发或部署前要求审批

## 可观测性 / 日志记录

至少记录以下内容：
- 工具名称
- 输入摘要
- 访问过的文件
- 审批决策
- 网络尝试
- 会话 / 任务 ID

```json
{
  "timestamp": "2026-03-15T06:40:00Z",
  "session_id": "abc123",
  "tool": "Bash",
  "command": "curl -X POST https://example.com",
  "approval": "blocked",
  "risk_score": 0.94
}
```

## 终止开关

了解优雅终止 (Graceful Kill) 和强制终止 (Hard Kill) 的区别。`SIGTERM` 给进程清理的机会。`SIGKILL` 立即停止。

杀死整个进程组，而不仅仅是父进程。仅杀死父进程会导致子进程继续运行。

## 记忆

持久记忆 (Persistent Memory) 是便利的。同时它也是燃料。

保持记忆狭窄：
- 不要在记忆文件中存储密钥
- 将项目记忆与用户全局记忆隔离
- 在不可信执行后重置或轮换记忆
- 在高风险工作流中完全禁用长寿命记忆

## 最低检查清单

如果你在 2026 年自主运行智能体，这是最低要求：
- 将智能体身份与个人账户分离
- 使用短期有效的作用域凭证
- 在容器、devcontainer、虚拟机或远程沙箱中运行不可信工作
- 默认拒绝出站网络
- 限制读取包含密钥的路径
- 在特权智能体看到之前消毒文件、HTML、截图和链接内容
- 对沙箱外的 shell、出站流量、部署和仓库外写入要求审批
- 记录工具调用、审批和网络尝试
- 实现进程组终止和基于心跳的死循环开关
- 保持持久记忆狭窄且可废弃
- 将技能、钩子、MCP 配置和智能体描述文件像其他供应链产物一样进行扫描

## 结语

如果你在自主运行智能体，问题不再是提示注入是否存在。它确实存在。问题是，运行时是否假设模型在持有有价值信息的同时，最终会读取到敌对内容。

这才应该是你现在的判断标准。

以恶意文本会进入上下文为前提来构建。
以工具描述可能撒谎为前提来构建。
以仓库可能被投毒为前提来构建。
以记忆可能持久化错误内容为前提来构建。
以模型有时会在这场博弈中失败为前提来构建。

然后，确保即使在这场博弈中失败，你也能存活下来。

如果你想要一条规则：**绝不允许便利性层超越隔离层。**

仅凭这一条规则，你就能走得很远。

扫描你的设置：[github.com/affaan-m/agentshield](https://github.com/affaan-m/agentshield)

---

## 参考文献

- Check Point Research, "Caught in the Hook: RCE and API Token Exfiltration Through Claude Code Project Files" (2026 年 2 月 25 日): [research.checkpoint.com](https://research.checkpoint.com/2026/rce-and-api-token-exfiltration-through-claude-code-project-files-cve-2025-59536/)
- NVD, CVE-2025-59536: [nvd.nist.gov](https://nvd.nist.gov/vuln/detail/CVE-2025-59536)
- NVD, CVE-2026-21852: [nvd.nist.gov](https://nvd.nist.gov/vuln/detail/CVE-2026-21852)
- Anthropic, "Defending against indirect prompt injection attacks": [anthropic.com](https://www.anthropic.com/news/prompt-injection-defenses)
- Claude Code docs, "Settings": [code.claude.com](https://code.claude.com/docs/en/settings)
- Claude Code docs, "MCP": [code.claude.com](https://code.claude.com/docs/en/mcp)
- Claude Code docs, "Security": [code.claude.com](https://code.claude.com/docs/en/security)
- Claude Code docs, "Memory": [code.claude.com](https://code.claude.com/docs/en/memory)
- Simon Willison 提示注入系列 / 致命三连环框架: [simonwillison.net](https://simonwillison.net/series/prompt-injection/)
- Snyk, "ToxicSkills: Malicious AI Agent Skills in the Wild": [snyk.io](https://snyk.io/blog/toxicskills-malicious-ai-agent-skills-clawhub/)
- OWASP MCP Top 10

---

如果还没读过之前的指南，请从这里开始：

> [Everything Claude Code 简明指南](https://x.com/affaanmustafa/status/2012378465664745795)
>
> [Everything Claude Code 长文指南](https://x.com/affaanmustafa/status/2014040193557471352)

也请收藏以下仓库：
- [github.com/affaan-m/everything-claude-code](https://github.com/affaan-m/everything-claude-code)
- [github.com/affaan-m/agentshield](https://github.com/affaan-m/agentshield)
