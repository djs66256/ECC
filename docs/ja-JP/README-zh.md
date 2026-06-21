---
translated_from: README.md
translated_at: 2026-06-21
---

**言語:** [English](../../README.md) | [Português (Brasil)](../pt-BR/README.md) | [简体中文](../../README.zh-CN.md) | [繁體中文](../zh-TW/README.md) | [日本語](README.md) | [한국어](../ko-KR/README.md) | [Türkçe](../tr/README.md) | [Русский](../ru/README.md) | [Tiếng Việt](../vi-VN/README.md) | [ไทย](../th/README.md) | [Deutsch](../de-DE/README.md)

# Everything Claude Code

[![Stars](https://img.shields.io/github/stars/affaan-m/everything-claude-code?style=flat)](https://github.com/affaan-m/everything-claude-code/stargazers)
[![Forks](https://img.shields.io/github/forks/affaan-m/everything-claude-code?style=flat)](https://github.com/affaan-m/everything-claude-code/network/members)
[![Contributors](https://img.shields.io/github/contributors/affaan-m/everything-claude-code?style=flat)](https://github.com/affaan-m/everything-claude-code/graphs/contributors)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Shell](https://img.shields.io/badge/-Shell-4EAA25?logo=gnu-bash&logoColor=white)
![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/-Python-3776AB?logo=python&logoColor=white)
![Go](https://img.shields.io/badge/-Go-00ADD8?logo=go&logoColor=white)
![Java](https://img.shields.io/badge/-Java-ED8B00?logo=openjdk&logoColor=white)
![Markdown](https://img.shields.io/badge/-Markdown-000000?logo=markdown&logoColor=white)

> **140K+ stars** | **21K+ forks** | **170+ contributors** | **12+ language ecosystems**

---

<div align="center">

**言語 / Language / 語言 / Dil / Язык / Ngôn ngữ**

[**English**](../../README.md) | [Português (Brasil)](../pt-BR/README.md) | [简体中文](../../README.zh-CN.md) | [繁體中文](../zh-TW/README.md) | [日本語](README.md) | [한국어](../ko-KR/README.md) | [Türkçe](../tr/README.md) | [Русский](../ru/README.md) | [Tiếng Việt](../vi-VN/README.md) | [ไทย](../th/README.md) | [Deutsch](../de-DE/README.md)

</div>

---

**Anthropic 黑客松优胜者打造的完整 Claude Code 配置集。**

经过 10 个月以上的密集日常使用，在真实产品构建过程中不断进化，形成了一套生产环境就绪的代理 (Agent)、技能 (Skill)、钩子 (Hook)、命令 (Command)、规则 (Rule) 和 MCP 配置。

---

## 指南

本仓库仅包含原始代码。所有说明都在指南中。

<table>
<tr>
<td width="50%">
<a href="https://x.com/affaanmustafa/status/2012378465664745795">
<img src="https://github.com/user-attachments/assets/1a471488-59cc-425b-8345-5245c7efbcef" alt="Everything Claude Code 简洁指南" />
</a>
</td>
<td width="50%">
<a href="https://x.com/affaanmustafa/status/2014040193557471352">
<img src="https://github.com/user-attachments/assets/c9ca43bc-b149-427f-b551-af6840c368f0" alt="Everything Claude Code 长篇指南" />
</a>
</td>
</tr>
<tr>
<td align="center"><b>简洁指南</b><br/>安装、基础、理念。<b>请先阅读此指南。</b></td>
<td align="center"><b>长篇指南</b><br/>Token 优化、内存持久化、评估、并行化。</td>
</tr>
</table>

| 主题 | 学习内容 |
|-------|-------------------|
| Token 优化 | 模型选择、系统提示精简、后台进程 |
| 内存持久化 | 会话间自动保存/加载上下文的钩子 |
| 持续学习 | 从会话中自动提取模式并转化为可复用的技能 |
| 验证循环 | 检查点与持续评估、评分器类型、pass@k 指标 |
| 并行化 | Git 工作树、级联方法、何时扩展 |
| 子代理编排 | 上下文问题、迭代检索模式 |

---

## 新功能

### v1.4.1 — 错误修复（2026 年 2 月）

- **修复 instinct 导入时内容丢失的问题** — 修复了 `/instinct-import` 执行时 `parse_instinct_file()` 会隐式删除 frontmatter 之后所有内容（Action、Evidence、Examples 部分）的问题。由社区贡献者 @ericcai0814 解决（[#148](https://github.com/affaan-m/everything-claude-code/issues/148), [#161](https://github.com/affaan-m/everything-claude-code/pull/161)）

### v1.4.0 — 多语言规则、安装向导 & PM2（2026 年 2 月）

- **交互式安装向导** — 新的 `configure-ecc` 技能提供带合并/覆盖检测的引导式安装
- **PM2 与多代理编排** — 用于复杂多服务工作流管理的 6 个新命令（`/pm2`, `/multi-plan`, `/multi-execute`, `/multi-backend`, `/multi-frontend`, `/multi-workflow`）
- **多语言规则架构** — 将规则从扁平文件重组为 `common/` + `typescript/` + `python/` + `golang/` 目录结构。可按需只安装所需语言
- **中文（zh-CN）翻译** — 所有代理、命令、技能、规则的完整翻译（80+ 个文件）
- **GitHub Sponsors 支持** — 可通过 GitHub Sponsors 赞助该项目
- **强化 CONTRIBUTING.md** — 为每种贡献类型提供详细的 PR 模板

### v1.3.0 — OpenCode 插件支持（2026 年 2 月）

- **完整 OpenCode 集成** — 通过 20+ 事件类型的 OpenCode 插件系统支持 12 个代理、24 个命令、16 个技能
- **3 个原生自定义工具** — run-tests、check-coverage、security-audit
- **LLM 文档** — 全面的 OpenCode 文档 `llms.txt`

### v1.2.0 — 集成命令与技能（2026 年 2 月）

- **Python/Django 支持** — Django 模式、安全、TDD、验证技能
- **Java Spring Boot 技能** — Spring Boot 的模式、安全、TDD、验证
- **会话管理** — 会话历史的 `/sessions` 命令
- **持续学习 v2** — 带置信度评分、导入/导出、进化的 instinct 驱动学习

完整变更日志请参阅 [Releases](https://github.com/affaan-m/everything-claude-code/releases)。

---

## 快速开始

2 分钟内即可启动运行：

### 步骤 1：安装插件

```bash
# 添加市场
/plugin marketplace add https://github.com/affaan-m/ECC

# 安装插件
/plugin install ecc@ecc
```

### 步骤 2：安装规则（必须）

> WARNING: **重要提示:** Claude Code 插件无法自动分发 `rules`。请手动安装：

```bash
# 首先克隆仓库
git clone https://github.com/affaan-m/everything-claude-code.git

# 安装通用规则（必须）
cp -r everything-claude-code/rules/common ~/.claude/rules/common

# 安装语言特定规则（根据你的技术栈选择）
cp -r everything-claude-code/rules/typescript ~/.claude/rules/typescript
cp -r everything-claude-code/rules/python ~/.claude/rules/python
cp -r everything-claude-code/rules/golang ~/.claude/rules/golang
```

### 步骤 3：开始使用

```bash
# 尝试命令（插件使用命名空间格式）
/ecc:plan "添加用户认证"

# 手动安装（选项 2）可使用简短格式：
# /plan "添加用户认证"

# 查看可用命令
/plugin list ecc@ecc
```

**大功告成！** 现在你可以访问 13 个代理、43 个技能、31 个命令。

---

## 跨平台支持

本插件完全支持 **Windows、macOS、Linux**。所有钩子和脚本均已用 Node.js 重写，以实现最大兼容性。

### 包管理器检测

插件将按以下优先级自动检测你偏好的包管理器（npm、pnpm、yarn、bun）：

1. **环境变量**: `CLAUDE_PACKAGE_MANAGER`
2. **项目配置**: `.claude/package-manager.json`
3. **package.json**: `packageManager` 字段
4. **锁文件**: 从 package-lock.json、yarn.lock、pnpm-lock.yaml、bun.lockb 检测
5. **全局配置**: `~/.claude/package-manager.json`
6. **回退**: 第一个可用的包管理器

设置偏好的包管理器：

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

---

## 包含内容

本仓库是一个 **Claude Code 插件** — 你可以直接安装，或手动复制组件。

```
everything-claude-code/
|-- .claude-plugin/   # 插件与市场清单
|   |-- plugin.json         # 插件元数据和组件路径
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
|   |-- refactor-cleaner.md  # 死代码清理
|   |-- doc-updater.md       # 文档同步
|   |-- go-reviewer.md       # Go 代码审查
|   |-- go-build-resolver.md # Go 构建错误解决
|   |-- python-reviewer.md   # Python 代码审查（新增）
|   |-- database-reviewer.md # 数据库/Supabase 审查（新增）
|
|-- skills/           # 工作流定义与领域知识
|   |-- coding-standards/           # 语言最佳实践
|   |-- backend-patterns/           # API、数据库、缓存模式
|   |-- frontend-patterns/          # React、Next.js 模式
|   |-- continuous-learning/        # 从会话中自动提取模式（长篇指南）
|   |-- continuous-learning-v2/     # 带置信度评分的直觉驱动学习
|   |-- iterative-retrieval/        # 子代理的分步上下文精炼
|   |-- strategic-compact/          # 手动压缩建议（长篇指南）
|   |-- tdd-workflow/               # TDD 方法论
|   |-- security-review/            # 安全检查清单
|   |-- eval-harness/               # 验证循环评估（长篇指南）
|   |-- verification-loop/          # 持续验证（长篇指南）
|   |-- golang-patterns/            # Go 惯用法与最佳实践
|   |-- golang-testing/             # Go 测试模式、TDD、基准测试
|   |-- cpp-testing/                # C++ 测试 GoogleTest、CMake/CTest（新增）
|   |-- django-patterns/            # Django 模式、模型、视图（新增）
|   |-- django-security/            # Django 安全最佳实践（新增）
|   |-- django-tdd/                 # Django TDD 工作流（新增）
|   |-- django-verification/        # Django 验证循环（新增）
|   |-- python-patterns/            # Python 惯用法与最佳实践（新增）
|   |-- python-testing/             # 使用 pytest 的 Python 测试（新增）
|   |-- quarkus-patterns/            # Quarkus 架构、Camel、CDI、Panache 模式（新增）
|   |-- quarkus-security/           # Quarkus 安全: JWT/OIDC、RBAC、验证（新增）
|   |-- quarkus-tdd/                # Quarkus TDD: JUnit 5、Mockito、REST Assured（新增）
|   |-- quarkus-verification/       # Quarkus 验证: 构建、测试、原生编译（新增）
|   |-- springboot-patterns/        # Java Spring Boot 模式（新增）
|   |-- springboot-security/        # Spring Boot 安全（新增）
|   |-- springboot-tdd/             # Spring Boot TDD（新增）
|   |-- springboot-verification/    # Spring Boot 验证（新增）
|   |-- configure-ecc/              # 交互式安装向导（新增）
|   |-- security-scan/              # AgentShield 安全审计集成（新增）
|
|-- commands/         # 斜杠命令的快速执行
|   |-- tdd.md              # /tdd - 测试驱动开发
|   |-- plan.md             # /plan - 实现规划
|   |-- e2e.md              # /e2e - E2E 测试生成
|   |-- code-review.md      # /code-review - 质量审查
|   |-- build-fix.md        # /build-fix - 构建错误修复
|   |-- refactor-clean.md   # /refactor-clean - 死代码清理
|   |-- learn.md            # /learn - 会话中模式提取（长篇指南）
|   |-- checkpoint.md       # /checkpoint - 保存验证状态（长篇指南）
|   |-- verify.md           # /verify - 执行验证循环（长篇指南）
|   |-- setup-pm.md         # /setup-pm - 设置包管理器
|   |-- go-review.md        # /go-review - Go 代码审查（新增）
|   |-- go-test.md          # /go-test - Go TDD 工作流（新增）
|   |-- go-build.md         # /go-build - 修复 Go 构建错误（新增）
|   |-- skill-create.md     # /skill-create - 从 Git 历史生成技能（新增）
|   |-- instinct-status.md  # /instinct-status - 显示已学习的直觉（新增）
|   |-- instinct-import.md  # /instinct-import - 导入直觉（新增）
|   |-- instinct-export.md  # /instinct-export - 导出直觉（新增）
|   |-- evolve.md           # /evolve - 将直觉聚类为技能
|   |-- pm2.md              # /pm2 - PM2 服务生命周期管理（新增）
|   |-- multi-plan.md       # /multi-plan - 多代理任务分解（新增）
|   |-- multi-execute.md    # /multi-execute - 编排多代理工作流（新增）
|   |-- multi-backend.md    # /multi-backend - 后端多服务编排（新增）
|   |-- multi-frontend.md   # /multi-frontend - 前端多服务编排（新增）
|   |-- multi-workflow.md   # /multi-workflow - 通用多服务工作流（新增）
|
|-- rules/            # 始终遵循的指南（复制到 ~/.claude/rules/）
|   |-- README.md            # 结构概述与安装指南
|   |-- common/              # 语言无关的原则
|   |   |-- coding-style.md    # 不可变性、文件组织
|   |   |-- git-workflow.md    # 提交格式、PR 流程
|   |   |-- testing.md         # TDD、80% 覆盖率要求
|   |   |-- performance.md     # 模型选择、上下文管理
|   |   |-- patterns.md        # 设计模式、项目骨架
|   |   |-- hooks.md           # 钩子架构、TodoWrite
|   |   |-- agents.md          # 委派给子代理的时机
|   |   |-- security.md        # 必需安全检查
|   |-- typescript/          # TypeScript/JavaScript 特定
|   |-- python/              # Python 特定
|   |-- golang/              # Go 特定
|
|-- hooks/            # 基于触发的自动化
|   |-- hooks.json                # 所有钩子配置（PreToolUse、PostToolUse、Stop 等）
|   |-- memory-persistence/       # 会话生命周期钩子（长篇指南）
|   |-- strategic-compact/        # 压缩建议（长篇指南）
|
|-- scripts/          # 跨平台 Node.js 脚本（新增）
|   |-- lib/                     # 共享工具
|   |   |-- utils.js             # 跨平台文件/路径/系统工具
|   |   |-- package-manager.js   # 包管理器检测与选择
|   |-- hooks/                   # 钩子实现
|   |   |-- session-start.js     # 会话开始时加载上下文
|   |   |-- session-end.js       # 会话结束时保存状态
|   |   |-- pre-compact.js       # 压缩前保存状态
|   |   |-- suggest-compact.js   # 战略性压缩建议
|   |   |-- evaluate-session.js  # 从会话中提取模式
|   |-- setup-package-manager.js # 交互式包管理器设置
|
|-- tests/            # 测试套件（新增）
|   |-- lib/                     # 库测试
|   |-- hooks/                   # 钩子测试
|   |-- run-all.js               # 运行所有测试
|
|-- contexts/         # 动态系统提示注入上下文（长篇指南）
|   |-- dev.md              # 开发模式上下文
|   |-- review.md           # 代码审查模式上下文
|   |-- research.md         # 研究/探索模式上下文
|
|-- examples/         # 配置示例与会话
|   |-- CLAUDE.md           # 项目级配置示例
|   |-- user-CLAUDE.md      # 用户级配置示例
|
|-- mcp-configs/      # MCP 服务器配置
|   |-- mcp-servers.json    # GitHub、Supabase、Vercel、Railway 等
|
|-- marketplace.json  # 自托管市场配置（用于 /plugin marketplace add）
```

---

## 生态系统工具

### 技能创建工具

从仓库生成 Claude Code 技能的两种方式：

#### 选项 A：本地分析（内置）

无需外部服务，使用 `/skill-create` 命令进行本地分析：

```bash
/skill-create                    # 分析当前仓库
/skill-create --instincts        # 同时生成用于持续学习的直觉
```

这在本地分析 Git 历史并生成 SKILL.md 文件。

#### 选项 B：GitHub 应用（高级功能）

用于高级功能（10k+ 提交、自动 PR、团队共享）：

[安装 GitHub 应用](https://github.com/apps/skill-creator) | [ecc.tools](https://ecc.tools)

```bash
# 在任何 Issue 中评论：
/skill-creator analyze

# 或推送到默认分支时自动触发
```

两种选项都能生成：
- **SKILL.md 文件** - Claude Code 立即可用的技能
- **instinct 集合** - 用于 continuous-learning-v2
- **模式提取** - 从提交历史中学习

### AgentShield — 安全审计工具

扫描 Claude Code 配置中的漏洞、误配置和注入风险。

```bash
# 快速扫描（无需安装）
npx ecc-agentshield scan

# 自动修复安全问题
npx ecc-agentshield scan --fix

# 使用 Opus 4.6 进行深度分析
npx ecc-agentshield scan --opus --stream

# 从零生成安全配置
npx ecc-agentshield init
```

检查 CLAUDE.md、settings.json、MCP 服务器、钩子、代理定义。生成安全等级（A-F）和可操作的结果。

可在 Claude Code 中运行 `/security-scan`，或通过 [GitHub Action](https://github.com/affaan-m/agentshield) 添加到 CI。

[GitHub](https://github.com/affaan-m/agentshield) | [npm](https://www.npmjs.com/package/ecc-agentshield)

### 持续学习 v2

instinct 驱动的学习系统自动学习模式：

```bash
/instinct-status        # 显示已学习的 instinct 及其置信度
/instinct-import <file> # 导入他人的 instinct
/instinct-export        # 导出 instinct 以共享
/evolve                 # 将相关的 instinct 聚类为技能
```

完整文档请参见 `skills/continuous-learning-v2/`。

---

## 前提条件

### Claude Code CLI 版本

**最低版本: v2.1.0 及以上**

本插件需要 Claude Code CLI v2.1.0+，因为插件系统处理钩子的方式已发生变化。

检查版本：
```bash
claude --version
```

### 重要: 钩子自动加载行为

> WARNING: **给贡献者的说明:** 不要在 `.claude-plugin/plugin.json` 中添加 `"hooks"` 字段。回归测试会强制执行此规则。

Claude Code v2.1+ 会自动加载已安装插件的 `hooks/hooks.json`（约定）。在 `plugin.json` 中显式声明会导致错误：

```
Duplicate hook file detected: ./hooks/hooks.json is already resolved to a loaded file
```

**背景:** 这在仓库中导致了多次修复/回退循环（[#29](https://github.com/affaan-m/everything-claude-code/issues/29), [#52](https://github.com/affaan-m/everything-claude-code/issues/52), [#103](https://github.com/affaan-m/everything-claude-code/issues/103)）。由于不同 Claude Code 版本之间的行为变化导致了混淆。为了防止再次发生，添加了回归测试。

---

## 安装

### 选项 1：作为插件安装（推荐）

使用本仓库的最简单方式 — 将其安装为 Claude Code 插件：

```bash
# 将此仓库添加为市场
/plugin marketplace add https://github.com/affaan-m/ECC

# 安装插件
/plugin install ecc@ecc
```

或者直接添加到 `~/.claude/settings.json`：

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

这样你就可以立即使用所有命令、代理、技能和钩子。

> **注意:** Claude Code 插件系统无法通过插件分发 `rules`（[上游限制](https://code.claude.com/docs/en/plugins-reference)）。规则需要手动安装：
>
> ```bash
> # 首先克隆仓库
> git clone https://github.com/affaan-m/everything-claude-code.git
>
> # 选项 A：用户级规则（适用于所有项目）
> mkdir -p ~/.claude/rules
> cp -r everything-claude-code/rules/common ~/.claude/rules/common
> cp -r everything-claude-code/rules/typescript ~/.claude/rules/typescript   # 根据技术栈选择
> cp -r everything-claude-code/rules/python ~/.claude/rules/python
> cp -r everything-claude-code/rules/golang ~/.claude/rules/golang
>
> # 选项 B：项目级规则（仅当前项目）
> mkdir -p .claude/rules
> cp -r everything-claude-code/rules/common .claude/rules/common
> cp -r everything-claude-code/rules/typescript .claude/rules/typescript     # 根据技术栈选择
> ```

---

### 选项 2：手动安装

如果要手动控制安装内容：

```bash
# 克隆仓库
git clone https://github.com/affaan-m/everything-claude-code.git

# 将代理复制到 Claude 配置
cp everything-claude-code/agents/*.md ~/.claude/agents/

# 复制规则（通用 + 语言特定）
cp -r everything-claude-code/rules/common ~/.claude/rules/common
cp -r everything-claude-code/rules/typescript ~/.claude/rules/typescript   # 根据技术栈选择
cp -r everything-claude-code/rules/python ~/.claude/rules/python
cp -r everything-claude-code/rules/golang ~/.claude/rules/golang

# 复制命令
cp everything-claude-code/commands/*.md ~/.claude/commands/

# 复制技能
cp -r everything-claude-code/skills/* ~/.claude/skills/
```

#### 在 settings.json 中添加钩子

仅在手动安装时，将 `hooks/hooks.json` 中的钩子复制到 `~/.claude/settings.json`。

如果通过 `/plugin install` 安装 ECC，则不要将这些钩子复制到 `settings.json`。Claude Code v2.1+ 会自动加载插件的 `hooks/hooks.json`，双重注册会导致重复执行或 `${CLAUDE_PLUGIN_ROOT}` 解析失败。

#### 配置 MCP

从 `mcp-configs/mcp-servers.json` 将所需的 MCP 服务器复制到 `~/.claude.json`。

**重要:** 请将 `YOUR_*_HERE` 占位符替换为实际的 API 密钥。

---

## 核心概念

### 代理

子代理处理限定范围内的任务。例如：

```markdown
---
name: code-reviewer
description: 审查代码质量、安全性和可维护性
tools: ["Read", "Grep", "Glob", "Bash"]
model: opus
---

你是一名经验丰富的代码审查员...

```

### 技能

技能是由命令或代理调用的工作流定义：

```markdown
# TDD 工作流

1. 先定义接口
2. 编写失败的测试 (RED)
3. 实现最简代码 (GREEN)
4. 重构 (IMPROVE)
5. 确认 80%+ 覆盖率
```

### 钩子

钩子在工具事件时被触发。例如 - 关于 console.log 的警告：

```json
{
  "matcher": "tool == \"Edit\" && tool_input.file_path matches \"\\\\.(ts|tsx|js|jsx)$\"",
  "hooks": [{
    "type": "command",
    "command": "#!/bin/bash\ngrep -n 'console\\.log' \"$file_path\" && echo '[Hook] Remove console.log' >&2"
  }]
}
```

### 规则

规则是始终需要遵循的指南，组织在 `common/`（语言无关）+ 语言特定目录中：

```
rules/
  common/          # 通用原则（始终安装）
  typescript/      # TS/JS 特定模式与工具
  python/          # Python 特定模式与工具
  golang/          # Go 特定模式与工具
```

安装和结构的详细信息请参见 [`rules/README.md`](rules/README.md)。

---

## 运行测试

插件包含全面的测试套件：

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

**我们热烈欢迎并鼓励贡献。**

本仓库旨在成为社区资源。如果你有以下内容：
- 有用的代理或技能
- 巧妙的钩子
- 更好的 MCP 配置
- 改进的规则

请随时贡献！指南请参见 [CONTRIBUTING.md](CONTRIBUTING.md)。

### 贡献想法

- 语言特定技能（Rust、C#、Swift、Kotlin） — Go、Python、Java 已包含
- 框架特定配置（Rails、Laravel、FastAPI） — Django、NestJS、Spring Boot 已包含
- DevOps 代理（Kubernetes、Terraform、AWS、Docker）
- 测试策略（不同框架、视觉回归）
- 专业领域知识（ML、数据工程、移动开发）

---

## Cursor IDE 支持

ecc-universal 包含 [Cursor IDE](https://cursor.com) 的预翻译配置。`.cursor/` 目录包含适用于 Cursor 格式的规则、代理、技能、命令和 MCP 配置。

### 快速开始 (Cursor)

```bash
# 安装包
npm install ecc-universal

# 安装语言
./install.sh --target cursor typescript
./install.sh --target cursor python golang
```

### 翻译内容

| 组件 | Claude Code → Cursor | 对等性 |
|-----------|---------------------|--------|
| Rules | 添加 YAML frontmatter、路径扁平化 | 完全 |
| Agents | 模型 ID 展开、工具 → 只读标志 | 完全 |
| Skills | 无需修改（同一标准） | 相同 |
| Commands | 更新路径引用、multi-* 存根化 | 部分 |
| MCP Config | 更新环境插值语法 | 完全 |
| Hooks | 无 Cursor 对应项 | 请参见替代方案 |

详细信息请参见 [.cursor/README.md](.cursor/README.md) 和完整迁移指南 [.cursor/MIGRATION.md](.cursor/MIGRATION.md)。

---

## OpenCode 支持

ECC 提供**完整的 OpenCode 支持**，包括插件和钩子。

### 快速开始

```bash
# 安装 OpenCode
npm install -g opencode

# 在仓库根目录运行
opencode
```

配置将从 `.opencode/opencode.json` 自动检测。

### 功能对等性

| 功能 | Claude Code | OpenCode | 状态 |
|---------|-------------|----------|--------|
| Agents | 通过: 14 个代理 | 通过: 12 个代理 | **Claude Code 领先** |
| Commands | 通过: 30 个命令 | 通过: 24 个命令 | **Claude Code 领先** |
| Skills | 通过: 28 个技能 | 通过: 16 个技能 | **Claude Code 领先** |
| Hooks | 通过: 3 个阶段 | 通过: 20+ 事件 | **OpenCode 更多！** |
| Rules | 通过: 8 条规则 | 通过: 8 条规则 | **完全对等** |
| MCP Servers | 通过: 完整 | 通过: 完整 | **完全对等** |
| Custom Tools | 通过: 通过钩子 | 通过: 原生支持 | **OpenCode 更优** |

### 通过插件的钩子支持

OpenCode 的插件系统比 Claude Code 更先进，拥有 20+ 事件类型：

| Claude Code 钩子 | OpenCode 插件事件 |
|-----------------|----------------------|
| PreToolUse | `tool.execute.before` |
| PostToolUse | `tool.execute.after` |
| Stop | `session.idle` |
| SessionStart | `session.created` |
| SessionEnd | `session.deleted` |

**额外 OpenCode 事件**: `file.edited`, `file.watcher.updated`, `message.updated`, `lsp.client.diagnostics`, `tui.toast.show` 等。

### 可用命令（24 个）

| 命令 | 说明 |
|---------|-------------|
| `/plan` | 创建实现计划 |
| `/tdd` | 执行 TDD 工作流 |
| `/code-review` | 审查代码变更 |
| `/security` | 执行安全审查 |
| `/build-fix` | 修复构建错误 |
| `/e2e` | 生成 E2E 测试 |
| `/refactor-clean` | 删除死代码 |
| `/orchestrate` | 多代理工作流 |
| `/learn` | 从会话中提取模式 |
| `/checkpoint` | 保存验证状态 |
| `/verify` | 执行验证循环 |
| `/eval` | 基于基准进行评估 |
| `/update-docs` | 更新文档 |
| `/update-codemaps` | 更新代码地图 |
| `/test-coverage` | 分析覆盖率 |
| `/go-review` | Go 代码审查 |
| `/go-test` | Go TDD 工作流 |
| `/go-build` | 修复 Go 构建错误 |
| `/skill-create` | 从 Git 生成技能 |
| `/instinct-status` | 显示已学习的直觉 |
| `/instinct-import` | 导入直觉 |
| `/instinct-export` | 导出直觉 |
| `/evolve` | 将直觉聚类为技能 |
| `/setup-pm` | 设置包管理器 |

### 插件安装

**选项 1：直接使用**
```bash
cd everything-claude-code
opencode
```

**选项 2：作为 npm 包安装**
```bash
npm install ecc-universal
```

然后添加到 `opencode.json`：
```json
{
  "plugin": ["ecc-universal"]
}
```

### 文档

- **迁移指南**: `.opencode/MIGRATION.md`
- **OpenCode 插件 README**: `.opencode/README.md`
- **集成规则**: `.opencode/instructions/INSTRUCTIONS.md`
- **LLM 文档**: `llms.txt`（完整的 OpenCode 文档）

---

## 背景

自实验版本发布以来，我一直使用 Claude Code。2025 年 9 月，我与 [@DRodriguezFX](https://x.com/DRodriguezFX) 一起使用 Claude Code 构建了 [zenith.chat](https://zenith.chat)，并在 Anthropic x Forum Ventures 黑客松中获胜。

这些配置已在多个生产环境应用中经过实战测试。

---

## WARNING: 重要注意事项

### 上下文窗口管理

**重要:** 不要一次性启用所有 MCP。启用过多工具可能会导致 200k 上下文窗口缩小到 70k。

经验法则：
- 配置 20-30 个 MCP
- 每个项目保持启用少于 10 个
- 活跃工具少于 80 个

在项目配置中使用 `disabledMcpServers` 禁用未使用的工具。

### 自定义

这些配置是为我的工作流设计的。你应该：
1. 从与你相关的部分开始
2. 根据自己的技术栈进行调整
3. 删除不使用的部分
4. 添加自己的模式

---

## Star 历史

[![Star History Chart](https://api.star-history.com/svg?repos=affaan-m/everything-claude-code&type=Date)](https://star-history.com/#affaan-m/everything-claude-code&Date)

---

## 链接

- **简洁指南（请先读这个）:** [Everything Claude Code 简洁指南](https://x.com/affaanmustafa/status/2012378465664745795)
- **详细指南（进阶）:** [Everything Claude Code 详细指南](https://x.com/affaanmustafa/status/2014040193557471352)
- **关注:** [@affaanmustafa](https://x.com/affaanmustafa)
- **zenith.chat:** [zenith.chat](https://zenith.chat)
- **技能目录:** awesome-agent-skills（社区管理的代理技能目录）

---

## 许可协议

MIT - 自由使用、根据需要修改、尽可能贡献。

---

**如果这个仓库对你有帮助，请给它一个 Star。请阅读两个指南。祝构建出精彩的作品。**
