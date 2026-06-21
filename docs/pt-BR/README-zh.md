**语言:** [English](../../README.md) | [简体中文](../../README.zh-CN.md) | [繁體中文](../zh-TW/README.md) | [日本語](../ja-JP/README.md) | [한국어](../ko-KR/README.md) | Português (Brasil) | [Türkçe](../tr/README.md) | [Русский](../ru/README.md) | [Tiếng Việt](../vi-VN/README.md) | [ไทย](../th/README.md) | [Deutsch](../de-DE/README.md)

# Everything Claude Code

[![Stars](https://img.shields.io/github/stars/affaan-m/everything-claude-code?style=flat)](https://github.com/affaan-m/everything-claude-code/stargazers)
[![Forks](https://img.shields.io/github/forks/affaan-m/everything-claude-code?style=flat)](https://github.com/affaan-m/everything-claude-code/network/members)
[![Contributors](https://img.shields.io/github/contributors/affaan-m/everything-claude-code?style=flat)](https://github.com/affaan-m/everything-claude-code/graphs/contributors)
[![npm ecc-universal](https://img.shields.io/npm/dw/ecc-universal?label=ecc-universal%20weekly%20downloads&logo=npm)](https://www.npmjs.com/package/ecc-universal)
[![npm ecc-agentshield](https://img.shields.io/npm/dw/ecc-agentshield?label=ecc-agentshield%20weekly%20downloads&logo=npm)](https://www.npmjs.com/package/ecc-agentshield)
[![GitHub App Install](https://img.shields.io/endpoint?url=https%3A%2F%2Fapi.ecc.tools%2Fbadge%2Finstalls&logo=github)](https://github.com/marketplace/ecc-tools)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](../../LICENSE)
![Shell](https://img.shields.io/badge/-Shell-4EAA25?logo=gnu-bash&logoColor=white)
![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/-Python-3776AB?logo=python&logoColor=white)
![Go](https://img.shields.io/badge/-Go-00ADD8?logo=go&logoColor=white)
![Java](https://img.shields.io/badge/-Java-ED8B00?logo=openjdk&logoColor=white)
![Markdown](https://img.shields.io/badge/-Markdown-000000?logo=markdown&logoColor=white)

> **140K+ Stars** | **21K+ Forks** | **170+ 贡献者** | **12+ 语言生态系统** | **Anthropic Hackathon 获奖项目**

---

<div align="center">

**Idioma / Language / 语言 / Dil / Язык / Ngôn ngữ**

[**English**](../../README.md) | [简体中文](../../README.zh-CN.md) | [繁體中文](../zh-TW/README.md) | [日本語](../ja-JP/README.md) | [한국어](../ko-KR/README.md) | [Português (Brasil)](README.md) | [Türkçe](../tr/README.md) | [Русский](../ru/README.md) | [Tiếng Việt](../vi-VN/README.md) | [ไทย](../th/README.md) | [Deutsch](../de-DE/README.md)

</div>

---

**AI Agent 运行环境 (Harness) 性能优化系统。来自 Anthropic Hackathon 获奖项目。**

不仅仅是配置。这是一个完整的系统：技能 (skills)、本能 (instincts)、内存优化、持续学习、安全扫描和以研究为先的开发模式。经过 10 个多月高强度日常使用构建真实产品的实战打磨，提供可直接用于生产环境的代理 (agents)、钩子 (hooks)、命令 (commands)、规则 (rules) 和 MCP 配置。

适用于 **Claude Code**、**Codex**、**Cursor**、**OpenCode**、**Gemini** 及其他 AI Agent 运行环境 (harnesses)。

---

## 使用指南

本仓库仅包含代码。指南文档解释了所有内容。

<table>
<tr>
<td width="33%">
<a href="https://x.com/affaanmustafa/status/2012378465664745795">
<img src="../../assets/images/guides/shorthand-guide.png" alt="Everything Claude Code 简明指南" />
</a>
</td>
<td width="33%">
<a href="https://x.com/affaanmustafa/status/2014040193557471352">
<img src="../../assets/images/guides/longform-guide.png" alt="Everything Claude Code 完整指南" />
</a>
</td>
<td width="33%">
<a href="https://x.com/affaanmustafa/status/2033263813387223421">
<img src="../../assets/images/security/security-guide-header.png" alt="Everything Agentic Security 简明指南" />
</a>
</td>
</tr>
<tr>
<td align="center"><b>简明指南</b><br/>配置、基础概念、核心理念。<b>请先阅读本篇。</b></td>
<td align="center"><b>完整指南</b><br/>Token 优化、记忆持久化、评估、并行化。</td>
<td align="center"><b>安全指南</b><br/>攻击向量、沙箱隔离、数据清洗、CVE、AgentShield。</td>
</tr>
</table>

| 主题 | 你将学到 |
|--------|----------------------|
| Token 优化 | 模型选择、系统提示精简、后台进程 |
| 记忆持久化 | 自动跨会话保存/加载上下文的钩子 |
| 持续学习 | 从会话中自动提取模式，生成可复用的技能 |
| 验证循环 | 检查点 vs 持续评估、评估器类型、pass@k 指标 |
| 并行化 | Git worktrees、级联方法、何时扩展实例 |
| 子代理编排 | 上下文窗口问题、迭代检索模式 |

---

## 最新动态

### v2.0.0 — Agent 运行环境操作系统 (2026 年 6 月)

2.0 系列稳定版本：261 项技能、控制面板基础层、MCP 清单、worktree 生命周期服务以及 [Discord](https://discord.gg/36yGMHGFbR) 社区。

### v2.0.0-rc.1 — 表面同步、运营工作流与 ECC 2.0 Alpha (2026 年 4 月)

- **公共表面与真实仓库同步** — 元数据、目录计数、插件清单和安装文档现已反映实际交付的 OSS 表面。
- **运营与外部工作流扩展** — `brand-voice`、`social-graph-ranker`、`customer-billing-ops`、`google-workspace-ops` 及相关技能加强了同一系统中的运营轨道。
- **媒体与发布工具** — `manim-video`、`remotion-video-creation` 及社交发布工作流将技术解说与发布纳入同一仓库。
- **框架与产品表面增长** — `nestjs-patterns`、面向 Codex/OpenCode 的更丰富安装表面以及跨运行环境的打包改进，扩展了超越 Claude Code 的使用场景。
- **ECC 2.0 alpha 已存在于仓库中** — `ecc2/` 内基于 Rust 的控制面板已可在本地编译，并暴露 `dashboard`、`start`、`sessions`、`status`、`stop`、`resume` 和 `daemon` 命令。
- **生态系统强化** — AgentShield、ECC Tools 成本控制、计费门户工作以及网站更新仍在围绕核心插件持续交付。

### v1.9.0 — 选择性安装与语言扩展 (2026 年 3 月)

- **选择性安装架构** — 基于清单的安装流水线，包含 `install-plan.js` 和 `install-apply.js`，支持定向组件安装。状态存储 (state store) 追踪已安装内容并支持增量更新。
- **6 个新代理** — `typescript-reviewer`、`pytorch-build-resolver`、`java-build-resolver`、`java-reviewer`、`kotlin-reviewer`、`kotlin-build-resolver` 将语言覆盖扩展到 10 种。
- **新增技能** — `pytorch-patterns` 用于深度学习工作流、`documentation-lookup` 用于 API 参考查询、`bun-runtime` 和 `nextjs-turbopack` 用于现代 JS 工具链，以及 8 项运营领域技能和 `mcp-server-patterns`。
- **会话与状态基础设施** — 基于 SQLite 的状态存储，附带查询 CLI、结构化记录的会话适配器、以及支持自我进化的技能进化基础。
- **编排审查** — 运行环境审计评分改为确定性计算、编排状态和启动器兼容性得到加强、5 层防护防止观察者循环。
- **观察者可靠性** — 通过限流和尾部采样修复内存暴涨、修复沙箱访问、惰性启动逻辑和重入防护。
- **12 个语言生态系统** — 新增 Java、PHP、Perl、Kotlin/Android/KMP、C++ 和 Rust 规则，加入现有的 TypeScript、Python、Go 和通用规则。
- **社区贡献** — 韩语和中文翻译、biome 钩子优化、VideoDB 技能、Evos 运营技能、PowerShell 安装程序、Antigravity IDE 支持。
- **CI 加固** — 修复 19 个测试失败、目录计数校验、安装清单验证、完整测试套件通过。

### v1.8.0 — 运行环境性能系统 (2026 年 3 月)

- **聚焦运行环境发布** — ECC 现在明确定位为 Agent 运行环境性能系统，不仅仅是一套配置包。
- **钩子可靠性审查** — SessionStart 根级回退、Stop 阶段会话摘要、基于脚本的钩子取代脆弱的内联单行命令。
- **钩子运行时控制** — `ECC_HOOK_PROFILE=minimal|standard|strict` 和 `ECC_DISABLED_HOOKS=...`，无需编辑钩子文件即可在运行时控制。
- **新增运行环境命令** — `/harness-audit`、`/loop-start`、`/loop-status`、`/quality-gate`、`/model-route`。
- **NanoClaw v2** — 模型路由、技能热加载、会话分支/搜索/导出/压缩/指标。
- **跨运行环境对等** — 在 Claude Code、Cursor、OpenCode 和 Codex app/CLI 上统一行为。
- **997 项内部测试通过** — 钩子/运行时重构和兼容性更新后完整套件通过。

---

## 快速开始

2 分钟内开始使用：

### 步骤 1：安装插件

```bash
# 添加 marketplace
/plugin marketplace add https://github.com/affaan-m/ECC

# 安装插件
/plugin install ecc@ecc
```

### 步骤 2：安装规则 (必需)

> WARNING: **重要提示：** Claude Code 插件无法自动分发 `rules`。请手动安装：

```bash
# 先克隆仓库
git clone https://github.com/affaan-m/everything-claude-code.git
cd everything-claude-code

# 安装依赖项（请选择你的包管理器）
npm install        # 或：pnpm install | yarn install | bun install

# macOS/Linux
./install.sh typescript    # 或 python 或 golang 或 swift 或 php
# ./install.sh typescript python golang swift php
# ./install.sh --target cursor typescript
# ./install.sh --target antigravity typescript
```

```powershell
# Windows PowerShell
.\install.ps1 typescript   # 或 python 或 golang 或 swift 或 php
# .\install.ps1 typescript python golang swift php
# .\install.ps1 --target cursor typescript
# .\install.ps1 --target antigravity typescript

# npm 兼容性入口点同样支持跨平台
npx ecc-install typescript
```

### 步骤 3：开始使用

```bash
# 尝试一个命令（插件安装方式使用带命名空间的格式）
/ecc:plan "添加用户认证"

# 手动安装（选项 2）使用更短的格式：
# /plan "添加用户认证"

# 查看可用命令
/plugin list ecc@ecc
```

**完成！** 你现在拥有 28 个代理、116 项技能和 59 个命令。

---

## 跨平台支持

此插件现已完全支持 **Windows、macOS 和 Linux**，并与主流 IDE（Cursor、OpenCode、Antigravity）和 CLI 运行环境深度集成。所有钩子和脚本已用 Node.js 重写，以获得最大兼容性。

### 包管理器检测

插件会自动检测你偏好的包管理器（npm、pnpm、yarn 或 bun），优先级如下：

1. **环境变量**：`CLAUDE_PACKAGE_MANAGER`
2. **项目配置**：`.claude/package-manager.json`
3. **package.json**：`packageManager` 字段
4. **锁定文件**：根据 package-lock.json、yarn.lock、pnpm-lock.yaml 或 bun.lockb 检测
5. **全局配置**：`~/.claude/package-manager.json`
6. **回退**：第一个可用的包管理器（pnpm > bun > yarn > npm）

设置首选包管理器：

```bash
# 通过环境变量
export CLAUDE_PACKAGE_MANAGER=pnpm

# 通过全局配置
node scripts/setup-package-manager.js --global pnpm

# 通过项目配置
node scripts/setup-package-manager.js --project bun

# 检测当前配置
node scripts/setup-package-manager.js --detect
```

或在 Claude Code 中使用 `/setup-pm` 命令。

### 钩子运行时控制

使用运行时标志来调整严格程度或临时禁用特定钩子：

```bash
# 钩子严格程度配置（默认：standard）
export ECC_HOOK_PROFILE=standard

# 逗号分隔的钩子 ID 列表以禁用
export ECC_DISABLED_HOOKS="pre:bash:tmux-reminder,post:edit:typecheck"
```

---

## 包含内容

```
everything-claude-code/
|-- agents/           # 28 个用于委派的专业子代理
|-- skills/           # 工作流定义和领域知识
|-- commands/         # 快速执行的斜杠命令
|-- rules/            # 始终遵循的准则（复制到 ~/.claude/rules/）
|-- hooks/            # 基于事件的自动化
|-- scripts/          # 跨平台 Node.js 脚本
|-- tests/            # 测试套件
|-- contexts/         # 系统提示注入上下文
|-- examples/         # 示例配置和会话
|-- mcp-configs/      # MCP 服务器配置
```

---

## 生态系统工具

### 技能创建器

两种从仓库生成 Claude Code 技能的模式：

#### 选项 A：本地分析（内置）

使用 `/skill-create` 命令进行本地分析，无需外部服务：

```bash
/skill-create                    # 分析当前仓库
/skill-create --instincts        # 同时为持续学习生成 instincts
```

#### 选项 B：GitHub App（高级）

适用于高级功能（10k+ 提交、自动 PR、团队共享）：

[安装 GitHub App](https://github.com/apps/skill-creator) | [ecc.tools](https://ecc.tools)

### AgentShield — 安全审计工具

> 在 Claude Code Hackathon（Cerebral Valley x Anthropic，2026 年 2 月）上构建。1282 项测试，98% 覆盖率，102 条静态分析规则。

```bash
# 快速扫描（无需安装）
npx ecc-agentshield scan

# 自动修复安全的问题
npx ecc-agentshield scan --fix

# 使用三个 Opus 4.6 代理进行深度分析
npx ecc-agentshield scan --opus --stream

# 从头生成安全配置
npx ecc-agentshield init
```

### 持续学习 v2

基于 instincts 的学习系统自动学习你的模式：

```bash
/instinct-status        # 显示已学习的 instincts 及其置信度
/instinct-import <file> # 从他人处导入 instincts
/instinct-export        # 导出你的 instincts 以供分享
/evolve                 # 将相关 instincts 组合成技能
```

---

## 系统要求

### Claude Code CLI 版本

**最低版本：v2.1.0 或更高**

检查你的版本：
```bash
claude --version
```

---

## 安装

### 选项 1：安装为插件（推荐）

```bash
# 将此仓库添加为 marketplace
/plugin marketplace add https://github.com/affaan-m/ECC

# 安装插件
/plugin install ecc@ecc
```

或直接添加到 `~/.claude/settings.json`：

```json
{
  "extraKnownMarketplaces": {
    "ecc": {
      "source": {
        "source": "github",
        "repo": "affaan-m/everything-claude-code"
      }
    }
  },
  "enabledPlugins": {
    "ecc@ecc": true
  }
}
```

> **注意：** Claude Code 插件系统不支持通过插件分发 `rules`。你需要手动安装规则：
>
> ```bash
> # 先克隆仓库
> git clone https://github.com/affaan-m/everything-claude-code.git
>
> # 选项 A：用户级规则（适用于所有项目）
> mkdir -p ~/.claude/rules
> cp -r everything-claude-code/rules/common ~/.claude/rules/common
> cp -r everything-claude-code/rules/typescript ~/.claude/rules/typescript   # 根据你的技术栈选择
>
> # 选项 B：项目级规则（仅适用于当前项目）
> mkdir -p .claude/rules
> cp -r everything-claude-code/rules/common .claude/rules/common
> ```

---

### 选项 2：手动安装

```bash
# 克隆仓库
git clone https://github.com/affaan-m/everything-claude-code.git

# 复制代理到 Claude 配置
cp everything-claude-code/agents/*.md ~/.claude/agents/

# 复制规则（通用 + 语言特定）
cp -r everything-claude-code/rules/common ~/.claude/rules/common
cp -r everything-claude-code/rules/typescript ~/.claude/rules/typescript

# 复制命令
cp everything-claude-code/commands/*.md ~/.claude/commands/

# 复制技能（核心 vs 细分领域）
cp -r everything-claude-code/.agents/skills/* ~/.claude/skills/
```

---

## 核心概念

### 代理 (Agents)

子代理处理委派的有限范围任务。

### 技能 (Skills)

技能是由命令或代理调用的工作流定义。

### 钩子 (Hooks)

钩子在工具事件触发时执行。示例 — 提醒 console.log：

```json
{
  "matcher": "tool == \"Edit\" && tool_input.file_path matches \"\\\\.(ts|tsx|js|jsx)$\"",
  "hooks": [{
    "type": "command",
    "command": "#!/bin/bash\ngrep -n 'console\\.log' \"$file_path\" && echo '[Hook] 请移除 console.log' >&2"
  }]
}
```

### 规则 (Rules)

规则是始终遵循的准则，组织在 `common/`（语言无关）和各语言特定目录中。

---

## 应该使用哪个代理？

| 我想要... | 使用此命令 | 使用的代理 |
|----------|-----------------|--------------|
| 规划新功能 | `/ecc:plan "添加认证"` | planner |
| 设计系统架构 | `/ecc:plan` + architect 代理 | architect |
| 先写测试再写代码 | `/tdd` | tdd-guide |
| 审查刚刚编写的代码 | `/code-review` | code-reviewer |
| 修复构建失败 | `/build-fix` | build-error-resolver |
| 运行端到端测试 | `/e2e` | e2e-runner |
| 查找安全漏洞 | `/security-scan` | security-reviewer |
| 移除死代码 | `/refactor-clean` | refactor-cleaner |
| 更新文档 | `/update-docs` | doc-updater |
| 审查 Go 代码 | `/go-review` | go-reviewer |
| 审查 Python 代码 | `/python-review` | python-reviewer |

### 常见工作流

**开始新功能：**
```
/ecc:plan "使用 OAuth 添加用户认证"
                                              → planner 创建实现蓝图
/tdd                                          → tdd-guide 应用测试驱动开发
/code-review                                  → code-reviewer 检查你的工作
```

**修复 bug：**
```
/tdd                                          → tdd-guide：编写失败测试以复现 bug
                                              → 实现修复，验证测试通过
/code-review                                  → code-reviewer：检测回归
```

**准备上线：**
```
/security-scan                                → security-reviewer：OWASP Top 10 审计
/e2e                                          → e2e-runner：关键用户流程测试
/test-coverage                                → 验证覆盖率 80%+
```

---

## 常见问题 (FAQ)

<details>
<summary><b>如何查看已安装的代理/命令？</b></summary>

```bash
/plugin list ecc@ecc
```
</details>

<details>
<summary><b>我的钩子不工作 / 看到 "Duplicate hooks file" 错误</b></summary>

这是最常见的问题。**不要在 `.claude-plugin/plugin.json` 中添加 `"hooks"` 字段。** Claude Code v2.1+ 会自动加载已安装插件的 `hooks/hooks.json`。显式声明会导致重复检测错误。
</details>

<details>
<summary><b>可以在 Cursor / OpenCode / Codex / Antigravity 上使用 ECC 吗？</b></summary>

可以。ECC 是跨平台的：
- **Cursor**：预转换配置位于 `.cursor/`
- **OpenCode**：在 `.opencode/` 中完整支持插件
- **Codex**：一流支持 macOS app 和 CLI
- **Antigravity**：集成配置位于 `.agent/`
- **Claude Code**：原生支持 — 这是主要目标平台
</details>

<details>
<summary><b>如何贡献新的技能或代理？</b></summary>

请参阅 [CONTRIBUTING.md](CONTRIBUTING.md)。简要说明：
1. Fork 此仓库
2. 在 `skills/your-skill-name/SKILL.md` 中创建你的技能（需 YAML frontmatter）
3. 或在 `agents/your-agent.md` 中创建代理
4. 提交 PR 并清晰描述其功能和使用场景
</details>

---

## 运行测试

```bash
# 运行所有测试
node tests/run-all.js

# 运行单个测试文件
node tests/lib/utils.test.js
node tests/lib/package-manager.test.js
node tests/hooks/hooks.test.js
```

---

## 贡献

**欢迎并鼓励贡献。**

这个仓库是社区资源。如果你有：
- 有用的代理或技能
- 巧妙的钩子
- 更好的 MCP 配置
- 改进的规则

请贡献！查看 [CONTRIBUTING.md](CONTRIBUTING.md) 了解指南。

---

## 许可证

MIT — 详见 [LICENSE 文件](../../LICENSE)。
