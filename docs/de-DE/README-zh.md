**语言 (Language):** [English](../../README.md) | [Deutsch](README.md) | [Português (Brasil)](../pt-BR/README.md) | [简体中文](../../README.zh-CN.md) | [繁體中文](../zh-TW/README.md) | [日本語](../ja-JP/README.md) | [한국어](../ko-KR/README.md) | [Türkçe](../tr/README.md) | [Русский](../ru/README.md) | [Tiếng Việt](../vi-VN/README.md) | [ไทย](../th/README.md)

# ECC

![ECC - 代理化工作的 Harness 原生算子系统](../../assets/hero.png)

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

> **182K+ Stars** | **28K+ Forks** | **170+ 贡献者** | **12+ 语言生态** | **Anthropic 黑客松获奖者**

---

<div align="center">

**Language / 语言 / 語言 / Dil / Язык / Ngôn ngữ**

[English](../../README.md) | [**Deutsch**](README.md) | [Português (Brasil)](../pt-BR/README.md) | [简体中文](../../README.zh-CN.md) | [繁體中文](../zh-TW/README.md) | [日本語](../ja-JP/README.md) | [한국어](../ko-KR/README.md)
 | [Türkçe](../tr/README.md) | [Русский](../ru/README.md) | [Tiếng Việt](../vi-VN/README.md) | [ไทย](../th/README.md)

</div>

---

**Harness 原生的代理化工作算子系统。由 Anthropic 黑客松获奖者打造。**

不仅仅是配置。这是一个完整的系统：技能 (Skills)、本能 (Instincts)、内存优化、持续学习、安全扫描以及研究优先的开发方式。包含经过 10 个多月在构建真实产品的高强度日常使用中锤炼而成的生产级代理 (Agents)、技能 (Skills)、钩子 (Hooks)、规则 (Rules)、MCP 配置和遗留命令垫片 (Legacy Command Shims)。

适用于 **Claude Code**、**Codex**、**Cursor**、**OpenCode**、**Gemini**、**Zed**、**GitHub Copilot** 等跨多种 AI 代理 Harness 环境。

ECC v2.0.0-rc.1 通过公开的 Hermes 算子 (Operator) 故事补充了这层可复用层：从 [Hermes 设置指南](../../docs/HERMES-SETUP.md)开始，然后查看 [rc.1 发布说明](../../docs/releases/2.0.0-rc.1/release-notes.md) 和 [跨 Harness 架构](../../docs/architecture/cross-harness.md)。

---

<table>
<tr>
<td width="25%" align="center">
  <a href="https://ecc.tools/pricing">
    <strong>ECC Pro</strong><br />
    <sub>私有仓库 · GitHub App · 19 美元/席位/月</sub>
  </a>
</td>
<td width="25%" align="center">
  <a href="https://github.com/sponsors/affaan-m">
    <strong>赞助</strong><br />
    <sub>资助开源 · 每月 5 美元起</sub>
  </a>
</td>
<td width="25%" align="center">
  <a href="https://github.com/affaan-m/ECC/discussions">
    <strong>社区</strong>
    <br />
    <sub>讨论 · 问答 · 展示与分享</sub>
  </a>
</td>
<td width="25%" align="center">
  <a href="https://github.com/apps/ecc-tools">
    <strong>GitHub App</strong><br />
    <sub>安装 · PR 审计 · 免费层</sub>
  </a>
</td>
</tr>
</table>

<sub>**开源保持免费。** 本仓库永久采用 MIT 许可。ECC Pro 是面向私有仓库的托管 GitHub App。<a href="https://github.com/sponsors/affaan-m">赞助者</a>和<a href="https://ecc.tools/pricing">Pro 订阅者</a>资助了这项工作——这就是为什么单个维护者每周在超过 7 个 Harness 上发布更新。</sub>

---

## 指南

本仓库仅包含原始代码。指南解释了一切。

<table>
<tr>
<td width="33%">
<a href="https://x.com/affaanmustafa/status/2012378465664745795">
<img src="../../assets/images/guides/shorthand-guide.png" alt="Everything Claude Code 简明指南" />
</a>
</td>
<td width="33%">
<a href="https://x.com/affaanmustafa/status/2014040193557471352">
<img src="../../assets/images/guides/longform-guide.png" alt="Everything Claude Code 长篇指南" />
</a>
</td>
<td width="33%">
<a href="https://x.com/affaanmustafa/status/2033263813387223421">
<img src="../../assets/images/security/security-guide-header.png" alt="Everything Agentic Security 简明指南" />
</a>
</td>
</tr>
<tr>
<td align="center"><b>简明指南</b><br/>设置、基础、理念。<b>请先阅读此指南。</b></td>
<td align="center"><b>长篇指南</b><br/>Token 优化、内存持久化、评估、并行化。</td>
<td align="center"><b>安全指南</b><br/>攻击向量、沙箱、清洗、CVE、AgentShield。</td>
</tr>
</table>

| 主题 | 你将学到 |
|-------|-------------------|
| Token 优化 | 模型选择、精简系统提示、后台进程 |
| 内存持久化 | 跨会话自动保存/加载上下文的 Hooks |
| 持续学习 | 自动从会话中提取模式到可复用的 Skills |
| 验证循环 | 检查点与持续评估、评分器类型、pass@k 指标 |
| 并行化 | Git Worktrees、级联方法、何时扩展实例 |
| 子代理编排 | 上下文问题、迭代检索模式 |

---

## 新特性

### v2.0.0-rc.1 — 界面刷新、算子工作流和 ECC 2.0 Alpha（2026 年 4 月）

- **仪表盘 GUI** — 基于 Tkinter 的新桌面应用（`ecc_dashboard.py` 或 `npm run dashboard`），支持深色/浅色主题切换、字体调整以及头部和任务栏中的项目 Logo。
- **公开界面与实时仓库同步** — 元数据、目录编号、插件清单和安装相关文档现已与实际开源表面一致：60 个代理 (Agents)、232 个技能 (Skills) 和 75 个遗留命令垫片 (Legacy Command Shims)。
- **算子与出站工作流扩展** — `brand-voice`、`social-graph-ranker`、`connections-optimizer`、`customer-billing-ops`、`ecc-tools-cost-audit`、`google-workspace-ops`、`project-flow-ops` 和 `workspace-surface-audit` 完善了算子轨道。
- **媒体与发布工具** — `manim-video`、`remotion-video-creation` 以及改进的社交发布界面使技术讲解内容和发布内容成为同一系统的一部分。
- **框架与产品表面增长** — `nestjs-patterns`、更丰富的 Codex/OpenCode 安装表面以及扩展的跨 Harness 打包，使得本仓库在 Claude Code 之外也可使用。
- **ECC 2.0 Alpha 已就位** — 位于 `ecc2/` 中的 Rust 控制平面原型现已可本地构建，并提供 `dashboard`、`start`、`sessions`、`status`、`stop`、`resume` 和 `daemon` 命令。可作为 Alpha 版本使用，但尚未作为通用版本发布。
- **算子状态快照** — `ecc status --markdown --write status.md` 将本地状态存储转换为可移植的交接文件，涵盖就绪状态、活动会话、技能运行健康度、安装健康度、待处理的治理事件以及来自 Linear/GitHub/Handovers 的关联工作项。使用 `ecc work-items upsert ...` 手动添加条目，使用 `ecc work-items sync-github --repo owner/repo` 获取 PR/Issue 队列状态，使用 `ecc status --exit-code` 在就绪状态需要关注时让自动化流程失败。
- **生态加固** — AgentShield、ECC Tools 成本控制、计费门户工作和网站刷新持续围绕核心插件交付，而非漂移到独立的竖井中。

### v1.9.0 — 选择性安装与语言扩展（2026 年 3 月）

- **选择性安装架构** — 清单驱动的安装管道，包含 `install-plan.js` 和 `install-apply.js`，用于定向组件安装。状态存储追踪已安装内容，支持增量更新。
- **6 个新代理 (Agents)** — `typescript-reviewer`、`pytorch-build-resolver`、`java-build-resolver`、`java-reviewer`、`kotlin-reviewer`、`kotlin-build-resolver` 将语言覆盖扩展到 10 种语言。
- **新技能 (Skills)** — 用于深度学习工作流的 `pytorch-patterns`、用于 API 参考研究的 `documentation-lookup`、用于现代 JS 工具链的 `bun-runtime` 和 `nextjs-turbopack`，以及 8 个运营领域技能和 `mcp-server-patterns`。
- **会话与状态基础设施** — 带有查询 CLI 的 SQLite 状态存储、用于结构化记录的会话适配器、为自我改进技能奠定基础的技能进化 (Skill Evolution)。
- **编排重构** — 使 Harness 审计评分确定性化、加固编排状态和启动器兼容性、使用 5 层保护防止观察者循环。
- **观察者可靠性** — 修复了使用限流和尾部采样的内存爆炸问题、修复了沙箱访问、延迟启动逻辑和重入保护。
- **12 个语言生态** — 针对 Java、PHP、Perl、Kotlin/Android/KMP、C++ 和 Rust 的新规则，加入了现有的 TypeScript、Python、Go 和通用规则。
- **社区贡献** — 韩语和中文翻译、Biome 钩子优化、视频处理技能、运营技能、PowerShell 安装程序、Antigravity IDE 支持。
- **CI 加固** — 修复了 19 个测试失败问题、强制目录编号、验证安装清单、完整测试套件变绿。

### v1.8.0 — Harness 性能系统（2026 年 3 月）

- **Harness 优先发布** — ECC 现在明确作为代理 Harness 的性能系统定位，而不仅仅是配置包。
- **钩子可靠性重构** — SessionStart 根目录回退、Stop 阶段的会话摘要、以及取代脆弱的内联单行脚本的基于脚本的钩子。
- **钩子运行时控制** — `ECC_HOOK_PROFILE=minimal|standard|strict` 和 `ECC_DISABLED_HOOKS=...`，无需编辑钩子文件即可进行运行时门控。
- **新 Harness 命令** — `/harness-audit`、`/loop-start`、`/loop-status`、`/quality-gate`、`/model-route`。
- **NanoClaw v2** — 模型路由、技能热加载、会话分支/搜索/导出/压缩/指标。
- **跨 Harness 一致性** — 在 Claude Code、Cursor、OpenCode 和 Codex App/CLI 之间加强了行为一致性。
- **通过 997 个内部测试** — 在钩子/运行时重构和兼容性更新后，完整套件变绿。

### v1.7.0 — 跨平台扩展与演示构建器（2026 年 2 月）

- **Codex App + CLI 支持** — 基于 `AGENTS.md` 的直接 Codex 支持、安装程序定位和 Codex 文档
- **`frontend-slides` 技能** — 无依赖的 HTML 演示构建器，附带 PPTX 转换指南和严格的视口适配规则
- **5 个新的通用业务/内容技能** — `article-writing`、`content-engine`、`market-research`、`investor-materials`、`investor-outreach`
- **更广泛的工具覆盖** — 加固了 Cursor、Codex 和 OpenCode 支持，使同一仓库能干净地在所有主要 Harness 上交付
- **992 个内部测试** — 跨插件、钩子、技能和打包的扩展验证和回归覆盖

### v1.6.0 — Codex CLI、AgentShield 和 Marketplace（2026 年 2 月）

- **Codex CLI 支持** — 新命令 `/codex-setup` 为 OpenAI Codex CLI 兼容性生成 `codex.md`
- **7 个新技能** — `search-first`、`swift-actor-persistence`、`swift-protocol-di-testing`、`regex-vs-llm-structured-text`、`content-hash-cache-pattern`、`cost-aware-llm-pipeline`、`skill-stocktake`
- **AgentShield 集成** — `/security-scan` 技能直接在 Claude Code 中运行 AgentShield；1282 个测试，102 条规则
- **GitHub Marketplace** — ECC Tools GitHub App 已在 [github.com/marketplace/ecc-tools](https://github.com/marketplace/ecc-tools) 上线，提供免费/Pro/企业版
- **合并了 30 多个社区 PR** — 来自 30 位贡献者，跨越 6 种语言
- **978 个内部测试** — 跨代理、技能、命令、钩子和规则的扩展验证套件

### v1.4.1 — Bug 修复（2026 年 2 月）

- **修复了本能导入时的内容丢失问题** — `parse_instinct_file()` 在 `/instinct-import` 期间静默丢弃了 frontmatter 之后的所有内容（Action、Evidence、Examples 部分）。（[#148](https://github.com/affaan-m/ECC/issues/148)、[#161](https://github.com/affaan-m/ECC/pull/161)）

### v1.4.0 — 多语言规则、安装向导和 PM2（2026 年 2 月）

- **交互式安装向导** — 新的 `configure-ecc` 技能提供带合并/覆盖检测的引导式设置
- **PM2 和 Multi-Agent 编排** — 6 个新命令（`/pm2`、`/multi-plan`、`/multi-execute`、`/multi-backend`、`/multi-frontend`、`/multi-workflow`）用于管理复杂的多服务工作流
- **多语言规则架构** — 规则从平面文件重构为 `common/` + `typescript/` + `python/` + `golang/` 目录。只安装你需要的语言
- **中文 (zh-CN) 翻译** — 所有代理、命令、技能和规则（80+ 文件）的完整翻译
- **GitHub Sponsors 支持** — 通过 GitHub Sponsors 支持该项目
- **扩展的 CONTRIBUTING.md** — 为每种贡献类型提供详细的 PR 模板

### v1.3.0 — OpenCode 插件支持（2026 年 2 月）

- **完整的 OpenCode 集成** — 12 个代理、24 个命令、16 个技能，通过 OpenCode 的插件系统（20+ 事件类型）支持钩子
- **3 个原生自定义工具** — run-tests、check-coverage、security-audit
- **LLM 文档** — `llms.txt` 用于全面的 OpenCode 文档

### v1.2.0 — 统一命令和技能（2026 年 2 月）

- **Python/Django 支持** — Django 模式、安全、TDD 和验证技能
- **Java Spring Boot 技能** — Spring Boot 的模式、安全、TDD 和验证
- **会话管理** — `/sessions` 命令用于会话历史
- **持续学习 v2** — 基于本能的学习，带置信度评分、导入/导出、进化

完整变更日志请参见 [Releases](https://github.com/affaan-m/ECC/releases)。

---

## 快速开始

不到 2 分钟即可开始使用：

### 只选择一个路径

大多数 Claude Code 用户应该只使用一个安装路径：

- **推荐预设：** 安装 Claude Code 插件，然后只复制你实际想要的那些规则文件夹。
- **仅在以下情况下使用手动安装程序：** 你需要更精细的控制、想完全绕过插件路径，或者你的 Claude Code 构建在解析自托管 Marketplace 条目时存在问题。
- **不要叠加安装方法。** 最常见的损坏设置是：先 `/plugin install`，然后 `install.sh --profile full` 或 `npx ecc-install --profile full`。

如果你已经叠加了多次安装且内容看起来重复，请直接跳到 [重置/卸载 ECC](#ecc-重置卸载-ecc)。

### 低上下文/无钩子路径

如果钩子感觉太全局，或者你只想要 ECC 的规则、代理、命令和核心工作流技能，请跳过插件并使用最小手动配置文件：

```bash
./install.sh --profile minimal --target claude
```

```powershell
.\install.ps1 --profile minimal --target claude
# 或
npx ecc-install --profile minimal --target claude
```

此配置特意排除了 `hooks-runtime`。

如果你想要常规的核心配置文件但需要禁用钩子，请使用：

```bash
./install.sh --profile core --without baseline:hooks --target claude
```

以后在需要运行时强制执行时再添加钩子：

```bash
./install.sh --target claude --modules hooks-runtime
```

### 首先找到正确的组件

如果你不确定应该安装哪个 ECC 配置文件或组件，请从任何项目中询问附带的顾问：

```bash
npx ecc consult "security reviews" --target claude
```

它将返回匹配的组件、相关配置文件和预览/安装命令。如果要在安装前检查确切的文件计划，请使用预览命令。

使生产级 ML/MLOps 工作流的安装保持可选和组件化：

```bash
npx ecc consult "mlops training model deployment" --target claude
npx ecc install --profile minimal --target claude --with capability:machine-learning
```

### 步骤 1: 安装插件（推荐）

> 注意：插件很方便，但如果你的 Claude Code 构建在解析自托管 Marketplace 条目时存在问题，下面的开源安装程序仍然是更可靠的路径。

```bash
# 添加 Marketplace
/plugin marketplace add https://github.com/affaan-m/ECC

# 安装插件
/plugin install ecc@ecc
```

### 关于命名和迁移的说明

ECC 现在有三个公开标识符，它们不可互换：

- GitHub 源代码仓库：`affaan-m/ECC`
- Claude Marketplace/插件标识符：`ecc@ecc`
- npm 包：`ecc-universal`

这是有意为之。Anthropic Marketplace/插件安装通过规范化插件标识符进行键控，因此 ECC 使用 `ecc@ecc` 来保持工具名称和斜杠命令命名空间足够短，以满足严格的桌面/API 验证器。较早的帖子可能仍显示较早的长 Marketplace 标识符；请将其视为遗留别名。npm 包保持独立为 `ecc-universal`，因此 npm 安装和 Marketplace 安装有意使用不同的名称。

### 步骤 2: 只在需要时安装规则

> 警告：**重要：** Claude Code 插件无法自动分发 `rules`。
>
> 如果你已经通过 `/plugin install` 安装了 ECC，**之后不要运行 `./install.sh --profile full`、`.\install.ps1 --profile full` 或 `npx ecc-install --profile full`**。插件已经加载了 ECC 的技能、命令和钩子。如果在插件安装后运行完整安装程序，它会将相同的界面复制到你的用户目录中，可能导致技能重复和运行时行为重复。
>
> 对于插件安装，只手动复制你想要的 `rules/` 目录到 `~/.claude/rules/ecc/`。从 `rules/common` 加上一个你实际使用的语言或框架包开始。不要复制每个规则目录，除非你明确希望将所有这些上下文放入 Claude。
>
> 仅在你进行完全手动 ECC 安装而非使用插件路径时，才使用完整安装程序。
>
> 如果你的本地 Claude 设置被删除或重置，并不意味着你需要重新购买 ECC。先运行 `node scripts/ecc.js list-installed`，然后运行 `node scripts/ecc.js doctor` 和 `node scripts/ecc.js repair`，然后再重新安装任何内容。这通常可以恢复 ECC 管理的文件，而无需重建你的设置。如果问题出在 ECC Tools 的账户或 Marketplace 访问权限上，请单独处理账户/账单恢复。

```bash
# 首先克隆仓库
git clone https://github.com/affaan-m/ECC.git
cd ECC

# 安装依赖（选择你的包管理器）
npm install        # 或：pnpm install | yarn install | bun install

# 插件安装路径：仅复制 ECC 规则到 ECC 自己的命名空间
mkdir -p ~/.claude/rules/ecc
cp -R rules/common ~/.claude/rules/ecc/
cp -R rules/typescript ~/.claude/rules/ecc/

# 完全手动 ECC 安装路径（使用此路径代替 /plugin install）
# ./install.sh --profile full
```

```powershell
# Windows PowerShell

# 插件安装路径：仅复制 ECC 规则到 ECC 自己的命名空间
New-Item -ItemType Directory -Force -Path "$HOME/.claude/rules/ecc" | Out-Null
Copy-Item -Recurse rules/common "$HOME/.claude/rules/ecc/"
Copy-Item -Recurse rules/typescript "$HOME/.claude/rules/ecc/"

# 完全手动 ECC 安装路径（使用此路径代替 /plugin install）
# .\install.ps1 --profile full
# npx ecc-install --profile full
```

手动安装说明请参见 `rules/` 文件夹中的 README。始终以整个语言目录（例如 `rules/common` 或 `rules/golang`）手动复制规则，而不是其中的单个文件，以便相对引用正常工作且文件名不会冲突。

### 完全手动安装（备用方案）

仅在你故意跳过插件路径时使用：

```bash
./install.sh --profile full
```

```powershell
.\install.ps1 --profile full
# 或
npx ecc-install --profile full
```

如果你选择此路径，请到此为止。不要再额外运行 `/plugin install`。

### 重置/卸载 ECC

如果 ECC 感觉重复、侵入或损坏，不要再在其上叠加安装。

- **插件路径：** 从 Claude Code 中移除插件，然后删除你手动复制到 `~/.claude/rules/ecc/` 下的具体规则文件夹。
- **手动安装程序/CLI 路径：** 从仓库根目录先预览移除：

```bash
node scripts/uninstall.js --dry-run
```

然后移除 ECC 管理的文件：

```bash
node scripts/uninstall.js
```

你也可以使用生命周期包装器：

```bash
node scripts/ecc.js list-installed
node scripts/ecc.js doctor
node scripts/ecc.js repair
node scripts/ecc.js uninstall --dry-run
```

ECC 只移除在其安装状态中记录的文件。它不会删除任何它没有安装过的外来文件。

如果你叠加了多种方法，请按此顺序清理：

1. 移除 Claude Code 插件安装。
2. 从仓库根目录运行 ECC 卸载命令，以移除安装状态管理的文件。
3. 删除任何你手动复制且不再需要的额外规则文件夹。
4. 通过单一路径重新安装一次。

### 步骤 3: 开始使用

```bash
# 技能是主要的工作流界面。
# 在 ECC 从 commands/ 迁移的过程中，现有的斜杠式命令名称仍可继续使用。

# 插件安装使用规范化命名空间形式
/ecc:plan "添加用户认证"

# 手动安装保持较短的斜杠形式：
# /plan "添加用户认证"

# 检查可用命令
/plugin list ecc@ecc
```

**就这样！** 你现在可以访问 60 个代理 (Agents)、232 个技能 (Skills) 和 75 个遗留命令垫片 (Legacy Command Shims)。

### 仪表盘 GUI

启动桌面仪表盘以可视化方式浏览 ECC 组件：

```bash
npm run dashboard
# 或
python3 ./ecc_dashboard.py
```

**功能：**
- 标签式界面：Agents、Skills、Commands、Rules、Settings
- 深色/浅色主题切换
- 字体调整（字族和字号）
- 头部和任务栏中的项目 Logo
- 所有组件的搜索和筛选

### 多模型命令需要额外设置

> 警告：`multi-*` 命令**不**包含在上述基础插件/规则安装中。
>
> 要使用 `/multi-plan`、`/multi-execute`、`/multi-backend`、`/multi-frontend` 和 `/multi-workflow`，你需要额外安装 `ccg-workflow` 运行时。
>
> 使用 `npx ccg-workflow` 初始化它。
>
> 此运行时提供这些命令期望的外部依赖，包括：
> - `~/.claude/bin/codeagent-wrapper`
> - `~/.claude/.ccg/prompts/*`
>
> 没有 `ccg-workflow`，这些 `multi-*` 命令将无法正常运行。

---

## 跨平台支持

该插件现在完全支持 **Windows、macOS 和 Linux**，并与主流 IDE（Cursor、Zed、OpenCode、Antigravity）和 CLI Harness 紧密集成。所有钩子和脚本已为最大兼容性用 Node.js 重写。

### 包管理器检测

该插件自动检测你偏好的包管理器（npm、pnpm、yarn 或 bun），优先级如下：

1. **环境变量**：`CLAUDE_PACKAGE_MANAGER`
2. **项目配置**：`.claude/package-manager.json`
3. **package.json**：`packageManager` 字段
4. **锁定文件**：从 package-lock.json、yarn.lock、pnpm-lock.yaml 或 bun.lockb 检测
5. **全局配置**：`~/.claude/package-manager.json`
6. **回退**：第一个可用的包管理器

设置你偏好的包管理器：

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

或者使用 Claude Code 中的 `/setup-pm` 命令。

### 钩子运行时控制

使用运行时标志调整严格度或临时禁用特定钩子：

```bash
# 钩子严格度配置文件（默认：standard）
export ECC_HOOK_PROFILE=standard

# 要禁用的钩子 ID，以逗号分隔
export ECC_DISABLED_HOOKS="pre:bash:tmux-reminder,post:edit:typecheck"

# 限制 SessionStart 时的额外上下文（默认：8000 字符）
export ECC_SESSION_START_MAX_CHARS=4000

# 为低上下文/本地模型设置完全禁用 SessionStart 时的额外上下文
export ECC_SESSION_START_CONTEXT=off

# 保留上下文/范围/循环警告，但抑制 API 速率成本估算
export ECC_CONTEXT_MONITOR_COST_WARNINGS=off
```

Windows PowerShell：

```powershell
[Environment]::SetEnvironmentVariable('ECC_CONTEXT_MONITOR_COST_WARNINGS', 'off', 'User')
```

---

## 包含内容

本仓库是一个 **Claude Code 插件** - 可以直接安装或手动复制组件。

```
ECC/
|-- .claude-plugin/   # 插件和 Marketplace 清单
|   |-- plugin.json         # 插件元数据和组件路径
|   |-- marketplace.json    # /plugin marketplace add 的 Marketplace 目录
|
|-- agents/           # 60 个用于委托的专业化子代理
|   |-- planner.md           # 功能实现规划
|   |-- architect.md         # 系统设计决策
|   |-- tdd-guide.md         # 测试驱动开发
|   |-- code-reviewer.md     # 质量和安全审查
|   |-- security-reviewer.md # 漏洞分析
|   |-- build-error-resolver.md
|   |-- e2e-runner.md        # Playwright E2E 测试
|   |-- refactor-cleaner.md  # 清除死代码
|   |-- doc-updater.md       # 文档同步
|   |-- docs-lookup.md       # 文档/API 查询
|   |-- chief-of-staff.md    # 通信分类和草稿
|   |-- loop-operator.md     # 自主循环执行
|   |-- harness-optimizer.md # Harness 配置调优
|   |-- cpp-reviewer.md      # C++ 代码审查
|   |-- cpp-build-resolver.md # C++ 构建错误解决
|   |-- fsharp-reviewer.md   # F# 函数式代码审查
|   |-- go-reviewer.md       # Go 代码审查
|   |-- go-build-resolver.md # Go 构建错误解决
|   |-- python-reviewer.md   # Python 代码审查
|   |-- database-reviewer.md # 数据库/Supabase 审查
|   |-- typescript-reviewer.md # TypeScript/JavaScript 代码审查
|   |-- java-reviewer.md     # Java/Spring Boot 代码审查
|   |-- java-build-resolver.md # Java/Maven/Gradle 构建错误
|   |-- kotlin-reviewer.md   # Kotlin/Android/KMP 代码审查
|   |-- kotlin-build-resolver.md # Kotlin/Gradle 构建错误
|   |-- harmonyos-app-resolver.md # HarmonyOS/ArkTS 应用开发
|   |-- rust-reviewer.md     # Rust 代码审查
|   |-- rust-build-resolver.md # Rust 构建错误解决
|   |-- pytorch-build-resolver.md # PyTorch/CUDA 训练错误
|   |-- mle-reviewer.md      # 生产级 ML 管道、评估、服务和监控审查
|
|-- skills/           # 工作流定义和领域知识
|   |-- coding-standards/           # 语言最佳实践
|   |-- clickhouse-io/              # ClickHouse 分析、查询、数据工程
|   |-- backend-patterns/           # API、数据库、缓存模式
|   |-- frontend-patterns/          # React、Next.js 模式
|   |-- frontend-slides/            # HTML 幻灯片和 PPTX 转网页演示工作流（新）
|   |-- article-writing/            # 以特定风格撰写长文，避免通用 AI 腔调（新）
|   |-- content-engine/             # 跨平台社交内容和重用工作流（新）
|   |-- market-research/            # 带来源引用的市场、竞争和投资者研究（新）
|   |-- investor-materials/         # 融资演讲稿、一页纸、备忘录和财务模型（新）
|   |-- investor-outreach/          # 个性化融资联系和跟进（新）
|   |-- continuous-learning/        # 旧版 v1 Stop-Hook 模式提取
|   |-- continuous-learning-v2/     # 基于本能的带置信度评分的学习
|   |-- iterative-retrieval/        # 子代理的渐进式上下文精炼
|   |-- strategic-compact/          # 手动压缩建议（长篇指南）
|   |-- tdd-workflow/               # TDD 方法
|   |-- security-review/            # 安全检查清单
|   |-- eval-harness/               # 验证循环评估（长篇指南）
|   |-- verification-loop/          # 持续验证（长篇指南）
|   |-- videodb/                    # 视频和音频：摄取、搜索、编辑、生成、流媒体（新）
|   |-- golang-patterns/            # Go 惯用法和最佳实践
|   |-- golang-testing/             # Go 测试模式、TDD、基准测试
|   |-- cpp-coding-standards/         # 基于 C++ Core Guidelines 的 C++ 编码标准（新）
|   |-- cpp-testing/                # 使用 GoogleTest、CMake/CTest 进行 C++ 测试（新）
|   |-- django-patterns/            # Django 模式、模型、视图（新）
|   |-- django-security/            # Django 安全最佳实践（新）
|   |-- django-tdd/                 # Django TDD 工作流（新）
|   |-- django-verification/        # Django 验证循环（新）
|   |-- laravel-patterns/           # Laravel 架构模式（新）
|   |-- laravel-security/           # Laravel 安全最佳实践（新）
|   |-- laravel-tdd/                # Laravel TDD 工作流（新）
|   |-- laravel-verification/       # Laravel 验证循环（新）
|   |-- python-patterns/            # Python 惯用法和最佳实践（新）
|   |-- python-testing/             # 使用 pytest 进行 Python 测试（新）
|   |-- quarkus-patterns/            # Java Quarkus 模式（新）
|   |-- quarkus-security/            # Quarkus 安全（新）
|   |-- quarkus-tdd/                 # Quarkus TDD（新）
|   |-- quarkus-verification/        # Quarkus 验证（新）
|   |-- springboot-patterns/        # Java Spring Boot 模式（新）
|   |-- springboot-security/        # Spring Boot 安全（新）
|   |-- springboot-tdd/             # Spring Boot TDD（新）
|   |-- springboot-verification/    # Spring Boot 验证（新）
|   |-- configure-ecc/              # 交互式安装向导（新）
|   |-- security-scan/              # AgentShield 安全审计集成（新）
|   |-- java-coding-standards/     # Java 编码标准（新）
|   |-- jpa-patterns/              # JPA/Hibernate 模式（新）
|   |-- postgres-patterns/         # PostgreSQL 优化模式（新）
|   |-- nutrient-document-processing/ # 使用 Nutrient API 处理文档（新）
|   |-- docs/examples/project-guidelines-template.md  # 项目特定技能模板
|   |-- database-migrations/         # 迁移模式（Prisma、Drizzle、Django、Go）（新）
|   |-- api-design/                  # REST API 设计、分页、错误响应（新）
|   |-- deployment-patterns/         # CI/CD、Docker、健康检查、回滚（新）
|   |-- docker-patterns/            # Docker Compose、网络、卷、容器安全（新）
|   |-- e2e-testing/                 # Playwright E2E 模式和 Page Object Model（新）
|   |-- content-hash-cache-pattern/  # 用于文件处理的 SHA-256 内容哈希缓存（新）
|   |-- cost-aware-llm-pipeline/     # LLM 成本优化、模型路由、预算追踪（新）
|   |-- regex-vs-llm-structured-text/ # 决策框架：正则表达式与 LLM 的文本解析对比（新）
|   |-- swift-actor-persistence/     # 使用 Actors 进行线程安全的 Swift 数据持久化（新）
|   |-- swift-protocol-di-testing/   # 基于协议 DI 的可测试 Swift 代码（新）
|   |-- search-first/               # 研究优先于编码的工作流（新）
|   |-- skill-stocktake/            # 审计技能和命令的质量（新）
|   |-- liquid-glass-design/         # iOS 26 Liquid Glass 设计系统（新）
|   |-- foundation-models-on-device/ # 使用 FoundationModels 的 Apple 设备端 LLM（新）
|   |-- swift-concurrency-6-2/       # Swift 6.2 易用并发（新）
|   |-- mle-workflow/               # 生产级 ML 数据契约、评估、部署、监控（新）
|   |-- perl-patterns/             # 现代 Perl 5.36+ 惯用法和最佳实践（新）
|   |-- perl-security/             # Perl 安全模式、Taint 模式、安全 I/O（新）
|   |-- perl-testing/              # 使用 Test2::V0、prove、Devel::Cover 进行 Perl TDD（新）
|   |-- autonomous-loops/           # 自主循环模式：顺序管道、PR 循环、DAG 编排（新）
|   |-- plankton-code-quality/      # 使用 Plankton Hooks 在编写时强制执行代码质量（新）
|
|-- commands/         # 维护的斜杠入口兼容性；优先使用 skills/
|   |-- plan.md             # /plan - 实现规划
|   |-- code-review.md      # /code-review - 质量审查
|   |-- build-fix.md        # /build-fix - 修复构建错误
|   |-- refactor-clean.md   # /refactor-clean - 移除死代码
|   |-- quality-gate.md     # /quality-gate - 验证门
|   |-- learn.md            # /learn - 在会话中提取模式（长篇指南）
|   |-- learn-eval.md       # /learn-eval - 提取、评估和保存模式（新）
|   |-- checkpoint.md       # /checkpoint - 保存验证状态（长篇指南）
|   |-- setup-pm.md         # /setup-pm - 配置包管理器
|   |-- go-review.md        # /go-review - Go 代码审查（新）
|   |-- go-test.md          # /go-test - Go TDD 工作流（新）
|   |-- go-build.md         # /go-build - 修复 Go 构建错误（新）
|   |-- skill-create.md     # /skill-create - 从 Git 历史生成技能（新）
|   |-- instinct-status.md  # /instinct-status - 查看学到的本能（新）
|   |-- instinct-import.md  # /instinct-import - 导入本能（新）
|   |-- instinct-export.md  # /instinct-export - 导出本能（新）
|   |-- evolve.md           # /evolve - 将本能聚类为技能
|   |-- prune.md            # /prune - 删除过期的待处理本能（新）
|   |-- pm2.md              # /pm2 - PM2 服务生命周期管理（新）
|   |-- multi-plan.md       # /multi-plan - 多代理任务分解（新）
|   |-- multi-execute.md    # /multi-execute - 编排的多代理工作流（新）
|   |-- multi-backend.md    # /multi-backend - 后端多服务编排（新）
|   |-- multi-frontend.md   # /multi-frontend - 前端多服务编排（新）
|   |-- multi-workflow.md   # /multi-workflow - 通用多服务工作流（新）
|   |-- sessions.md         # /sessions - 管理会话历史
|   |-- test-coverage.md    # /test-coverage - 测试覆盖率分析
|   |-- update-docs.md      # /update-docs - 更新文档
|   |-- update-codemaps.md  # /update-codemaps - 更新代码映射
|   |-- python-review.md    # /python-review - Python 代码审查（新）
|-- legacy-command-shims/   # 已退役的垫片的可选归档，如 /tdd 和 /eval
|   |-- tdd.md              # /tdd - 优先使用 tdd-workflow 技能
|   |-- e2e.md              # /e2e - 优先使用 e2e-testing 技能
|   |-- eval.md             # /eval - 优先使用 eval-harness 技能
|   |-- verify.md           # /verify - 优先使用 verification-loop 技能
|   |-- orchestrate.md      # /orchestrate - 优先使用 dmux-workflows 或 multi-workflow
|
|-- rules/            # 始终遵循的准则（复制到 ~/.claude/rules/ecc/）
|   |-- README.md            # 结构概览和安装说明
|   |-- common/              # 语言无关的原则
|   |   |-- coding-style.md    # 不可变性、文件组织
|   |   |-- git-workflow.md    # 提交格式、PR 流程
|   |   |-- testing.md         # TDD、80% 覆盖率要求
|   |   |-- performance.md     # 模型选择、上下文管理
|   |   |-- patterns.md        # 设计模式、骨架项目
|   |   |-- hooks.md           # 钩子架构、TodoWrite
|   |   |-- agents.md          # 何时委托给子代理
|   |   |-- security.md        # 强制性安全检查
|   |-- typescript/          # TypeScript/JavaScript 特定
|   |-- python/              # Python 特定
|   |-- golang/              # Go 特定
|   |-- swift/               # Swift 特定
|   |-- php/                 # PHP 特定（新）
|   |-- arkts/               # HarmonyOS / ArkTS 特定
|
|-- hooks/            # 基于触发的自动化
|   |-- README.md                 # 钩子文档、配方和自定义指南
|   |-- hooks.json                # 所有钩子的配置（PreToolUse、PostToolUse、Stop 等）
|   |-- memory-persistence/       # 会话生命周期钩子（长篇指南）
|   |-- strategic-compact/        # 压缩建议（长篇指南）
|
|-- scripts/          # 跨平台 Node.js 脚本（新）
|   |-- lib/                     # 通用工具
|   |   |-- utils.js             # 跨平台文件/路径/系统工具
|   |   |-- package-manager.js   # 包管理器检测和选择
|   |-- hooks/                   # 钩子实现
|   |   |-- session-start.js     # 会话启动时加载上下文
|   |   |-- session-end.js       # 会话结束时保存状态
|   |   |-- pre-compact.js       # 压缩前保存状态
|   |   |-- suggest-compact.js   # 策略性压缩建议
|   |   |-- evaluate-session.js  # 从会话中提取模式
|   |-- setup-package-manager.js # 交互式 PM 设置
|
|-- tests/            # 测试套件（新）
|   |-- lib/                     # 库测试
|   |-- hooks/                   # 钩子测试
|   |-- run-all.js               # 运行所有测试
|
|-- contexts/         # 用于动态系统提示注入的上下文（长篇指南）
|   |-- dev.md              # 开发模式上下文
|   |-- review.md           # 代码审查模式上下文
|   |-- research.md         # 研究/探索模式上下文
|
|-- examples/         # 示例配置和会话
|   |-- CLAUDE.md             # 项目级示例配置
|   |-- user-CLAUDE.md        # 用户级示例配置
|   |-- saas-nextjs-CLAUDE.md   # 真实 SaaS（Next.js + Supabase + Stripe）
|   |-- go-microservice-CLAUDE.md # 真实 Go 微服务（gRPC + PostgreSQL）
|   |-- django-api-CLAUDE.md      # 真实 Django REST API（DRF + Celery）
|   |-- laravel-api-CLAUDE.md     # 真实 Laravel API（PostgreSQL + Redis）（新）
|   |-- rust-api-CLAUDE.md        # 真实 Rust API（Axum + SQLx + PostgreSQL）（新）
|
|-- mcp-configs/      # MCP 服务器配置
|   |-- mcp-servers.json    # GitHub、Supabase、Vercel、Railway 等
|
|-- ecc_dashboard.py  # 桌面 GUI 仪表盘（Tkinter）
|
|-- assets/           # 仪表盘资源
|   |-- images/
|       |-- ecc-logo.png
|
|-- marketplace.json  # 自托管 Marketplace 配置（用于 /plugin marketplace add）
```

---

## 生态系统工具

### Skill Creator (技能创建器)

从你的仓库生成 Claude Code 技能的两种方式：

#### 选项 A：本地分析（内置）

使用 `/skill-create` 命令进行无需外部服务的本地分析：

```bash
/skill-create                    # 分析当前仓库
/skill-create --instincts        # 同时为持续学习 v2 生成本能
```

这在本地分析你的 Git 历史并生成 SKILL.md 文件。

#### 选项 B：GitHub App（高级）

适用于高级功能（10k+ 提交、自动 PR、团队共享）：

[安装 GitHub App](https://github.com/apps/skill-creator) | [ecc.tools](https://ecc.tools)

```bash
# 在任何 Issue 上评论：
/skill-creator analyze

# 或者在推送至默认分支时自动触发
```

两个选项都生成：
- **SKILL.md 文件** - 立即可用于 Claude Code 的技能
- **本能集合** - 用于持续学习 v2
- **模式提取** - 从你的提交历史中学习

### AgentShield — 安全审计器

> 在 Claude Code 黑客松（Cerebral Valley x Anthropic，2026 年 2 月）构建。1282 个测试，98% 覆盖率，102 条静态分析规则。

扫描你的 Claude Code 配置以发现漏洞、错误配置和注入风险。

```bash
# 快速扫描（无需安装）
npx ecc-agentshield scan

# 自动修复安全问题
npx ecc-agentshield scan --fix

# 使用三个 Opus 4.6 代理进行深度分析
npx ecc-agentshield scan --opus --stream

# 从头生成安全配置
npx ecc-agentshield init
```

**扫描内容：** CLAUDE.md、settings.json、MCP 配置、钩子、代理定义和技能，覆盖 5 个类别——秘密检测（14 种模式）、权限审计、钩子注入分析、MCP 服务器风险分析和代理配置审查。

**`--opus` 标志**在红队/蓝队/审计员管道中运行三个 Claude Opus 4.6 代理。攻击者发现利用链，防御者评估防护措施，审计员综合两者得出优先级排序的风险评估。对抗性推理，而不仅仅是模式匹配。

**输出格式：** 终端（A-F 颜色分级）、JSON（CI 管道）、Markdown、HTML。对于构建门，关键发现时退出码为 2。

在 Claude Code 中使用 `/security-scan` 运行，或通过 [GitHub Action](https://github.com/affaan-m/agentshield) 添加到 CI。

[GitHub](https://github.com/affaan-m/agentshield) | [npm](https://www.npmjs.com/package/ecc-agentshield)

### 持续学习 v2

基于本能的学习系统会自动学习你的模式：

```bash
/instinct-status        # 查看学到的本能及其置信度
/instinct-import <file> # 从他人处导入本能
/instinct-export        # 导出你的本能以供分享
/evolve                 # 将相关的本能聚类为技能
```

完整文档请参见 `skills/continuous-learning-v2/`。
仅在你明确想要旧版 v1 Stop-Hook 流程来学习技能时，才保留 `continuous-learning/`。

---

## 前置要求

### Claude Code CLI 版本

**最低版本：v2.1.0 或更新版本**

此插件需要 Claude Code CLI v2.1.0+，因为插件系统处理钩子的方式发生了变化。

检查你的版本：
```bash
claude --version
```

### 重要：钩子自动加载行为

> 警告：**对于贡献者：** 不要向 `.claude-plugin/plugin.json` 添加 `"hooks"` 字段。这一点由回归测试强制执行。

Claude Code v2.1+ 按照约定从任何已安装的插件**自动加载** `hooks/hooks.json`。在 `plugin.json` 中显式声明它会导致重复检测错误：

```
Duplicate hooks file detected: ./hooks/hooks.json resolves to already-loaded file
```

**历史：** 这在本仓库中导致了多次修复/回退循环（[#29](https://github.com/affaan-m/ECC/issues/29)、[#52](https://github.com/affaan-m/ECC/issues/52)、[#103](https://github.com/affaan-m/ECC/issues/103)）。该行为在 Claude Code 版本间发生了变化，导致混淆。我们现在有一个回归测试，防止此问题再次引入。

---

## 安装

### 选项 1：作为插件安装（推荐）

使用此仓库的最简单方式——作为 Claude Code 插件安装：

```bash
# 将此仓库添加为 Marketplace
/plugin marketplace add https://github.com/affaan-m/ECC

# 安装插件
/plugin install ecc@ecc
```

或者直接添加到你的 `~/.claude/settings.json`：

```json
{
  "extraKnownMarketplaces": {
    "ecc": {
      "source": {
        "source": "github",
        "repo": "affaan-m/ECC"
      }
    }
  },
  "enabledPlugins": {
    "ecc@ecc": true
  }
}
```

这将立即为你提供所有命令、代理、技能和钩子的访问权限。

> **注意：** Claude Code 插件系统不支持通过插件分发 `rules`（[上游限制](https://code.claude.com/docs/en/plugins-reference)）。你需要手动安装规则：
>
> ```bash
> # 首先克隆仓库
> git clone https://github.com/affaan-m/ECC.git
> cd ECC
>
> # 选项 A：用户级规则（适用于所有项目）
> mkdir -p ~/.claude/rules/ecc
> cp -r rules/common ~/.claude/rules/ecc/
> cp -r rules/typescript ~/.claude/rules/ecc/   # 选择你的技术栈
> cp -r rules/python ~/.claude/rules/ecc/
> cp -r rules/golang ~/.claude/rules/ecc/
> cp -r rules/php ~/.claude/rules/ecc/
>
> # 选项 B：项目级规则（仅适用于当前项目）
> mkdir -p .claude/rules/ecc
> cp -r rules/common .claude/rules/ecc/
> cp -r rules/typescript .claude/rules/ecc/     # 选择你的技术栈
> ```

---

### 选项 2：手动安装

如果你更喜欢手动控制安装内容：

```bash
# 克隆仓库
git clone https://github.com/affaan-m/ECC.git
cd ECC

# 将代理复制到 Claude 配置中
cp agents/*.md ~/.claude/agents/

# 复制规则目录（通用 + 语言特定）
mkdir -p ~/.claude/rules/ecc
cp -r rules/common ~/.claude/rules/ecc/
cp -r rules/typescript ~/.claude/rules/ecc/   # 选择你的技术栈
cp -r rules/python ~/.claude/rules/ecc/
cp -r rules/golang ~/.claude/rules/ecc/
cp -r rules/php ~/.claude/rules/ecc/
cp -r rules/arkts ~/.claude/rules/ecc/

# 首先复制技能（主要工作流界面）
# 建议（新用户）：仅核心/通用技能
mkdir -p ~/.claude/skills
cp -r .agents/skills/* ~/.claude/skills/
cp -r skills/search-first ~/.claude/skills/
# Claude Code 只从 ~/.claude/skills 的直接子目录加载技能。
# 手动安装时不要嵌套在 ~/.claude/skills/ecc/ 下。

# 可选：仅在需要时添加小众/框架特定技能
# for s in django-patterns django-tdd laravel-patterns springboot-patterns quarkus-patterns; do
# cp -r skills/$s ~/.claude/skills/
# done

# 可选：在迁移期间保持维护的斜杠命令兼容性
mkdir -p ~/.claude/commands
cp commands/*.md ~/.claude/commands/

# 已退役的垫片位于 legacy-command-shims/commands/ 中。
# 仅在你仍然需要旧名称（如 /tdd）时，才从那里复制单个文件。
```

#### 安装钩子

不要将原始仓库文件 `hooks/hooks.json` 复制到 `~/.claude/settings.json` 或 `~/.claude/hooks/hooks.json`。该文件是插件/仓库导向的，旨在通过 ECC 安装程序安装或作为插件加载，因此原始复制不是受支持的手动安装路径。

使用安装程序仅安装 Claude 钩子运行时，以便命令路径被正确重写：

```bash
# macOS / Linux
bash ./install.sh --target claude --modules hooks-runtime
```

```powershell
# Windows PowerShell
pwsh -File .\install.ps1 --target claude --modules hooks-runtime
```

这会将解析后的钩子写入 `~/.claude/hooks/hooks.json`，并保持现有的 `~/.claude/settings.json` 不变。

如果你已通过 `/plugin install` 安装了 ECC，不要将这些钩子复制到 `settings.json` 中。Claude Code v2.1+ 已自动加载插件的 `hooks/hooks.json`，在 `settings.json` 中重复会导致双重执行和跨平台钩子冲突。

Windows 注意：Claude 配置目录是 `%USERPROFILE%\\.claude`，而不是 `~/claude`。

#### 配置 MCP

Claude 插件安装有意不自动启用 ECC 附带的 MCP 服务器定义。这避免了在严格的第三方网关上出现过长的插件 MCP 工具名称，同时保持手动 MCP 设置可用。

使用 Claude Code 的 `/mcp` 命令或 CLI 管理的 MCP 设置进行 Claude Code 服务器的实时更改。在 Claude Code 中使用 `/mcp` 进行运行时停用；Claude Code 将这些决定保存在 `~/.claude.json` 中。

对于仓库本地 MCP 访问，将所需的 MCP 服务器定义从 `mcp-configs/mcp-servers.json` 复制到项目特定的 `.mcp.json`。

如果你已经在运行自己的 ECC 附带的 MCP 副本，请设置：

```bash
export ECC_DISABLED_MCPS="github,context7,exa,playwright,sequential-thinking,memory"
```

ECC 管理的安装和 Codex 同步流程会跳过或移除这些附带的服务器，而不是再次添加重复项。`ECC_DISABLED_MCPS` 是一个 ECC 安装/同步过滤器，不是 Claude Code 的实时切换开关。

**重要：** 将 `YOUR_*_HERE` 占位符替换为你实际的 API 密钥。

---

## 核心概念

### 代理 (Agents)

子代理以有限的范围处理委托任务。例如：

```markdown
---
name: code-reviewer
description: 审查代码的质量、安全性和可维护性
tools: ["Read", "Grep", "Glob", "Bash"]
model: opus
---

你是一位高级代码审查者...
```

### 技能 (Skills)

技能是主要的工作流界面。它们可以直接调用、自动建议并由代理重用。在迁移期间，ECC 继续提供维护的 `commands/`，而已退役的短名称垫片仅在 `legacy-command-shims/` 中供明确选择使用。新的工作流开发应首先放在 `skills/` 中。

```markdown
# TDD 工作流

1. 首先定义接口
2. 编写失败的测试（RED）
3. 实现最简代码（GREEN）
4. 重构（IMPROVE）
5. 验证 80%+ 覆盖率
```

### 钩子 (Hooks)

钩子在工具事件时触发。示例——对 console.log 的警告：

```json
{
  "matcher": "tool == \"Edit\" && tool_input.file_path matches \"\\\\.(ts|tsx|js|jsx)$\"",
  "hooks": [{
    "type": "command",
    "command": "#!/bin/bash\ngrep -n 'console\\.log' \"$file_path\" && echo '[Hook] Remove console.log' >&2"
  }]
}
```

### 规则 (Rules)

规则是始终遵循的准则，组织在 `common/`（语言无关）+ 语言特定目录中：

```
rules/
  common/          # 通用原则（始终安装）
  typescript/      # TS/JS 特定模式和工具
  python/          # Python 特定模式和工具
  golang/          # Go 特定模式和工具
  swift/           # Swift 特定模式和工具
  php/             # PHP 特定模式和工具
  arkts/           # HarmonyOS / ArkTS 模式和约束
```

安装和结构详情请参见 [`rules/README.md`](../../rules/README.md)。

---

## 我应该使用哪个代理？

不确定从哪里开始？使用此快速参考。技能是规范的工作流界面；维护的斜杠条目仍可供命令优先的工作流使用。

| 我想要… | 使用此界面 | 使用的代理 |
|--------------|-----------------|------------|
| 规划一个新功能 | `/ecc:plan "Add auth"` | planner |
| 设计系统架构 | `/ecc:plan` + architect 代理 | architect |
| 先写测试再写代码 | `tdd-workflow` 技能 | tdd-guide |
| 审查刚写的代码 | `/code-review` | code-reviewer |
| 修复失败的构建 | `/build-fix` | build-error-resolver |
| 运行端到端测试 | `e2e-testing` 技能 | e2e-runner |
| 发现安全漏洞 | `/security-scan` | security-reviewer |
| 移除死代码 | `/refactor-clean` | refactor-cleaner |
| 更新文档 | `/update-docs` | doc-updater |
| 审查 Go 代码 | `/go-review` | go-reviewer |
| 审查 Python 代码 | `/python-review` | python-reviewer |
| 审查 F# 代码 | *（直接调用 `fsharp-reviewer`）* | fsharp-reviewer |
| 审查 TypeScript/JavaScript 代码 | *（直接调用 `typescript-reviewer`）* | typescript-reviewer |
| 开发 HarmonyOS 应用 | *（直接调用 `harmonyos-app-resolver`）* | harmonyos-app-resolver |
| 审计数据库查询 | *（自动委托）* | database-reviewer |
| 审查生产级 ML 变更 | `mle-workflow` 技能 + `mle-reviewer` 代理 | mle-reviewer |

### 常见工作流

下面的斜杠形式在那里显示，它们是维护的命令界面的一部分。已退役的短名称垫片如 `/tdd` 和 `/eval` 仅在 `legacy-command-shims/` 中供明确选择使用。

**开始一个新功能：**
```
/ecc:plan "Add user authentication with OAuth"
                                              → planner 创建实现蓝图
tdd-workflow skill                            → tdd-guide 强制执行先写测试
/code-review                                  → code-reviewer 检查你的工作
```

**修复一个 Bug：**
```
tdd-workflow skill                            → tdd-guide：编写一个失败测试来复现
                                              → 实现修复，验证测试通过
/code-review                                  → code-reviewer：捕捉回归
```

**为生产就绪做准备：**
```
/security-scan                                → security-reviewer：OWASP Top 10 审计
e2e-testing skill                             → e2e-runner：关键用户流程测试
/test-coverage                                → 验证 80%+ 覆盖率
```

---

## FAQ

<details>
<summary><b>如何检查安装了哪些代理/命令？</b></summary>

```bash
/plugin list ecc@ecc
```

这显示插件中所有可用的代理、命令和技能。
</details>

<details>
<summary><b>我的钩子不工作 / 我看到 "Duplicate hooks file" 错误</b></summary>

这是最常见的问题。**不要向 `.claude-plugin/plugin.json` 添加 `"hooks"` 字段。** Claude Code v2.1+ 会从已安装的插件自动加载 `hooks/hooks.json`。显式声明它会导致重复检测错误。参见 [#29](https://github.com/affaan-m/ECC/issues/29)、[#52](https://github.com/affaan-m/ECC/issues/52)、[#103](https://github.com/affaan-m/ECC/issues/103)。
</details>

<details>
<summary><b>我可以将 ECC 与 Claude Code 一起用于自定义 API 端点或模型网关吗？</b></summary>

可以。ECC 没有硬编码任何 Anthropic 托管的传输设置。它通过 Claude Code 的正常 CLI/插件界面本地运行，因此它适用于：

- Anthropic 托管的 Claude Code
- 使用 `ANTHROPIC_BASE_URL` 和 `ANTHROPIC_AUTH_TOKEN` 的官方 Claude Code 网关设置
- 兼容的自定义端点，支持 Claude Code 期望的 Anthropic API

最小示例：

```bash
export ANTHROPIC_BASE_URL=https://your-gateway.example.com
export ANTHROPIC_AUTH_TOKEN=your-token
claude
```

如果你的网关重写模型名称，请在 Claude Code 中配置，而不是在 ECC 中。一旦 `claude` CLI 已经正常工作，ECC 的钩子、技能、命令和规则与模型提供商无关。

官方参考：
- [Claude Code LLM 网关文档](https://docs.anthropic.com/en/docs/claude-code/llm-gateway)
- [Claude Code 模型配置文档](https://docs.anthropic.com/en/docs/claude-code/model-config)

</details>

<details>
<summary><b>我的上下文窗口在缩小 / Claude 的上下文用完了</b></summary>

太多的 MCP 服务器占用你的上下文。每个 MCP 工具描述都会消耗你 200k 窗口中的 token，可能将其减少到约 70k。SessionStart 上下文默认限制为 8000 字符；对于本地模型或低上下文设置，用 `ECC_SESSION_START_MAX_CHARS=4000` 降低它或用 `ECC_SESSION_START_CONTEXT=off` 禁用它。

**解决方案：** 使用 `/mcp` 从 Claude Code 中禁用未使用的 MCP。Claude Code 将这些运行时决定写入 `~/.claude.json`；`.claude/settings.json` 和 `.claude/settings.local.json` 不是已加载 MCP 服务器的可靠切换。

保持激活的 MCP 少于 10 个，激活的工具少于 80 个。
</details>

<details>
<summary><b>我可以只使用部分组件吗（例如仅代理）？</b></summary>

可以。使用选项 2（手动安装）并只复制你需要的内容：

```bash
# 仅代理
cp agents/*.md ~/.claude/agents/

# 仅规则
mkdir -p ~/.claude/rules/ecc/
cp -r rules/common ~/.claude/rules/ecc/
```

每个组件完全独立。
</details>

<details>
<summary><b>这适用于 Cursor / OpenCode / Codex / Antigravity / GitHub Copilot 吗？</b></summary>

可以。ECC 是跨平台的：
- **Cursor**：在 `.cursor/` 中预翻译的配置。参见 [Cursor IDE 支持](#cursor-ide-支持-cursor)。
- **Gemini CLI**：通过 `.gemini/GEMINI.md` 和共享安装程序接线的实验性项目本地支持。
- **OpenCode**：在 `.opencode/` 中完全支持插件。参见 [OpenCode 支持](#opencode-支持-opencode)。
- **Codex**：一流支持 macOS App 和 CLI，带有适配器漂移保护和 SessionStart 回退。参见 PR [#257](https://github.com/affaan-m/ECC/pull/257)。
- **GitHub Copilot (VS Code)**：通过 `.github/copilot-instructions.md`、`.vscode/settings.json` 和 `.github/prompts/` 的指令和提示层。参见 [GitHub Copilot 支持](#github-copilot-支持-github-copilot)。
- **Antigravity**：在 `.agent/` 中紧密集成的工作流、技能和扁平化规则设置。参见 [Antigravity 指南](../../docs/ANTIGRAVITY-GUIDE.md)。
- **JoyCode / CodeBuddy**：用于选择性安装命令、代理、技能和扁平化规则的项目本地适配器。参见 [JoyCode 适配器指南](../../docs/JOYCODE-GUIDE.md)。
- **Qwen CLI**：用于主目录选择性安装命令、代理、技能、规则和 Qwen 配置的适配器。参见 [Qwen CLI 适配器指南](../../docs/QWEN-GUIDE.md)。
- **Zed**：用于选择性安装 `.zed/settings.json`、扁平化规则、命令、代理和技能的项目本地适配器。
- **非原生 Harness**：针对 Grok 和类似界面的手动回退路径。参见 [手动适配指南](../../docs/MANUAL-ADAPTATION-GUIDE.md)。
- **Claude Code**：原生——这是主要目标。
</details>

<details>
<summary><b>如何贡献新的技能或代理？</b></summary>

参见 [CONTRIBUTING.md](../../CONTRIBUTING.md)。简要说明：
1. Fork 该仓库
2. 在 `skills/your-skill-name/SKILL.md` 中创建你的技能（带 YAML frontmatter）
3. 或者在 `agents/your-agent.md` 中创建代理
4. 提交 PR，清晰描述它的功能和使用时机
</details>

---

## 运行测试

该插件包含一个全面的测试套件：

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

这个仓库旨在成为社区资源。如果你有以下内容：
- 有用的代理或技能
- 巧妙的钩子
- 更好的 MCP 配置
- 改进的规则

请贡献！指南请参见 [CONTRIBUTING.md](../../CONTRIBUTING.md)。

### 贡献想法

- 语言特定技能（Rust、C#、Kotlin、Java）——Go、Python、Perl、Swift、TypeScript 和 HarmonyOS/ArkTS 已包含
- 框架特定配置（Rails、FastAPI）——Django、NestJS、Spring Boot 和 Laravel 已包含
- DevOps 代理（Kubernetes、Terraform、AWS、Docker）
- 测试策略（各种框架、视觉回归）
- 领域特定知识（ML、数据工程、移动端）

### 社区生态说明

这些不随 ECC 提供，也不受本仓库审计，但如果你探索更广泛的 Claude Code 技能生态系统，它们值得了解：

- [claude-seo](https://github.com/AgriciDaniel/claude-seo) — SEO 重点技能和代理集合
- [claude-ads](https://github.com/AgriciDaniel/claude-ads) — 广告审计和付费增长工作流集合
- [claude-cybersecurity](https://github.com/AgriciDaniel/claude-cybersecurity) — 安全重点技能和代理集合

---

## Cursor IDE 支持

ECC 提供 Cursor IDE 支持，包括针对 Cursor 项目布局定制的钩子、规则、代理、技能、命令和 MCP 配置。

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
|-----------|-------|---------|
| 钩子事件 | 15 | sessionStart、beforeShellExecution、afterFileEdit、beforeMCPExecution、beforeSubmitPrompt 等 10 多个 |
| 钩子脚本 | 16 | 瘦 Node.js 脚本，通过共享适配器委托给 `scripts/hooks/` |
| 规则 | 34 | 9 个通用（alwaysApply）+ 25 个语言特定（TypeScript、Python、Go、Swift、PHP） |
| 代理 | 48 | 安装时为 `.cursor/agents/ecc-*.md`；加前缀以避免与用户或 Marketplace 代理冲突 |
| 技能 | 共享 + 附带 | `.cursor/skills/` 用于翻译补充 |
| 命令 | 共享 | 如果安装了则为 `.cursor/commands/` |
| MCP 配置 | 共享 | 如果安装了则为 `.cursor/mcp.json` |

### Cursor 加载说明

ECC 不在 `.cursor/` 中安装根 `AGENTS.md`。Cursor 将嵌套的 `AGENTS.md` 文件视为目录上下文，因此将 ECC 的仓库标识复制到宿主项目会污染该项目。

Cursor 的原生加载行为可能因 Cursor 版本而异。ECC 将代理安装为 `.cursor/agents/ecc-*.md`；如果你的 Cursor 版本不提供项目代理，这些文件仍可作为显式引用定义，而不是隐藏的全局提示上下文。

### 钩子架构（DRY 适配器模式）

Cursor 的**钩子事件比 Claude Code 更多**（20 个 vs. 8 个）。`.cursor/hooks/adapter.js` 模块将 Cursor 的标准输入 JSON 转换为 Claude Code 的格式，从而无需重复即可重用现有的 `scripts/hooks/*.js`。

```
Cursor stdin JSON → adapter.js → transforms → scripts/hooks/*.js
                                              (shared with Claude Code)
```

重要钩子：
- **beforeShellExecution** — 阻止在 tmux 之外运行开发服务器 (exit 2)、git-push 审查
- **afterFileEdit** — 自动格式化 + TypeScript 检查 + console.log 警告
- **beforeSubmitPrompt** — 检测提示中的秘密（sk-、ghp_、AKIA 模式）
- **beforeTabFileRead** — 阻止 Tab 读取 .env、.key、.pem 文件 (exit 2)
- **beforeMCPExecution / afterMCPExecution** — MCP 审计日志

### 规则格式

Cursor 规则使用带有 `description`、`globs` 和 `alwaysApply` 的 YAML frontmatter：

```yaml
---
description: "扩展通用规则的 TypeScript 编码风格"
globs: ["**/*.ts", "**/*.tsx", "**/*.js", "**/*.jsx"]
alwaysApply: false
---
```

---

## Codex macOS App + CLI 支持

ECC 为 macOS App 和 CLI 提供**一流 Codex 支持**，包括参考配置、Codex 特定的 AGENTS.md 补充和共享技能。

### 快速开始（Codex App + CLI）

```bash
# 在仓库中运行 Codex CLI — AGENTS.md 和 .codex/ 会自动被检测
codex

# 自动设置：将 ECC 资源（AGENTS.md、技能、MCP 服务器）同步到 ~/.codex
npm install && bash scripts/sync-ecc-to-codex.sh
# 或：pnpm install && bash scripts/sync-ecc-to-codex.sh
# 或：yarn install && bash scripts/sync-ecc-to-codex.sh
# 或：bun install && bash scripts/sync-ecc-to-codex.sh

# 或手动：将参考配置复制到你的主目录
cp .codex/config.toml ~/.codex/config.toml
```

同步脚本使用 **add-only** 策略安全地将 ECC MCP 服务器合并到你现有的 `~/.codex/config.toml` 中——它永远不会删除或更改你现有的服务器。使用 `--dry-run` 预览更改，或使用 `--update-mcp` 强制刷新 ECC 服务器到最新的推荐配置。

对于 Context7，ECC 使用规范的 Codex 节名称 `[mcp_servers.context7]`，但继续启动包 `@upstash/context7-mcp`。如果你已有旧版 `[mcp_servers.context7-mcp]` 条目，`--update-mcp` 会将其迁移到规范节名称。

Codex macOS App：
- 将此仓库作为你的工作区打开。
- 根 `AGENTS.md` 会被自动检测。
- `.codex/config.toml` 和 `.codex/agents/*.toml` 最好保持项目本地。
- 参考 `.codex/config.toml` 有意不锁定 `model` 或 `model_provider`，以便 Codex 使用其当前的默认值，除非你覆盖它们。
- 可选：将 `.codex/config.toml` 复制到 `~/.codex/config.toml` 以设置全局默认值；保持多代理角色文件项目本地，除非你也复制 `.codex/agents/`。

### 包含内容

| 组件 | 数量 | 详情 |
|-----------|-------|---------|
| 配置 | 1 | `.codex/config.toml` — 顶级审批/沙箱/web_search、MCP 服务器、通知、配置文件 |
| AGENTS.md | 2 | 根（通用）+ `.codex/AGENTS.md`（Codex 特定补充） |
| 技能 | 32 | `.agents/skills/` — 每个技能的 SKILL.md + agents/openai.yaml |
| MCP 服务器 | 6 | GitHub、Context7、Exa、Memory、Playwright、Sequential Thinking（通过 `--update-mcp` 同步时有 7 个，包含 Supabase） |
| 配置文件 | 2 | `strict`（只读沙箱）和 `yolo`（完全自动审批） |
| 代理角色 | 3 | `.codex/agents/` — explorer、reviewer、docs-researcher |

### 技能

`.agents/skills/` 下的技能会被 Codex 自动加载：

规范的 Anthropic 技能如 `claude-api`、`frontend-design` 和 `skill-creator` 有意不在此处重新附带。如果你想要官方版本，请从 [`anthropics/skills`](https://github.com/anthropics/skills) 安装。

| 技能 | 描述 |
|-------|-------------|
| agent-introspection-debugging | 调试代理行为、路由和提示边界 |
| agent-sort | 整理代理目录和分配界面 |
| api-design | REST API 设计模式 |
| article-writing | 从笔记和风格参考撰写长文 |
| backend-patterns | API 设计、数据库、缓存 |
| brand-voice | 基于真实内容的来源驱动写作风格档案 |
| bun-runtime | Bun 作为运行时、包管理器、打包器和测试运行器 |
| coding-standards | 通用编码标准 |
| content-engine | 平台原生社交内容和重用 |
| crosspost | 跨 X、LinkedIn、Threads 的多平台内容分发 |
| deep-research | 多来源研究，带综合分析和来源引用 |
| dmux-workflows | 使用 tmux 窗格管理器的多代理编排 |
| documentation-lookup | 通过 Context7 MCP 获取最新的库和框架文档 |
| e2e-testing | Playwright E2E 测试 |
| eval-harness | 评估驱动开发 |
| everything-claude-code | 项目的开发约定和模式 |
| exa-search | 通过 Exa MCP 进行神经搜索，适用于网络、代码、企业研究 |
| fal-ai-media | 统一的图像、视频和音频媒体生成 |
| frontend-patterns | React/Next.js 模式 |
| frontend-slides | HTML 演示文稿、PPTX 转换、视觉风格探索 |
| investor-materials | 演讲稿、备忘录、模型和一页纸 |
| investor-outreach | 个性化联系、跟进和介绍短文 |
| market-research | 带来源引用的市场和竞争研究 |
| mcp-server-patterns | 使用 Node/TypeScript SDK 构建 MCP 服务器 |
| nextjs-turbopack | Next.js 16+ 和增量 Turbopack 打包 |
| product-capability | 将产品目标转化为边界清晰的能力地图 |
| security-review | 全面的安全检查清单 |
| strategic-compact | 上下文管理 |
| tdd-workflow | 测试驱动开发，80%+ 覆盖率 |
| verification-loop | 构建、测试、检查、类型检查、安全 |
| video-editing | 使用 FFmpeg 和 Remotion 的 AI 辅助视频编辑工作流 |
| x-api | X/Twitter API 集成用于发帖和分析 |

### 重要限制

Codex **尚不支持 Claude 级别的钩子执行一致性**。ECC 的强制执行是通过 `AGENTS.md`、可选的 `model_instructions_file` 覆盖以及沙箱/审批设置的指令式方法。

### 多代理支持

当前的 Codex 构建支持稳定的多代理工作流。

- 在 `.codex/config.toml` 中启用 `features.multi_agent = true`
- 在 `[agents.<name>]` 下定义角色
- 将每个角色指向 `.codex/agents/` 下的文件
- 在 CLI 中使用 `/agent` 检查和控制子代理

ECC 附带了三个示例角色配置：

| 角色 | 目的 |
|------|---------|
| `explorer` | 在编辑之前只读收集代码库证据 |
| `reviewer` | 审查正确性、安全性和缺少的测试 |
| `docs_researcher` | 在发布/文档变更前进行文档和 API 验证 |

---

## Zed 支持

ECC 通过一个保守的 `.zed` 适配器为 Zed 项目提供支持，用于项目本地设置、扁平化规则、代理、命令和技能。

```bash
./install.sh --profile minimal --target zed
```

```powershell
.\install.ps1 --profile minimal --target zed
```

适配器将 ECC 管理的文件写入 `.zed/`，并将 BYOK/OpenRouter 凭据保留在仓库之外。通过 Zed 自己的设置 UI 或你的本地用户设置配置 Zed 账户或 API 密钥。

---

## OpenCode 支持

ECC 提供**完整的 OpenCode 支持**，包括插件和钩子。

### 快速开始

```bash
# 安装 OpenCode
npm install -g opencode

# 在仓库根目录中运行
opencode
```

配置会自动从 `.opencode/opencode.json` 检测。

### 功能一致性

| 功能 | Claude Code | OpenCode | 状态 |
|---------|-------------|----------|--------|
| 代理 | 通过：60 个代理 | 通过：12 个代理 | **Claude Code 领先** |
| 命令 | 通过：75 个命令 | 通过：35 个命令 | **Claude Code 领先** |
| 技能 | 通过：232 个技能 | 通过：37 个技能 | **Claude Code 领先** |
| 钩子 | 通过：8 种事件类型 | 通过：11 种事件 | **OpenCode 更多！** |
| 规则 | 通过：29 条规则 | 通过：13 条指令 | **Claude Code 领先** |
| MCP 服务器 | 通过：14 个服务器 | 通过：完全 | **完全一致** |
| 自定义工具 | 通过：通过钩子 | 通过：6 个原生工具 | **OpenCode 更好** |

### 通过插件的钩子支持

OpenCode 的插件系统比 Claude Code 的更**精细**，有 20 多种事件类型：

| Claude Code 钩子 | OpenCode 插件事件 |
|-----------------|----------------------|
| PreToolUse | `tool.execute.before` |
| PostToolUse | `tool.execute.after` |
| Stop | `session.idle` |
| SessionStart | `session.created` |
| SessionEnd | `session.deleted` |

**额外的 OpenCode 事件**：`file.edited`、`file.watcher.updated`、`message.updated`、`lsp.client.diagnostics`、`tui.toast.show` 等。

### 维护的斜杠条目

| 命令 | 描述 |
|---------|-------------|
| `/plan` | 创建实现计划 |
| `/code-review` | 审查代码更改 |
| `/build-fix` | 修复构建错误 |
| `/refactor-clean` | 移除死代码 |
| `/learn` | 从会话中提取模式 |
| `/checkpoint` | 保存验证状态 |
| `/quality-gate` | 运行维护的验证门 |
| `/update-docs` | 更新文档 |
| `/update-codemaps` | 更新代码映射 |
| `/test-coverage` | 分析覆盖率 |
| `/go-review` | Go 代码审查 |
| `/go-test` | Go TDD 工作流 |
| `/go-build` | 修复 Go 构建错误 |
| `/python-review` | Python 代码审查（PEP 8、类型提示、安全） |
| `/multi-plan` | 协作式多模型规划 |
| `/multi-execute` | 协作式多模型执行 |
| `/multi-backend` | 后端聚焦的多模型工作流 |
| `/multi-frontend` | 前端聚焦的多模型工作流 |
| `/multi-workflow` | 完整的多模型开发工作流 |
| `/pm2` | 自动生成 PM2 服务命令 |
| `/sessions` | 管理会话历史 |
| `/skill-create` | 从 Git 生成技能 |
| `/instinct-status` | 查看学到的本能 |
| `/instinct-import` | 导入本能 |
| `/instinct-export` | 导出本能 |
| `/evolve` | 将本能聚类为技能 |
| `/promote` | 将项目本能提升到全局范围 |
| `/projects` | 列出已知项目和本能统计信息 |
| `/prune` | 删除过期的待处理本能（30 天 TTL） |
| `/learn-eval` | 在保存前提取和评估模式 |
| `/setup-pm` | 配置包管理器 |
| `/harness-audit` | 审计 Harness 可靠性、评估就绪性和风险状况 |
| `/loop-start` | 启动受控的代理循环执行模式 |
| `/loop-status` | 检查活动循环状态和检查点 |
| `/quality-gate` | 对路径或整个仓库运行质量门检查 |
| `/model-route` | 根据复杂性和预算将任务路由到模型 |

### 插件安装

**选项 1：直接使用**
```bash
cd ECC
opencode
```

**选项 2：作为 npm 包安装**
```bash
npm install ecc-universal
```

然后将其添加到你的 `opencode.json`：
```json
{
  "plugin": ["ecc-universal"]
}
```

此 npm 插件条目激活 ECC 发布的 OpenCode 插件模块（钩子/事件和插件工具）。
它**不会**自动将 ECC 的完整命令/代理/指令目录添加到你的项目配置中。

要获得完整的 ECC OpenCode 设置，要么：
- 在此仓库内运行 OpenCode，或
- 将附带的 `.opencode/` 配置资源复制到你的项目中，并连接 `opencode.json` 中的 `instructions`、`agent` 和 `command` 条目

### 文档

- **迁移指南**：`.opencode/MIGRATION.md`
- **OpenCode 插件 README**：`.opencode/README.md`
- **合并规则**：`.opencode/instructions/INSTRUCTIONS.md`
- **LLM 文档**：`llms.txt`（适用于 LLM 的完整 OpenCode 文档）

---

## GitHub Copilot 支持

ECC 通过 Copilot Chat 的原生指令和提示文件系统提供 **GitHub Copilot 支持**，适用于 VS Code —— 无需额外工具。

### 包含内容

| 组件 | 文件 | 目的 |
|-----------|------|---------|
| 核心指令 | `.github/copilot-instructions.md` | 始终加载的规则：编码风格、安全、测试、Git 工作流 |
| VS Code 设置 | `.vscode/settings.json` | 针对代码生成、测试生成和提交消息的任务特定指令文件 |
| 规划提示 | `.github/prompts/plan.prompt.md` | 分阶段实现规划 |
| TDD 提示 | `.github/prompts/tdd.prompt.md` | Red-Green-Improve 循环 |
| 安全审查提示 | `.github/prompts/security-review.prompt.md` | 深度、OWASP 导向的安全分析 |
| 构建修复提示 | `.github/prompts/build-fix.prompt.md` | 系统修复构建和 CI 错误 |
| 重构提示 | `.github/prompts/refactor.prompt.md` | 死代码移除和简化 |

### 快速开始（GitHub Copilot）

文件已就位——打开任何包含此项目的仓库，GitHub Copilot Chat 会自动拾取 `.github/copilot-instructions.md`。
已检入的 `.vscode/settings.json` 启用 `chat.promptFiles`，允许 VS Code 从 `.github/prompts/` 加载可重用提示。

在 Copilot Chat 中使用工作流提示：
1. 打开 VS Code 中的 Copilot Chat 面板。
2. 点击**回形针/附件图标**并选择 **Prompt...**，或键入 `/` 并选择一个提示。
3. 选择提示（例如 `plan`、`tdd`、`security-review`）。

### 工作原理

VS Code 中的 GitHub Copilot 自动读取两种文件类型：

- **`.github/copilot-instructions.md`** — 仓库级别的指令，注入到每个 Copilot Chat 请求中。包含 ECC 的核心编码标准、安全检查清单、测试要求和 Git 工作流。
- **`.github/prompts/*.prompt.md`** — 用户按需调用的可重用提示文件。每个提示引导 Copilot 完成特定的 ECC 工作流，如规划、TDD、安全审查、构建修复或重构。

**`.vscode/settings.json`** 添加了任务特定的指令覆盖，以便 Copilot 为代码生成、测试生成和提交消息获得正确的上下文。

### 功能覆盖

| ECC 功能 | Copilot 对应功能 |
|-------------|-------------------|
| 编码标准 | 通过 `copilot-instructions.md` 始终激活 |
| 安全检查清单 | 始终激活 + `security-review` 提示 |
| 测试 / TDD | 始终激活 + `tdd` 提示 |
| 实现规划 | `plan` 提示 |
| 代码审查 | 通过 CodeRabbit + Greptile 的外部 PR 审查 |
| 构建错误修复 | `build-fix` 提示 |
| 重构 | `refactor` 提示 |
| 提交消息格式 | `settings.json` 中的任务特定指令 |
| 钩子 / 自动化 | 不支持（Copilot 没有钩子系统） |
| 代理 / 委托 | 不支持（Copilot 没有子代理 API） |

### 限制

GitHub Copilot 没有钩子系统和子代理 API，因此 ECC 的钩子自动化（自动格式化、TypeScript 检查、会话持久化、开发服务器保护）以及代理委托不可用。不过，指令和提示层将完整的 ECC 编码理念——标准、安全、TDD 和工作流——带入每个 Copilot Chat 会话。

---

## 跨工具功能一致性

ECC 是**第一个充分利用每个主要 AI 编码工具的插件**。以下是每个 Harness 的对比：

| 功能 | Claude Code | Cursor IDE | Codex CLI | OpenCode | GitHub Copilot |
|---------|------------|------------|-----------|----------|----------------|
| **代理** | 60 | 共享 (AGENTS.md) | 共享 (AGENTS.md) | 12 | 不可用 |
| **命令** | 75 | 共享 | 指令驱动 | 35 | 5 个提示 |
| **技能** | 232 | 共享 | 10（原生格式） | 37 | 通过指令 |
| **钩子事件** | 8 种类型 | 15 种类型 | 暂无 | 11 种类型 | 无 |
| **钩子脚本** | 20+ 脚本 | 16 个脚本（DRY 适配器） | 不可用 | 插件钩子 | 不可用 |
| **规则** | 34（通用 + 语言） | 34（YAML frontmatter） | 指令驱动 | 13 条指令 | 1 个始终激活的文件 |
| **自定义工具** | 通过钩子 | 通过钩子 | 不可用 | 6 个原生工具 | 不可用 |
| **MCP 服务器** | 14 | 共享 (mcp.json) | 7（通过 TOML 解析器自动合并） | 完全 | 不可用 |
| **配置格式** | settings.json | hooks.json + rules/ | config.toml | opencode.json | copilot-instructions.md + settings.json |
| **上下文文件** | CLAUDE.md + AGENTS.md | AGENTS.md | AGENTS.md | AGENTS.md | copilot-instructions.md |
| **秘密检测** | 基于钩子 | beforeSubmitPrompt 钩子 | 基于沙箱 | 基于钩子 | 基于指令 |
| **自动格式化** | PostToolUse 钩子 | afterFileEdit 钩子 | 不可用 | file.edited 钩子 | 不可用 |
| **版本** | 插件 | 插件 | 参考配置 | 2.0.0-rc.1 | 指令层 |

**关键架构决策：**
- 根目录的 **AGENTS.md** 是跨工具的通用文件（被 Claude Code、Cursor、Codex 和 OpenCode 读取——GitHub Copilot 使用 `.github/copilot-instructions.md`）
- **DRY 适配器模式**允许 Cursor 无需重复即可重用 Claude Code 的钩子脚本
- **技能格式**（带 YAML frontmatter 的 SKILL.md）适用于 Claude Code、Codex 和 OpenCode
- Codex 缺少的钩子通过 `AGENTS.md`、可选的 `model_instructions_file` 覆盖和沙箱权限来弥补

---

## 背景

我从实验性推出开始使用 Claude Code。2025 年 9 月，我与 [@DRodriguezFX](https://x.com/DRodriguezFX) 一起赢得了 Anthropic x Forum Ventures 黑客松——[zenith.chat](https://zenith.chat) 完全使用 Claude Code 构建。

这些配置在多个生产级应用中经受了实践的考验。

---

## Token 优化

如果你不控制 token 消耗，使用 Claude Code 可能会很昂贵。这些设置可以在不牺牲质量的情况下大幅降低成本。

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

| 设置 | 默认 | 推荐 | 效果 |
|---------|---------|-------------|--------|
| `model` | opus | **sonnet** | 约 60% 成本降低；处理 80%+ 的编码任务 |
| `MAX_THINKING_TOKENS` | 31,999 | **10,000** | 每次请求约 70% 的隐藏思考成本降低 |
| `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` | 95 | **50** | 更早压缩——长会话中质量更好 |
| `ECC_CONTEXT_MONITOR_COST_WARNINGS` | on | **off 用于订阅用户** | 抑制代理端 API 速率估算警告，但保留上下文/范围/循环警告 |

仅在需要深度架构推演时切换到 Opus：
```
/model opus
```

### 日常工作命令

| 命令 | 使用时机 |
|---------|-------------|
| `/model sonnet` | 大多数任务的标准配置 |
| `/model opus` | 复杂架构、调试、深度推演 |
| `/clear` | 在独立任务之间（免费，即时重置） |
| `/compact` | 在逻辑任务断点（研究完成、里程碑完成） |
| `/cost` | 监控会话期间的 token 支出 |

如果你使用 Claude 订阅且上下文监视器的 API 速率估算对你不实用，设置 `ECC_CONTEXT_MONITOR_COST_WARNINGS=off`。这仅抑制代理端成本警告；不会禁用上下文耗尽、范围或循环的警告。

### 策略性压缩

`strategic-compact` 技能（包含在此插件中）在逻辑断点处建议 `/compact`，而不是依赖 95% 上下文时的自动压缩。完整决策指南请参见 `skills/strategic-compact/SKILL.md`。

**何时压缩：**
- 在研究/探索之后、实现之前
- 在完成一个里程碑之后、开始下一个之前
- 在调试之后、继续功能工作之前
- 在失败的方法之后、尝试新方法之前

**何时不压缩：**
- 在实现过程中（你会丢失变量名、文件路径、部分状态）

### 上下文窗口管理

**关键：** 不要一次性激活所有 MCP 服务器。每个 MCP 工具描述都会消耗你 200k 窗口中的 token，可能将其减少到约 70k。

- 保持每个项目激活的 MCP 少于 10 个
- 保持激活的工具少于 80 个
- 使用 `/mcp` 禁用未使用的 Claude Code MCP 服务器；这些运行时决定保存在 `~/.claude.json` 中
- 仅在安装/同步流程期间使用 `ECC_DISABLED_MCPS` 过滤 ECC 生成的 MCP 配置

### 代理团队成本警告

代理团队创建多个上下文窗口。每个团队成员独立消耗 token。仅在并行性提供明确价值的任务中使用它们（跨多个模块工作、并行审查）。对于简单的顺序任务，子代理在 token 上更高效。

---

## 警告：重要提示

### Token 优化

达到了每日限制？请参见 **[Token 优化指南](../../docs/token-optimization.md)** 了解推荐设置和工作流提示。

快速见效：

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

在独立任务之间使用 `/clear`，在逻辑断点处使用 `/compact`，使用 `/cost` 监控支出。

### 自定义

这些配置适用于我的工作流。你应该：
1. 从你感兴趣的内容开始
2. 为你的技术栈进行调整
3. 移除你不使用的内容
4. 添加你自己的模式

---

## 社区项目

基于 ECC 构建或受其启发的项目：

| 项目 | 描述 |
|---------|-------------|
| [EVC](https://github.com/SaigonXIII/evc) | 营销代理工作区 —— 42 个命令，用于内容运营、品牌治理和多渠道发布。[视觉概览](https://saigonxiii.github.io/evc)。 |
| [trading-skills](https://github.com/VictorVVedtion/trading-skills) | 68 个交易主题 Claude Code 技能，带交易前审查提示和风险门，受市场参与者启发。 |

用 ECC 构建了什么东西？提交 PR 来添加到这里。

---

## 赞助方

本项目免费且开源。赞助方帮助它保持维护和增长。

[**成为赞助方**](https://github.com/sponsors/affaan-m) | [赞助方等级](../../SPONSORS.md) | [赞助计划](../../SPONSORING.md)

---

## Star 历史

[![Star History Chart](https://api.star-history.com/svg?repos=affaan-m/ECC&type=Date)](https://star-history.com/#affaan-m/ECC&Date)

---

## 链接

- **简明指南（从这里开始）：** [The Shorthand Guide to Everything Claude Code](https://x.com/affaanmustafa/status/2012378465664745795)
- **长篇指南（进阶）：** [The Longform Guide to Everything Claude Code](https://x.com/affaanmustafa/status/2014040193557471352)
- **安全指南：** [安全指南](../../the-security-guide.md) | [Thread](https://x.com/affaanmustafa/status/2033263813387223421)
- **关注：** [@affaanmustafa](https://x.com/affaanmustafa)

---

## 许可证

MIT - 自由使用，根据需要修改，如果可能请回馈。

---

**如果这个仓库有帮助，请给它一个 Star。阅读两个指南。构建一些了不起的东西。**

**如果这个仓库有帮助，请给它一个 Star。阅读两个指南。构建一些了不起的东西。**
