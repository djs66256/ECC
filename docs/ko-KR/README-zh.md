**语言:** [English](../../README.md) | [Português (Brasil)](../pt-BR/README.md) | 简体中文 | [繁體中文](../zh-TW/README.md) | [日本語](../ja-JP/README.md) | [한국어](README.md) | [Türkçe](../tr/README.md) | [Русский](../ru/README.md) | [Tiếng Việt](../vi-VN/README.md) | [ไทย](../th/README.md) | [Deutsch](../de-DE/README.md)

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

> **140K+ stars** | **21K+ forks** | **170+ contributors** | **12+ language ecosystems** | **Anthropic 黑客马拉松获奖作品**

---

<div align="center">

**语言 / Language / 語言 / 언어 / Dil / Язык / Ngôn ngữ**

[**English**](../../README.md) | [Português (Brasil)](../pt-BR/README.md) | [简体中文](../../README.zh-CN.md) | [繁體中文](../zh-TW/README.md) | [日本語](../ja-JP/README.md) | [한국어](README.md) | [Türkçe](../tr/README.md) | [Русский](../ru/README.md) | [Tiếng Việt](../vi-VN/README.md) | [ไทย](../th/README.md) | [Deutsch](../de-DE/README.md)

</div>

---

**为 AI 代理工作框架 (Agent Harness) 打造的性能优化系统。由 Anthropic 黑客马拉松获奖者开发。**

这不仅仅是一个配置文件集合。它是一套涵盖技能 (Skill)、直觉 (Instinct)、记忆优化、持续学习、安全扫描和以研究为先的开发方式的完整系统。包含经过 10 个月以上实际产品开发、每日密集使用而打磨出的生产级代理 (Agent)、钩子 (Hook)、命令 (Command)、规则 (Rule) 和 MCP 配置。

适用于 **Claude Code**、**Codex**、**Cursor**、**OpenCode**、**Gemini** 等多种 AI 代理工作框架。

---

## 指南

本仓库仅包含代码。所有内容在指南中均有详细说明。

<table>
<tr>
<td width="50%">
<a href="https://x.com/affaanmustafa/status/2012378465664745795">
<img src="https://github.com/user-attachments/assets/1a471488-59cc-425b-8345-5245c7efbcef" alt="Everything Claude Code 简明指南" />
</a>
</td>
<td width="50%">
<a href="https://x.com/affaanmustafa/status/2014040193557471352">
<img src="https://github.com/user-attachments/assets/c9ca43bc-b149-427f-b551-af6840c368f0" alt="Everything Claude Code 详细指南" />
</a>
</td>
</tr>
<tr>
<td align="center"><b>简明指南</b><br/>配置、基础、理念。<b>请从此处开始阅读。</b></td>
<td align="center"><b>详细指南</b><br/>Token 优化、内存持久化、评估、并行处理。</td>
</tr>
</table>

| 主题 | 你能学到什么 |
|------|----------------|
| Token 优化 | 模型选择、系统提示词优化、后台进程 |
| 内存持久化 | 跨会话自动保存/加载上下文的钩子 |
| 持续学习 | 从会话中自动提取模式并转化为可复用的技能 |
| 验证循环 | 检查点与持续评估、评分类型、pass@k 指标 |
| 并行处理 | Git Worktree、级联方式、实例扩展时机 |
| 子代理编排 | 上下文问题、重复搜索模式 |

---

## 最新消息

### v1.8.0 — 工作框架性能系统 (2026 年 3 月)

- **以工作框架为中心的发布** — ECC 现在明确被定义为代理工作框架性能系统，而非简单的配置集合。
- **钩子稳定性改进** — SessionStart 根目录回退、Stop 阶段会话摘要、将脆弱的单行内联脚本替换为基于脚本的钩子。
- **钩子运行时控制** — 通过 `ECC_HOOK_PROFILE=minimal|standard|strict` 和 `ECC_DISABLED_HOOKS=...` 实现无需修改钩子文件的运行时控制。
- **新的工作框架命令** — `/harness-audit`、`/loop-start`、`/loop-status`、`/quality-gate`、`/model-route`。
- **NanoClaw v2** — 模型路由、技能热加载、会话分支/搜索/导出/压缩/指标。
- **跨工作框架兼容性** — 增强 Claude Code、Cursor、OpenCode、Codex 之间的行为一致性。
- **通过 997 项内部测试** — 钩子/运行时重构及兼容性更新后全部测试通过。

### v1.7.0 — 跨平台扩展与演示文稿构建器 (2026 年 2 月)

- **Codex 应用 + CLI 支持** — 基于 AGENTS.md 的直接 Codex 支持
- **`frontend-slides` 技能** — 无依赖的 HTML 演示文稿构建器
- **5 个新的业务/内容技能** — `article-writing`、`content-engine`、`market-research`、`investor-materials`、`investor-outreach`
- **992 项内部测试** — 扩展的验证及回归测试覆盖范围

### v1.6.0 — Codex CLI、AgentShield 与 Marketplace (2026 年 2 月)

- **Codex CLI 支持** — 为 OpenAI Codex CLI 兼容性提供的 `/codex-setup` 命令
- **7 个新技能** — `search-first`、`swift-actor-persistence`、`swift-protocol-di-testing` 等
- **AgentShield 集成** — 通过 `/security-scan` 在 Claude Code 中直接运行 AgentShield；1282 项测试、102 条规则
- **GitHub Marketplace** — 在 [github.com/marketplace/ecc-tools](https://github.com/marketplace/ecc-tools) 上提供免费/专业/企业版
- **30+ 社区贡献者** — 来自 6 种语言的 30 位贡献者
- **978 项内部测试** — 涵盖代理、技能、命令、钩子、规则的验证

完整变更日志请参见 [Releases](https://github.com/affaan-m/everything-claude-code/releases)。

---

## 快速开始

2 分钟内完成设置：

### 第 1 步：安装插件

```bash
# 添加市场
/plugin marketplace add https://github.com/affaan-m/ECC

# 安装插件
/plugin install ecc@ecc
```

### 第 2 步：安装规则 (必需)

> WARNING: **重要提示:** Claude Code 插件无法自动部署 `rules`。需要手动安装：

```bash
# 先克隆仓库
git clone https://github.com/affaan-m/everything-claude-code.git
cd everything-claude-code

# 推荐：使用安装脚本 (安全处理 common + 语言特定规则)
./install.sh typescript    # 或 python、golang
# 可以一次性安装多种语言：
# ./install.sh typescript python golang
# 针对 Cursor 安装：
# ./install.sh --target cursor typescript
```

手动安装方法请参考 `rules/` 文件夹中的 README。

### 第 3 步：开始使用

```bash
# 执行命令 (安装插件后使用命名空间形式)
/ecc:plan "添加用户认证"

# 手动安装 (选项 2) 时使用简短形式：
# /plan "添加用户认证"

# 查看可用命令
/plugin list ecc@ecc
```

**完成！** 现在你可以使用 16 个代理、65 个技能、40 个命令。

---

## 跨平台支持

本插件完美支持 **Windows、macOS、Linux**，并与主流 IDE (Cursor、OpenCode、Antigravity) 及 CLI 工作框架紧密集成。所有钩子和脚本均使用 Node.js 编写，以实现最大兼容性。

### 包管理器检测

插件会自动检测偏好的包管理器 (npm、pnpm、yarn、bun)：

1. **环境变量**：`CLAUDE_PACKAGE_MANAGER`
2. **项目配置**：`.claude/package-manager.json`
3. **package.json**：`packageManager` 字段
4. **锁文件**：从 package-lock.json、yarn.lock、pnpm-lock.yaml、bun.lockb 检测
5. **全局配置**：`~/.claude/package-manager.json`
6. **回退**：`npm`

包管理器设置方法：

```bash
# 通过环境变量设置
export CLAUDE_PACKAGE_MANAGER=pnpm

# 全局设置
node scripts/setup-package-manager.js --global pnpm

# 项目设置
node scripts/setup-package-manager.js --project bun

# 查看当前设置
node scripts/setup-package-manager.js --detect
```

或者使用 Claude Code 中的 `/setup-pm` 命令。

### 钩子运行时控制

通过运行时标志调整严格度或临时禁用特定钩子：

```bash
# 钩子严格度配置 (默认值：standard)
export ECC_HOOK_PROFILE=standard

# 要禁用的钩子 ID (逗号分隔)
export ECC_DISABLED_HOOKS="pre:bash:tmux-reminder,post:edit:typecheck"
```

---

## 组件

本仓库是 **Claude Code 插件** — 可以直接安装，也可以手动复制组件。

```
everything-claude-code/
|-- .claude-plugin/   # 插件及市场清单
|   |-- plugin.json         # 插件元数据与组件路径
|   |-- marketplace.json    # 用于 /plugin marketplace add 的市场目录
|
|-- agents/           # 用于委派的专业子代理
|   |-- planner.md           # 功能实现规划
|   |-- architect.md         # 系统设计决策
|   |-- tdd-guide.md         # 测试驱动开发
|   |-- code-reviewer.md     # 质量与安全审查
|   |-- security-reviewer.md # 漏洞分析
|   |-- build-error-resolver.md
|   |-- e2e-runner.md        # Playwright E2E 测试
|   |-- refactor-cleaner.md  # 清理未使用代码
|   |-- doc-updater.md       # 文档同步
|   |-- go-reviewer.md       # Go 代码审查
|   |-- go-build-resolver.md # Go 构建错误解决
|   |-- python-reviewer.md   # Python 代码审查
|   |-- database-reviewer.md # 数据库/Supabase 审查
|
|-- skills/           # 工作流定义与领域知识
|   |-- coding-standards/           # 语言最佳实践
|   |-- backend-patterns/           # API、数据库、缓存模式
|   |-- frontend-patterns/          # React、Next.js 模式
|   |-- continuous-learning/        # 从会话中自动提取模式
|   |-- continuous-learning-v2/     # 基于置信度评分的直觉学习
|   |-- tdd-workflow/               # TDD 方法论
|   |-- security-review/            # 安全检查清单
|   |-- 以及其他更多...
|
|-- commands/         # 用于快速执行的斜杠命令
|   |-- tdd.md              # /tdd - 测试驱动开发
|   |-- plan.md             # /plan - 实现规划
|   |-- e2e.md              # /e2e - 生成 E2E 测试
|   |-- code-review.md      # /code-review - 质量审查
|   |-- build-fix.md        # /build-fix - 修复构建错误
|   |-- 以及其他更多...
|
|-- rules/            # 始终遵循的指导方针 (复制到 ~/.claude/rules/)
|   |-- common/              # 语言无关原则
|   |-- typescript/          # TypeScript/JavaScript 专属
|   |-- python/              # Python 专属
|   |-- golang/              # Go 专属
|
|-- hooks/            # 基于触发的自动化
|   |-- hooks.json                # 所有钩子配置
|   |-- memory-persistence/       # 会话生命周期钩子
|
|-- scripts/          # 跨平台 Node.js 脚本
|-- tests/            # 测试套件
|-- contexts/         # 动态系统提示注入上下文
|-- examples/         # 示例配置与对话记录
|-- mcp-configs/      # MCP 服务器配置
```

---

## 生态系统工具

### Skill Creator (技能创建器)

从仓库中创建 Claude Code 技能的两种方法：

#### 选项 A：本地分析 (内置)

无需外部服务，在本地进行分析：

```bash
/skill-create                    # 分析当前仓库
/skill-create --instincts        # 同时生成直觉
```

在本地分析 git 历史生成 SKILL.md 文件。

#### 选项 B：GitHub 应用 (高级)

如需高级功能 (10k+ 提交、自动 PR、团队共享)：

[安装 GitHub 应用](https://github.com/apps/skill-creator) | [ecc.tools](https://ecc.tools)

### AgentShield — 安全审计工具

> 在 Claude Code 黑客马拉松 (Cerebral Valley x Anthropic，2026 年 2 月) 中开发。1282 项测试、98% 覆盖率、102 条静态分析规则。

扫描 Claude Code 配置中的漏洞、错误配置和注入风险。

```bash
# 快速扫描 (无需安装)
npx ecc-agentshield scan

# 自动修复安全问题
npx ecc-agentshield scan --fix

# 使用 3 个 Opus 4.6 代理进行精确分析
npx ecc-agentshield scan --opus --stream

# 从头开始生成安全配置
npx ecc-agentshield init
```

**扫描目标：** CLAUDE.md、settings.json、MCP 配置、钩子、代理定义、技能 -- 涵盖秘密检测 (14 种模式)、权限审计、钩子注入分析、MCP 服务器风险分析、代理配置审查五大类别。

**`--opus` 标志** 以红队/蓝队/审计员流水线的方式运行 3 个 Claude Opus 4.6 代理。攻击者寻找利用链，防御者评估保护措施，审计员综合双方结果，生成按优先级排序的风险评估。

在 Claude Code 中使用 `/security-scan`，或通过 [GitHub Action](https://github.com/affaan-m/agentshield) 添加到 CI 中。

[GitHub](https://github.com/affaan-m/agentshield) | [npm](https://www.npmjs.com/package/ecc-agentshield)

### 持续学习 v2

基于直觉 (Instinct) 的学习系统会自动学习你的模式：

```bash
/instinct-status        # 查看已学习的直觉和置信度
/instinct-import <file> # 导入他人的直觉
/instinct-export        # 导出你的直觉
/evolve                 # 将相关直觉聚类为技能
```

详见 `skills/continuous-learning-v2/`。

---

## 系统要求

### Claude Code CLI 版本

**最低版本：v2.1.0 及以上**

由于钩子系统变更，本插件需要 Claude Code CLI v2.1.0 及以上版本。

检查版本：
```bash
claude --version
```

### 重要：钩子自动加载行为

> WARNING: **贡献者注意：** 请**不要**在 `.claude-plugin/plugin.json` 中添加 `"hooks"` 字段。回归测试会强制执行这一点。

Claude Code v2.1+ **会自动加载**已安装插件的 `hooks/hooks.json`。如果显式声明会导致重复检测错误。

---

## 安装

### 选项 1：作为插件安装 (推荐)

```bash
# 添加市场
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

> **注意：** Claude Code 插件系统不支持通过插件分发 `rules`。规则需要手动安装：
>
> ```bash
> git clone https://github.com/affaan-m/everything-claude-code.git
>
> # 选项 A：用户级规则 (适用于所有项目)
> mkdir -p ~/.claude/rules
> cp -r everything-claude-code/rules/common ~/.claude/rules/common
> cp -r everything-claude-code/rules/typescript ~/.claude/rules/typescript   # 选择你使用的技术栈
>
> # 选项 B：项目级规则 (仅适用于当前项目)
> mkdir -p .claude/rules
> cp -r everything-claude-code/rules/common .claude/rules/common
> ```

---

### 选项 2：手动安装

如果你想自行选择要安装的内容：

```bash
# 克隆仓库
git clone https://github.com/affaan-m/everything-claude-code.git

# 复制代理
cp everything-claude-code/agents/*.md ~/.claude/agents/

# 复制规则 (common + 语言特定)
cp -r everything-claude-code/rules/common ~/.claude/rules/common
cp -r everything-claude-code/rules/typescript ~/.claude/rules/typescript   # 选择你使用的技术栈

# 复制命令
cp everything-claude-code/commands/*.md ~/.claude/commands/

# 复制技能
cp -r everything-claude-code/skills/* ~/.claude/skills/
cp -r everything-claude-code/skills/search-first ~/.claude/skills/
```

---

## 核心概念

### 代理 (Agent)

子代理在限定范围内处理委派的任务。示例：

```markdown
---
name: code-reviewer
description: 审查代码的质量、安全性和可维护性
tools: ["Read", "Grep", "Glob", "Bash"]
model: opus
---

你是一位资深代码审查员...
```

### 技能 (Skill)

技能是由命令或代理调用的工作流定义：

```markdown
# TDD 工作流

1. 先定义接口
2. 编写失败测试 (RED)
3. 实现最小代码量 (GREEN)
4. 重构 (IMPROVE)
5. 确认 80% 以上覆盖率
```

### 钩子 (Hook)

钩子在工具事件触发时执行。示例 - console.log 警告：

```json
{
  "matcher": "tool == \"Edit\" && tool_input.file_path matches \"\\\\.(ts|tsx|js|jsx)$\"",
  "hooks": [{
    "type": "command",
    "command": "#!/bin/bash\ngrep -n 'console\\.log' \"$file_path\" && echo '[Hook] 请移除 console.log' >&2"
  }]
}
```

### 规则 (Rule)

规则是必须始终遵循的指导方针，由 `common/` (语言无关) + 语言特定目录组成：

```
rules/
  common/          # 通用原则 (始终安装)
  typescript/      # TS/JS 专属模式与工具
  python/          # Python 专属模式与工具
  golang/          # Go 专属模式与工具
```

详见 [`rules/README.md`](../../rules/README.md)。

---

## 应该使用哪个代理？

如果不知道从何开始，请参考下表：

| 你想做什么 | 使用的命令 | 使用的代理 |
|-------------|-------------|-----------------|
| 规划新功能 | `/ecc:plan "添加认证"` | planner |
| 设计系统架构 | `/ecc:plan` + architect 代理 | architect |
| 先写测试再编码 | `/tdd` | tdd-guide |
| 审查刚写的代码 | `/code-review` | code-reviewer |
| 修复构建失败 | `/build-fix` | build-error-resolver |
| 运行 E2E 测试 | `/e2e` | e2e-runner |
| 查找安全漏洞 | `/security-scan` | security-reviewer |
| 移除未使用代码 | `/refactor-clean` | refactor-cleaner |
| 更新文档 | `/update-docs` | doc-updater |
| 修复 Go 构建失败 | `/go-build` | go-build-resolver |
| 审查 Go 代码 | `/go-review` | go-reviewer |
| 审查数据库模式/查询 | `/code-review` + database-reviewer 代理 | database-reviewer |
| 审查 Python 代码 | `/python-review` | python-reviewer |

### 常见工作流

**开始新功能：**
```
/ecc:plan "使用 OAuth 添加用户认证"
                                              → planner 创建实现蓝图
/tdd                                          → tdd-guide 强制先写测试
/code-review                                  → code-reviewer 审查代码
```

**修复 Bug：**
```
/tdd                                          → tdd-guide：编写复现 bug 的失败测试
                                              → 实现修复，确认测试通过
/code-review                                  → code-reviewer：回归检查
```

**生产就绪检查：**
```
/security-scan                                → security-reviewer：OWASP Top 10 审计
/e2e                                          → e2e-runner：测试核心用户流程
/test-coverage                                → 确认 80% 以上覆盖率
```

---

## FAQ

<details>
<summary><b>如何查看已安装的代理/命令？</b></summary>

```bash
/plugin list ecc@ecc
```

显示插件中所有可用的代理、命令和技能。
</details>

<details>
<summary><b>钩子不工作或出现 "Duplicate hooks file" 错误</b></summary>

这是最常见的问题。请**不要**在 `.claude-plugin/plugin.json` 中添加 `"hooks"` 字段。Claude Code v2.1+ 会自动加载已安装插件的 `hooks/hooks.json`。
</details>

<details>
<summary><b>上下文窗口在缩小 / Claude 说上下文不足</b></summary>

MCP 服务器过多会消耗上下文。每个 MCP 工具描述都会在 200k 窗口中消耗 Token，可能降至约 70k。

**解决方法：** 按项目禁用不使用的 MCP：
```json
// 在项目的 .claude/settings.json 中
{
  "disabledMcpServers": ["supabase", "railway", "vercel"]
}
```

保持激活的 MCP 少于 10 个，工具少于 80 个。
</details>

<details>
<summary><b>可以只使用部分组件吗？(例如仅代理)</b></summary>

可以。使用选项 2 (手动安装) 仅复制所需内容：

```bash
# 仅代理
cp everything-claude-code/agents/*.md ~/.claude/agents/

# 仅规则
cp -r everything-claude-code/rules/common ~/.claude/rules/common
```

每个组件完全独立。
</details>

<details>
<summary><b>可以在 Cursor / OpenCode / Codex / Antigravity 上使用吗？</b></summary>

可以。ECC 是跨平台的：
- **Cursor**：在 `.cursor/` 中提供转换后的配置
- **OpenCode**：在 `.opencode/` 中提供完整的插件支持
- **Codex**：macOS 应用和 CLI 均获得一级支持
- **Antigravity**：在 `.agent/` 中集成工作流、技能、扁平化规则
- **Claude Code**：原生支持 — 这是主要目标平台
</details>

<details>
<summary><b>我想贡献新技能或新代理</b></summary>

请参考 [CONTRIBUTING.md](../../CONTRIBUTING.md)。简单来说：
1. Fork 本仓库
2. 在 `skills/your-skill-name/SKILL.md` 中创建技能 (包含 YAML frontmatter)
3. 或在 `agents/your-agent.md` 中创建代理
4. 提交带有清晰描述的 PR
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

## 贡献指南

**欢迎贡献。**

本仓库是作为社区资源创建的。如果你有：

- 有用的代理或技能
- 酷炫的钩子
- 更好的 MCP 配置
- 改进的规则

请贡献出来！指南请参考 [CONTRIBUTING.md](../../CONTRIBUTING.md)。

### 贡献创意

- 语言特定技能 (Rust、C#、Swift、Kotlin) — Go、Python、Java 已包含
- 框架特定配置 (Rails、Laravel、FastAPI) — Django、NestJS、Spring Boot 已包含
- DevOps 代理 (Kubernetes、Terraform、AWS、Docker)
- 测试策略 (各种框架、视觉回归测试)
- 领域特定知识 (机器学习、数据工程、移动端)

---

## Token 优化

如果 Claude Code 使用成本较高，需要管理 Token 消耗。以下配置可在不降低质量的情况下大幅降低成本。

### 推荐配置

添加到 `~/.claude/settings.json`：

```json
{
  "model": "sonnet",
  "env": {
    "MAX_THINKING_TOKENS": "10000",
    "CLAUDE_AUTOCOMPACT_PCT_OVERRIDE": "50"
  }
}
```

| 配置项 | 默认值 | 推荐值 | 效果 |
|------|--------|--------|------|
| `model` | opus | **sonnet** | 节省约 60% 成本；可处理 80% 以上的编码任务 |
| `MAX_THINKING_TOKENS` | 31,999 | **10,000** | 每次请求隐藏思考成本降低约 70% |
| `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` | 95 | **50** | 更早压缩 — 在长会话中获得更佳质量 |

仅在需要深度架构推理时切换到 Opus：
```
/model opus
```

### 日常工作流命令

| 命令 | 使用时机 |
|--------|----------|
| `/model sonnet` | 大多数任务的默认值 |
| `/model opus` | 复杂架构、调试、深度推理 |
| `/clear` | 在无关任务之间 (免费，即时重置) |
| `/compact` | 在逻辑任务切换时 (研究完成、里程碑达成) |
| `/cost` | 监控会话期间的 Token 支出 |

### 上下文窗口管理

**重要：** 不要同时激活所有 MCP。每个 MCP 工具描述都会在 200k 窗口中消耗 Token，可能降至约 70k。

- 每个项目保持少于 10 个 MCP 激活
- 保持激活的工具少于 80 个
- 在项目配置中使用 `disabledMcpServers` 禁用什么不使用的

---

## WARNING：重要注意事项

### 自定义

本配置是根据我的工作流程定制的。你可以：

1. 从有共鸣的部分开始
2. 根据你的技术栈进行修改
3. 移除不使用的部分
4. 添加你自己的模式

---

## 赞助商

本项目是免费开源的。在赞助商的支持下得以维护和发展。

[**成为赞助商**](https://github.com/sponsors/affaan-m) | [赞助商等级](../../SPONSORS.md) | [赞助计划](../../SPONSORING.md)

---

## Star 历史

[![Star History Chart](https://api.star-history.com/svg?repos=affaan-m/everything-claude-code&type=Date)](https://star-history.com/#affaan-m/everything-claude-code&Date)

---

## 链接

- **简明指南 (从此处开始)：** [The Shorthand Guide to Everything Claude Code](https://x.com/affaanmustafa/status/2012378465664745795)
- **详细指南 (进阶)：** [The Longform Guide to Everything Claude Code](https://x.com/affaanmustafa/status/2014040193557471352)
- **关注：** [@affaanmustafa](https://x.com/affaanmustafa)
- **zenith.chat：** [zenith.chat](https://zenith.chat)

---

## 许可证

MIT - 自由使用，根据需要修改，如果可能请贡献。

---

**如果本仓库对你有帮助，请点个 Star。请务必阅读两个指南。去创造一些伟大的东西吧。**
