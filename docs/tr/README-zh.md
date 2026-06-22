# Everything Claude Code

[![Stars](https://img.shields.io/github/stars/affaan-m/everything-claude-code?style=flat)](https://github.com/affaan-m/everything-claude-code/stargazers)
[![Forks](https://img.shields.io/github/forks/affaan-m/everything-claude-code?style=flat)](https://github.com/affaan-m/everything-claude-code/network/members)
[![Contributors](https://img.shields.io/github/contributors/affaan-m/everything-claude-code?style=flat)](https://github.com/affaan-m/everything-claude-code/graphs/contributors)
[![npm ecc-universal](https://img.shields.io/npm/dw/ecc-universal?label=ecc-universal%20haftalık%20indirme&logo=npm)](https://www.npmjs.com/package/ecc-universal)
[![npm ecc-agentshield](https://img.shields.io/npm/dw/ecc-agentshield?label=ecc-agentshield%20haftalık%20indirme&logo=npm)](https://www.npmjs.com/package/ecc-agentshield)
[![GitHub App Install](https://img.shields.io/badge/GitHub%20App-150%20kurulum-2ea44f?logo=github)](https://github.com/marketplace/ecc-tools)
[![License](https://img.shields.io/badge/lisans-MIT-blue.svg)](../../LICENSE)
![Shell](https://img.shields.io/badge/-Shell-4EAA25?logo=gnu-bash&logoColor=white)
![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/-Python-3776AB?logo=python&logoColor=white)
![Go](https://img.shields.io/badge/-Go-00ADD8?logo=go&logoColor=white)
![Java](https://img.shields.io/badge/-Java-ED8B00?logo=openjdk&logoColor=white)
![Perl](https://img.shields.io/badge/-Perl-39457E?logo=perl&logoColor=white)
![Markdown](https://img.shields.io/badge/-Markdown-000000?logo=markdown&logoColor=white)

> **140K+ 星标** | **21K+ 复刻 (fork)** | **170+ 贡献者** | **12+ 语言生态系统** | **Anthropic 黑客马拉松获奖项目**

---

<div align="center">

**Dil / Language / 语言 / 語言 / Язык / Ngôn ngữ**

[**English**](../../README.md) | [Português (Brasil)](../pt-BR/README.md) | [简体中文](../../README.zh-CN.md) | [繁體中文](../zh-TW/README.md) | [日本語](../ja-JP/README.md) | [한국어](../ko-KR/README.md) | [**Türkçe**](README.md) | [Русский](../ru/README.md) | [Tiếng Việt](../vi-VN/README.md) | [ไทย](../th/README.md) | [Deutsch](../de-DE/README.md)

</div>

---

**AI 代理框架 (agent harness) 的性能优化系统。来自 Anthropic 黑客马拉松获奖项目。**

这不仅仅是配置文件。而是一套完整的系统：技能 (skills)、直觉 (instincts)、内存优化、持续学习、安全扫描和以研究为导向的开发。经过 10 多个月的密集日常使用——在构建真实产品的过程中不断演进——形成了生产就绪的代理 (agents)、钩子 (hooks)、命令 (commands)、规则 (rules) 和 MCP 配置。

适用于 **Claude Code**、**Codex**、**Cursor**、**OpenCode**、**Gemini** 及其他 AI 代理框架 (agent harness)。

---

## 指南 (Rehberler)

本仓库仅包含原始代码。指南中解释了一切。

<table>
<tr>
<td width="33%">
<a href="https://x.com/affaanmustafa/status/2012378465664745795">
<img src="../../assets/images/guides/shorthand-guide.png" alt="Everything Claude Code 快速指南" />
</a>
</td>
<td width="33%">
<a href="https://x.com/affaanmustafa/status/2014040193557471352">
<img src="../../assets/images/guides/longform-guide.png" alt="Everything Claude Code 详细指南" />
</a>
</td>
<td width="33%">
<a href="https://x.com/affaanmustafa/status/2033263813387223421">
<img src="../../assets/images/security/security-guide-header.png" alt="代理安全快速指南" />
</a>
</td>
</tr>
<tr>
<td align="center"><b>快速指南</b><br/>安装、基础、理念。<b>请先阅读此篇。</b></td>
<td align="center"><b>详细指南</b><br/>令牌 (token) 优化、内存持久化、评估 (eval)、并行化。</td>
<td align="center"><b>安全指南</b><br/>攻击向量、沙箱 (sandboxing)、清理 (sanitization)、CVE、AgentShield。</td>
</tr>
</table>

| 主题 | 你将学到 |
|------|---------|
| 令牌优化 (Token Optimization) | 模型选择、系统提示词缩减、后台进程 (background process) |
| 内存持久化 (Memory Persistence) | 跨会话自动保存/加载上下文的钩子 (hook) |
| 持续学习 (Continuous Learning) | 从会话中自动提取模式 (pattern) 并转化为可复用的技能 (skill) |
| 验证循环 (Verification Loop) | 检查点 (checkpoint) 与持续评估、评分器类型、pass@k 指标 |
| 并行化 (Parallelization) | Git 工作树 (worktree)、级联方法、何时扩展实例 |
| 子代理编排 (Subagent Orchestration) | 上下文问题、迭代检索模式 (iterative retrieval pattern) |

---

## 更新内容

### v2.0.0 — 代理框架操作系统 (Ajan Harness İşletim Sistemi) (2026 年 6 月)

2.0 系列稳定版：261 项技能、控制面板基础设施、MCP 清单、工作树生命周期服务以及 [Discord 社区](https://discord.gg/36yGMHGFbR)。

### v2.0.0-rc.1 — Surface Sync、操作员工作流及 ECC 2.0 Alpha (2026 年 4 月)

- **公开表面与实时仓库同步** — 元数据、目录数量、插件清单 (plugin manifest) 及面向安装的文档现已与实际的 OSS 外观相匹配。
- **操作员 (operatör) 和面向外部的工作流持续扩展** — `brand-voice`、`social-graph-ranker`、`customer-billing-ops`、`google-workspace-ops` 及相关操作员技能在同一系统内完成。
- **媒体与发布工具** — `manim-video`、`remotion-video-creation` 及社交媒体发布面将技术讲解和公告流程纳入同一仓库。
- **框架和产品面扩展** — `nestjs-patterns`、更丰富的 Codex/OpenCode 安装面以及跨框架打包改进，使仓库超越了 Claude Code 的范畴。
- **ECC 2.0 alpha 已在仓库中** — `ecc2/` 下的 Rust 控制层现已可在本地编译，并提供 `dashboard`、`start`、`sessions`、`status`、`stop`、`resume` 和 `daemon` 命令。
- **生态系统巩固** — AgentShield、ECC Tools 成本控制、计费门户工作及 Web 界面持续围绕核心插件共同发展。

### v1.9.0 — 选择性安装与语言扩展 (2026 年 3 月)

- **选择性安装架构** — 通过 `install-plan.js` 和 `install-apply.js` 实现的基于清单 (manifest) 的安装流水线 (pipeline)，支持目标组件安装。状态存储 (state store) 跟踪已安装内容并允许增量更新。
- **6 个新的代理 (agent)** — `typescript-reviewer`、`pytorch-build-resolver`、`java-build-resolver`、`java-reviewer`、`kotlin-reviewer`、`kotlin-build-resolver`，将语言支持扩展至 10 种语言。
- **新技能 (skill)** — 深度学习工作流的 `pytorch-patterns`、API 参考查询的 `documentation-lookup`、现代 JS 工具链的 `bun-runtime` 和 `nextjs-turbopack`，外加 8 个运营领域技能和 `mcp-server-patterns`。
- **会话与状态基础设施** — 带有 SQLite 状态存储的查询 CLI、用于结构化记录的会话适配器 (session adapter)、用于自我进化技能 (skill) 的技能进化基础 (skill evolution foundation)。
- **编排改进** — 框架审计评分变为确定性，编排状态和启动器兼容性得到巩固，通过 5 层防护防止观察者循环。
- **观察者可靠性** — 通过限流 (throttling) 和尾部采样 (tail sampling) 修复内存爆炸问题，沙箱访问修复，延迟启动逻辑和重入保护。
- **12 种语言生态系统** — 在现有的 TypeScript、Python、Go 和通用规则基础上，新增了 Java、PHP、Perl、Kotlin/Android/KMP、C++ 和 Rust 的规则。
- **社区贡献** — 韩语和中文翻译、安全钩子 (security hook)、biome 钩子优化、视频处理技能、运营技能、PowerShell 安装程序、Antigravity IDE 支持。
- **CI 加固** — 修复 19 个测试错误、强制目录数量验证、安装清单验证，全套测试均为绿色。

### v1.8.0 — 框架性能系统 (2026 年 3 月)

- **框架优先版本** — ECC 现在被明确界定为代理框架 (agent harness) 性能优化系统，而不仅仅是一个配置包。
- **钩子可靠性改进** — SessionStart 根目录回退 (fallback)、停止阶段的会话摘要、以及用基于脚本的钩子替换脆弱的单行内联脚本。
- **钩子运行时控制** — `ECC_HOOK_PROFILE=minimal|standard|strict` 和 `ECC_DISABLED_HOOKS=...` 用于无需编辑钩子文件即可实现运行时门控 (runtime gating)。
- **新的框架命令** — `/harness-audit`、`/loop-start`、`/loop-status`、`/quality-gate`、`/model-route`。
- **NanoClaw v2** — 模型路由 (model routing)、技能热加载 (skill hot-load)、会话分支/搜索/导出/压缩/指标。
- **跨框架对等性** — Claude Code、Cursor、OpenCode 和 Codex 应用/CLI 之间的行为得到了严格统一。
- **997 个内部测试通过** — 经过钩子/运行时重构和兼容性更新后，整套测试均为绿色。

[完整变更日志请参阅 Releases 部分](https://github.com/affaan-m/everything-claude-code/releases)。

---

## 快速入门

从开始到运行只需不到 2 分钟：

### 步骤 1：安装插件 (Plugin)

```bash
# 添加 Marketplaace
/plugin marketplace add https://github.com/affaan-m/ECC

# 安装插件
/plugin install ecc@ecc
```

### 步骤 2：安装规则 (Rule) (必需)

> WARNING: **重要提示：** Claude Code 插件 (plugin) 无法自动部署规则 (rule)。您必须手动安装：

```bash
# 先克隆仓库
git clone https://github.com/affaan-m/everything-claude-code.git
cd everything-claude-code

# 安装依赖（选择您的包管理器）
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

# npm 安装的兼容入口点也可跨平台运行
npx ecc-install typescript
```

手动安装说明请参阅 `rules/` 文件夹中的 README。

### 步骤 3：开始使用

```bash
# 试用命令（插件安装使用带命名空间的格式）
/ecc:plan "添加用户身份验证"

# 手动安装（选项 2）使用较短格式：
# /plan "添加用户身份验证"

# 查看可用命令
/plugin list ecc@ecc
```

**就是这样！** 您现在可以访问 28 个代理 (agent)、116 项技能 (skill) 和 59 个命令 (command)。

---

## 跨平台支持

该插件现已全面支持 **Windows、macOS 和 Linux**，并与主要 IDE（Cursor、OpenCode、Antigravity）和 CLI 框架 (harness) 紧密集成。所有钩子 (hook) 和脚本均已使用 Node.js 重写，以实现最大兼容性。

### 包管理器检测

插件会自动检测您偏好的包管理器（npm、pnpm、yarn 或 bun），优先级顺序如下：

1. **环境变量**：`CLAUDE_PACKAGE_MANAGER`
2. **项目配置**：`.claude/package-manager.json`
3. **package.json**：`packageManager` 字段
4. **锁定文件**：通过 package-lock.json、yarn.lock、pnpm-lock.yaml 或 bun.lockb 检测
5. **全局配置**：`~/.claude/package-manager.json`
6. **回退**：第一个可用的包管理器

设置您偏好的包管理器：

```bash
# 通过环境变量
export CLAUDE_PACKAGE_MANAGER=pnpm

# 通过全局配置
node scripts/setup-package-manager.js --global pnpm

# 通过项目配置
node scripts/setup-package-manager.js --project bun

# 检测当前设置
node scripts/setup-package-manager.js --detect
```

或在 Claude Code 中使用 `/setup-pm` 命令。

### 钩子运行时控制

使用运行时标志调整严格度或临时禁用特定钩子：

```bash
# 钩子严格度配置文件（默认：standard）
export ECC_HOOK_PROFILE=standard

# 要禁用的钩子 ID（逗号分隔）
export ECC_DISABLED_HOOKS="pre:bash:tmux-reminder,post:edit:typecheck"
```

---

## 目录结构

本仓库是一个 **Claude Code 插件 (plugin)** — 可直接安装，也可手动复制组件。

```
everything-claude-code/
|-- .claude-plugin/   # 插件 (plugin) 和市场 (marketplace) 清单
|   |-- plugin.json         # 插件元数据和组件路径
|   |-- marketplace.json    # 用于 /plugin marketplace add 的市场目录
|
|-- agents/           # 用于委派的 28 个专用子代理 (subagent)
|   |-- planner.md           # 功能实现规划
|   |-- architect.md         # 系统设计决策
|   |-- tdd-guide.md         # 测试驱动开发 (TDD)
|   |-- code-reviewer.md     # 质量与安全审查
|   |-- security-reviewer.md # 漏洞分析
|   |-- build-error-resolver.md
|   |-- e2e-runner.md        # Playwright 端到端测试
|   |-- refactor-cleaner.md  # 死代码清理
|   |-- doc-updater.md       # 文档同步
|   |-- docs-lookup.md       # 文档/API 查询
|   |-- chief-of-staff.md    # 通信分流与草稿
|   |-- loop-operator.md     # 自主循环执行
|   |-- harness-optimizer.md # 框架配置调优
|   |-- 以及更多...
|
|-- skills/           # 工作流定义和领域知识
|   |-- coding-standards/           # 语言最佳实践
|   |-- backend-patterns/           # API、数据库、缓存模式 (pattern)
|   |-- frontend-patterns/          # React、Next.js 模式 (pattern)
|   |-- security-review/            # 安全检查清单
|   |-- tdd-workflow/               # TDD 方法论
|   |-- continuous-learning/        # 从会话中自动提取模式 (pattern)
|   |-- django-patterns/            # Django 模式 (pattern)
|   |-- golang-patterns/            # Go 惯用法和最佳实践
|   |-- 以及 100+ 更多技能 (skill)...
|
|-- commands/         # 用于快速执行的斜杠命令 (slash command)
|   |-- tdd.md              # /tdd - 测试驱动开发
|   |-- plan.md             # /plan - 实现规划
|   |-- e2e.md              # /e2e - 端到端测试生成
|   |-- code-review.md      # /code-review - 质量审查
|   |-- build-fix.md        # /build-fix - 修复构建错误
|   |-- 以及 50+ 更多命令 (command)...
|
|-- rules/            # 始终遵循的规则（复制到 ~/.claude/rules/）
|   |-- README.md            # 结构概览和安装指南
|   |-- common/              # 语言无关的原则
|   |   |-- coding-style.md    # 不可变性、文件组织
|   |   |-- git-workflow.md    # 提交格式、PR 流程
|   |   |-- testing.md         # TDD、80% 覆盖率要求
|   |   |-- performance.md     # 模型选择、上下文管理
|   |   |-- patterns.md        # 设计模式 (pattern)
|   |   |-- hooks.md           # 钩子架构
|   |   |-- agents.md          # 何时委派给子代理 (subagent)
|   |   |-- security.md        # 强制性安全检查
|   |-- typescript/          # TypeScript/JavaScript 专用
|   |-- python/              # Python 专用
|   |-- golang/              # Go 专用
|   |-- swift/               # Swift 专用
|   |-- php/                 # PHP 专用
|
|-- hooks/            # 基于触发的自动化
|   |-- hooks.json                # 所有钩子的配置
|   |-- memory-persistence/       # 会话生命周期钩子
|   |-- strategic-compact/        # 压缩建议
|
|-- scripts/          # 跨平台 Node.js 脚本
|   |-- lib/                     # 共享辅助工具
|   |-- hooks/                   # 钩子实现
|   |-- setup-package-manager.js # 交互式包管理器设置
|
|-- mcp-configs/      # MCP 服务器配置
|   |-- mcp-servers.json    # GitHub、Supabase、Vercel、Railway 等
```

---

## 我应该使用哪个代理 (Agent)？

不确定从哪里开始？请使用此快速参考：

| 我想... | 使用此命令 | 使用的代理 |
|---------|-----------|-----------|
| 规划一个新功能 | `/ecc:plan "添加认证"` | planner |
| 设计系统架构 | `/ecc:plan` + architect 代理 | architect |
| 先写测试再写代码 | `/tdd` | tdd-guide |
| 审查我写的代码 | `/code-review` | code-reviewer |
| 修复失败的构建 | `/build-fix` | build-error-resolver |
| 运行端到端测试 | `/e2e` | e2e-runner |
| 查找安全漏洞 | `/security-scan` | security-reviewer |
| 移除死代码 | `/refactor-clean` | refactor-cleaner |
| 更新文档 | `/update-docs` | doc-updater |
| 审查 Go 代码 | `/go-review` | go-reviewer |
| 审查 Python 代码 | `/python-review` | python-reviewer |

### 常见工作流

**启动一个新功能：**
```
/ecc:plan "通过 OAuth 添加用户身份验证"
                                              → planner 创建实现计划
/tdd                                          → tdd-guide 强制先写测试
/code-review                                  → code-reviewer 检查您的工作
```

**修复一个 Bug：**
```
/tdd                                          → tdd-guide：编写一个重现 bug 的失败测试
                                              → 应用修复，验证测试通过
/code-review                                  → code-reviewer：捕获回归
```

**准备生产环境：**
```
/security-scan                                → security-reviewer：OWASP Top 10 审计
/e2e                                          → e2e-runner：关键用户流程测试
/test-coverage                                → 验证 80%+ 覆盖率
```

---

## 常见问题 (SSS)

<details>
<summary><b>如何检查已安装了哪些代理 (agent) / 命令 (command)？</b></summary>

```bash
/plugin list ecc@ecc
```

这将显示插件中所有可用的代理 (agent)、命令 (command) 和技能 (skill)。
</details>

<details>
<summary><b>我的钩子 (hook) 不工作 / 收到 "重复的钩子文件" 错误</b></summary>

这是最常见的问题。不要向 `.claude-plugin/plugin.json` **添加** `"hooks"` 字段。Claude Code v2.1+ 会自动从已安装的插件中加载 `hooks/hooks.json`。显式指定会导致重复检测错误。请参见 [#29](https://github.com/affaan-m/everything-claude-code/issues/29)、[#52](https://github.com/affaan-m/everything-claude-code/issues/52)、[#103](https://github.com/affaan-m/everything-claude-code/issues/103)。
</details>

<details>
<summary><b>我的上下文窗口 (context window) 在缩小 / Claude 上下文耗尽</b></summary>

过多的 MCP 服务器正在消耗您的上下文。每个 MCP 工具描述都会从您 200k 的窗口中消耗令牌 (token)，可能将其降至约 70k。

**修复：** 按项目禁用未使用的 MCP：
```json
// 在您项目的 .claude/settings.json 中
{
  "disabledMcpServers": ["supabase", "railway", "vercel"]
}
```

保持活跃的 MCP 少于 10 个，活跃工具少于 80 个。
</details>

<details>
<summary><b>我可以只使用部分组件吗（例如，仅代理）？</b></summary>

可以。使用选项 2（手动安装）并仅复制您需要的内容：

```bash
# 仅代理 (agent)
cp everything-claude-code/agents/*.md ~/.claude/agents/

# 仅规则 (rule)
cp -r everything-claude-code/rules/common ~/.claude/rules/common
```

每个组件完全独立。
</details>

<details>
<summary><b>这能在 Cursor / OpenCode / Codex / Antigravity 上运行吗？</b></summary>

可以。ECC 是跨平台的：
- **Cursor**：`.cursor/` 中提供了预转换的配置。请参阅 [Cursor IDE 支持](../../README.md#cursor-ide-support) 部分。
- **OpenCode**：`.opencode/` 中提供完整的插件支持。请参阅 [OpenCode 支持](../../README.md#opencode-support) 部分。
- **Codex**：macOS 应用和 CLI 的一流支持。请参阅 PR [#257](https://github.com/affaan-m/everything-claude-code/pull/257)。
- **Antigravity**：工作流、技能 (skill) 和 `.agent/` 中扁平化规则 (rule) 的紧密集成安装。
- **Claude Code**：原生支持 — 这是主要目标平台。
</details>

<details>
<summary><b>如何贡献新的技能 (skill) 或代理 (agent)？</b></summary>

请参阅 [CONTRIBUTING.md](../../CONTRIBUTING.md)。简要版：
1. Fork 本仓库
2. 在 `skills/your-skill-name/SKILL.md` 中创建您的技能（带 YAML 前置元数据）
3. 或者在 `agents/your-agent.md` 中创建代理
4. 提交 PR，附带清晰的说明，解释它的功能和使用时机
</details>

---

## 运行测试

插件包含一套全面的测试套件：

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

本仓库旨在成为一个社区资源。如果您拥有：
- 有用的代理 (agent) 或技能 (skill)
- 智能的钩子 (hook)
- 更优的 MCP 配置
- 改进的规则 (rule)

请贡献！有关指南，请参阅 [CONTRIBUTING.md](../../CONTRIBUTING.md)。

### 贡献创意

- 语言特定的技能（Rust、C#、Kotlin、Java）— Go、Python、Perl、Swift 和 TypeScript 已包含
- 框架特定的配置（Rails、FastAPI）— Django、NestJS、Spring Boot 和 Laravel 已包含
- DevOps 代理（Kubernetes、Terraform、AWS、Docker）
- 测试策略（不同框架、视觉回归）
- 领域特定知识（机器学习、数据工程、移动端）

---

## 许可证

MIT — 随意使用，按需修改，如有余力请回馈社区。

---

**如果本仓库对您有帮助，请给它点个星标。阅读两篇指南。做出一些了不起的事情。**
