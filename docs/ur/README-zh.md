---
translated_from: README.md
translated_at: 2026-06-22
---

**语言:** [English](../../README.md) | [اردو](README.md) | [Deutsch](../de-DE/README.md) | [Português (Brasil)](../pt-BR/README.md) | [简体中文](../../README.zh-CN.md) | [繁體中文](../zh-TW/README.md) | [日本語](../ja-JP/README.md) | [한국어](../ko-KR/README.md) | [Türkçe](../tr/README.md) | [Русский](../ru/README.md) | [Tiếng Việt](../vi-VN/README.md) | [ไทย](../th/README.md)

# ECC

![ECC - 面向智能体工作 (Agentic Work) 的交互网络原生 (Harness-Native) 操作系统](../../assets/hero.png)

[![Stars](https://img.shields.io/endpoint?url=https%3A%2F%2Fapi.ecc.tools%2Fbadge%2Fstars&style=flat)](https://github.com/affaan-m/ECC/stargazers)
[![Forks](https://img.shields.io/endpoint?url=https%3A%2F%2Fapi.ecc.tools%2Fbadge%2Fforks&style=flat)](https://github.com/affaan-m/ECC/network/members)
[![Contributors](https://img.shields.io/github/contributors/affaan-m/ECC?style=flat)](https://github.com/affaan-m/ECC/graphs/contributors)
[![npm ecc-universal](https://img.shields.io/npm/dw/ecc-universal?label=ecc-universal%20weekly%20downloads&logo=npm)](https://www.npmjs.com/package/ecc-universal)
[![npm ecc-agentshield](https://img.shields.io/npm/dw/ecc-agentshield?label=ecc-agentshield%20weekly%20downloads&logo=npm)](https://www.npmjs.com/package/ecc-agentshield)
[![GitHub App Install](https://img.shields.io/endpoint?url=https%3A%2F%2Fapi.ecc.tools%2Fbadge%2Finstalls&logo=github)](https://github.com/marketplace/ecc-tools)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](../../LICENSE)
![Shell](https://img.shields.io/badge/-Shell-4EAA25?logo=gnu-bash&logoColor=white)
![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/-Python-3776AB?logo=python&logoColor=white)
![Go](https://img.shields.io/badge/-Go-00ADD8?logo=go&logoColor=white)
![Java](https://img.shields.io/badge/-Java-ED8B00?logo=openjdk&logoColor=white)
![Perl](https://img.shields.io/badge/-Perl-39457E?logo=perl&logoColor=white)
![Markdown](https://img.shields.io/badge/-Markdown-000000?logo=markdown&logoColor=white)

> **182K+ Stars** | **28K+ Forks** | **170+ 贡献者 (Contributors)** | **12+ 语言生态系统 (Language Ecosystem)** | **Anthropic Hackathon 冠军 (Winner)**

---

<div align="center">

**语言 / Language / 语言**

[English](../../README.md) | [**اردو**](README.md) | [Deutsch](../de-DE/README.md) | [Português (Brasil)](../pt-BR/README.md) | [简体中文](../../README.zh-CN.md) | [繁體中文](../zh-TW/README.md) | [日本語](../ja-JP/README.md) | [한국어](../ko-KR/README.md) | [Türkçe](../tr/README.md) | [Русский](../ru/README.md) | [Tiếng Việt](../vi-VN/README.md) | [ไทย](../th/README.md)

</div>

---

**面向智能体工作 (Agentic Work) 的交互网络原生 (Harness-Native) 操作系统。由 Anthropic Hackathon 冠军打造。**

不仅仅是配置。这是一个完整的系统：技能 (skills)、直觉 (instincts)、内存优化 (Memory Optimization)、持续学习 (Continuous Learning)、安全扫描 (Security Scanning) 和以研究为先的开发 (Research-First Development)。经过 10 多个月的日常深入使用，打造出生产就绪 (Production-Ready) 的代理 (agents)、技能 (skills)、钩子 (hooks)、规则 (rules)、MCP 配置 (MCP Configurations) 和遗留命令垫片 (Legacy Command Shims)。

运行在 **Claude Code**、**Codex**、**Cursor**、**OpenCode**、**Gemini**、**Zed**、**GitHub Copilot** 和其他 AI 代理交互中介 (AI Agent Harnesses) 之上。

ECC v2.0.0-rc.1 在此可复用层上添加了公开的 Hermes 操作器故事 (Operator Story)：从 [Hermes 设置指南](../../docs/HERMES-SETUP.md) 开始，然后查看 [rc.1 发布说明](../../docs/releases/2.0.0-rc.1/release-notes.md) 和 [跨交互中介架构 (Cross-Harness Architecture)](../../docs/architecture/cross-harness.md)。

---

<table>
<tr>
<td width="25%" align="center">
  <a href="https://ecc.tools/pricing">
    <strong> ECC Pro</strong><br />
    <sub>私有仓库 (Private Repos) · GitHub App · $19/席位/月</sub>
  </a>
</td>
<td width="25%" align="center">
  <a href="https://github.com/sponsors/affaan-m">
    <strong> 赞助 (Sponsor)</strong><br />
    <sub>资助开源 (OSS) · 从 $5/月起</sub>
  </a>
</td>
<td width="25%" align="center">
  <a href="https://github.com/affaan-m/ECC/discussions">
    <strong> 社区 (Community)</strong>
    <br />
    <sub>讨论 (Discussions) · 问答 (Q&A) · 展示与讲述 (Show & Tell)</sub>
  </a>
</td>
<td width="25%" align="center">
  <a href="https://github.com/apps/ecc-tools">
    <strong> GitHub App</strong><br />
    <sub>安装 (Install) · PR 审计 (Audits) · 免费层 (Free Tier)</sub>
  </a>
</td>
</tr>
</table>

<sub>**OSS 保持免费。** 此仓库永久使用 MIT 许可证。ECC Pro 是为私有仓库提供的托管 GitHub App。<a href="https://github.com/sponsors/affaan-m">赞助者 (Sponsors)</a> 和 <a href="https://ecc.tools/pricing">Pro 订阅者 (Subscribers)</a> 资助这项工作。</sub>

---

## 指南 (Guides)

此仓库仅包含原始代码。指南解释了一切。

| 主题 (Topic) | 你将学到什么 (What You'll Learn) |
| ----- | --------------- |
| 令牌优化 (Token Optimization) | 模型选择 (Model Selection)、精简系统提示 (System Prompt Reduction)、后台进程 (Background Processes) |
| 内存持久化 (Memory Persistence) | 在会话之间保存/加载上下文的钩子 (Hooks) |
| 持续学习 (Continuous Learning) | 自动从会话中提取模式 (Patterns) |
| 验证循环 (Validation Loops) | 检查点 (Checkpoint) 与持续评估 (Continuous Evals)、评分器类型 (Grader Types) |
| 并行化 (Parallelization) | Git 工作树 (Worktrees)、级联方法 (Cascade Method)、何时扩展实例 (Scale Instances) |
| 子代理编排 (Subagent Orchestration) | 上下文问题 (Context Problem)、迭代检索模式 (Iterative Retrieval Pattern) |

---

## 快速开始 (Quick Start)

2 分钟以内即可开始：

### 仅选择一个路径

大多数 Claude Code 用户应仅使用一个安装路径：

- **推荐默认：** 安装 Claude Code 插件 (Plugin)，然后仅复制你真正需要的规则文件夹 (Rule Folders)。
- **仅当你想要更多控制时**才使用手动安装程序 (Manual Installer)。
- **不要混合安装方式。** 最常见的错误设置是：先 `/plugin install`，然后 `install.sh --profile full`。

### 步骤 1：安装插件（推荐）

```bash
# مارکیٹ پلیس شامل کریں
/plugin marketplace add https://github.com/affaan-m/ECC

# پلگ ان انسٹال کریں
/plugin install ecc@ecc
```

### 步骤 2：安装规则（如果需要）

```bash
# ریپو کلون کریں
git clone https://github.com/affaan-m/ECC.git
cd ECC

# ECC-owned نیم اسپیس میں rules کاپی کریں
mkdir -p ~/.claude/rules/ecc
cp -R rules/common ~/.claude/rules/ecc/
cp -R rules/typescript ~/.claude/rules/ecc/  # اپنی زبان منتخب کریں
```

### 步骤 3：开始使用

```bash
# Skills بنیادی workflow سطح ہیں
/ecc:plan "یوزر تصدیق شامل کریں"

# دستیاب commands چیک کریں
/plugin list ecc@ecc
```

**搞定！** 你现在可以访问 61 个代理 (agents)、246 个技能 (skills) 和 76 个遗留命令垫片 (legacy command shims)。

### 仪表盘 GUI (Dashboard GUI)

```bash
npm run dashboard
# یا
python3 ./ecc_dashboard.py
```

---

## 内部结构 (What's Inside)

此仓库是一个 **Claude Code 插件 (Plugin)** — 直接安装或手动复制组件。

```
ECC/
├── agents/           # 60 مخصوص subagents
├── skills/           # Workflow تعریفیں اور ڈومین علم
├── commands/         # Slash-entry compatibility
├── rules/            # ہمیشہ پیروی کرنے والی ہدایات
├── hooks/            # Trigger-based آٹومیشن
├── scripts/          # Cross-platform Node.js اسکرپٹس
└── tests/            # ٹیسٹ سوئٹ
```

---

## 该用哪个代理 (Which Agent Should I Use)?

| 我想要... | 使用此级别 | 代理 (Agent) |
| --------------- | ------------------- | ----- |
| 规划新功能 (Feature) | `/ecc:plan "添加 Auth"` | planner |
| 设计系统架构 | `/ecc:plan` + architect agent | architect |
| 先写测试再写代码 | `tdd-workflow` skill | tdd-guide |
| 审查已写代码 | `/code-review` | code-reviewer |
| 修复构建失败 | `/build-fix` | build-error-resolver |
| 查找安全漏洞 | `/security-scan` | security-reviewer |
| 移除不必要的代码 | `/refactor-clean` | refactor-cleaner |
| 更新文档 | `/update-docs` | doc-updater |
| Python 代码审查 | `/python-review` | python-reviewer |

---

## AgentShield — 安全审计员 (Security Auditor)

在 Claude Code Hackathon (Cerebral Valley x Anthropic) 中构建。1282 个测试，98% 覆盖率，102 条静态分析规则 (Static Analysis Rules)。

```bash
# فوری اسکین (کوئی انسٹال ضروری نہیں)
npx ecc-agentshield scan

# محفوظ مسائل خودکار طریقے سے ٹھیک کریں
npx ecc-agentshield scan --fix

# تین Opus 4.6 agents کے ساتھ گہرا تجزیہ
npx ecc-agentshield scan --opus --stream
```

**扫描内容：** CLAUDE.md、settings.json、MCP 配置、钩子 (hooks)、代理定义 (agent definitions) 和技能 (skills) — 5 个类别：秘密检测 (Secrets Detection)（14 种模式）、权限审计 (Permission Auditing)、钩子注入分析 (Hook Injection Analysis)、MCP 服务器风险评估 (MCP Server Risk Profiling) 和代理配置审查 (Agent Config Review)。

---

## 要求 (Requirements)

- **Claude Code CLI v2.1.0 或更高版本**

```bash
# اپنا ورژن چیک کریں
claude --version
```

---

## 运行测试 (Running Tests)

```bash
# تمام ٹیسٹ چلائیں
node tests/run-all.js
```

---

## 贡献 (Contributing)

**欢迎并鼓励贡献。**

如果你有以下内容，请贡献：
- 有用的代理 (agents) 或技能 (skills)
- 巧妙的钩子 (hooks)
- 更好的 MCP 配置 (MCP Configurations)
- 更好的规则 (rules)

详情请查看 [CONTRIBUTING.md](../../CONTRIBUTING.md)。

### 贡献创意 (Ideas for Contributions)

- 语言特定技能 (Rust, C#)
- 框架特定配置 (Rails, FastAPI)
- DevOps 代理 (Kubernetes, Terraform, AWS)
- 测试策略
- 领域特定知识 (ML, 数据工程)

---

## 跨平台支持 (Cross-Platform Support)

此插件完全支持 **Windows、macOS 和 Linux**，并与主流 IDE（Cursor、Zed、OpenCode）和 CLI 交互中介 (CLI Harnesses) 紧密集成。所有钩子和脚本已用 Node.js 重写，以实现最大兼容性。

---

## Hook 运行时控制 (Hook Runtime Controls)

```bash
# Hook strictness پروفائل (ڈیفالٹ: standard)
export ECC_HOOK_PROFILE=standard

# مخصوص hooks عارضی طور پر غیر فعال کریں
export ECC_DISABLED_HOOKS="pre:bash:tmux-reminder,post:edit:typecheck"

# SessionStart کے لیے سیاق و سباق محدود کریں
export ECC_SESSION_START_MAX_CHARS=4000

# SessionStart سیاق و سباق مکمل طور پر غیر فعال کریں
export ECC_SESSION_START_CONTEXT=off
```

---

## 常见问题 (FAQ)

**如何检查安装了哪些代理/命令？**

```bash
/plugin list ecc@ecc
```

**我的钩子不工作 / 出现 "Duplicate hooks file" 错误**

不要在 `.claude-plugin/plugin.json` 中添加 `"hooks"` 字段。Claude Code v2.1+ 会自动加载 `hooks/hooks.json`。

**我可以只使用部分组件来使用 ECC 吗？**

可以。使用方法 2（手动安装）并只复制你需要的：

```bash
# صرف agents
cp agents/*.md ~/.claude/agents/

# صرف rules
mkdir -p ~/.claude/rules/ecc/
cp -r rules/common ~/.claude/rules/ecc/
```

**它是否适用于 Cursor / OpenCode / Codex？**

是的。ECC 是跨平台的 — 适用于 Claude Code、Cursor、OpenCode、Codex、GitHub Copilot、Gemini、Zed 等。

---

## 许可证 (License)

MIT 许可证 — 查看 [LICENSE](../../LICENSE)
