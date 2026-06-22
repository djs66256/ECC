**语言:** [English](../../README.md) | [Português (Brasil)](../pt-BR/README.md) | **简体中文** | [繁體中文](../zh-TW/README.md) | [日本語](../ja-JP/README.md) | [한국어](../ko-KR/README.md) | [Türkçe](../tr/README.md) | [Русский](./README.md) | [Tiếng Việt](../vi-VN/README.md) | [ไทย](../th/README.md) | [Deutsch](../de-DE/README.md)

# Everything Claude Code

![Everything Claude Code — 人工智能代理环境效率增强系统](../../assets/hero.png)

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
![Perl](https://img.shields.io/badge/-Perl-39457E?logo=perl&logoColor=white)
![Markdown](https://img.shields.io/badge/-Markdown-000000?logo=markdown&logoColor=white)

> **140K+ Stars** | **21K+ Forks** | **170+ Contributors** | **12+ Language Ecosystems** | **Anthropic Hackathon Winner**

---

<div align="center">

**语言**

[**English**](../../README.md) | [Português (Brasil)](../pt-BR/README.md) | **简体中文** | [繁體中文](../zh-TW/README.md) | [日本語](../ja-JP/README.md) | [한국어](../ko-KR/README.md) | [Türkçe](../tr/README.md) | [Русский](./README.md) | [Tiếng Việt](../vi-VN/README.md) | [ไทย](../th/README.md) | [Deutsch](../de-DE/README.md)

</div>

---

**为人工智能代理环境打造的效率增强系统。来自 Anthropic 黑客马拉松获奖者。**

这不仅仅是配置文件。这是一套完整的系统：技能 (Skills)、直觉 (Instincts)、内存优化、持续学习、安全扫描和以研究为先的开发方法。包含经过 10 个多月高强度的日常真实产品开发打磨而成的、可直接投入生产使用的代理 (Agents)、技能 (Skills)、钩子 (Hooks)、规则 (Rules)、MCP 配置以及向后兼容的命令填充程序。

适用于 **Claude Code**、**Codex**、**Cursor**、**OpenCode**、**Gemini** 及其他人工智能代理环境。

ECC v2.0.0-rc.1 在此可复用层之上新增了 Hermes 公共操作器历史记录：从 [Hermes 设置指南](../HERMES-SETUP.md) 开始，然后阅读 [rc.1 发布说明](../releases/2.0.0-rc.1/release-notes.md) 和 [跨平台架构文档](../architecture/cross-harness.md)。

---

## 指南

本仓库仅包含源代码。指南文档解释了其他所有内容。

<table>
<tr>
<td width="33%">
<a href="https://x.com/affaanmustafa/status/2012378465664745795">
<img src="../../assets/images/guides/shorthand-guide.png" alt="Everything Claude Code 简明指南" />
</a>
</td>
<td width="33%">
<a href="https://x.com/affaanmustafa/status/2014040193557471352">
<img src="../../assets/images/guides/longform-guide.png" alt="Everything Claude Code 详细指南" />
</a>
</td>
<td width="33%">
<a href="https://x.com/affaanmustafa/status/2033263813387223421">
<img src="../../assets/images/security/security-guide-header.png" alt="代理系统安全简明指南" />
</a>
</td>
</tr>
<tr>
<td align="center"><b>简明指南</b><br/>安装、基础、理念。<b>请先阅读此指南。</b></td>
<td align="center"><b>详细指南</b><br/>Token 优化、内存持久化、评估 (Evals)、并行化。</td>
<td align="center"><b>安全指南</b><br/>攻击向量、沙箱、数据清理、CVE、AgentShield。</td>
</tr>
</table>

| 主题 | 您将学到什么 |
|------|-------------|
| Token 优化 | 模型选择、系统提示词缩减、后台进程 |
| 内存持久化 | 自动在会话间保存和加载上下文的钩子 |
| 持续学习 | 从会话中自动提取模式并生成可复用的技能 |
| 验证循环 | 检查点与持续评估、评估器类型、pass@k 指标 |
| 并行化 | Git Worktree、级联方法、何时扩展实例 |
| 子代理编排 | 上下文问题、迭代提取模式 |

---

## 新特性

### v2.0.0-rc.1 — 公共面板更新、操作器工作流与 ECC 2.0 Alpha（2026 年 4 月）

- **Dashboard GUI** — 基于 Tkinter 的全新桌面应用程序（`ecc_dashboard.py` 或 `npm run dashboard`），支持深色/浅色主题切换、字体设置，并在标题栏和任务栏中显示项目 Logo。
- **公共面板已与当前仓库同步** — 元数据、目录计数、插件清单和安装文档现已与真实 OSS 数据集匹配：50 个代理、185 个技能和 68 个向后兼容的命令填充程序。
- **操作器与对外工作流扩展** — `brand-voice`、`social-graph-ranker`、`connections-optimizer`、`customer-billing-ops`、`ecc-tools-cost-audit`、`google-workspace-ops`、`project-flow-ops` 和 `workspace-surface-audit` 丰富了操作器方向。
- **媒体与启动工具** — `manim-video`、`remotion-video-creation` 以及更新的社交媒体发布接口，将技术讲解和启动内容纳入同一系统。
- **框架与产品支持增长** — `nestjs-patterns`、更完善的 Codex/OpenCode 安装路径以及扩展的跨平台打包，确保该仓库不仅限于 Claude Code。
- **ECC 2.0 Alpha 已纳入仓库目录树** — 位于 `ecc2/` 的 Rust 控制平面原型现已支持本地构建，并提供 `dashboard`、`start`、`sessions`、`status`、`stop`、`resume` 和 `daemon` 命令。这是一个可用的 Alpha 版本，但尚未正式发布。
- **生态体系巩固** — AgentShield、ECC Tools 成本控制、计费门户和网站更新继续围绕核心插件交付，而非分散到独立方向。

### v1.9.0 — 选择性安装与语言支持扩展（2026 年 3 月）

- **选择性安装架构** — 基于清单的安装，通过 `install-plan.js` 和 `install-apply.js` 实现精确组件安装。状态存储跟踪已安装组件并支持增量更新。
- **6 个新代理** — `typescript-reviewer`、`pytorch-build-resolver`、`java-build-resolver`、`java-reviewer`、`kotlin-reviewer`、`kotlin-build-resolver` 将语言覆盖扩展至 10 种语言。
- **新技能** — `pytorch-patterns` 用于深度学习工作流、`documentation-lookup` 用于 API 参考文档查询、`bun-runtime` 和 `nextjs-turbopack` 用于现代 JS 工具，以及 8 个运营领域的技能和 `mcp-server-patterns`。
- **会话与状态基础设施** — 基于 SQLite 的状态存储，提供 CLI 查询、结构化会话记录适配器、以及技能自我进化的基础。
- **编排重构** — 环境审计评估变为确定性执行、编排状态和启动器兼容性得到加强、通过 5 层防护实现了 Observer 循环预防。
- **Observer 可靠性** — 通过节流和尾部采样修复了内存爆炸增长、修复了沙箱访问、引入了惰性启动逻辑和重入保护。
- **12 种语言生态** — 新增 Java、PHP、Perl、Kotlin/Android/KMP、C++ 和 Rust 规则，覆盖已有的 TypeScript、Python、Go 和通用规则。
- **社区贡献** — 韩语和中文翻译、Biome 钩子优化、视频处理技能、运营技能、PowerShell 安装器、Antigravity IDE 支持。
- **CI 加固** — 修复 19 个测试失败、新增强制目录计数检查、安装清单验证、完整测试套件通过。

### v1.8.0 — AI 代理环境效率增强系统（2026 年 3 月）

- **聚焦 AI 代理环境发布** — ECC 现已明确定位为 AI 代理环境的效率增强系统，而不仅仅是配置集合。
- **钩子可靠性重构** — SessionStart 根目录回退、Stop 阶段会话摘要、基于脚本的钩子替代脆弱的内联单行命令。
- **运行时钩子管理** — `ECC_HOOK_PROFILE=minimal|standard|strict` 和 `ECC_DISABLED_HOOKS=...` 实现运行时限制，无需编辑钩子文件。
- **新环境命令** — `/harness-audit`、`/loop-start`、`/loop-status`、`/quality-gate`、`/model-route`。
- **NanoClaw v2** — 模型路由、技能热加载、会话分支/搜索/导出/压缩/指标。
- **跨环境一致性** — 行为在 Claude Code、Cursor、OpenCode 和 Codex app/CLI 中保持一致。
- **997 个内部测试通过** — 在 hooks/runtime 重构和兼容性更新后，全测试套件变绿。

### v1.7.0 — 跨平台扩展与演示文稿构建器（2026 年 2 月）

- **Codex App + CLI 支持** — 通过 `AGENTS.md`、安装器目标选择和 Codex 文档直接支持 Codex
- **`frontend-slides` 技能** — 无依赖的 HTML 演示文稿构建器，附带 PPTX 转换建议和严格的视口适配规则
- **5 个新通用商业与内容技能** — `article-writing`、`content-engine`、`market-research`、`investor-materials`、`investor-outreach`
- **更广泛的工具覆盖** — 增强了对 Cursor、Codex 和 OpenCode 的支持，确保单一仓库能精确交付到所有主流环境
- **992 个内部测试** — 插件、钩子、技能和打包的扩展验证与回归覆盖

### v1.6.0 — Codex CLI、AgentShield 与 Marketplace（2026 年 2 月）

- **Codex CLI 支持** — 新命令 `/codex-setup` 生成 `codex.md` 以实现与 OpenAI Codex CLI 的兼容
- **7 个新技能** — `search-first`、`swift-actor-persistence`、`swift-protocol-di-testing`、`regex-vs-llm-structured-text`、`content-hash-cache-pattern`、`cost-aware-llm-pipeline`、`skill-stocktake`
- **AgentShield 集成** — `/security-scan` 技能可直接从 Claude Code 启动 AgentShield；1282 个测试，102 条规则
- **GitHub Marketplace** — ECC Tools GitHub App 可在 [github.com/marketplace/ecc-tools](https://github.com/marketplace/ecc-tools) 获取，提供 Free/Pro/Enterprise 套餐
- **合并 30+ 社区 PR** — 来自 30 位贡献者、覆盖 6 种语言的贡献
- **978 个内部测试** — 代理、技能、命令、钩子和规则的扩展验证套件

### v1.4.1 — 错误修复（2026 年 2 月）

- **修复直觉导入时内容丢失问题** — `parse_instinct_file()` 在 `/instinct-import` 过程中静默丢弃了 frontmatter 之后的所有内容（Action、Evidence、Examples 部分）。（[#148](https://github.com/affaan-m/everything-claude-code/issues/148)、[#161](https://github.com/affaan-m/everything-claude-code/pull/161)）

### v1.4.0 — 多语言规则、安装向导与 PM2（2026 年 2 月）

- **交互式安装向导** — 新技能 `configure-ecc` 提供分步配置，支持合并/覆盖检测
- **PM2 与多代理编排** — 6 个新命令（`/pm2`、`/multi-plan`、`/multi-execute`、`/multi-backend`、`/multi-frontend`、`/multi-workflow`），用于管理复杂的多服务工作流
- **多语言规则架构** — 规则从扁平文件重构为 `common/` + `typescript/` + `python/` + `golang/` 目录结构。仅安装所需语言
- **简体中文翻译** — 所有代理、命令、技能和规则的完整翻译（80+ 文件）
- **GitHub Sponsors 支持** — 通过 GitHub Sponsors 支持项目
- **改进的 CONTRIBUTING.md** — 为每种贡献类型提供详细的 PR 模板

### v1.3.0 — OpenCode 插件支持（2026 年 2 月）

- **完全 OpenCode 集成** — 12 个代理、24 条命令、16 个技能，通过 OpenCode 插件系统（20+ 事件类型）支持钩子
- **3 个原生自定义工具** — run-tests、check-coverage、security-audit
- **LLM 文档** — `llms.txt` 包含完整的 OpenCode 文档

### v1.2.0 — 统一命令与技能（2026 年 2 月）

- **Python/Django 支持** — Django 模式、安全、TDD 和验证技能
- **Java Spring Boot 技能** — Spring Boot 的模式、安全、TDD 和验证
- **会话管理** — `/sessions` 命令用于会话历史
- **持续学习 v2** — 基于直觉的学习，包含置信度评分、导入/导出和进化

完整变更日志请参见 [Releases](https://github.com/affaan-m/everything-claude-code/releases)。

---

## 快速开始

在 2 分钟内完成全部设置：

### 仅选择一条安装路径

大多数 Claude Code 用户只需一条安装路径：

- **推荐的默认方式：** 安装 Claude Code 插件，然后仅复制您实际需要的规则文件夹。
- **仅在以下情况使用手动安装器：** 您需要更精细的控制、希望完全绕过插件路径，或者您的 Claude Code 构建无法解析自托管 marketplace 记录。
- **不要叠加使用安装方法。** 最常见的损坏配置是：先 `/plugin install`，再运行 `install.sh --profile full` 或 `npx ecc-install --profile full`。

如果您已经叠加了多个安装并出现重复，请直接跳到 [重置 / 卸载 ECC](#重置--卸载-ecc) 部分。

### 低上下文 / 无钩子路径

如果钩子感觉过于侵入，或者您只需要 ECC 的规则、代理、命令和核心工作流技能，请跳过插件并使用最小手动配置文件：

```bash
./install.sh --profile minimal --target claude
```

```powershell
.\install.ps1 --profile minimal --target claude
# 或
npx ecc-install --profile minimal --target claude
```

此配置文件有意排除了 `hooks-runtime`。

如果您需要普通的核心配置文件但不含钩子，请使用：

```bash
./install.sh --profile core --without baseline:hooks --target claude
```

稍后仅在需要运行时强制执行时再添加钩子：

```bash
./install.sh --target claude --modules hooks-runtime
```

### 先查找所需组件

如果您不确定安装哪个 ECC 配置文件或组件，可以从任何项目中使用打包的顾问工具：

```bash
npx ecc consult "security reviews" --target claude
```

它将返回匹配的组件、相关配置文件以及预览/安装命令。如需查看精确的文件计划，可在安装前使用预览命令。

### 步骤 1：安装插件（推荐）

> 注意：插件方式很方便，但如果您的 Claude Code 构建无法解析自托管 marketplace 记录，下面的 OSS 安装器仍然是最可靠的路径。

```bash
# 添加 marketplace
/plugin marketplace add https://github.com/affaan-m/ECC

# 安装插件
/plugin install ecc@ecc
```

### 关于命名与迁移的说明

ECC 现在有三个公开标识符，它们不可互换：

- GitHub 原始仓库：`affaan-m/everything-claude-code`
- Claude marketplace/plugin 标识符：`ecc@ecc`
- npm 包名：`ecc-universal`

这是有意为之。Anthropic marketplace/plugin 安装使用规范的插件标识符进行键控，因此 ECC 使用 `ecc@ecc`，以使工具名称和 slash 命令命名空间在严格的 Desktop/API 验证器中保持足够简短。旧版本发布仍可能显示之前的 marketplace 长标识符；请仅将其视为过时别名。另请注意，npm 包名保留为 `ecc-universal`，因此 npm 安装和 marketplace 安装特意使用不同的名称。

### 步骤 2：安装规则（必须执行）

> 警告：**重要提示：** Claude Code 插件无法自动分发 `rules`。
>
> 如果您已通过 `/plugin install` 安装了 ECC，**请勿再运行 `./install.sh --profile full`、`.\install.ps1 --profile full` 或 `npx ecc-install --profile full`**。插件已加载 ECC 的技能、命令和钩子。在插件安装后运行完整安装器，会将相同组件复制到用户目录，可能导致技能和运行时行为重复。
>
> 对于通过插件安装的方式，请手动将所需的 `rules/` 目录复制到 `~/.claude/rules/ecc/`。从 `rules/common` 加上一个您实际使用的语言或框架包开始。除非您明确需要全部上下文，否则不要复制所有规则目录。
>
> 仅在您进行完全手动 ECC 安装而非通过插件方式时，才使用完整安装器。
>
> 如果您的本地 Claude 安装已被清除或重置，这并不意味着需要重新购买 ECC。首先运行 `node scripts/ecc.js list-installed`，然后在重新安装之前运行 `node scripts/ecc.js doctor` 和 `node scripts/ecc.js repair`。这通常可以恢复 ECC 管理的文件，而无需重建整个配置。如果问题与 ECC Tools 的账户或 marketplace 访问权限有关，则需要单独处理 billing/account 恢复。

```bash
# 首先克隆仓库
git clone https://github.com/affaan-m/everything-claude-code.git
cd everything-claude-code

# 安装依赖（选择包管理器）
npm install        # 或：pnpm install | yarn install | bun install

# 插件安装路径：仅将 ECC 规则复制到 ECC 命名空间
mkdir -p ~/.claude/rules/ecc
cp -R rules/common ~/.claude/rules/ecc/
cp -R rules/typescript ~/.claude/rules/ecc/

# 完全手动 ECC 安装路径（替代 /plugin install 使用）
# ./install.sh --profile full
```

```powershell
# Windows PowerShell

# 插件安装路径：仅将 ECC 规则复制到 ECC 命名空间
New-Item -ItemType Directory -Force -Path "$HOME/.claude/rules/ecc" | Out-Null
Copy-Item -Recurse rules/common "$HOME/.claude/rules/ecc/"
Copy-Item -Recurse rules/typescript "$HOME/.claude/rules/ecc/"

# 完全手动 ECC 安装路径（替代 /plugin install 使用）
# .\install.ps1 --profile full
# npx ecc-install --profile full
```

手动安装说明请参见 `rules/` 文件夹中的 README。手动复制规则时，请复制整个语言目录（如 `rules/common` 或 `rules/golang`），而非其中的单个文件，以确保相对引用继续生效且文件名不冲突。

### 完全手动安装（备用方案）

仅当您有意跳过插件路径时使用：

```bash
./install.sh --profile full
```

```powershell
.\install.ps1 --profile full
# 或
npx ecc-install --profile full
```

如果选择此路径，请坚持使用。不要再额外运行 `/plugin install`。

### 重置 / 卸载 ECC

如果 ECC 看起来重复、过于侵入或损坏，不要在其之上再次重新安装。

- **插件路径：** 从 Claude Code 中移除插件，然后删除您手动复制到 `~/.claude/rules/ecc/` 的特定规则文件夹。
- **手动安装器 / CLI 路径：** 从仓库根目录首先查看卸载预览：

```bash
node scripts/uninstall.js --dry-run
```

然后删除 ECC 管理的文件：

```bash
node scripts/uninstall.js
```

也可以使用生命周期包装器：

```bash
node scripts/ecc.js list-installed
node scripts/ecc.js doctor
node scripts/ecc.js repair
node scripts/ecc.js uninstall --dry-run
```

ECC 仅删除其安装状态中记录的文件。它不会删除未由自身安装的非相关文件。

如果您混合使用了多种方法，请按以下顺序清理：

1. 移除 Claude Code 的插件安装。
2. 从仓库根目录运行 ECC 卸载命令，删除安装状态管理的文件。
3. 删除任何您手动复制且不再需要的额外规则文件夹。
4. 使用单一路径重新安装一次。

### 步骤 3：开始使用

```bash
# 技能 — 主要工作接口。
# 在 ECC 从 commands/ 迁移期间，现有的 slash 风格命令名称仍继续可用。

# 插件安装使用带命名空间的规范形式
/ecc:plan "添加用户认证"

# 手动安装保留较短的 slash 形式：
# /plan "添加用户认证"

# 查看可用命令
/plugin list ecc@ecc
```

**完成。** 您现在可以访问 50 个代理、185 个技能和 68 个向后兼容的命令填充程序。

### Dashboard GUI

启动桌面仪表盘以可视化方式浏览 ECC 组件：

```bash
npm run dashboard
# 或
python3 ./ecc_dashboard.py
```

**功能特性：**
- 标签页界面：Agents、Skills、Commands、Rules、Settings
- 深色/浅色主题切换
- 字体设置（字体族和字号）
- 标题栏和任务栏中的项目 Logo
- 跨所有组件的搜索和筛选

### 多模型命令需要额外配置

> 警告：`multi-*` 命令 **不** 包含在上述基本插件/规则安装中。
>
> 要使用 `/multi-plan`、`/multi-execute`、`/multi-backend`、`/multi-frontend` 和 `/multi-workflow`，您还需要安装 `ccg-workflow` 运行时。
>
> 通过 `npx ccg-workflow` 进行初始化。
>
> 该运行时提供这些命令所需的外部依赖项，包括：
> - `~/.claude/bin/codeagent-wrapper`
> - `~/.claude/.ccg/prompts/*`
>
> 没有 `ccg-workflow`，这些 `multi-*` 命令将无法正常工作。

---

## 跨平台支持

该插件现已完全支持 **Windows、macOS 和 Linux**，并紧密集成主流的 IDE（Cursor、OpenCode、Antigravity）和 CLI 环境。所有钩子和脚本均已用 Node.js 重写，以实现最大兼容性。

### 包管理器检测

插件按以下优先级自动检测首选包管理器（npm、pnpm、yarn 或 bun）：

1. **环境变量**：`CLAUDE_PACKAGE_MANAGER`
2. **项目配置**：`.claude/package-manager.json`
3. **package.json**：`packageManager` 字段
4. **锁定文件**：根据 package-lock.json、yarn.lock、pnpm-lock.yaml 或 bun.lockb 检测
5. **全局配置**：`~/.claude/package-manager.json`
6. **回退**：第一个可用的包管理器

设置首选包管理器：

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

### 运行时钩子管理

使用运行时标志调整严格性或临时禁用特定钩子：

```bash
# 钩子严格性配置文件（默认值：standard）
export ECC_HOOK_PROFILE=standard

# 要禁用的钩子 ID，以逗号分隔
export ECC_DISABLED_HOOKS="pre:bash:tmux-reminder,post:edit:typecheck"

# 限制 SessionStart 额外上下文（默认值：8000 字符）
export ECC_SESSION_START_MAX_CHARS=4000

# 完全禁用 SessionStart 额外上下文（适用于 local-model/低上下文配置）
export ECC_SESSION_START_CONTEXT=off
```

---

## 内容总览

此仓库是一个 **Claude Code 插件**：可直接安装，或手动复制组件。

```
everything-claude-code/
|-- .claude-plugin/   # 插件和市场清单
|   |-- plugin.json         # 插件元数据和组件路径
|   |-- marketplace.json    # 用于 /plugin marketplace add 的市场目录
|
|-- agents/           # 50 个用于委派的专业化子代理
|   |-- planner.md           # 功能实现规划
|   |-- architect.md         # 系统设计决策
|   |-- tdd-guide.md         # 测试驱动开发
|   |-- code-reviewer.md     # 质量和安全审查
|   |-- security-reviewer.md # 漏洞分析
|   |-- build-error-resolver.md
|   |-- e2e-runner.md        # Playwright E2E 测试
|   |-- refactor-cleaner.md  # 清理死代码
|   |-- doc-updater.md       # 文档同步
|   |-- docs-lookup.md       # 文档/API 查找
|   |-- chief-of-staff.md    # 沟通分类和草稿
|   |-- loop-operator.md     # 自主循环执行
|   |-- harness-optimizer.md # AI 代理环境配置调优
|   |-- cpp-reviewer.md      # C++ 代码审查
|   |-- cpp-build-resolver.md # C++ 构建错误修复
|   |-- go-reviewer.md       # Go 代码审查
|   |-- go-build-resolver.md # Go 构建错误修复
|   |-- python-reviewer.md   # Python 代码审查
|   |-- database-reviewer.md # Database/Supabase 审查
|   |-- typescript-reviewer.md # TypeScript/JavaScript 代码审查
|   |-- java-reviewer.md     # Java/Spring Boot 代码审查
|   |-- java-build-resolver.md # Java/Maven/Gradle 构建错误
|   |-- kotlin-reviewer.md   # Kotlin/Android/KMP 代码审查
|   |-- kotlin-build-resolver.md # Kotlin/Gradle 构建错误
|   |-- rust-reviewer.md     # Rust 代码审查
|   |-- rust-build-resolver.md # Rust 构建错误修复
|   |-- pytorch-build-resolver.md # PyTorch/CUDA/Training 错误
|
|-- skills/           # 工作流定义和领域知识
|   |-- coding-standards/           # 语言最佳实践
|   |-- clickhouse-io/              # ClickHouse 分析、查询、数据工程
|   |-- backend-patterns/           # API、数据库、缓存模式
|   |-- frontend-patterns/          # React、Next.js 模式
|   |-- frontend-slides/            # HTML 幻灯片和 PPTX 转换演示工作流（新）
|   |-- article-writing/            # 基于给定风格的长文写作，避免通用 AI 语气（新）
|   |-- content-engine/             # 多平台社交内容与素材重新包装（新）
|   |-- market-research/            # 市场/竞品/投资者研究，附带来源归属（新）
|   |-- investor-materials/         # 融资演示文稿、一页纸、备忘录和财务模型（新）
|   |-- investor-outreach/          # 个性化融资外联与跟进（新）
|   |-- continuous-learning/        # 旧版 v1 Stop-hook 模式提取
|   |-- continuous-learning-v2/     # 基于直觉的持续学习，带置信度评分
|   |-- iterative-retrieval/        # 子代理的渐进式上下文细化
|   |-- strategic-compact/          # 手动压缩建议（详细指南）
|   |-- tdd-workflow/               # TDD 方法论
|   |-- security-review/            # 安全检查清单
|   |-- eval-harness/               # 验证循环评估（详细指南）
|   |-- verification-loop/          # 持续验证（详细指南）
|   |-- videodb/                   # 视频和音频：摄取、搜索、编辑、生成、流传输（新）
|   |-- golang-patterns/            # Go 惯用语法和最佳实践
|   |-- golang-testing/             # Go 测试模式、TDD、基准测试
|   |-- cpp-coding-standards/         # 基于 C++ Core Guidelines 的 C++ 编码标准（新）
|   |-- cpp-testing/                # 基于 GoogleTest、CMake/CTest 的 C++ 测试（新）
|   |-- django-patterns/            # Django 模式、模型、视图（新）
|   |-- django-security/            # Django 安全最佳实践（新）
|   |-- django-tdd/                 # Django TDD 工作流（新）
|   |-- django-verification/        # Django 验证循环（新）
|   |-- laravel-patterns/           # Laravel 架构模式（新）
|   |-- laravel-security/           # Laravel 安全最佳实践（新）
|   |-- laravel-tdd/                # Laravel TDD 工作流（新）
|   |-- laravel-verification/       # Laravel 验证循环（新）
|   |-- python-patterns/            # Python 惯用语法和最佳实践（新）
|   |-- python-testing/             # 基于 pytest 的 Python 测试（新）
|   |-- springboot-patterns/        # Java Spring Boot 模式（新）
|   |-- springboot-security/        # Spring Boot 安全（新）
|   |-- springboot-tdd/             # Spring Boot TDD（新）
|   |-- springboot-verification/    # Spring Boot 验证（新）
|   |-- configure-ecc/              # 交互式安装向导（新）
|   |-- security-scan/              # AgentShield 安全审计集成（新）
|   |-- java-coding-standards/     # Java 编码标准（新）
|   |-- jpa-patterns/              # JPA/Hibernate 模式（新）
|   |-- postgres-patterns/         # PostgreSQL 优化模式（新）
|   |-- nutrient-document-processing/ # 通过 Nutrient API 处理文档（新）
|   |-- docs/examples/project-guidelines-template.md  # 项目技能模板
|   |-- database-migrations/         # 迁移模式（Prisma、Drizzle、Django、Go）（新）
|   |-- api-design/                  # REST API 设计、分页、错误响应（新）
|   |-- deployment-patterns/         # CI/CD、Docker、健康检查、回滚（新）
|   |-- docker-patterns/            # Docker Compose、网络、卷、容器安全（新）
|   |-- e2e-testing/                 # Playwright E2E 模式与 Page Object Model（新）
|   |-- content-hash-cache-pattern/  # 基于 SHA-256 内容哈希的文件处理缓存（新）
|   |-- cost-aware-llm-pipeline/     # LLM 成本优化、模型路由、预算跟踪（新）
|   |-- regex-vs-llm-structured-text/ # 决策框架：正则表达式 vs LLM 用于文本解析（新）
|   |-- swift-actor-persistence/     # 通过 Actor 实现线程安全的 Swift 数据持久化（新）
|   |-- swift-protocol-di-testing/   # 基于协议依赖注入的可测试 Swift 代码（新）
|   |-- search-first/               # 先研究后编码的工作流（新）
|   |-- skill-stocktake/            # 技能和命令质量审计（新）
|   |-- liquid-glass-design/         # iOS 26 Liquid Glass 设计系统（新）
|   |-- foundation-models-on-device/ # 基于 FoundationModels 的 Apple 设备端 LLM（新）
|   |-- swift-concurrency-6-2/       # Swift 6.2 便捷并发（新）
|   |-- perl-patterns/             # 现代 Perl 5.36+ 惯用语法和最佳实践（新）
|   |-- perl-security/             # Perl 安全模式、taint 模式、安全 I/O（新）
|   |-- perl-testing/              # 基于 Test2::V0、prove、Devel::Cover 的 Perl TDD（新）
|   |-- autonomous-loops/           # 自主循环模式：顺序流水线、PR 循环、DAG 编排（新）
|   |-- plankton-code-quality/      # 通过 Plankton 钩子实现写入时代码质量强制执行（新）
|
|-- commands/         # 受支持的向后兼容 slash 条目；优先使用 skills/
|   |-- plan.md             # /plan — 实现规划
|   |-- code-review.md      # /code-review — 质量审查
|   |-- build-fix.md        # /build-fix — 构建错误修复
|   |-- refactor-clean.md   # /refactor-clean — 删除死代码
|   |-- quality-gate.md     # /quality-gate — 验证门禁
|   |-- learn.md            # /learn — 会话中模式提取（详细指南）
|   |-- learn-eval.md       # /learn-eval — 提取、评估并保存模式（新）
|   |-- checkpoint.md       # /checkpoint — 保存验证状态（详细指南）
|   |-- setup-pm.md         # /setup-pm — 配置包管理器
|   |-- go-review.md        # /go-review — Go 代码审查（新）
|   |-- go-test.md          # /go-test — Go TDD 工作流（新）
|   |-- go-build.md         # /go-build — Go 构建错误修复（新）
|   |-- skill-create.md     # /skill-create — 从 Git 历史生成技能（新）
|   |-- instinct-status.md  # /instinct-status — 查看已学习的直觉（新）
|   |-- instinct-import.md  # /instinct-import — 导入直觉（新）
|   |-- instinct-export.md  # /instinct-export — 导出直觉（新）
|   |-- evolve.md           # /evolve — 将直觉聚类为技能
|   |-- prune.md            # /prune — 删除过期的待处理直觉（新）
|   |-- pm2.md              # /pm2 — 管理 PM2 服务生命周期（新）
|   |-- multi-plan.md       # /multi-plan — 多代理任务分解（新）
|   |-- multi-execute.md    # /multi-execute — 编排式多代理工作流（新）
|   |-- multi-backend.md    # /multi-backend — 后端多服务编排（新）
|   |-- multi-frontend.md   # /multi-frontend — 前端多服务编排（新）
|   |-- multi-workflow.md   # /multi-workflow — 通用多服务工作流（新）
|   |-- sessions.md         # /sessions — 会话历史管理
|   |-- test-coverage.md    # /test-coverage — 测试覆盖率分析
|   |-- update-docs.md      # /update-docs — 更新文档
|   |-- update-codemaps.md  # /update-codemaps — 更新代码映射
|   |-- python-review.md    # /python-review — Python 代码审查（新）
|-- legacy-command-shims/   # 可选存档，存放已退役的填充程序
|   |-- tdd.md              # /tdd — 优先使用 tdd-workflow 技能
|   |-- e2e.md              # /e2e — 优先使用 e2e-testing 技能
|   |-- eval.md             # /eval — 优先使用 eval-harness 技能
|   |-- verify.md           # /verify — 优先使用 verification-loop 技能
|   |-- orchestrate.md      # /orchestrate — 优先使用 dmux-workflows 或 multi-workflow
|
|-- rules/            # 始终遵循的指南（复制到 ~/.claude/rules/ecc/）
|   |-- README.md            # 结构概览和安装指南
|   |-- common/              # 语言无关的原则
|   |   |-- coding-style.md    # 不可变性、文件组织
|   |   |-- git-workflow.md    # 提交格式、PR 流程
|   |   |-- testing.md         # TDD、80% 覆盖率要求
|   |   |-- performance.md     # 模型选择、上下文管理
|   |   |-- patterns.md        # 设计模式、脚手架项目
|   |   |-- hooks.md           # 钩子架构、TodoWrite
|   |   |-- agents.md          # 何时委派给子代理
|   |   |-- security.md        # 强制安全检查
|   |-- typescript/          # TypeScript/JavaScript 特定
|   |-- python/              # Python 特定
|   |-- golang/              # Go 特定
|   |-- swift/               # Swift 特定
|   |-- php/                 # PHP 特定（新）
|
|-- hooks/            # 基于触发器的自动化
|   |-- README.md                 # 钩子文档、配置指南和自定义教程
|   |-- hooks.json                # 所有钩子的配置（PreToolUse、PostToolUse、Stop 等）
|   |-- memory-persistence/       # 会话生命周期钩子（详细指南）
|   |-- strategic-compact/        # 压缩建议（详细指南）
|
|-- scripts/          # 跨平台 Node.js 脚本（新）
|   |-- lib/                     # 公共工具
|   |   |-- utils.js             # 文件、路径和系统的跨平台工具
|   |   |-- package-manager.js   # 包管理器检测和选择
|   |-- hooks/                   # 钩子实现
|   |   |-- session-start.js     # 会话启动时加载上下文
|   |   |-- session-end.js       # 会话结束时保存状态
|   |   |-- pre-compact.js       # 压缩前保存状态
|   |   |-- suggest-compact.js   # 策略性压缩建议
|   |   |-- evaluate-session.js  # 从会话中提取模式
|   |-- setup-package-manager.js # 交互式包管理器设置
|
|-- tests/            # 测试套件（新）
|   |-- lib/                     # 库测试
|   |-- hooks/                   # 钩子测试
|   |-- run-all.js               # 运行所有测试
|
|-- contexts/         # 系统提示词动态注入上下文（详细指南）
|   |-- dev.md              # 开发模式上下文
|   |-- review.md           # 代码审查模式上下文
|   |-- research.md         # 研究/探索模式上下文
|
|-- examples/         # 配置和会话示例
|   |-- CLAUDE.md             # 项目级配置示例
|   |-- user-CLAUDE.md        # 用户级配置示例
|   |-- saas-nextjs-CLAUDE.md   # 真实 SaaS（Next.js + Supabase + Stripe）
|   |-- go-microservice-CLAUDE.md # 真实 Go 微服务（gRPC + PostgreSQL）
|   |-- django-api-CLAUDE.md      # 真实 Django REST API（DRF + Celery）
|   |-- laravel-api-CLAUDE.md     # 真实 Laravel API（PostgreSQL + Redis）（新）
|   |-- rust-api-CLAUDE.md        # 真实 Rust API（Axum + SQLx + PostgreSQL）（新）
|
|-- mcp-configs/      # MCP 服务器配置
|   |-- mcp-servers.json    # GitHub、Supabase、Vercel、Railway 等
|
|-- ecc_dashboard.py  # 桌面 GUI 控制面板（Tkinter）
|
|-- assets/           # 仪表盘资源
|   |-- images/
|       |-- ecc-logo.png
|
|-- marketplace.json  # 自托管 marketplace 配置（用于 /plugin marketplace add）
```

---

## 生态系统工具

### Skill Creator

从您的仓库生成 Claude Code 技能的两种方式：

#### 方案 A：本地分析（内置）

使用 `/skill-create` 命令进行本地分析，无需外部服务：

```bash
/skill-create                    # 分析当前仓库
/skill-create --instincts        # 同时为 continuous-learning-v2 生成直觉
```

这将本地分析您的 Git 历史并生成 SKILL.md 文件。

#### 方案 B：GitHub App（高级）

适用于高级功能（10k+ 提交、自动 PR、团队共享）：

[安装 GitHub App](https://github.com/apps/skill-creator) | [ecc.tools](https://ecc.tools)

```bash
# 在任何 issue 中留下评论：
/skill-creator analyze

# 或在推送到默认分支时自动触发
```

两种方案都会创建：
- **SKILL.md 文件** — 可供 Claude Code 直接使用的技能
- **直觉集合** — 用于 continuous-learning-v2
- **模式提取** — 从您的提交历史中学习

### AgentShield — 安全审计工具

> 在 Claude Code 黑客马拉松（Cerebral Valley x Anthropic，2026 年 2 月）中创建。1282 个测试，98% 覆盖率，102 条静态分析规则。

扫描您的 Claude Code 配置以发现漏洞、错误配置和注入风险。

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

**扫描内容：** CLAUDE.md、settings.json、MCP 配置、钩子、代理定义和技能，涵盖 5 个类别：密钥检测（14 种模式）、权限审计、钩子注入分析、MCP 服务器风险画像、代理配置审查。

**`--opus` 标志** 在红队/蓝队/审计流水线中运行三个 Claude Opus 4.6 代理。攻击代理寻找漏洞利用链，防御代理评估防护措施，审计代理综合双方结果为优先级排序的风险评估。这是对抗性推理，而不仅仅是模式匹配。

**输出格式：** 终端（颜色分级 A-F）、JSON（CI 流水线）、Markdown、HTML。严重发现时退出码为 2，用于构建门禁。

在 Claude Code 中使用 `/security-scan` 运行，或通过 [GitHub Action](https://github.com/affaan-m/agentshield) 添加到 CI。

[GitHub](https://github.com/affaan-m/agentshield) | [npm](https://www.npmjs.com/package/ecc-agentshield)

### 持续学习 v2

基于直觉的学习系统自动学习您的模式：

```bash
/instinct-status        # 显示已学习的直觉及其置信度
/instinct-import <file> # 从他人导入直觉
/instinct-export        # 导出您的直觉以供分享
/evolve                 # 将相关直觉聚类为技能
```

完整文档请参见 `skills/continuous-learning-v2/`。
仅当您明确需要旧版 v1 Stop-hook learned-skill 流程时，才保留 `continuous-learning/`。

---

## 系统要求

### Claude Code CLI 版本

**最低版本要求：v2.1.0 或更高**

此插件需要 Claude Code CLI v2.1.0+，因为插件系统处理钩子的方式发生了变化。

检查版本：
```bash
claude --version
```

### 重要：钩子自动加载行为

> 警告：**给贡献者：** 请**勿**在 `.claude-plugin/plugin.json` 中添加 `"hooks"` 字段。这一点由回归测试来保证。

Claude Code v2.1+ **自动加载** 任何已安装插件中的 `hooks/hooks.json`（按约定）。在 `plugin.json` 中显式声明会导致重复检测错误：

```
Duplicate hooks file detected: ./hooks/hooks.json resolves to already-loaded file
```

**背景：** 这已在仓库中导致了反复的修复/回退循环（[#29](https://github.com/affaan-m/everything-claude-code/issues/29)、[#52](https://github.com/affaan-m/everything-claude-code/issues/52)、[#103](https://github.com/affaan-m/everything-claude-code/issues/103)）。该行为在 Claude Code 的不同版本间发生了变化，引发了混淆。现在已有回归测试来防止该错误再次出现。

---

## 安装

### 选项 1：作为插件安装（推荐）

使用此仓库的最简单方式是将其安装为 Claude Code 插件：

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

这可以立即访问所有命令、代理、技能和钩子。

> **注意：** Claude Code 插件系统不支持通过插件分发 `rules`（[上游限制](https://code.claude.com/docs/en/plugins-reference)）。规则需要手动安装：
>
> ```bash
> # 首先克隆仓库
> git clone https://github.com/affaan-m/everything-claude-code.git
>
> # 选项 A：用户级规则（适用于所有项目）
> mkdir -p ~/.claude/rules/ecc
> cp -r everything-claude-code/rules/common ~/.claude/rules/ecc/
> cp -r everything-claude-code/rules/typescript ~/.claude/rules/ecc/   # 选择您的技术栈
> cp -r everything-claude-code/rules/python ~/.claude/rules/ecc/
> cp -r everything-claude-code/rules/golang ~/.claude/rules/ecc/
> cp -r everything-claude-code/rules/php ~/.claude/rules/ecc/
>
> # 选项 B：项目级规则（仅适用于当前项目）
> mkdir -p .claude/rules/ecc
> cp -r everything-claude-code/rules/common .claude/rules/ecc/
> cp -r everything-claude-code/rules/typescript .claude/rules/ecc/     # 选择您的技术栈
> ```

---

### 选项 2：手动安装

如果您需要手动控制安装内容：

```bash
# 克隆仓库
git clone https://github.com/affaan-m/everything-claude-code.git

# 将代理复制到 Claude 配置
cp everything-claude-code/agents/*.md ~/.claude/agents/

# 复制规则目录（common + 语言特定）
mkdir -p ~/.claude/rules/ecc
cp -r everything-claude-code/rules/common ~/.claude/rules/ecc/
cp -r everything-claude-code/rules/typescript ~/.claude/rules/ecc/   # 选择您的技术栈
cp -r everything-claude-code/rules/python ~/.claude/rules/ecc/
cp -r everything-claude-code/rules/golang ~/.claude/rules/ecc/
cp -r everything-claude-code/rules/php ~/.claude/rules/ecc/

# 首先复制技能（主要工作接口）
# 推荐给新用户：仅核心/通用技能
mkdir -p ~/.claude/skills
cp -r everything-claude-code/.agents/skills/* ~/.claude/skills/
cp -r everything-claude-code/skills/search-first ~/.claude/skills/
# Claude Code 仅从 ~/.claude/skills 的直接子目录加载技能。
# 请勿将手动安装放置在 ~/.claude/skills/ecc/ 中。

# 可选：仅在需要时添加细分领域/框架特定技能
# for s in django-patterns django-tdd laravel-patterns springboot-patterns; do
# cp -r everything-claude-code/skills/$s ~/.claude/skills/
# done

# 可选：在迁移期间保留向后兼容的 slash 命令
mkdir -p ~/.claude/commands
cp everything-claude-code/commands/*.md ~/.claude/commands/

# 已退役的填充程序位于 legacy-command-shims/commands/。
# 仅当您仍需要 /tdd 等旧名称时，才从该目录复制单独的文件。
```

#### 安装钩子

请勿将原始的 repo 文件 `hooks/hooks.json` 复制到 `~/.claude/settings.json` 或 `~/.claude/hooks/hooks.json`。该文件面向插件/仓库，应通过 ECC 安装器安装或作为插件加载，因此直接复制不是受支持的手动安装方式。

使用安装器仅安装 Claude 钩子运行时并正确重写命令路径：

```bash
# macOS / Linux
bash ./install.sh --target claude --modules hooks-runtime
```

```powershell
# Windows PowerShell
pwsh -File .\install.ps1 --target claude --modules hooks-runtime
```

这会将解析后的钩子写入 `~/.claude/hooks/hooks.json`，且不会修改现有的 `~/.claude/settings.json`。

如果您已通过 `/plugin install` 安装了 ECC，请勿将这些钩子复制到 `settings.json`。Claude Code v2.1+ 已自动加载插件 `hooks/hooks.json`，在 `settings.json` 中重复会导致双重执行和跨平台钩子冲突。

Windows 注意：Claude 配置目录是 `%USERPROFILE%\\.claude`，而非 `~/claude`。

#### 配置 MCP

Claude 插件安装有意不自动包含 ECC 捆绑的 MCP 服务器定义。这是为了防止插件 MCP 工具名称在严格的三方网关上过长，但手动 MCP 配置仍然是可用的。

要对 Claude Code 的服务器进行实时更改，请使用 Claude Code 的 `/mcp` 命令或 CLI 管理的 MCP 设置。使用 `/mcp` 进行 Claude Code 运行时的禁用操作；Claude Code 将这些决策保存在 `~/.claude.json` 中。

对于仓库本地的 MCP 访问，请将 `mcp-configs/mcp-servers.json` 中所需的 MCP 服务器定义复制到项目范围的 `.mcp.json`。

如果您已运行自己的 ECC 捆绑 MCP 副本，请设置：

```bash
export ECC_DISABLED_MCPS="github,context7,exa,playwright,sequential-thinking,memory"
```

ECC 管理的安装和 Codex 同步流程将跳过或删除这些捆绑的服务器，而不是重复添加。`ECC_DISABLED_MCPS` 是 ECC 的安装/同步过滤器，而非 Claude Code 的实时开关。

**重要提示：** 请将 `YOUR_*_HERE` 占位符替换为真实的 API 密钥。

---

## 核心概念

### 代理

子代理执行限定范围的委派任务。示例：

```markdown
---
name: code-reviewer
description: 检查代码的质量、安全性和可维护性
tools: ["Read", "Grep", "Glob", "Bash"]
model: opus
---

您是一名高级代码审查员...
```

### 技能

技能是主要的工作接口。可以直接调用、自动建议或由代理复用。ECC 在迁移期间仍提供受支持的 `commands/`，而已退役的短名称填充程序仅以显式 opt-in 方式存在于 `legacy-command-shims/` 中。新的工作流开发应首先放入 `skills/`。

```markdown
# TDD Workflow

1. 首先定义接口
2. 编写失败的测试（RED）
3. 实现最简代码（GREEN）
4. 执行重构（IMPROVE）
5. 验证 80%+ 覆盖率
```

### 钩子

钩子在工具事件上触发。示例 — 警告 `console.log`：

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

规则是始终遵循的指南，组织在 `common/`（语言无关）和语言特定目录中：

```
rules/
  common/          # 通用原则（始终安装）
  typescript/      # TS/JS 特定模式和工具
  python/          # Python 特定模式和工具
  golang/          # Go 特定模式和工具
  swift/           # Swift 特定模式和工具
  php/             # PHP 特定模式和工具
```

安装和结构详情请参见 [`rules/README.md`](../../rules/README.md)。

---

## 使用哪个代理？

不知道从何开始？使用此快速参考。技能是规范的工作接口；受支持的 slash 条目对于偏好命令式工作流的用户仍然可用。

| 我想要... | 使用 | 代理 |
|-----------|------|------|
| 规划新功能 | `/ecc:plan "添加认证"` | planner |
| 设计系统架构 | `/ecc:plan` + architect 代理 | architect |
| 先测试再写代码 | skill `tdd-workflow` | tdd-guide |
| 审查刚写的代码 | `/code-review` | code-reviewer |
| 修复失败的构建 | `/build-fix` | build-error-resolver |
| 运行端到端测试 | skill `e2e-testing` | e2e-runner |
| 发现安全漏洞 | `/security-scan` | security-reviewer |
| 删除死代码 | `/refactor-clean` | refactor-cleaner |
| 更新文档 | `/update-docs` | doc-updater |
| 审查 Go 代码 | `/go-review` | go-reviewer |
| 审查 Python 代码 | `/python-review` | python-reviewer |
| 审查 TypeScript/JavaScript 代码 | *(直接调用 `typescript-reviewer`)* | typescript-reviewer |
| 审计数据库查询 | *(自动委派)* | database-reviewer |

### 典型工作流

下方显示的 slash 形式在其仍然是受支持的命令接口的一部分之处予以保留。`/tdd` 和 `/eval` 等已退役的短名称填充程序仅以显式 opt-in 方式存在于 `legacy-command-shims/` 中。

**开始新功能：**
```
/ecc:plan "添加 OAuth 用户认证"
                                              → planner 创建实现蓝图
tdd-workflow skill                            → tdd-guide 强制执行先写测试
/code-review                                  → code-reviewer 检查工作质量
```

**修复错误：**
```
tdd-workflow skill                            → tdd-guide：编写一个复现错误的失败测试
                                              → 实现修复，确保测试通过
/code-review                                  → code-reviewer：捕获回归
```

**生产就绪准备：**
```
/security-scan                                → security-reviewer：OWASP Top 10 审计
e2e-testing skill                             → e2e-runner：测试关键用户流程
/test-coverage                                → 验证 80%+ 覆盖率
```

---

## 常见问题

<details>
<summary><b>如何检查已安装的代理/命令？</b></summary>

```bash
/plugin list ecc@ecc
```

显示插件中所有可用的代理、命令和技能。
</details>

<details>
<summary><b>钩子不工作 / 我看到了 "Duplicate hooks file" 错误</b></summary>

这是最常见的问题。**请勿**在 `.claude-plugin/plugin.json` 中添加 `"hooks"` 字段。Claude Code v2.1+ 会自动加载已安装插件中的 `hooks/hooks.json`。显式声明会导致重复检测错误。参见 [#29](https://github.com/affaan-m/everything-claude-code/issues/29)、[#52](https://github.com/affaan-m/everything-claude-code/issues/52)、[#103](https://github.com/affaan-m/everything-claude-code/issues/103)。
</details>

<details>
<summary><b>ECC 能否与使用自定义 API 端点或模型网关的 Claude Code 一起使用？</b></summary>

可以。ECC 没有硬编码 Anthropic 托管环境的传输设置。它通过常规的 Claude Code CLI/插件接口在本地运行，因此适用于：

- Anthropic 托管的 Claude Code
- 通过 `ANTHROPIC_BASE_URL` 和 `ANTHROPIC_AUTH_TOKEN` 设置的官方 Claude Code 网关配置
- 与 Claude Code 预期的 Anthropic API 兼容的自定义端点

最小示例：

```bash
export ANTHROPIC_BASE_URL=https://your-gateway.example.com
export ANTHROPIC_AUTH_TOKEN=your-token
claude
```

如果您的网关重命名了模型，请在 Claude Code 中而非 ECC 中进行配置。只要 `claude` CLI 能够正常工作，ECC 的钩子、技能、命令和规则就与模型提供商无关。

官方链接：
- [Claude Code LLM 网关文档](https://docs.anthropic.com/en/docs/claude-code/llm-gateway)
- [Claude Code 模型配置文档](https://docs.anthropic.com/en/docs/claude-code/model-config)

</details>

<details>
<summary><b>上下文窗口被压缩 / Claude 上下文不足</b></summary>

过多的 MCP 服务器消耗上下文。每个 MCP 工具描述都会从您的 200k 窗口中消耗 token，可能将其缩减至约 70k。SessionStart 上下文默认限制为 8000 字符；可通过 `ECC_SESSION_START_MAX_CHARS=4000` 减少，或通过 `ECC_SESSION_START_CONTEXT=off` 为本地模型或低上下文配置完全禁用。

**解决方案：** 通过 `/mcp` 在 Claude Code 中禁用未使用的 MCP。Claude Code 将这些运行时决策写入 `~/.claude.json`；`.claude/settings.json` 和 `.claude/settings.local.json` 不是已加载 MCP 服务器的可靠开关。

保持启用少于 10 个 MCP 和少于 80 个活动工具。
</details>

<details>
<summary><b>可以只使用部分组件吗？例如仅代理？</b></summary>

可以。使用方案 2（手动安装）并仅复制所需内容：

```bash
# 仅代理
cp everything-claude-code/agents/*.md ~/.claude/agents/

# 仅规则
mkdir -p ~/.claude/rules/ecc/
cp -r everything-claude-code/rules/common ~/.claude/rules/ecc/
```

每个组件完全独立。
</details>

<details>
<summary><b>这适用于 Cursor / OpenCode / Codex / Antigravity 吗？</b></summary>

可以。ECC 是跨平台的：
- **Cursor**：`.cursor/` 中预适配的配置。参见 [Cursor IDE 支持](#cursor-ide-支持)。
- **Gemini CLI**：通过 `.gemini/GEMINI.md` 和通用安装器管道提供实验性项目本地支持。
- **OpenCode**：`.opencode/` 中的完整插件支持。参见 [OpenCode 支持](#opencode-支持)。
- **Codex**：对 macOS app 和 CLI 提供一等支持，配有防止适配器漂移的防护和 SessionStart 回退。参见 PR [#257](https://github.com/affaan-m/everything-claude-code/pull/257)。
- **Antigravity**：`.agent/` 中针对工作流、技能和扁平化规则的精调配置。参见 [Antigravity 指南](../ANTIGRAVITY-GUIDE.md)。
- **非原生环境**：针对 Grok 及类似界面的手动回退路径。参见 [手动适配指南](../MANUAL-ADAPTATION-GUIDE.md)。
- **Claude Code**：原生支持——这是主要目标平台。
</details>

<details>
<summary><b>如何贡献新的 skill 或 agent？</b></summary>

参见 [CONTRIBUTING.md](../../CONTRIBUTING.md)。简要版本：
1. Fork 仓库
2. 在 `skills/your-skill-name/SKILL.md` 中创建技能（带 YAML frontmatter）
3. 或在 `agents/your-agent.md` 中创建代理
4. 提交 PR，附上清晰的描述，说明其功能及使用时机
</details>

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

## 为项目做贡献

**欢迎并鼓励贡献。**

此仓库旨在作为社区资源。如果您有：
- 有用的代理或技能
- 聪明的钩子
- 更好的 MCP 配置
- 改进的规则

请贡献。参见 [CONTRIBUTING.md](../../CONTRIBUTING.md) 了解指南。

### 贡献创意

- 语言特定技能（Rust、C#、Kotlin、Java）——Go、Python、Perl、Swift 和 TypeScript 已包含
- 框架特定配置（Rails、FastAPI）——Django、NestJS、Spring Boot 和 Laravel 已包含
- DevOps 代理（Kubernetes、Terraform、AWS、Docker）
- 测试策略（不同框架、视觉回归）
- 领域知识（机器学习、数据工程、移动端）

### 社区生态说明

以下项目不与 ECC 一起提供，也不由本仓库审计，但如果您在探索更广泛的 Claude Code 技能生态，值得了解：

- [claude-seo](https://github.com/AgriciDaniel/claude-seo) — SEO 聚焦的技能和代理集合
- [claude-ads](https://github.com/AgriciDaniel/claude-ads) — 广告审计和付费增长工作流集合
- [claude-cybersecurity](https://github.com/AgriciDaniel/claude-cybersecurity) — 安全导向的技能和代理集合

---

## Cursor IDE 支持

ECC 提供对 Cursor IDE 的支持，包含适配 Cursor 项目布局的钩子、规则、代理、技能、命令和 MCP 配置。

### 快速开始（Cursor）

```bash
# macOS/Linux
./install.sh --target cursor typescript
./install.sh --target cursor python golang swift php
```

```powershell
# Windows PowerShell
.\install.ps1 --target cursor typescript
.\install.ps1 --target cursor python golang swift php
```

### 包含内容

| 组件 | 数量 | 详情 |
|------|------|------|
| Hook Events | 15 | sessionStart、beforeShellExecution、afterFileEdit、beforeMCPExecution、beforeSubmitPrompt 等 10 个事件 |
| Hook Scripts | 16 | 通过公共 adapter 委派到 `scripts/hooks/` 的窄 Node.js 脚本 |
| Rules | 34 | 9 个通用（alwaysApply）+ 25 个语言特定（TypeScript、Python、Go、Swift、PHP） |
| Agents | 50 | 安装时位于 `.cursor/agents/ecc-*.md`；带前缀以避免与用户或 marketplace 代理冲突 |
| Skills | 共享 + 捆绑 | `.cursor/skills/` 用于适配的补充 |
| Commands | 共享 | 安装时位于 `.cursor/commands/` |
| MCP Config | 共享 | 安装时位于 `.cursor/mcp.json` |

### Cursor 加载说明

ECC 不在 `.cursor/` 中安装根 `AGENTS.md`。Cursor 会将嵌套的 `AGENTS.md` 视为目录上下文，因此将 ECC 仓库的身份复制到宿主项目会污染该项目。

Cursor 原生加载行为在不同 Cursor 版本间可能有所不同。ECC 将代理安装为 `.cursor/agents/ecc-*.md`；如果您的 Cursor 版本不显示项目代理，这些文件仍可作为显式引用定义工作，而非隐藏的全局提示词上下文。

### 钩子架构（DRY adapter 模式）

Cursor 的 **hook events 比 Claude Code 更多**（20 个对比 8 个）。模块 `.cursor/hooks/adapter.js` 将 Cursor 的 stdin JSON 转换为 Claude Code 格式，使现有的 `scripts/hooks/*.js` 可被复用而无需重复。

```
Cursor stdin JSON → adapter.js → transforms → scripts/hooks/*.js
                                              (shared with Claude Code)
```

关键钩子：
- **beforeShellExecution** — 阻止在 tmux 外运行开发服务器（exit 2），git push 前审查
- **afterFileEdit** — 自动格式化 + TypeScript 检查 + console.log 警告
- **beforeSubmitPrompt** — 检测提示词中的密钥（sk-、ghp_、AKIA 等模式）
- **beforeTabFileRead** — 阻止读取 .env、.key、.pem 等敏感文件（exit 2）
- **beforeMCPExecution / afterMCPExecution** — MCP 审计日志

### 规则格式

Cursor 规则使用 YAML frontmatter，包含 `description`、`globs` 和 `alwaysApply`：

```yaml
---
description: "扩展通用规则的 TypeScript 编码风格"
globs: ["**/*.ts", "**/*.tsx", "**/*.js", "**/*.jsx"]
alwaysApply: false
---
```

---

## Codex macOS App + CLI 支持

ECC 为 **Codex** 提供 **一等支持**，包括 macOS app 和 CLI：参考配置、Codex 特定补充 `AGENTS.md` 和共享技能。

### 快速开始（Codex App + CLI）

```bash
# 在仓库中运行 Codex CLI — AGENTS.md 和 .codex/ 自动识别
codex

# 自动设置：将 ECC 资源（AGENTS.md、skills、MCP servers）同步到 ~/.codex
npm install && bash scripts/sync-ecc-to-codex.sh
# 或：pnpm install && bash scripts/sync-ecc-to-codex.sh
# 或：yarn install && bash scripts/sync-ecc-to-codex.sh
# 或：bun install && bash scripts/sync-ecc-to-codex.sh

# 或手动：将参考配置复制到主目录
cp .codex/config.toml ~/.codex/config.toml
```

同步脚本通过 **仅添加** 策略安全地将 ECC MCP 服务器合并到现有的 `~/.codex/config.toml` 中：它从不会删除或修改您现有的服务器。使用 `--dry-run` 查看更改，或使用 `--update-mcp` 强制更新 ECC 服务器至最新推荐配置。

对于 Context7，ECC 使用 Codex 的规范节名 `[mcp_servers.context7]`，但仍运行 `@upstash/context7-mcp` 包。如果您已有旧版记录 `[mcp_servers.context7-mcp]`，`--update-mcp` 会将其迁移到规范节名。

Codex macOS app：
- 将此仓库作为工作区打开。
- 根 `AGENTS.md` 会自动识别。
- `.codex/config.toml` 和 `.codex/agents/*.toml` 最好保持项目本地化。
- 参考 `.codex/config.toml` 有意不固定 `model` 或 `model_provider`，因此 Codex 使用其当前默认值（除非您已覆盖）。
- 可选：将 `.codex/config.toml` 复制到 `~/.codex/config.toml` 作为全局默认值；多代理角色文件应保持项目本地化，除非同时复制 `.codex/agents/`。

### 包含内容

| 组件 | 数量 | 详情 |
|------|------|------|
| Config | 1 | `.codex/config.toml` — 顶层审批/沙箱/网络搜索、MCP 服务器、通知、配置文件 |
| AGENTS.md | 2 | 根（通用）+ `.codex/AGENTS.md`（Codex 特定补充） |
| Skills | 32 | `.agents/skills/` — 每个技能包含 SKILL.md + agents/openai.yaml |
| MCP Servers | 6 | GitHub、Context7、Exa、Memory、Playwright、Sequential Thinking（通过 `--update-mcp` 同步增加至 7 个含 Supabase） |
| Profiles | 2 | `strict`（只读沙箱）和 `yolo`（完全自动批准） |
| Agent Roles | 3 | `.codex/agents/` — explorer、reviewer、docs-researcher |

### 技能

`.agents/skills/` 中的技能被 Codex 自动加载：

像 `claude-api`、`frontend-design` 和 `skill-creator` 这样的规范 Anthropic 技能有意不在此处重新打包。需要官方版本时请从 [`anthropics/skills`](https://github.com/anthropics/skills) 安装。

| Skill | 描述 |
|-------|------|
| agent-introspection-debugging | 调试代理行为、路由和提示词边界 |
| agent-sort | 代理目录和分配面排序 |
| api-design | REST API 设计模式 |
| article-writing | 基于笔记和风格参考的长文写作 |
| backend-patterns | API 设计、数据库、缓存 |
| brand-voice | 从实际内容中提取的、来源衍生的写作风格档案 |
| bun-runtime | Bun 作为运行时、包管理器、打包器和测试运行器 |
| coding-standards | 通用编码标准 |
| content-engine | 平台原生社交内容和重新包装 |
| crosspost | 跨 X、LinkedIn、Threads 的多平台分发 |
| deep-research | 多源研究和合成，附带来源归属 |
| dmux-workflows | 通过 tmux 窗格管理器实现的多代理编排 |
| documentation-lookup | 通过 Context7 MCP 获取库和框架的最新文档 |
| e2e-testing | Playwright E2E 测试 |
| eval-harness | 评估驱动开发 |
| everything-claude-code | 项目的开发约定和模式 |
| exa-search | 通过 Exa MCP 实现的神经搜索，用于网络、代码、公司研究 |
| fal-ai-media | 用于图像、视频和音频的统一媒体生成 |
| frontend-patterns | React/Next.js 模式 |
| frontend-slides | HTML 演示文稿、PPTX 转换、视觉样式探索 |
| investor-materials | 演示文稿、备忘录、模型和一页纸 |
| investor-outreach | 个性化外联、跟进和简介 |
| market-research | 市场和竞品研究，附带来源归属 |
| mcp-server-patterns | 使用 Node/TypeScript SDK 构建 MCP 服务器 |
| nextjs-turbopack | Next.js 16+ 和 Turbopack 增量打包 |
| product-capability | 将产品目标转化为范围化的能力映射 |
| security-review | 综合安全检查清单 |
| strategic-compact | 上下文管理 |
| tdd-workflow | 测试驱动开发，80%+ 覆盖率 |
| verification-loop | 构建、测试、代码检查、类型检查、安全 |
| video-editing | 使用 FFmpeg 和 Remotion 的 AI 辅助视频编辑工作流 |
| x-api | X/Twitter API 集成，用于发布和分析 |

### 关键限制

Codex **目前尚不提供与 Claude 式钩子执行相当的功能**。ECC 的强制执行是通过 `AGENTS.md` 中的指令、可选的 `model_instructions_file` 覆盖以及沙箱/审批设置来实现的。

### 多代理支持

当前 Codex 版本支持稳定的多代理工作流。

- 在 `.codex/config.toml` 中启用 `features.multi_agent = true`
- 在 `[agents.<name>]` 中定义角色
- 将每个角色指向 `.codex/agents/` 中的文件
- 在 CLI 中使用 `/agent` 检查或引导子代理

ECC 提供三个示例角色配置：

| 角色 | 用途 |
|------|------|
| `explorer` | 在编辑前对代码库进行只读证据收集 |
| `reviewer` | 审查正确性、安全性和缺失的测试 |
| `docs_researcher` | 在发布/文档更改前检查文档和 API |

---

## OpenCode 支持

ECC 提供 **完整的 OpenCode 支持**，包括插件和钩子。

### 快速开始

```bash
# 安装 OpenCode
npm install -g opencode

# 在仓库根目录运行
opencode
```

配置自动从 `.opencode/opencode.json` 中识别。

### 功能对比

| 功能 | Claude Code | OpenCode | 状态 |
|------|-------------|----------|------|
| Agents | 通过：50 个代理 | 通过：12 个代理 | **Claude Code 领先** |
| Commands | 通过：68 条命令 | 通过：31 条命令 | **Claude Code 领先** |
| Skills | 通过：185 个技能 | 通过：37 个技能 | **Claude Code 领先** |
| Hooks | 通过：8 种事件类型 | 通过：11 种事件 | **OpenCode 更多** |
| Rules | 通过：29 条规则 | 通过：13 条指令 | **Claude Code 领先** |
| MCP Servers | 通过：14 个服务器 | 通过：完整 | **完全对等** |
| Custom Tools | 通过：通过钩子 | 通过：6 个原生工具 | **OpenCode 更优** |

### 通过插件实现的钩子支持

OpenCode 的插件系统比 Claude Code **更先进**，拥有 20+ 种事件类型：

| Claude Code Hook | OpenCode Plugin Event |
|------------------|----------------------|
| PreToolUse | `tool.execute.before` |
| PostToolUse | `tool.execute.after` |
| Stop | `session.idle` |
| SessionStart | `session.created` |
| SessionEnd | `session.deleted` |

**额外的 OpenCode 事件**：`file.edited`、`file.watcher.updated`、`message.updated`、`lsp.client.diagnostics`、`tui.toast.show` 等。

### 受支持的 slash 条目

| 命令 | 描述 |
|------|------|
| `/plan` | 创建实现计划 |
| `/code-review` | 审查代码变更 |
| `/build-fix` | 修复构建错误 |
| `/refactor-clean` | 删除死代码 |
| `/learn` | 从会话中提取模式 |
| `/checkpoint` | 保存验证状态 |
| `/quality-gate` | 运行受支持的验证门禁 |
| `/update-docs` | 更新文档 |
| `/update-codemaps` | 更新代码映射 |
| `/test-coverage` | 分析覆盖率 |
| `/go-review` | 审查 Go 代码 |
| `/go-test` | Go TDD 工作流 |
| `/go-build` | 修复 Go 构建错误 |
| `/python-review` | 审查 Python 代码（PEP 8、类型提示、安全性） |
| `/multi-plan` | 多模型协作规划 |
| `/multi-execute` | 多模型协作执行 |
| `/multi-backend` | 后端聚焦的多模型工作流 |
| `/multi-frontend` | 前端聚焦的多模型工作流 |
| `/multi-workflow` | 完整的多模型开发工作流 |
| `/pm2` | 自动生成 PM2 服务命令 |
| `/sessions` | 管理会话历史 |
| `/skill-create` | 从 Git 生成技能 |
| `/instinct-status` | 查看已学习的直觉 |
| `/instinct-import` | 导入直觉 |
| `/instinct-export` | 导出直觉 |
| `/evolve` | 将直觉聚类为技能 |
| `/promote` | 将项目直觉提升至全局范围 |
| `/projects` | 列出已知项目和直觉统计 |
| `/prune` | 删除过期的待处理直觉（30 天 TTL） |
| `/learn-eval` | 在保存前提取并评估模式 |
| `/setup-pm` | 配置包管理器 |
| `/harness-audit` | 审计环境可靠性、评估就绪状态和风险状况 |
| `/loop-start` | 启动受控的代理循环执行模式 |
| `/loop-status` | 检查活动循环的状态和检查点 |
| `/quality-gate` | 对路径或整个仓库运行质量门禁检查 |
| `/model-route` | 按复杂性和预算将任务路由到模型 |

### 插件安装

**方案 1：直接使用**
```bash
cd everything-claude-code
opencode
```

**方案 2：安装为 npm 包**
```bash
npm install ecc-universal
```

然后添加到 `opencode.json`：
```json
{
  "plugin": ["ecc-universal"]
}
```

此 npm 插件入口包含已发布的 ECC OpenCode 插件模块（钩子/事件和插件工具）。
它**不会**自动将 ECC 的完整命令/代理/指令目录添加到您的项目配置中。

要进行完整的 ECC OpenCode 设置：
- 在此仓库内运行 OpenCode，或
- 将捆绑的 `.opencode/` 配置资源复制到您的项目，并在 `opencode.json` 中连接 `instructions`、`agent` 和 `command` 条目

### 文档

- **迁移指南**：`.opencode/MIGRATION.md`
- **OpenCode 插件 README**：`.opencode/README.md`
- **合并规则**：`.opencode/instructions/INSTRUCTIONS.md`
- **LLM 文档**：`llms.txt`（面向 LLM 的完整 OpenCode 文档）

---

## 工具间功能对比

ECC 是 **首个帮助您充分利用每个主要 AI 编码工具的插件**。以下是各环境的对比：

| 功能 | Claude Code | Cursor IDE | Codex CLI | OpenCode |
|------|-------------|------------|-----------|----------|
| **Agents** | 50 | 共享 (AGENTS.md) | 共享 (AGENTS.md) | 12 |
| **Commands** | 68 | 共享 | 基于指令 | 31 |
| **Skills** | 185 | 共享 | 10（原生格式） | 37 |
| **Hook Events** | 8 种类型 | 15 种类型 | 暂无 | 11 种类型 |
| **Hook Scripts** | 20+ 脚本 | 16 脚本（DRY adapter） | 不适用 | 插件钩子 |
| **Rules** | 34（通用 + 语言） | 34（YAML frontmatter） | 基于指令 | 13 条指令 |
| **Custom Tools** | 通过钩子 | 通过钩子 | 不适用 | 6 个原生工具 |
| **MCP Servers** | 14 | 共享 (mcp.json) | 7（通过 TOML 解析器自动合并） | 完整 |
| **Config Format** | settings.json | hooks.json + rules/ | config.toml | opencode.json |
| **Context File** | CLAUDE.md + AGENTS.md | AGENTS.md | AGENTS.md | AGENTS.md |
| **Secret Detection** | 基于钩子 | beforeSubmitPrompt 钩子 | 基于沙箱 | 基于钩子 |
| **Auto-Format** | PostToolUse 钩子 | afterFileEdit 钩子 | 不适用 | file.edited 钩子 |
| **Version** | 插件 | 插件 | 参考配置 | 2.0.0-rc.1 |

**关键架构决策：**
- 根目录下的 **AGENTS.md** 是通用跨工具文件（所有 4 个工具均可读取）
- **DRY adapter 模式** 使 Cursor 能复用 Claude Code 的钩子脚本，无需重复
- **技能格式**（带 YAML frontmatter 的 SKILL.md）可在 Claude Code、Codex 和 OpenCode 中工作
- Codex 中缺少钩子，由 `AGENTS.md`、可选的 `model_instructions_file` 覆盖和沙箱权限补偿

---

## 背景故事

我从实验性发布起就开始使用 Claude Code。2025 年 9 月，我与 [@DRodriguezFX](https://x.com/DRodriguezFX) 一起赢得了 Anthropic x Forum Ventures 黑客马拉松——我们完全使用 Claude Code 构建了 [zenith.chat](https://zenith.chat)。

这些配置已在多个生产应用中经过实战检验。

---

## Token 优化

如果不管理 token 消耗，使用 Claude Code 可能会很昂贵。以下设置可显著降低成本而不牺牲质量。

### 推荐设置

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

| 设置 | 默认值 | 推荐值 | 效果 |
|------|--------|--------|------|
| `model` | opus | **sonnet** | 约可降低 60% 成本；可处理 80%+ 的编码任务 |
| `MAX_THINKING_TOKENS` | 31,999 | **10,000** | 每次请求的思考隐藏成本降低约 70% |
| `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` | 95 | **50** | 更早压缩 — 长会话中质量更好 |

仅在需要深入架构推理时切换到 Opus：
```
/model opus
```

### 日常工作流命令

| 命令 | 何时使用 |
|------|----------|
| `/model sonnet` | 大多数任务的默认选项 |
| `/model opus` | 复杂架构、调试、深度推理 |
| `/clear` | 在不相关的任务之间（免费即时重置） |
| `/compact` | 在任务的逻辑断点（研究完成、里程碑就绪） |
| `/cost` | 在会话期间监控 token 支出 |

### 策略性压缩

`strategic-compact` 技能（包含在此插件中）在逻辑断点处建议 `/compact`，而不是依赖 95% 上下文时的自动压缩。完整决策指南请参见 `skills/strategic-compact/SKILL.md`。

**何时压缩：**
- 在 research/exploration 之后、implementation 之前
- 在完成一个里程碑之后、开始下一个之前
- 在调试之后、继续功能开发之前
- 在一个方法失败之后、尝试新方法之前

**何时不压缩：**
- 在 implementation 过程中（会丢失变量名、文件路径、部分状态）

### 上下文窗口管理

**关键：** 不要一次性启用所有 MCP。每个 MCP 工具描述都会从您的 200k 窗口中消耗 token，可能将其缩减至约 70k。

- 每个项目保持启用少于 10 个 MCP
- 保持活动工具少于 80 个
- 使用 `/mcp` 禁用未使用的 Claude Code MCP 服务器；这些运行时决策保存在 `~/.claude.json` 中
- 仅使用 `ECC_DISABLED_MCPS` 在安装/同步流程中过滤 ECC 生成的 MCP 配置

### Agent Teams 成本警告

Agent Teams 会创建多个上下文窗口。每个团队成员独立消耗 token。仅对并行化带来明显好处的任务（多模块工作、并行审查）使用此功能。对于简单的顺序任务，子代理的 token 效率更高。

---

## 重要提醒

### Token 优化

遇到日常限制？请参阅 **[Token 优化指南](../token-optimization.md)**，包含推荐设置和工作流建议。

快速收益：

```json
// ~/.claude/settings.json
{
  "model": "sonnet",
  "env": {
    "MAX_THINKING_TOKENS": "10000",
    "CLAUDE_AUTOCOMPACT_PCT_OVERRIDE": "50",
    "CLAUDE_CODE_SUBAGENT_MODEL": "haiku"
  }
}
```

在不相关的任务之间使用 `/clear`，在逻辑断点使用 `/compact`，使用 `/cost` 监控支出。

### 自定义

这些配置适用于我的工作流。您应当：
1. 从共鸣的内容开始
2. 根据您的技术栈进行适配
3. 删除您不用的部分
4. 添加您自己的模式

---

## 社区项目

基于 Everything Claude Code 构建或受其启发的项目：

| 项目 | 描述 |
|------|------|
| [EVC](https://github.com/SaigonXIII/evc) | 营销代理工作区 — 42 条命令，用于内容运营、品牌治理和多渠道发布。[视觉概览](https://saigonxiii.github.io/evc)。 |

用 ECC 构建了什么？提交 PR 将其添加到此处。

---

## 赞助商

此项目免费且开源。赞助商帮助维持和推动其发展。

[**成为赞助商**](https://github.com/sponsors/affaan-m) | [赞助等级](../../SPONSORS.md) | [赞助计划](../../SPONSORING.md)

---

## Star 历史

[![Star History Chart](https://api.star-history.com/svg?repos=affaan-m/everything-claude-code&type=Date)](https://star-history.com/#affaan-m/everything-claude-code&Date)

---

## 链接

- **简明指南（从这里开始）：** [The Shorthand Guide to Everything Claude Code](https://x.com/affaanmustafa/status/2012378465664745795)
- **详细指南（进阶）：** [The Longform Guide to Everything Claude Code](https://x.com/affaanmustafa/status/2014040193557471352)
- **安全指南：** [Security Guide](../../the-security-guide.md) | [Thread](https://x.com/affaanmustafa/status/2033263813387223421)
- **关注：** [@affaanmustafa](https://x.com/affaanmustafa)

---

## 许可证

MIT — 自由使用、按需修改、尽力贡献。

---

**如果此仓库对您有帮助，请给它点个 Star。阅读两个指南。打造优秀产品。**
