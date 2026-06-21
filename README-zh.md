**语言:** English | [Português (Brasil)](docs/pt-BR/README.md) | [简体中文](README.zh-CN.md) | [繁體中文](docs/zh-TW/README.md) | [日本語](docs/ja-JP/README.md) | [한국어](docs/ko-KR/README.md) | [Türkçe](docs/tr/README.md) | [Русский](docs/ru/README.md) | [Tiếng Việt](docs/vi-VN/README.md) | [ไทย](docs/th/README.md) | [Deutsch](docs/de-DE/README.md) | [Español](docs/es/README.md)

![ECC — the agent harness operating system](assets/hero.png)

[![Stars](https://img.shields.io/endpoint?url=https%3A%2F%2Fapi.ecc.tools%2Fbadge%2Fstars&style=flat)](https://github.com/affaan-m/ECC/stargazers)
[![Forks](https://img.shields.io/endpoint?url=https%3A%2F%2Fapi.ecc.tools%2Fbadge%2Fforks&style=flat)](https://github.com/affaan-m/ECC/network/members)
[![Contributors](https://img.shields.io/github/contributors/affaan-m/ECC?style=flat)](https://github.com/affaan-m/ECC/graphs/contributors)
[![npm ecc-universal](https://img.shields.io/npm/dw/ecc-universal?label=ecc-universal%20weekly%20downloads&logo=npm)](https://www.npmjs.com/package/ecc-universal)
[![npm ecc-agentshield](https://img.shields.io/npm/dw/ecc-agentshield?label=ecc-agentshield%20weekly%20downloads&logo=npm)](https://www.npmjs.com/package/ecc-agentshield)
[![GitHub App Install](https://img.shields.io/endpoint?url=https%3A%2F%2Fapi.ecc.tools%2Fbadge%2Finstalls&logo=github)](https://github.com/marketplace/ecc-tools)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Shell](https://img.shields.io/badge/-Shell-4EAA25?logo=gnu-bash&logoColor=white)
![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/-Python-3776AB?logo=python&logoColor=white)
![Go](https://img.shields.io/badge/-Go-00ADD8?logo=go&logoColor=white)
![Java](https://img.shields.io/badge/-Java-ED8B00?logo=openjdk&logoColor=white)
![Perl](https://img.shields.io/badge/-Perl-39457E?logo=perl&logoColor=white)
![Markdown](https://img.shields.io/badge/-Markdown-000000?logo=markdown&logoColor=white)

> [!WARNING]
> **仅限官方渠道。** 请仅从已验证的渠道安装 ECC：GitHub 仓库 [github.com/affaan-m/ECC](https://github.com/affaan-m/ECC)、npm 包 [`ecc-universal`](https://www.npmjs.com/package/ecc-universal) 和 [`ecc-agentshield`](https://www.npmjs.com/package/ecc-agentshield)、[GitHub App](https://github.com/apps/ecc-tools)、插件标识符 `ecc@ecc` 以及项目官网 [ecc.tools](https://ecc.tools)。第三方重新上传和非官方镜像未经项目维护或审查，可能包含恶意软件。

**211.9K+ 星标** | **32.5K+ 复刻** | **230+ 贡献者** | **12+ 语言生态** | **跨工具链 (Cross-harness) Agent 工作流**

---

<div align="center">

**语言 / Language / 语言 / Dil / Язык / Ngôn ngữ / Idioma**

[**English**](README.md) | [Português (Brasil)](docs/pt-BR/README.md) | [简体中文](README.zh-CN.md) | [繁體中文](docs/zh-TW/README.md) | [日本語](docs/ja-JP/README.md) | [한국어](docs/ko-KR/README.md)
 | [Türkçe](docs/tr/README.md) | [Русский](docs/ru/README.md) | [Tiếng Việt](docs/vi-VN/README.md) | [ไทย](docs/th/README.md) | [Deutsch](docs/de-DE/README.md) | [Español](docs/es/README.md)

</div>

---

**面向 Agent 化工作的工具链原生操作系统 (Harness-Native Operator System)。基于真实的多工具链工程工作流构建。**

不仅仅是配置。而是一套完整的系统：技能 (skills)、本能 (instincts)、内存优化、持续学习、安全扫描以及研究优先的开发方式。经过 10 个多月密集的日常使用、在构建真实产品过程中演进出的生产就绪的 agents、skills、hooks、rules、MCP 配置和遗留命令垫片 (legacy command shims)。

适用于 **Codex**、**Claude Code**、**Cursor**、**OpenCode**、**Gemini**、**Zed**、**GitHub Copilot** 及其他 AI Agent 工具链 (harnesses)。

ECC v2.0.0 在可复用层之上增加了公开的 Hermes 操作员 (operator) 故事：从 [Hermes 设置指南](docs/HERMES-SETUP.md)开始，然后查看 [2.0.0 发布说明](docs/releases/2.0.0/release-notes.md)和[跨工具链架构](docs/architecture/cross-harness.md)。

---

<table>
<tr>
<td width="25%" align="center">
  <a href="https://ecc.tools/pricing">
    <strong> ECC Pro</strong><br />
    <sub>私有仓库 · GitHub App · $19/席位/月</sub>
  </a>
</td>
<td width="25%" align="center">
  <a href="https://github.com/sponsors/affaan-m">
    <strong> 赞助</strong><br />
    <sub>资助开源 · 从 $5/月起</sub>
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
    <strong> GitHub App</strong><br />
    <sub>安装 · PR 审计 · 免费层</sub>
  </a>
</td>
</tr>
</table>

<sub>**开源永远免费。** 本仓库采用 MIT 许可证永久开源。ECC Pro 是面向私有仓库的托管 GitHub App。<a href="https://github.com/sponsors/affaan-m">赞助者</a>和<a href="https://ecc.tools/pricing">Pro 订阅者</a>为这项工作提供资金支持 — 这就是为什么单个维护者能每周在 7 个工具链上发布更新的原因。</sub>

<div align="center">

<sub><strong>商业赞助商</strong></sub>

<table>
<tr>
<td align="center" width="220">
  <a href="https://www.coderabbit.ai">
    <img src="assets/images/sponsors/coderabbit.png" width="96" alt="CodeRabbit logo" /><br />
    <strong>CodeRabbit</strong>
  </a>
</td>
<td align="center" width="220">
  <a href="https://www.greptile.com/go/ecc">
    <img src="assets/images/sponsors/greptile.png" width="96" alt="Greptile logo" /><br />
    <strong>Greptile</strong>
  </a>
</td>
<td align="center" width="220">
  <a href="https://www.atlascloud.ai/?utm_source=github&utm_medium=link&utm_campaign=ECC">
    <img src="assets/images/sponsors/atlascloud.png" width="96" alt="Atlas Cloud logo" /><br />
    <strong>Atlas Cloud</strong>
  </a>
</td>
</tr>
</table>

<sub><strong>社区赞助者：</strong> <a href="https://github.com/mikejmorgan-ai">Mike Morgan</a> · <a href="https://github.com/jasonwu513">@jasonwu513</a> · <a href="https://github.com/1anter">@1anter</a> · <a href="https://github.com/massimotodaro">@massimotodaro</a> · <a href="https://github.com/meadmccabe">@meadmccabe</a></sub>

<sub><a href="https://github.com/sponsors/affaan-m"><strong>成为赞助者</strong></a> · <a href="SPONSORS.md">赞助者层级</a> · <a href="SPONSORING.md">赞助计划</a></sub>

</div>

---

## 指南 (The Guides)

本仓库仅包含原始代码。指南则解释一切。

<table>
<tr>
<td width="50%" align="center">
<a href="./the-shortform-guide.md">
<img src="./assets/images/shortform/00-header.png" width="420" alt="ECC 精简指南" /><br />
<b>精简指南 (The Shorthand Guide)</b>
</a>
<br /><sub>设置、基础、理念。<b>请先阅读此文。</b> (<a href="https://x.com/affaan/status/2012378465664745795">推文链接</a>)</sub>
</td>
<td width="50%" align="center">
<a href="./the-longform-guide.md">
<img src="./assets/images/longform/01-header.png" width="420" alt="ECC 详细指南" /><br />
<b>详细指南 (The Longform Guide)</b>
</a>
<br /><sub>令牌优化、内存持久化、评估、并行化。(<a href="https://x.com/affaan/status/2014040193557471352">推文链接</a>)</sub>
</td>
</tr>
</table>

<div align="center">
<a href="./the-security-guide.md">
<img src="./assets/images/security/security-guide-header.png" width="420" alt="全能 Agent 安全精简指南" /><br />
<b>安全指南 (The Security Guide)</b>
</a>
<br /><sub>攻击向量、沙箱、清理、CVE、AgentShield。(<a href="https://x.com/affaan/status/2033263813387223421">推文链接</a>)</sub>
</div>

| 主题 | 你将学到什么 |
|-------|-------------------|
| 令牌优化 (Token Optimization) | 模型选择、系统提示精简、后台进程 |
| 内存持久化 (Memory Persistence) | 跨会话自动保存/加载上下文的钩子 |
| 持续学习 (Continuous Learning) | 从会话中自动提取模式并生成可复用的技能 |
| 验证循环 (Verification Loops) | 检查点与持续评估、评分器类型、pass@k 指标 |
| 并行化 (Parallelization) | Git 工作树、串联方法、何时扩展实例 |
| 子 Agent 编排 (Subagent Orchestration) | 上下文问题、迭代检索模式 |

---

## 更新内容 (What's New)

### v2.0.0 — Agent 工具链操作系统 (Agent Harness Operating System)（2026 年 6 月）

2.0 系列的稳定毕业：261 个技能、控制面板基础层（会话适配器 + MCP 清单）、工作树生命周期服务、`orch-*` 编排器家族，以及 [ECC Discord 社区](https://discord.gg/36yGMHGFbR)的推出。完整说明：[docs/releases/2.0.0/release-notes.md](docs/releases/2.0.0/release-notes.md)。

### v2.0.0-rc.1 — 界面刷新、操作员工作流与 ECC 2.0 Alpha（2026 年 4 月）

- **仪表盘 GUI** — 基于 Tkinter 的全新桌面应用程序（`ecc_dashboard.py` 或 `npm run dashboard`），支持深色/浅色主题切换、字体自定义，以及页眉和任务栏中的项目徽标。
- **公共界面与实时仓库同步** — 元数据、目录计数、插件清单和面向安装的文档现已与实际开源表面匹配：66 个 agents、268 个 skills 和 84 个遗留命令垫片。
- **操作员与外出工作流扩展** — `brand-voice`、`social-graph-ranker`、`connections-optimizer`、`customer-billing-ops`、`ecc-tools-cost-audit`、`google-workspace-ops`、`project-flow-ops` 和 `workspace-surface-audit` 完善了操作员通道。
- **媒体与发布工具** — `manim-video`、`remotion-video-creation` 以及升级的社交发布界面，使技术讲解和发布内容成为同一系统的一部分。
- **框架与产品表面增长** — `nestjs-patterns`、更丰富的 Codex/OpenCode 安装界面，以及扩展的跨工具链打包，使本仓库不仅限于 Claude Code 使用。
- **Itô 预测市场技能包** — `ito-market-intelligence`、`ito-basket-compare`、`ito-trade-planner`、`ito-data-atlas-agent`、`prediction-market-oracle-research` 和 `prediction-market-risk-review` 增加了公开的非顾问性市场/篮子工作流，同时将实时的 Itô API 访问权限与 ECC Tools 计费分开并加以限制。
- **优化技能包** — `parallel-execution-optimizer`、`benchmark-optimization-loop`、`data-throughput-accelerator`、`latency-critical-systems` 和 `recursive-decision-ledger` 将重复的速度/递归提示转化为有边界的基准测试、吞吐量和决策账本工作流。
- **ECC 2.0 alpha 已入库** — `ecc2/` 中的 Rust 控制平面原型现已可在本地构建，并暴露 `dashboard`、`start`、`sessions`、`status`、`stop`、`resume` 和 `daemon` 命令。它作为 alpha 版本可用，但尚未正式发布。
- **操作员状态快照** — `ecc status --markdown --write status.md` 将本地状态存储转化为便携式交接文档，涵盖就绪状态、活跃会话、技能运行健康度、安装健康度、待处理治理事件以及来自 Linear/GitHub/交接的工作项。使用 `ecc work-items upsert ...` 手动录入，使用 `ecc work-items sync-github --repo owner/repo` 同步 PR/问题队列状态，使用 `ecc status --exit-code` 在就绪状态需要关注时使自动化流程失败。
- **生态系统加固** — AgentShield、ECC Tools 成本控制、计费门户工作和网站更新持续围绕核心插件发布，而非分散到独立的孤岛中。

### v1.9.0 — 选择性安装与语言扩展（2026 年 3 月）

- **选择性安装架构** — 基于清单的安装管线，使用 `install-plan.js` 和 `install-apply.js` 进行目标组件安装。状态存储跟踪已安装内容并支持增量更新。
- **6 个新 Agent** — `typescript-reviewer`、`pytorch-build-resolver`、`java-build-resolver`、`java-reviewer`、`kotlin-reviewer`、`kotlin-build-resolver` 将语言覆盖扩展到 10 种编程语言。
- **新技能** — 面向深度学习工作流的 `pytorch-patterns`、面向 API 参考研究的 `documentation-lookup`、适用于现代 JS 工具链的 `bun-runtime` 和 `nextjs-turbopack`，此外还有 8 个运营领域技能和 `mcp-server-patterns`。
- **会话与状态基础设施** — 带有查询 CLI 的 SQLite 状态存储、用于结构化记录会话的适配器、用于自我改进技能的基础技能演化。
- **编排重构** — 工具链审计评分变得确定化、编排状态和启动器兼容性得到加固，观察者循环防止采用 5 层防护。
- **观察者可靠性** — 通过限流和尾部采样修复内存爆炸问题、沙箱访问修复、懒加载逻辑和重入防护。
- **12 种语言生态** — 新增 Java、PHP、Perl、Kotlin/Android/KMP、C++ 和 Rust 规则，加入已有的 TypeScript、Python、Go 和通用规则。
- **社区贡献** — 韩语和中文翻译、biome 钩子优化、视频处理技能、运营技能、PowerShell 安装程序、Antigravity IDE 支持。
- **CI 加固** — 修复 19 个测试失败、目录计数强制执行、安装清单验证以及完整测试套件通过。

### v1.8.0 — 工具链性能系统 (Harness Performance System)（2026 年 3 月）

- **工具链优先发布** — ECC 现在明确被定义为一个 Agent 工具链性能系统，而不仅仅是一个配置包。
- **钩子可靠性重构** — SessionStart 根回退、Stop 阶段会话摘要，以及基于脚本的钩子替代了脆弱的内联单行命令。
- **钩子运行时控制** — `ECC_HOOK_PROFILE=minimal|standard|strict` 和 `ECC_DISABLED_HOOKS=...` 用于在不编辑钩子文件的情况下进行运行时门控。
- **新工具链命令** — `/harness-audit`、`/loop-start`、`/loop-status`、`/quality-gate`、`/model-route`。
- **NanoClaw v2** — 模型路由、技能热加载、会话分支/搜索/导出/压缩/指标。
- **跨工具链对等性** — 在 Claude Code、Cursor、OpenCode 和 Codex app/CLI 之间统一了行为。
- **997 个内部测试通过** — 在钩子/运行时重构和兼容性更新后，完整套件通过。

### v1.7.0 — 跨平台扩展与演示构建器（2026 年 2 月）

- **Codex app + CLI 支持** — 基于 `AGENTS.md` 的直接 Codex 支持、安装程序定位和 Codex 文档
- **`frontend-slides` 技能** — 零依赖的 HTML 演示文稿构建器，含 PPTX 转换指导和严格的视口适配规则
- **5 个新的通用商业/内容技能** — `article-writing`、`content-engine`、`market-research`、`investor-materials`、`investor-outreach`
- **更广泛的工具覆盖** — Cursor、Codex 和 OpenCode 支持得到加强，使同一仓库能够干净地跨越所有主流工具链
- **992 个内部测试** — 插件、钩子、技能和打包的扩展验证和回归覆盖

### v1.6.0 — Codex CLI、AgentShield 与市场（2026 年 2 月）

- **Codex CLI 支持** — 新的 `/codex-setup` 命令生成 `codex.md` 以实现与 OpenAI Codex CLI 的兼容
- **7 个新技能** — `search-first`、`swift-actor-persistence`、`swift-protocol-di-testing`、`regex-vs-llm-structured-text`、`content-hash-cache-pattern`、`cost-aware-llm-pipeline`、`skill-stocktake`
- **AgentShield 集成** — `/security-scan` 技能直接从 Claude Code 运行 AgentShield；1282 个测试，102 条规则
- **GitHub 市场** — ECC Tools GitHub App 已上线 [github.com/marketplace/ecc-tools](https://github.com/marketplace/ecc-tools)，提供免费/专业/企业层级
- **合并了 30+ 社区 PR** — 来自 30 名贡献者，涵盖 6 种语言
- **978 个内部测试** — 跨 agents、skills、commands、hooks 和 rules 的扩展验证套件

### v1.4.1 — 错误修复（2026 年 2 月）

- **修复本能导入内容丢失问题** — 在 `/instinct-import` 过程中，`parse_instinct_file()` 会静默丢弃前置元数据之后的所有内容（Action、Evidence、Examples 章节）。（[#148](https://github.com/affaan-m/ECC/issues/148)，[#161](https://github.com/affaan-m/ECC/pull/161)）

### v1.4.0 — 多语言规则、安装向导与 PM2（2026 年 2 月）

- **交互式安装向导** — 新的 `configure-ecc` 技能提供带合并/覆盖检测的引导式设置
- **PM2 与多 Agent 编排** — 6 个新命令（`/pm2`、`/multi-plan`、`/multi-execute`、`/multi-backend`、`/multi-frontend`、`/multi-workflow`），用于管理复杂的多服务工作流
- **多语言规则架构** — 规则从扁平文件重构为 `common/` + `typescript/` + `python/` + `golang/` 目录结构。仅安装你需要的语言
- **中文 (zh-CN) 翻译** — 所有 agents、commands、skills 和 rules 的完整翻译（80+ 个文件）
- **GitHub Sponsors 支持** — 通过 GitHub Sponsors 赞助项目
- **增强的 CONTRIBUTING.md** — 为每种贡献类型提供详细的 PR 模板

### v1.3.0 — OpenCode 插件支持（2026 年 2 月）

- **完整的 OpenCode 集成** — 12 个 agents、24 个 commands、16 个 skills，通过 OpenCode 的插件系统（20+ 事件类型）支持钩子
- **3 个原生自定义工具** — run-tests、check-coverage、security-audit
- **LLM 文档** — 面向完整 OpenCode 文档的 `llms.txt`

### v1.2.0 — 统一命令与技能（2026 年 2 月）

- **Python/Django 支持** — Django 模式、安全、TDD 和验证技能
- **Java Spring Boot 技能** — 面向 Spring Boot 的模式、安全、TDD 和验证
- **会话管理** — `/sessions` 命令用于会话历史
- **持续学习 v2** — 基于本能的（Instinct-based）学习，含置信度评分、导入/导出、演化

查看 [Releases](https://github.com/affaan-m/ECC/releases) 中的完整变更日志。

---

## 快速开始 (Quick Start)

在 2 分钟内开始使用：

### 仅选择一种安装路径

大多数 Claude Code 用户应只使用一种安装路径：

- **推荐默认：** 安装 Claude Code 插件，然后仅复制你实际需要的规则文件夹。
- **仅在以下情况使用手动安装程序：** 你需要更精细的控制、希望完全避免插件路径，或者你的 Claude Code 版本无法解析自托管市场条目。
- **不要叠加安装方法。** 最常见的问题配置是：先执行 `/plugin install`，然后再执行 `install.sh --profile full` 或 `npx ecc-install --profile full`。

如果你已经叠加了多次安装并且内容看起来重复了，请直接跳到[重置 / 卸载 ECC](#重置--卸载-ecc)。

### 低上下文 / 无钩子路径

如果你觉得钩子过于全局化，或者你只想要 ECC 的 rules、agents、commands 和核心工作流技能，请跳过插件并使用最小手动配置：

```bash
./install.sh --profile minimal --target claude
```

```powershell
.\install.ps1 --profile minimal --target claude
# 或
npx ecc-install --profile minimal --target claude
```

此配置有意排除了 `hooks-runtime`。

如果你想要正常的核心配置但需要关闭钩子，请使用：

```bash
./install.sh --profile core --without baseline:hooks --target claude
```

以后如果需要运行时强制功能，可稍后添加钩子：

```bash
./install.sh --target claude --modules hooks-runtime
```

### 先找到合适的组件

如果不确定要安装哪个 ECC 配置或组件，可以从任意项目向内置顾问咨询：

```bash
npx ecc consult "security reviews" --target claude
```

它会返回匹配的组件、相关配置以及预览/安装命令。在安装前，如果你想检查确切的文件计划，请使用预览命令。

对于生产环境的 ML/MLOps 工作流，请保持安装为选择性加入且限定组件范围：

```bash
npx ecc consult "mlops training model deployment" --target claude
npx ecc install --profile minimal --target claude --with capability:machine-learning
```

### 步骤 1：安装插件（推荐）

> 注意：插件很方便，但如果你的 Claude Code 版本无法解析自托管市场条目，下面的开源安装程序仍然是更可靠的路径。

```bash
# 添加市场
/plugin marketplace add https://github.com/affaan-m/ECC

# 安装插件
/plugin install ecc@ecc
```

### 命名 + 迁移说明

ECC 现在有三个公开标识符，它们不可互换：

- GitHub 源码仓库：`affaan-m/ECC`
- Claude 市场/插件标识符：`ecc@ecc`
- npm 包：`ecc-universal`

这是有意为之的。Anthropic 市场/插件安装按规范插件标识符 (canonical plugin identifier) 进行键控，因此 ECC 使用 `ecc@ecc` 以保持工具名称和斜杠命令命名空间足够短，以满足严格的 Desktop/API 验证器。较早的帖子可能仍显示之前的较长市场标识符；请仅将其视为遗留别名。另外，npm 包保留了 `ecc-universal` 的名称，因此 npm 安装和市场安装有意使用不同的名称。

### 步骤 2：仅在需要时安装规则

> 警告：**重要提示：** Claude Code 插件无法自动分发 `rules`。
>
> 如果你已通过 `/plugin install` 安装了 ECC，**之后不要运行 `./install.sh --profile full`、`.\install.ps1 --profile full` 或 `npx ecc-install --profile full`**。插件已加载了 ECC 的 skills、commands 和 hooks。在插件安装后运行完整安装程序会将这些相同的表面复制到你的用户目录中，可能导致重复的技能和重复的运行时行为。
>
> 对于插件安装，请手动将你想要的 `rules/` 目录复制到 `~/.claude/rules/ecc/`。从 `rules/common` 加上一个你实际使用的语言或框架包开始。除非你明确希望将所有规则上下文都加入 Claude，否则不要复制每个规则目录。
>
> 仅在你进行完全手动的 ECC 安装（而非插件路径）时使用完整安装程序。
>
> 如果你的本地 Claude 设置被清除或重置，这并不意味着你需要重新购买 ECC。首先运行 `node scripts/ecc.js list-installed`，然后运行 `node scripts/ecc.js doctor` 和 `node scripts/ecc.js repair`，然后再重新安装任何内容。这通常能在不重建设置的情况下恢复 ECC 管理的文件。如果是账户或市场访问 ECC Tools 的问题，请单独处理计费/账户恢复。

```bash
# 先克隆仓库
git clone https://github.com/affaan-m/ECC.git
cd ECC

# 安装依赖（选择你的包管理器）
npm install        # 或：pnpm install | yarn install | bun install

# 插件安装路径：仅将 ECC 规则复制到 ECC 拥有的命名空间
mkdir -p ~/.claude/rules/ecc
cp -R rules/common ~/.claude/rules/ecc/
cp -R rules/typescript ~/.claude/rules/ecc/

# 完全手动 ECC 安装路径（使用此路径替代 /plugin install）
# ./install.sh --profile full
```

```powershell
# Windows PowerShell

# 插件安装路径：仅将 ECC 规则复制到 ECC 拥有的命名空间
New-Item -ItemType Directory -Force -Path "$HOME/.claude/rules/ecc" | Out-Null
Copy-Item -Recurse rules/common "$HOME/.claude/rules/ecc/"
Copy-Item -Recurse rules/typescript "$HOME/.claude/rules/ecc/"

# 完全手动 ECC 安装路径（使用此路径替代 /plugin install）
# .\install.ps1 --profile full
# npx ecc-install --profile full
```

有关手动安装说明，请参见 `rules/` 文件夹中的 README。手动复制规则时，请复制整个语言目录（例如 `rules/common` 或 `rules/golang`），而不是其中的文件，这样相对引用才能正常工作且文件名不会冲突。

### 完全手动安装（备用方案）

仅在你有意跳过插件路径时使用：

```bash
./install.sh --profile full
```

```powershell
.\install.ps1 --profile full
# 或
npx ecc-install --profile full
```

如果你选择此路径，请到此为止。不要再运行 `/plugin install`。

### 重置 / 卸载 ECC

如果 ECC 感觉重复、侵入或损坏，不要继续在其之上重复安装。

- **插件路径：** 从 Claude Code 中移除插件，然后删除你在 `~/.claude/rules/ecc/` 下手动复制的特定规则文件夹。
- **手动安装程序 / CLI 路径：** 从仓库根目录，先预览移除内容：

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

ECC 仅会移除其安装状态中记录的文件。它不会删除它未安装的不相关文件。

如果你叠加了安装方法，请按以下顺序清理：

1. 移除 Claude Code 插件安装。
2. 从仓库根目录运行 ECC 卸载命令，以移除安装状态管理的文件。
3. 删除你手动复制且不再需要的任何额外规则文件夹。
4. 使用单一路径重新安装一次。

### 步骤 3：开始使用

```bash
# 技能是主要的工作流界面。
# 在 ECC 从 commands/ 迁移期间，现有的斜杠风格命令名称仍然有效。

# 插件安装使用规范的命名空间形式
/ecc:plan "Add user authentication"

# 手动安装保留较短的斜杠形式：
# /plan "Add user authentication"

# 检查可用命令
/plugin list ecc@ecc
```

**就这样！** 你现在可以使用 67 个 agents、271 个 skills 和 92 个遗留命令垫片了。

### 仪表盘 GUI

启动桌面仪表盘以可视化方式浏览 ECC 组件：

```bash
npm run dashboard
# 或
python3 ./ecc_dashboard.py
```

**功能特性：**
- 标签页界面：Agents、Skills、Commands、Rules、Settings
- 深色/浅色主题切换
- 字体自定义（字体系列和大小）
- 页眉和任务栏中的项目徽标
- 跨所有组件的搜索和筛选

### 多模型命令需要额外设置

> 警告：`multi-*` 命令**不**包含在上述基础插件/规则安装中。
>
> 要使用 `/multi-plan`、`/multi-execute`、`/multi-backend`、`/multi-frontend` 和 `/multi-workflow`，你还必须安装 `ccg-workflow` 运行时。
>
> 使用 `npx ccg-workflow` 进行初始化。
>
> 该运行时提供了这些命令期望的外部依赖，包括：
> - `~/.claude/bin/codeagent-wrapper`
> - `~/.claude/.ccg/prompts/*`
>
> 如果没有 `ccg-workflow`，这些 `multi-*` 命令将无法正常运行。

---

## 跨平台支持

本插件现已完全支持 **Windows、macOS 和 Linux**，并与主流 IDE（Cursor、Zed、OpenCode、Antigravity）和 CLI 工具链紧密集成。所有钩子和脚本均已使用 Node.js 重写以获得最大兼容性。

### 包管理器检测

插件会自动检测你偏好的包管理器（npm、pnpm、yarn 或 bun），优先级如下：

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

或者在 Claude Code 中使用 `/setup-pm` 命令。

### 钩子运行时控制

使用运行时标志调整严格度或临时禁用特定钩子：

```bash
# 钩子严格度配置（默认：standard）
export ECC_HOOK_PROFILE=standard

# 逗号分隔的钩子 ID 列表以禁用
export ECC_DISABLED_HOOKS="pre:bash:tmux-reminder,post:edit:typecheck"

# 限制 SessionStart 额外上下文（默认：8000 字符）
export ECC_SESSION_START_MAX_CHARS=4000

# 完全禁用 SessionStart 额外上下文（用于低上下文/本地模型设置）
export ECC_SESSION_START_CONTEXT=off

# 会话临时文件保留天数（默认：30）。
# 设置为 0、off、false、disabled、never 或 none 以保留所有会话（禁用修剪）。
export ECC_SESSION_RETENTION_DAYS=14

# 保留上下文/范围/循环警告，但抑制 API 费率成本估算
export ECC_CONTEXT_MONITOR_COST_WARNINGS=off
```

Windows PowerShell：

```powershell
[Environment]::SetEnvironmentVariable('ECC_CONTEXT_MONITOR_COST_WARNINGS', 'off', 'User')
[Environment]::SetEnvironmentVariable('ECC_SESSION_RETENTION_DAYS', '14', 'User')
```

### Agent 数据目录（多工具链隔离）

内存持久化钩子（会话摘要、已学技能、会话别名、指标）将数据存储在单一的 agent 数据根目录下。默认情况下该根目录为 `~/.claude`。当你在同一台机器上同时使用 Claude Code 和 Cursor 中的 ECC 时，请为 Cursor 设置一个单独的根目录，以免两个环境互相覆盖各自的会话文件：

```bash
# Cursor 独有的边界（Claude Code 保留默认的 ~/.claude）
export ECC_AGENT_DATA_HOME="$HOME/.cursor/ecc"
```

在该根目录下解析的路径包括：

- `$ECC_AGENT_DATA_HOME/session-data/` — 会话摘要
- `$ECC_AGENT_DATA_HOME/skills/learned/` — 从评估会话中学到的技能
- `$ECC_AGENT_DATA_HOME/session-aliases.json` — 会话别名
- `$ECC_AGENT_DATA_HOME/metrics/` — 成本和活动指标

参见 [affaan-m/ECC#2065](https://github.com/affaan-m/ECC/issues/2065)。

---

## 内部结构 (What's Inside)

本仓库是一个 **Claude Code 插件** — 你可以直接安装或手动复制组件。

```
ECC/
|-- .claude-plugin/   # 插件和市场清单
|   |-- plugin.json         # 插件元数据和组件路径
|   |-- marketplace.json    # 市场目录，用于 /plugin marketplace add
|
|-- agents/           # 67 个用于委派的专门子 Agent
|   |-- planner.md           # 功能实现规划
|   |-- architect.md         # 系统设计决策
|   |-- tdd-guide.md         # 测试驱动开发
|   |-- code-reviewer.md     # 质量和安全审查
|   |-- security-reviewer.md # 漏洞分析
|   |-- build-error-resolver.md
|   |-- e2e-runner.md        # Playwright E2E 测试
|   |-- refactor-cleaner.md  # 死代码清理
|   |-- doc-updater.md       # 文档同步
|   |-- docs-lookup.md       # 文档/API 查找
|   |-- chief-of-staff.md    # 沟通分类和草稿
|   |-- loop-operator.md     # 自主循环执行
|   |-- harness-optimizer.md # 工具链配置调优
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
|   |-- mle-reviewer.md      # 生产 ML 管线、评估、服务和监控审查
|
|-- skills/           # 工作流定义和领域知识
|   |-- coding-standards/           # 语言最佳实践
|   |-- clickhouse-io/              # ClickHouse 分析、查询、数据工程
|   |-- backend-patterns/           # API、数据库、缓存模式
|   |-- frontend-patterns/          # React、Next.js 模式
|   |-- frontend-slides/            # HTML 幻灯片和 PPTX 转网页演示工作流（新）
|   |-- article-writing/            # 以指定语气进行长篇写作，避免通用 AI 腔调（新）
|   |-- content-engine/             # 多平台社交内容和再利用工作流（新）
|   |-- market-research/            # 带来源引用的市场、竞争对手和投资者研究（新）
|   |-- investor-materials/         # 融资演讲稿、一页纸、备忘录和财务模型（新）
|   |-- investor-outreach/          # 个性化融资推广和跟进（新）
|   |-- continuous-learning/        # 遗留 v1 Stop 钩子模式提取
|   |-- continuous-learning-v2/     # 基于本能的（Instinct-based）学习，含置信度评分
|   |-- iterative-retrieval/        # 子 Agent 的渐进式上下文优化
|   |-- strategic-compact/          # 手动压缩建议（详细指南）
|   |-- tdd-workflow/               # TDD 方法论
|   |-- security-review/            # 安全清单
|   |-- eval-harness/               # 验证循环评估（详细指南）
|   |-- verification-loop/          # 持续验证（详细指南）
|   |-- videodb/                   # 视频和音频：摄取、搜索、编辑、生成、流式传输（新）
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
|   |-- security-scan/              # AgentShield 安全审计器集成（新）
|   |-- java-coding-standards/     # Java 编码标准（新）
|   |-- jpa-patterns/              # JPA/Hibernate 模式（新）
|   |-- postgres-patterns/         # PostgreSQL 优化模式（新）
|   |-- nutrient-document-processing/ # 使用 Nutrient API 进行文档处理（新）
|   |-- docs/examples/project-guidelines-template.md  # 项目特定技能模板
|   |-- database-migrations/         # 迁移模式（Prisma、Drizzle、Django、Go）（新）
|   |-- api-design/                  # REST API 设计、分页、错误响应（新）
|   |-- deployment-patterns/         # CI/CD、Docker、健康检查、回滚（新）
|   |-- docker-patterns/            # Docker Compose、网络、卷、容器安全（新）
|   |-- e2e-testing/                 # Playwright E2E 模式和 Page Object Model（新）
|   |-- content-hash-cache-pattern/  # 用于文件处理的 SHA-256 内容哈希缓存（新）
|   |-- cost-aware-llm-pipeline/     # LLM 成本优化、模型路由、预算跟踪（新）
|   |-- regex-vs-llm-structured-text/ # 决策框架：用于文本解析的正则表达式 vs LLM（新）
|   |-- swift-actor-persistence/     # 使用 Actor 的线程安全 Swift 数据持久化（新）
|   |-- swift-protocol-di-testing/   # 基于协议依赖注入实现可测试 Swift 代码（新）
|   |-- search-first/               # 先研究再编码的工作流（新）
|   |-- skill-stocktake/            # 审计技能和命令的质量（新）
|   |-- liquid-glass-design/         # iOS 26 Liquid Glass 设计系统（新）
|   |-- foundation-models-on-device/ # 使用 FoundationModels 的 Apple 设备端 LLM（新）
|   |-- swift-concurrency-6-2/       # Swift 6.2 平易近人的并发模型（新）
|   |-- mle-workflow/               # 生产 ML 数据契约、评估、部署、监控（新）
|   |-- perl-patterns/             # 现代 Perl 5.36+ 惯用法和最佳实践（新）
|   |-- perl-security/             # Perl 安全模式、污点模式、安全 I/O（新）
|   |-- perl-testing/              # 使用 Test2::V0、prove、Devel::Cover 的 Perl TDD（新）
|   |-- autonomous-loops/           # 自主循环模式：顺序管线、PR 循环、DAG 编排（新）
|   |-- plankton-code-quality/      # 使用 Plankton 钩子的写入时代码质量强制（新）
|   |-- codehealth-mcp/             # 可选的 CodeScene Code Health MCP 技能（选择加入，默认不启用）（新）
|
|-- commands/         # 维护中的斜杠命令兼容性；优先使用 skills/
|   |-- plan.md             # /plan - 实现规划
|   |-- code-review.md      # /code-review - 质量审查
|   |-- build-fix.md        # /build-fix - 修复构建错误
|   |-- refactor-clean.md   # /refactor-clean - 死代码移除
|   |-- quality-gate.md     # /quality-gate - 验证门禁
|   |-- learn.md            # /learn - 在会话中提取模式（详细指南）
|   |-- learn-eval.md       # /learn-eval - 提取、评估和保存模式（新）
|   |-- checkpoint.md       # /checkpoint - 保存验证状态（详细指南）
|   |-- setup-pm.md         # /setup-pm - 配置包管理器
|   |-- go-review.md        # /go-review - Go 代码审查（新）
|   |-- go-test.md          # /go-test - Go TDD 工作流（新）
|   |-- go-build.md         # /go-build - 修复 Go 构建错误（新）
|   |-- skill-create.md     # /skill-create - 从 git 历史生成技能（新）
|   |-- instinct-status.md  # /instinct-status - 查看已学本能（新）
|   |-- instinct-import.md  # /instinct-import - 导入本能（新）
|   |-- instinct-export.md  # /instinct-export - 导出本能（新）
|   |-- evolve.md           # /evolve - 将本能聚类为技能
|   |-- prune.md            # /prune - 删除已过期待处理的本能（新）
|   |-- pm2.md              # /pm2 - PM2 服务生命周期管理（新）
|   |-- multi-plan.md       # /multi-plan - 多 Agent 任务分解（新）
|   |-- multi-execute.md    # /multi-execute - 编排的多 Agent 工作流（新）
|   |-- multi-backend.md    # /multi-backend - 后端多服务编排（新）
|   |-- multi-frontend.md   # /multi-frontend - 前端多服务编排（新）
|   |-- multi-workflow.md   # /multi-workflow - 通用多服务工作流（新）
|   |-- sessions.md         # /sessions - 会话历史管理
|   |-- test-coverage.md    # /test-coverage - 测试覆盖率分析
|   |-- update-docs.md      # /update-docs - 更新文档
|   |-- update-codemaps.md  # /update-codemaps - 更新代码映射
|   |-- python-review.md    # /python-review - Python 代码审查（新）
|-- legacy-command-shims/   # 可选的已退役垫片存档，例如 /tdd 和 /eval
|   |-- tdd.md              # /tdd - 建议使用 tdd-workflow 技能
|   |-- e2e.md              # /e2e - 建议使用 e2e-testing 技能
|   |-- eval.md             # /eval - 建议使用 eval-harness 技能
|   |-- verify.md           # /verify - 建议使用 verification-loop 技能
|   |-- orchestrate.md      # /orchestrate - 建议使用 dmux-workflows 或 multi-workflow
|
|-- rules/            # 始终遵循的指南（复制到 ~/.claude/rules/ecc/）
|   |-- README.md            # 结构概述和安装指南
|   |-- common/              # 语言无关的原则
|   |   |-- coding-style.md    # 不可变性、文件组织
|   |   |-- git-workflow.md    # 提交格式、PR 流程
|   |   |-- testing.md         # TDD、80% 覆盖率要求
|   |   |-- performance.md     # 模型选择、上下文管理
|   |   |-- patterns.md        # 设计模式、骨架项目
|   |   |-- hooks.md           # 钩子架构、TodoWrite
|   |   |-- agents.md          # 何时委派给子 Agent
|   |   |-- security.md        # 强制性安全检查
|   |-- typescript/          # TypeScript/JavaScript 专用
|   |-- python/              # Python 专用
|   |-- golang/              # Go 专用
|   |-- swift/               # Swift 专用
|   |-- php/                 # PHP 专用（新）
|   |-- arkts/               # HarmonyOS / ArkTS 专用
|
|-- hooks/            # 基于触发器的自动化
|   |-- README.md                 # 钩子文档、配方和自定义指南
|   |-- hooks.json                # 所有钩子配置（PreToolUse、PostToolUse、Stop 等）
|   |-- memory-persistence/       # 会话生命周期钩子（详细指南）
|   |-- strategic-compact/        # 压缩建议（详细指南）
|
|-- scripts/          # 跨平台 Node.js 脚本（新）
|   |-- lib/                     # 共享工具
|   |   |-- utils.js             # 跨平台文件/路径/系统工具
|   |   |-- package-manager.js   # 包管理器检测和选择
|   |-- hooks/                   # 钩子实现
|   |   |-- session-start.js     # 会话开始时加载上下文
|   |   |-- session-end.js       # 会话结束时保存状态
|   |   |-- pre-compact.js       # 压缩前状态保存
|   |   |-- suggest-compact.js   # 战略性压缩建议
|   |   |-- evaluate-session.js  # 从会话中提取模式
|   |-- setup-package-manager.js # 交互式 PM 设置
|
|-- tests/            # 测试套件（新）
|   |-- lib/                     # 库测试
|   |-- hooks/                   # 钩子测试
|   |-- run-all.js               # 运行所有测试
|
|-- contexts/         # 动态系统提示注入上下文（详细指南）
|   |-- dev.md              # 开发模式上下文
|   |-- review.md           # 代码审查模式上下文
|   |-- research.md         # 研究/探索模式上下文
|
|-- examples/         # 示例配置和会话
|   |-- CLAUDE.md             # 项目级配置示例
|   |-- user-CLAUDE.md        # 用户级配置示例
|   |-- saas-nextjs-CLAUDE.md   # 真实世界 SaaS（Next.js + Supabase + Stripe）
|   |-- go-microservice-CLAUDE.md # 真实世界 Go 微服务（gRPC + PostgreSQL）
|   |-- django-api-CLAUDE.md      # 真实世界 Django REST API（DRF + Celery）
|   |-- laravel-api-CLAUDE.md     # 真实世界 Laravel API（PostgreSQL + Redis）（新）
|   |-- rust-api-CLAUDE.md        # 真实世界 Rust API（Axum + SQLx + PostgreSQL）（新）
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
|-- marketplace.json  # 自托管市场配置（用于 /plugin marketplace add）
```

---

## 生态工具 (Ecosystem Tools)

### 技能创建器 (Skill Creator)

两种从仓库生成 Claude Code 技能的方式：

#### 选项 A：本地分析（内置）

使用 `/skill-create` 命令进行本地分析，无需外部服务：

```bash
/skill-create                    # 分析当前仓库
/skill-create --instincts        # 同时为 continuous-learning-v2 生成本能
```

这会在本地分析你的 git 历史并生成 SKILL.md 文件。

#### 选项 B：GitHub App（高级）

高级功能（10k+ 提交、自动 PR、团队共享）：

[安装 ECC Tools GitHub App](https://github.com/apps/ecc-tools) | [ecc.tools](https://ecc.tools)

```bash
# 在任何 issue 中评论：
/ecc-tools analyze

# 或者从托管应用对仓库运行
```

两个选项均会创建：
- **SKILL.md 文件** — 面向当前工具链的即用技能
- **本能集合 (Instinct collections)** — 用于 continuous-learning-v2
- **模式提取** — 从你的提交历史中学习

### AgentShield — 安全审计器

> 在 Claude Code Hackathon（Cerebral Valley x Anthropic，2026 年 2 月）构建。1282 个测试，98% 覆盖率，102 条静态分析规则。

扫描你的 Claude Code 配置以发现漏洞、配置错误和注入风险。

```bash
# 快速扫描（无需安装）
npx ecc-agentshield scan

# 自动修复安全的问题
npx ecc-agentshield scan --fix

# 使用三个 Opus 4.6 Agent 进行深度分析
npx ecc-agentshield scan --opus --stream

# 从头开始生成安全配置
npx ecc-agentshield init
```

**扫描范围：** CLAUDE.md、settings.json、MCP 配置、钩子、Agent 定义和技能，涵盖 5 个类别 — 密钥检测（14 种模式）、权限审计、钩子注入分析、MCP 服务器风险分析和 Agent 配置审查。

**`--opus` 标志** 在红队/蓝队/审计员管线中运行三个 Claude Opus 4.6 Agent。攻击者寻找利用链，防御者评估保护措施，审计员将两者综合为优先级风险评估。这是对抗性推理，而不仅仅是模式匹配。

**输出格式：** 终端（A-F 颜色分级）、JSON（CI 管线）、Markdown、HTML。关键发现时退出码为 2，适用于构建门禁。

在 Claude Code 中使用 `/security-scan` 运行它，或通过 [GitHub Action](https://github.com/affaan-m/agentshield) 添加到 CI。

[GitHub](https://github.com/affaan-m/agentshield) | [npm](https://www.npmjs.com/package/ecc-agentshield)

### 持续学习 v2 (Continuous Learning v2)

基于本能的学习系统会自动学习你的模式：

```bash
/instinct-status        # 显示已学本能及其置信度
/instinct-import <file> # 从他人处导入本能
/instinct-export        # 导出你的本能以供分享
/evolve                 # 将相关的本能聚类为技能
```

参见 `skills/continuous-learning-v2/` 获取完整文档。
仅在你明确需要遗留的 v1 Stop 钩子学习技能流程时保留 `continuous-learning/`。

---

## 要求 (Requirements)

### Claude Code CLI 版本

**最低版本：v2.1.0 或更高**

此插件需要 Claude Code CLI v2.1.0+，因为插件系统处理钩子的方式发生了变化。

检查你的版本：
```bash
claude --version
```

### 重要：钩子自动加载行为

> 警告：**对于贡献者：** 不要向 `.claude-plugin/plugin.json` 添加 `"hooks"` 字段。这由一个回归测试强制执行。

Claude Code v2.1+ 按照约定**自动加载**任何已安装插件中的 `hooks/hooks.json`。在 `plugin.json` 中显式声明它会导致重复检测错误：

```
Duplicate hooks file detected: ./hooks/hooks.json resolves to already-loaded file
```

**历史背景：** 这在本仓库中导致了多次修复/回滚循环（[#29](https://github.com/affaan-m/ECC/issues/29)，[#52](https://github.com/affaan-m/ECC/issues/52)，[#103](https://github.com/affaan-m/ECC/issues/103)）。该行为在不同 Claude Code 版本之间发生了变化，导致了混乱。我们现在有了一个回归测试来防止此问题被重新引入。

---

## 安装 (Installation)

### 选项 1：作为插件安装（推荐）

使用本仓库的最简单方式 — 作为 Claude Code 插件安装：

```bash
# 将此仓库添加为市场
/plugin marketplace add https://github.com/affaan-m/ECC

# 安装插件
/plugin install ecc@ecc
```

或直接添加到你的 `~/.claude/settings.json`：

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

这将使你可以立即访问所有命令、agent、技能和钩子。

> **注意：** Claude Code 插件系统不支持通过插件分发 `rules`（[上游限制](https://code.claude.com/docs/en/plugins-reference)）。你需要手动安装规则：
>
> ```bash
> # 先克隆仓库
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

如果你希望对安装内容有更精细的控制：

```bash
# 克隆仓库
git clone https://github.com/affaan-m/ECC.git
cd ECC

# 将 Agent 复制到你的 Claude 配置
cp agents/*.md ~/.claude/agents/

# 复制规则目录（通用 + 语言专用）
mkdir -p ~/.claude/rules/ecc
cp -r rules/common ~/.claude/rules/ecc/
cp -r rules/typescript ~/.claude/rules/ecc/   # 选择你的技术栈
cp -r rules/python ~/.claude/rules/ecc/
cp -r rules/golang ~/.claude/rules/ecc/
cp -r rules/php ~/.claude/rules/ecc/
cp -r rules/arkts ~/.claude/rules/ecc/

# 先复制技能（主要工作流界面）
# 推荐（新用户）：仅核心/通用技能
mkdir -p ~/.claude/skills
cp -r .agents/skills/* ~/.claude/skills/
cp -r skills/search-first ~/.claude/skills/
# Claude Code 仅从 ~/.claude/skills 的直接子目录加载技能。
# 不要将手动安装的内容嵌套在 ~/.claude/skills/ecc/ 下。

# 可选：仅在需要时添加小众/框架特定技能
# for s in django-patterns django-tdd laravel-patterns springboot-patterns quarkus-patterns; do
# cp -r skills/$s ~/.claude/skills/
# done

# 可选：在迁移期间保持维护中的斜杠命令兼容性
mkdir -p ~/.claude/commands
cp commands/*.md ~/.claude/commands/

# 已退役的垫片位于 legacy-command-shims/commands/。
# 仅在你仍然需要旧名称（如 /tdd）时从那里复制单个文件。
```

#### 安装钩子

不要将原始仓库的 `hooks/hooks.json` 复制到 `~/.claude/settings.json` 或 `~/.claude/hooks/hooks.json`。该文件是面向插件/仓库的，旨在通过 ECC 安装程序安装或作为插件加载，因此直接复制不是受支持的手动安装路径。

使用安装程序仅安装 Claude 钩子运行时，以便命令路径被正确重写：

```bash
# macOS / Linux
bash ./install.sh --target claude --modules hooks-runtime
```

```powershell
# Windows PowerShell
pwsh -File .\install.ps1 --target claude --modules hooks-runtime
```

这会将解析后的钩子写入 `~/.claude/hooks/hooks.json`，并保持任何现有的 `~/.claude/settings.json` 不变。

如果你通过 `/plugin install` 安装了 ECC，不要将这些钩子复制到 `settings.json` 中。Claude Code v2.1+ 已自动加载插件 `hooks/hooks.json`，将其重复放置在 `settings.json` 中会导致重复执行和跨平台钩子冲突。

Windows 注意：Claude 配置目录是 `%USERPROFILE%\\.claude`，而不是 `~/claude`。

#### 配置 MCP

Claude 插件安装有意不自动启用 ECC 捆绑的 MCP 服务器定义。这样可以避免在严格的第三方网关上产生过长的插件 MCP 工具名称，同时保持手动 MCP 设置可用。

使用 Claude Code 的 `/mcp` 命令或 CLI 管理的 MCP 设置进行实时的 Claude Code 服务器变更。使用 `/mcp` 在 Claude Code 运行时中禁用；Claude Code 将这些选择持久化到 `~/.claude.json` 中。

对于仓库本地的 MCP 访问，将所需的 MCP 服务器定义从 `mcp-configs/mcp-servers.json` 复制到项目作用域的 `.mcp.json` 中。

ECC 只附带一个默认连接器（`chrome-devtools`）；其他所有内容都是包装 CLI/REST API 的技能或选择加入的目录条目。相关规则以及 2026 年 6 月审计中退役之前六个默认配置的详细信息位于 [docs/MCP-CONNECTOR-POLICY.md](docs/MCP-CONNECTOR-POLICY.md)。

如果你已经在运行自己的 ECC 捆绑 MCP 副本，请设置：

```bash
export ECC_DISABLED_MCPS="chrome-devtools"
```

ECC 管理的安装和 Codex 同步流程将跳过或移除这些捆绑的服务器，而不是重新添加重复项。`ECC_DISABLED_MCPS` 是 ECC 安装/同步过滤器，不是实时的 Claude Code 开关。

**重要：** 将 `YOUR_*_HERE` 占位符替换为你的实际 API 密钥。

---

## 核心概念 (Key Concepts)

### Agent (子 Agent)

子 Agent 处理范围有限的委派任务。示例：

```markdown
---
name: code-reviewer
description: 审查代码的质量、安全性和可维护性
tools: ["Read", "Grep", "Glob", "Bash"]
model: opus
---

你是一名资深代码审查员...
```

### 技能 (Skills)

技能是主要的工作流界面。它们可以直接调用、自动建议并由 Agent 复用。ECC 在迁移期间仍然提供维护中的 `commands/`，而已退役的短名称垫片仅作为显式选择加入存在于 `legacy-command-shims/` 下。新的工作流开发应优先放在 `skills/` 中。

```markdown
# TDD 工作流

1. 先定义接口
2. 编写会失败的测试（RED）
3. 实现最简代码（GREEN）
4. 重构（IMPROVE）
5. 验证 80%+ 覆盖率
```

### 钩子 (Hooks)

钩子在工具事件上触发。示例 — 提醒 console.log：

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

规则是始终遵循的指南，组织为 `common/`（语言无关）+ 语言特定目录：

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

参见 [`rules/README.md`](rules/README.md) 了解安装和结构详情。

---

## 我应该使用哪个 Agent？

不确定从哪里开始？使用此快速参考。技能是规范的工作流界面；维护中的斜杠条目在命令优先的工作流中仍然可用。

| 我想要... | 使用此界面 | 使用的 Agent |
|--------------|-----------------|------------|
| 规划新功能 | `/ecc:plan "Add auth"` | planner |
| 设计系统架构 | `/ecc:plan` + architect agent | architect |
| 用测试优先的方式编写代码 | `tdd-workflow` skill | tdd-guide |
| 审查我刚写的代码 | `/code-review` | code-reviewer |
| 修复失败的构建 | `/build-fix` | build-error-resolver |
| 运行端到端测试 | `e2e-testing` skill | e2e-runner |
| 查找安全漏洞 | `/security-scan` | security-reviewer |
| 移除死代码 | `/refactor-clean` | refactor-cleaner |
| 更新文档 | `/update-docs` | doc-updater |
| 审查 Go 代码 | `/go-review` | go-reviewer |
| 审查 Python 代码 | `/python-review` | python-reviewer |
| 审查 F# 代码 | *(直接调用 `fsharp-reviewer`)* | fsharp-reviewer |
| 审查 TypeScript/JavaScript 代码 | *(直接调用 `typescript-reviewer`)* | typescript-reviewer |
| 开发 HarmonyOS 应用 | *(直接调用 `harmonyos-app-resolver`)* | harmonyos-app-resolver |
| 审计数据库查询 | *(自动委派)* | database-reviewer |
| 审查生产 ML 变更 | `mle-workflow` skill + `mle-reviewer` agent | mle-reviewer |

### 常见工作流

下面的斜杠形式显示在它们仍是维护中命令界面的一部分的地方。已退役的短名称垫片如 `/tdd` 和 `/eval` 仅作为显式选择加入存在于 `legacy-command-shims/` 中。

**开始一个新功能：**
```
/ecc:plan "Add user authentication with OAuth"
                                              → planner 创建实现蓝图
tdd-workflow skill                            → tdd-guide 强制先写测试
/code-review                                  → code-reviewer 检查你的工作
```

**修复一个错误：**
```
tdd-workflow skill                            → tdd-guide：编写一个能复现问题的失败测试
                                              → 实现修复，验证测试通过
/code-review                                  → code-reviewer：捕获回归问题
```

**准备上线：**
```
/security-scan                                → security-reviewer：OWASP Top 10 审计
e2e-testing skill                             → e2e-runner：关键用户流测试
/test-coverage                                → 验证 80%+ 覆盖率
```

---

## 常见问题 (FAQ)

<details>
<summary><b>如何检查已安装了哪些 agent/command？</b></summary>

```bash
/plugin list ecc@ecc
```

这会显示插件中所有可用的 agent、command 和 skill。
</details>

<details>
<summary><b>我的钩子不工作了 / 我看到 "Duplicate hooks file" 错误</b></summary>

这是最常见的问题。**不要向 `.claude-plugin/plugin.json` 添加 `"hooks"` 字段。** Claude Code v2.1+ 会自动从已安装的插件加载 `hooks/hooks.json`。显式声明它会导致重复检测错误。参见 [#29](https://github.com/affaan-m/ECC/issues/29)、[#52](https://github.com/affaan-m/ECC/issues/52)、[#103](https://github.com/affaan-m/ECC/issues/103)。
</details>

<details>
<summary><b>我可以在自定义 API 端点或模型网关上使用 ECC 与 Claude Code 吗？</b></summary>

可以。ECC 没有硬编码 Anthropic 托管的传输设置。它通过 Claude Code 正常的 CLI/插件界面在本地运行，因此它适用于：

- Anthropic 托管的 Claude Code
- 使用 `ANTHROPIC_BASE_URL` 和 `ANTHROPIC_AUTH_TOKEN` 的官方 Claude Code 网关设置
- 兼容的、支持 Claude Code 所期望的 Anthropic API 的自定义端点

最小示例：

```bash
export ANTHROPIC_BASE_URL=https://your-gateway.example.com
export ANTHROPIC_AUTH_TOKEN=your-token
claude
```

如果你的网关重映射了模型名称，请在 Claude Code 中配置，而不是在 ECC 中配置。一旦 `claude` CLI 正常工作，ECC 的钩子、技能、命令和规则就与模型提供商无关了。

官方参考：
- [Claude Code LLM 网关文档](https://docs.anthropic.com/en/docs/claude-code/llm-gateway)
- [Claude Code 模型配置文档](https://docs.anthropic.com/en/docs/claude-code/model-config)

</details>

<details>
<summary><b>我的上下文窗口在缩小 / Claude 的上下文不足了</b></summary>

太多 MCP 服务器会消耗你的上下文。每个 MCP 工具描述都会消耗你 200k 窗口中的令牌，可能将其减少到约 70k。SessionStart 上下文默认限制为 8000 字符；对于本地模型或低上下文设置，可通过 `ECC_SESSION_START_MAX_CHARS=4000` 降低或通过 `ECC_SESSION_START_CONTEXT=off` 禁用它。

**修复：** 在 Claude Code 中使用 `/mcp` 禁用未使用的 MCP。Claude Code 将这些运行时选择写入 `~/.claude.json`；`.claude/settings.json` 和 `.claude/settings.local.json` 不是已加载 MCP 服务器的可靠开关。

保持启用的 MCP 不超过 10 个，活跃工具不超过 80 个。
</details>

<details>
<summary><b>我可以只使用某些组件吗（例如，仅 agents）？</b></summary>

可以。使用选项 2（手动安装）并仅复制你需要的部分：

```bash
# 仅 agents
cp agents/*.md ~/.claude/agents/

# 仅 rules
mkdir -p ~/.claude/rules/ecc/
cp -r rules/common ~/.claude/rules/ecc/
```

每个组件完全独立。
</details>

<details>
<summary><b>这适用于 Cursor / OpenCode / Codex / Antigravity / GitHub Copilot 吗？</b></summary>

可以。ECC 是跨平台的：
- **Cursor**：`.cursor/` 中的预翻译配置。参见 [Cursor IDE 支持](#cursor-ide-支持)。
- **Gemini CLI**：通过 `.gemini/GEMINI.md` 和共享安装程序管道的实验性项目本地支持。
- **OpenCode**：`.opencode/` 中的完整插件支持。参见 [OpenCode 支持](#opencode-支持)。
- **Codex**：对 macOS 应用和 CLI 的一流支持，带有适配器漂移防护和 SessionStart 回退。参见 PR [#257](https://github.com/affaan-m/ECC/pull/257)。
- **GitHub Copilot (VS Code)**：通过 `.github/copilot-instructions.md`、`.vscode/settings.json` 和 `.github/prompts/` 的指令和提示层。参见 [GitHub Copilot 支持](#github-copilot-支持)。
- **Antigravity**：在 `.agent/` 中为工作流、技能和扁平化规则提供紧密集成的设置。参见 [Antigravity 指南](docs/ANTIGRAVITY-GUIDE.md)。
- **JoyCode / CodeBuddy**：项目本地选择性安装适配器，用于命令、agent、技能和扁平化规则。参见 [JoyCode 适配器指南](docs/JOYCODE-GUIDE.md)。
- **Qwen CLI**：主目录选择性安装适配器，用于命令、agent、技能、规则和 Qwen 配置。参见 [Qwen CLI 适配器指南](docs/QWEN-GUIDE.md)。
- **Zed**：项目本地选择性安装适配器，用于 `.zed/settings.json`、扁平化规则、命令、agent 和技能。
- **非原生工具链**：用于 Grok 及类似界面的手动回退路径。参见 [手动适配指南](docs/MANUAL-ADAPTATION-GUIDE.md)。
- **Claude Code**：原生 — 这是主要目标。
</details>

<details>
<summary><b>如何贡献新的技能或 agent？</b></summary>

参见 [CONTRIBUTING.md](CONTRIBUTING.md)。简要说明：
1. Fork 本仓库
2. 在 `skills/your-skill-name/SKILL.md` 中创建你的技能（带 YAML 前置元数据）
3. 或在 `agents/your-agent.md` 中创建一个 agent
4. 提交一个 PR，清晰描述它的功能以及何时使用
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

本仓库旨在成为一个社区资源。如果你有：
- 有用的 agent 或技能
- 巧妙的钩子
- 更好的 MCP 配置
- 改进的规则

请贡献！参见 [CONTRIBUTING.md](CONTRIBUTING.md) 获取指南。

### 贡献创意

- 语言特定技能（Rust、C#、Kotlin、Java）— Go、Python、Perl、Swift、TypeScript 和 HarmonyOS/ArkTS 已包含
- 框架特定配置（Rails、FastAPI）— Django、NestJS、Spring Boot 和 Laravel 已包含
- DevOps agent（Kubernetes、Terraform、AWS、Docker）
- 测试策略（不同的框架、视觉回归）
- 领域特定知识（ML、数据工程、移动端）

---

## Cursor IDE 支持

ECC 为 Cursor IDE 提供支持，包含针对 Cursor 项目布局适配的钩子、规则、agent、技能、命令和 MCP 配置。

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
| 钩子事件 | 15 | sessionStart、beforeShellExecution、afterFileEdit、beforeMCPExecution、beforeSubmitPrompt 等 10 余个 |
| 钩子脚本 | 16 | 通过共享适配器委托给 `scripts/hooks/` 的轻量 Node.js 脚本 |
| 规则 | 34 | 9 个通用（alwaysApply）+ 25 个语言特定（TypeScript、Python、Go、Swift、PHP） |
| Agent | 48 | 安装后为 `.cursor/agents/ecc-*.md`；添加前缀以避免与用户或市场 agent 冲突 |
| 技能 | 共享 + 捆绑 | `.cursor/skills/` 中的翻译补充内容 |
| 命令 | 共享 | 安装后为 `.cursor/commands/` |
| MCP 配置 | 共享 | 安装后为 `.cursor/mcp.json` |

### Cursor 加载说明

ECC 不会将根级 `AGENTS.md` 安装到 `.cursor/` 中。Cursor 将嵌套的 `AGENTS.md` 文件视为目录上下文，因此将 ECC 的仓库标识复制到宿主项目中会污染该项目。

Cursor 的原生加载行为可能因 Cursor 版本而异。ECC 将 agent 安装为 `.cursor/agents/ecc-*.md`；如果你的 Cursor 版本不暴露项目 agent，这些文件仍可作为显式引用定义（而非隐藏的全局提示上下文）使用。

### 内存和数据隔离（Cursor + Claude Code）

ECC 内存钩子使用与 Claude Code 相同的 `scripts/hooks/*.js`。对于 Cursor，ECC 尝试将内存**自动排除在 `~/.claude` 之外**：

1. **Cursor `sessionStart` 钩子**（在 `--target cursor` 时安装到 `.cursor/hooks.json`）为整个 composer 会话注入 `ECC_AGENT_DATA_HOME`。
2. **钩子运行时默认** — 当存在 `CURSOR_VERSION` 或 `CURSOR_PROJECT_DIR` 时，如果环境变量未设置，钩子默认使用 `~/.cursor/ecc`。
3. **项目配置** — `.cursor/ecc-agent-data.json` 记录并覆盖该路径（`agentDataHome`）。
4. **常开规则** — `.cursor/rules/ecc-agent-data-home.mdc` 提醒 agent 内存所在位置。

你仍然可以显式覆盖：

```bash
export ECC_AGENT_DATA_HOME="$HOME/.cursor/ecc"
```

要**有意与** Claude Code **共享**内存，请在 shell 中或在 `.cursor/ecc-agent-data.json` 中设置 `ECC_AGENT_DATA_HOME=~/.claude`。

持续学习 v2 的本能仍然在 `CLV2_HOMUNCULUS_DIR` 下单独保存（默认 `~/.local/share/ecc-homunculus`）。

### 钩子架构（DRY 适配器模式）

Cursor 的**钩子事件比 Claude Code 更多**（20 个对 8 个）。`.cursor/hooks/adapter.js` 模块将 Cursor 的标准输入 JSON 转换为 Claude Code 的格式，使得现有的 `scripts/hooks/*.js` 无需重复即可复用。

```
Cursor stdin JSON → adapter.js → transforms → scripts/hooks/*.js
                                              （与 Claude Code 共享）
```

关键钩子：
- **beforeShellExecution** — 阻止超出 tmux 的开发服务器（退出码 2）、git push 审查
- **afterFileEdit** — 自动格式化 + TypeScript 检查 + console.log 警告
- **beforeSubmitPrompt** — 检测提示中的密钥（sk-、ghp_、AKIA 模式）
- **beforeTabFileRead** — 阻止 Tab 读取 .env、.key、.pem 文件（退出码 2）
- **beforeMCPExecution / afterMCPExecution** — MCP 审计日志

### 规则格式

Cursor 规则使用带有 `description`、`globs` 和 `alwaysApply` 的 YAML 前置元数据：

```yaml
---
description: "扩展通用规则的 TypeScript 编码风格"
globs: ["**/*.ts", "**/*.tsx", "**/*.js", "**/*.jsx"]
alwaysApply: false
---
```

---

## Codex macOS App + CLI 支持

ECC 为 macOS 应用和 CLI 提供**一流 Codex 支持**，包含参考配置、Codex 特有的 AGENTS.md 补充说明以及共享技能。

### 快速开始（Codex App + CLI）

```bash
# 在仓库中运行 Codex CLI — AGENTS.md 和 .codex/ 会被自动检测
codex

# 自动设置：将 ECC 资源（AGENTS.md、技能、MCP 服务器）同步到 ~/.codex
npm install && bash scripts/sync-ecc-to-codex.sh
# 或：pnpm install && bash scripts/sync-ecc-to-codex.sh
# 或：yarn install && bash scripts/sync-ecc-to-codex.sh
# 或：bun install && bash scripts/sync-ecc-to-codex.sh

# 或手动：将参考配置复制到你的主目录
cp .codex/config.toml ~/.codex/config.toml
```

同步脚本使用**仅添加**策略安全地将 ECC MCP 服务器合并到你现有的 `~/.codex/config.toml` 中 — 它永远不会删除或修改你现有的服务器。使用 `--dry-run` 预览更改，或使用 `--update-mcp` 强制刷新 ECC 服务器到最新的推荐配置。

对于 Context7，ECC 使用规范的 Codex 节名称 `[mcp_servers.context7]`，同时仍然启动 `@upstash/context7-mcp` 包。如果你已有遗留的 `[mcp_servers.context7-mcp]` 条目，`--update-mcp` 会将其迁移到规范的节名称。

Codex macOS 应用：
- 将此仓库作为你的工作区打开。
- 根目录的 `AGENTS.md` 会被自动检测。
- `.codex/config.toml` 和 `.codex/agents/*.toml` 最好保持项目本地。
- 参考的 `.codex/config.toml` 有意不固定 `model` 或 `model_provider`，因此 Codex 使用其自身的当前默认值，除非你将其覆盖。
- 可选：将 `.codex/config.toml` 复制到 `~/.codex/config.toml` 作为全局默认值；将多 Agent 角色文件保持项目本地，除非你也复制 `.codex/agents/`。

### Codex 插件市场（实验性）

该仓库还暴露了一个 Codex 仓库作用域的市场（`.agents/plugins/marketplace.json`），其入口指向 `plugins/ecc/` 插件文件夹 — Codex 无法发现其本地市场 `source.path` 指向仓库根目录（`./`）的插件，因此入口必须指向一个具体的插件子目录：

```bash
codex plugin marketplace add affaan-m/ECC
codex plugin list
node scripts/codex/check-plugin-cache.js
```

`codex plugin list` 仅确认市场注册。安装后运行
`node scripts/codex/check-plugin-cache.js` 以验证已安装的缓存能否解析清单中的技能、MCP 配置和资源。

**插件模式目前在 Codex 上仍然脆弱。** 市场的发现和安装在此布局下可以工作，但从本地/仓库市场加载技能的运行时仍然在上游不可靠（[openai/codex#26037](https://github.com/openai/codex/issues/26037)）：Codex 仅将插件文件夹复制到其安装缓存中，因此引用共享仓库内容的插件可能无法在新会话中暴露技能。如果缓存健康检查报告缺少清单引用，请将插件路径仅视为发现工具，并优先使用上述手动同步流程（`scripts/sync-ecc-to-codex.sh`），这是受支持的 Codex 路由。参见 [#2128](https://github.com/affaan-m/ECC/issues/2128) 了解完整调查。

### 包含内容

| 组件 | 数量 | 详情 |
|-----------|-------|---------|
| 配置 | 1 | `.codex/config.toml` — 顶级审批/沙箱/网络搜索、MCP 服务器、通知、配置 |
| AGENTS.md | 2 | 根级（通用）+ `.codex/AGENTS.md`（Codex 特有补充） |
| 技能 | 32 | `.agents/skills/` — 每个技能包含 SKILL.md + agents/openai.yaml |
| MCP 服务器 | 6 | GitHub、Context7、Exa、Memory、Playwright、Sequential Thinking（通过 `--update-mcp` 同步可达 7 个，含 Supabase） |
| 配置 | 2 | `strict`（只读沙箱）和 `yolo`（完全自动批准） |
| Agent 角色 | 3 | `.codex/agents/` — explorer、reviewer、docs-researcher |

### 技能

位于 `.agents/skills/` 的技能由 Codex 自动加载：

```
规范性的 Anthropic 技能（如 claude-api、frontend-design 和 skill-creator）有意不在此处重新捆绑。
当你需要官方版本时，请从 [`anthropics/skills`](https://github.com/anthropics/skills) 安装它们。
```

| 技能 | 描述 |
|-------|-------------|
| agent-introspection-debugging | 调试 Agent 行为、路由和提示边界 |
| agent-sort | 对 Agent 目录和分配界面进行排序 |
| api-design | REST API 设计模式 |
| article-writing | 从笔记和语气参考中进行长篇写作 |
| backend-patterns | API 设计、数据库、缓存 |
| brand-voice | 从真实内容中提取的写作风格配置 |
| bun-runtime | 将 Bun 用作运行时、包管理器、打包器和测试运行器 |
| coding-standards | 通用编码标准 |
| codehealth-mcp | 可选 — Code Health MCP（选择加入的服务器 + 令牌）；结构审查和提交/PR 门禁 |
| content-engine | 面向平台原生的社交内容和再利用 |
| crosspost | 跨 X、LinkedIn、Threads 的多平台内容分发 |
| deep-research | 带综合分析和来源引用的多源研究 |
| dmux-workflows | 使用 tmux 面板管理器的多 Agent 编排 |
| documentation-lookup | 通过 Context7 MCP 获取最新的库和框架文档 |
| e2e-testing | Playwright E2E 测试 |
| eval-harness | 评估驱动开发 |
| everything-claude-code | 项目的开发约定和模式 |
| exa-search | 通过 Exa MCP 进行网页、代码、公司研究的神经搜索 |
| fal-ai-media | 图像、视频和音频的统一媒体生成 |
| frontend-patterns | React/Next.js 模式 |
| frontend-slides | HTML 演示文稿、PPTX 转换、视觉风格探索 |
| investor-materials | 演讲稿、备忘录、模型和一页纸 |
| investor-outreach | 个性化推广、跟进和介绍摘要 |
| market-research | 带来源引用的市场和竞争对手研究 |
| mcp-server-patterns | 使用 Node/TypeScript SDK 构建 MCP 服务器 |
| nextjs-turbopack | Next.js 16+ 和 Turbopack 增量捆绑 |
| product-capability | 将产品目标转化为范围化的能力地图 |
| security-review | 全面安全清单 |
| strategic-compact | 上下文管理 |
| tdd-workflow | 测试驱动开发，80%+ 覆盖率 |
| verification-loop | 构建、测试、代码检查、类型检查、安全 |
| video-editing | 使用 FFmpeg 和 Remotion 的 AI 辅助视频编辑工作流 |
| x-api | X/Twitter API 集成，用于发布和分析 |

### 主要限制

Codex **尚未提供类似 Claude 的钩子执行对等性**。ECC 在那里的强制执行是通过 `AGENTS.md`、可选的 `model_instructions_file` 覆盖以及沙箱/审批设置来基于指令实现的。

### 多 Agent 支持

当前的 Codex 版本支持稳定的多 Agent 工作流。

- 在 `.codex/config.toml` 中启用 `features.multi_agent = true`
- 在 `[agents.<name>]` 下定义角色
- 将每个角色指向 `.codex/agents/` 下的一个文件
- 在 CLI 中使用 `/agent` 检查或引导子 Agent

ECC 附带三个示例角色配置：

| 角色 | 用途 |
|------|---------|
| `explorer` | 编辑前的只读代码库证据收集 |
| `reviewer` | 正确性、安全和遗漏测试审查 |
| `docs_researcher` | 发布/文档变更前的文档和 API 验证 |

---

## Zed 支持

ECC 通过一个保守的 `.zed` 适配器提供 Zed 项目支持，用于项目本地设置、扁平化规则、agent、命令和技能。

```bash
./install.sh --profile minimal --target zed
```

```powershell
.\install.ps1 --profile minimal --target zed
```

适配器将 ECC 管理的文件写入 `.zed/` 下，并将 BYOK/OpenRouter 凭据排除在仓库之外。通过 Zed 自身的设置 UI 或本地用户设置配置 Zed 账户或 API 密钥。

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

配置会自动从 `.opencode/opencode.json` 中检测。

### 功能对等

| 功能 | Claude Code         | OpenCode | 状态 |
|---------|---------------------|----------|--------|
| Agent | 通过：67 个 Agent     | 通过：12 个 Agent | **Claude Code 领先** |
| 命令 | 通过：92 个命令   | 通过：35 个命令 | **Claude Code 领先** |
| 技能 | 通过：271 个技能    | 通过：37 个技能 | **Claude Code 领先** |
| 钩子 | 通过：8 种事件类型 | 通过：11 个事件 | **OpenCode 更多！** |
| 规则 | 通过：29 条规则      | 通过：13 条指令 | **Claude Code 领先** |
| MCP 服务器 | 通过：14 个服务器    | 通过：完整 | **完全对等** |
| 自定义工具 | 通过：通过钩子     | 通过：6 个原生工具 | **OpenCode 更好** |

### 通过插件支持钩子

OpenCode 的插件系统比 Claude Code 更复杂，拥有 20+ 种事件类型：

| Claude Code 钩子 | OpenCode 插件事件 |
|-----------------|----------------------|
| PreToolUse | `tool.execute.before` |
| PostToolUse | `tool.execute.after` |
| Stop | `session.idle` |
| SessionStart | `session.created` |
| SessionEnd | `session.deleted` |

**额外的 OpenCode 事件**：`file.edited`、`file.watcher.updated`、`message.updated`、`lsp.client.diagnostics`、`tui.toast.show` 等。

### 维护中的斜杠条目

| 命令 | 描述 |
|---------|-------------|
| `/plan` | 创建实现计划 |
| `/code-review` | 审查代码变更 |
| `/build-fix` | 修复构建错误 |
| `/refactor-clean` | 移除死代码 |
| `/learn` | 从会话中提取模式 |
| `/checkpoint` | 保存验证状态 |
| `/quality-gate` | 运行维护中的验证门禁 |
| `/update-docs` | 更新文档 |
| `/update-codemaps` | 更新代码映射 |
| `/test-coverage` | 分析覆盖率 |
| `/go-review` | Go 代码审查 |
| `/go-test` | Go TDD 工作流 |
| `/go-build` | 修复 Go 构建错误 |
| `/python-review` | Python 代码审查（PEP 8、类型提示、安全） |
| `/multi-plan` | 多模型协作规划 |
| `/multi-execute` | 多模型协作执行 |
| `/multi-backend` | 后端聚焦的多模型工作流 |
| `/multi-frontend` | 前端聚焦的多模型工作流 |
| `/multi-workflow` | 完整的多模型开发工作流 |
| `/pm2` | 自动生成 PM2 服务命令 |
| `/sessions` | 管理会话历史 |
| `/skill-create` | 从 git 生成技能 |
| `/instinct-status` | 查看已学本能 |
| `/instinct-import` | 导入本能 |
| `/instinct-export` | 导出本能 |
| `/evolve` | 将本能聚类为技能 |
| `/promote` | 将项目本能提升到全局范围 |
| `/projects` | 列出已知项目和本能统计 |
| `/prune` | 删除已过期待处理的本能（30 天 TTL） |
| `/learn-eval` | 提取和评估模式后再保存 |
| `/setup-pm` | 配置包管理器 |
| `/harness-audit` | 审计工具链可靠性、评估就绪度和风险状态 |
| `/loop-start` | 启动受控的 Agent 循环执行模式 |
| `/loop-status` | 检查活跃循环状态和检查点 |
| `/quality-gate` | 对路径或整个仓库运行质量门禁检查 |
| `/model-route` | 根据复杂度和预算将任务路由到模型 |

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

然后添加到你的 `opencode.json`：
```json
{
  "plugin": ["ecc-universal"]
}
```

该 npm 插件条目启用了 ECC 已发布的 OpenCode 插件模块（钩子/事件和插件工具）。
它**不会**自动将 ECC 的完整命令/agent/指令目录添加到你的项目配置中。

对于完整的 ECC OpenCode 设置，要么：
- 在此仓库内运行 OpenCode，或
- 将捆绑的 `.opencode/` 配置资源复制到你的项目中，并在 `opencode.json` 中连接 `instructions`、`agent` 和 `command` 条目

### 文档

- **迁移指南**：`.opencode/MIGRATION.md`
- **OpenCode 插件 README**：`.opencode/README.md`
- **合并规则**：`.opencode/instructions/INSTRUCTIONS.md`
- **LLM 文档**：`llms.txt`（面向 LLM 的完整 OpenCode 文档）

---

## GitHub Copilot 支持

ECC 通过 Copilot Chat 的原生指令和提示文件系统为 VS Code 提供 **GitHub Copilot 支持** — 无需额外工具。

### 包含内容

| 组件 | 文件 | 用途 |
|-----------|------|---------|
| 核心指令 | `.github/copilot-instructions.md` | 始终加载的规则：编码风格、安全、测试、git 工作流 |
| VS Code 设置 | `.vscode/settings.json` | 用于代码生成、测试生成和提交消息的每任务指令文件 |
| 计划提示 | `.github/prompts/plan.prompt.md` | 分阶段实现规划 |
| TDD 提示 | `.github/prompts/tdd.prompt.md` | 红-绿-改进循环 |
| 安全审查提示 | `.github/prompts/security-review.prompt.md` | 深度的 OWASP 对齐安全分析 |
| 构建修复提示 | `.github/prompts/build-fix.prompt.md` | 系统性的构建和 CI 错误解决 |
| 重构提示 | `.github/prompts/refactor.prompt.md` | 死代码清理和简化 |

### 快速开始（GitHub Copilot）

文件已经就位 — 打开包含此项目的任何仓库，GitHub Copilot Chat 将自动识别 `.github/copilot-instructions.md`。
已提交的 `.vscode/settings.json` 启用了 `chat.promptFiles`，以便 VS Code 可以从 `.github/prompts/` 加载可复用的提示。

在 Copilot Chat 中使用工作流提示：
1. 打开 VS Code 中的 Copilot Chat 面板。
2. 点击**回形针 / 附件**图标并选择 **Prompt...**，或输入 `/` 并选择一个提示。
3. 选择提示（例如 `plan`、`tdd`、`security-review`）。

### 工作原理

VS Code 中的 GitHub Copilot 会自动读取两种类型的文件：

- **`.github/copilot-instructions.md`** — 仓库级指令，始终注入到每个 Copilot Chat 请求中。包含 ECC 的核心编码标准、安全清单、测试要求和 git 工作流。
- **`.github/prompts/*.prompt.md`** — 用户按需调用的可复用提示文件。每个提示引导 Copilot 完成特定的 ECC 工作流，如规划、TDD、安全审查、构建修复或重构。

**`.vscode/settings.json`** 添加了每任务指令覆盖层，以便 Copilot 在代码生成、测试生成和提交消息草稿中获得正确的上下文。

### 功能覆盖

| ECC 功能 | Copilot 等效功能 |
|-------------|-------------------|
| 编码标准 | 通过 `copilot-instructions.md` 常开 |
| 安全清单 | 常开 + `security-review` 提示 |
| 测试 / TDD | 常开 + `tdd` 提示 |
| 实现规划 | `plan` 提示 |
| 代码审查 | 通过 CodeRabbit + Greptile 的外部 PR 审查 |
| 构建错误解决 | `build-fix` 提示 |
| 重构 | `refactor` 提示 |
| 提交消息格式 | `settings.json` 中的每任务指令 |
| 钩子 / 自动化 | 不支持（Copilot 没有钩子系统） |
| Agent / 委派 | 不支持（Copilot 没有子 Agent API） |

### 限制

GitHub Copilot 没有钩子系统或子 Agent API，因此 ECC 的钩子自动化（自动格式化、TypeScript 检查、会话持久化、开发服务器防护）和 Agent 委派不可用。但指令和提示层仍将完整的 ECC 编码理念 — 标准、安全、TDD 和工作流 — 带入每个 Copilot Chat 会话中。

---

## 跨工具功能对等

ECC 是**第一个最大化每个主要 AI 编码工具价值的插件**。以下是各工具链的比较：

| 功能 | Claude Code           | Cursor IDE | Codex CLI | OpenCode | GitHub Copilot |
|---------|-----------------------|------------|-----------|----------|----------------|
| **Agent** | 67                    | 共享 (AGENTS.md) | 共享 (AGENTS.md) | 12 | 无 |
| **命令** | 92                    | 共享 | 基于指令 | 35 | 5 个提示 |
| **技能** | 271                   | 共享 | 10（原生格式） | 37 | 通过指令 |
| **钩子事件** | 8 种类型               | 15 种类型 | 暂无 | 11 种类型 | 无 |
| **钩子脚本** | 20+ 脚本           | 16 个脚本（DRY 适配器） | 无 | 插件钩子 | 无 |
| **规则** | 34（通用 + 语言）    | 34（YAML 前置元数据） | 基于指令 | 13 条指令 | 1 个常开文件 |
| **自定义工具** | 通过钩子             | 通过钩子 | 无 | 6 个原生工具 | 无 |
| **MCP 服务器** | 14                    | 共享 (mcp.json) | 7（通过 TOML 解析器自动合并） | 完整 | 无 |
| **配置格式** | settings.json         | hooks.json + rules/ | config.toml | opencode.json | copilot-instructions.md + settings.json |
| **上下文文件** | CLAUDE.md + AGENTS.md | AGENTS.md | AGENTS.md | AGENTS.md | copilot-instructions.md |
| **密钥检测** | 基于钩子            | beforeSubmitPrompt 钩子 | 基于沙箱 | 基于钩子 | 基于指令 |
| **自动格式化** | PostToolUse 钩子      | afterFileEdit 钩子 | 无 | file.edited 钩子 | 无 |
| **版本** | 插件 | 插件 | 参考配置 | 2.0.0 | 指令层 |

**关键架构决策：**
- 根目录的 **AGENTS.md** 是通用的跨工具文件（被 Claude Code、Cursor、Codex 和 OpenCode 读取 — GitHub Copilot 使用 `.github/copilot-instructions.md` 代替）
- **DRY 适配器模式** 让 Cursor 无需重复即可复用 Claude Code 的钩子脚本
- **技能格式**（带 YAML 前置元数据的 SKILL.md）可在 Claude Code、Codex 和 OpenCode 中使用
- Codex 缺乏钩子，但通过 `AGENTS.md`、可选的 `model_instructions_file` 覆盖和沙箱权限得到补偿

---

## 背景 (Background)

我从实验性发布阶段就开始使用 Claude Code。在 2025 年 9 月与 [@DRodriguezFX](https://x.com/DRodriguezFX) 合作赢得了 Anthropic x Forum Ventures 黑客松 — 完全使用 Claude Code 构建了 [zenith.chat](https://zenith.chat)。

这些配置经过多个生产应用的实战检验。

---

## 令牌优化 (Token Optimization)

如果不管理令牌消耗，Claude Code 的使用成本可能很高。以下设置可以在不牺牲质量的前提下显著降低成本。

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

| 设置 | 默认值 | 推荐值 | 影响 |
|---------|---------|-------------|--------|
| `model` | opus | **sonnet** | 约 60% 成本降低；可处理 80%+ 的编码任务 |
| `MAX_THINKING_TOKENS` | 31,999 | **10,000** | 每次请求的隐藏思考成本约降低 70% |
| `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` | 95 | **50** | 更早压缩 — 长时间会话中质量更好 |
| `ECC_CONTEXT_MONITOR_COST_WARNINGS` | on | **订阅用户建议关闭** | 在保留上下文/范围/循环警告的同时，抑制面向 Agent 的 API 费率估算警告 |

仅在需要深度架构推理时切换到 Opus：
```
/model opus
```

### 日常工作流命令

| 命令 | 何时使用 |
|---------|-------------|
| `/model sonnet` | 大多数任务的默认值 |
| `/model opus` | 复杂架构、调试、深度推理 |
| `/clear` | 在不相关的任务之间（免费、即时重置） |
| `/compact` | 在逻辑任务断点处（研究完成、里程碑完成） |
| `/cost` | 在会话期间监控令牌支出 |

如果你使用 Claude 订阅且上下文监视器的 API 费率估算没有帮助，请设置 `ECC_CONTEXT_MONITOR_COST_WARNINGS=off`。这只会抑制面向 Agent 的成本警告；不会禁用上下文耗尽、范围或循环警告。

### 战略性压缩

`strategic-compact` 技能（包含在此插件中）建议在逻辑断点处使用 `/compact`，而不是依赖在 95% 上下文时的自动压缩。参见 `skills/strategic-compact/SKILL.md` 获取完整的决策指南。

**何时压缩：**
- 在研究/探索之后，实现之前
- 在完成一个里程碑之后，开始下一个之前
- 在调试之后，继续功能开发之前
- 在失败的方法之后，尝试新方法之前

**何时不要压缩：**
- 在实现过程中（你会丢失变量名、文件路径、部分状态）

### 上下文窗口管理

**关键：** 不要同时启用所有 MCP。每个 MCP 工具描述都会消耗你 200k 窗口中的令牌，可能将其减少到约 70k。

- 每个项目保持启用的 MCP 不超过 10 个
- 保持活跃工具不超过 80 个
- 使用 `/mcp` 禁用未使用的 Claude Code MCP 服务器；这些运行时选择会持久化到 `~/.claude.json` 中
- 仅使用 `ECC_DISABLED_MCPS` 在安装/同步流程中过滤 ECC 生成的 MCP 配置

### Agent 团队成本警告

Agent 团队会启动多个上下文窗口。每个团队成员独立消耗令牌。仅用于并行化能提供明确价值的任务（多模块工作、并行审查）。对于简单的顺序任务，子 Agent 更节省令牌。

---

## 警告：重要说明

### 令牌优化

达到每日限额？参见 **[令牌优化指南](docs/token-optimization.md)** 获取推荐设置和工作流技巧。

快速改进：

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

在不相关的任务之间使用 `/clear`，在逻辑断点处使用 `/compact`，使用 `/cost` 监控支出。

### 自定义

这些配置适用于我的工作流。你应该：
1. 从对你有用的部分开始
2. 根据你的技术栈修改
3. 移除你不用的部分
4. 添加你自己的模式

---

## 安全 (Security)

ECC 严肃对待供应链和 Agent 安全。

- **仅限官方渠道。** 仅从本 README 顶部横幅中列出的已验证渠道安装 ECC — [GitHub 仓库](https://github.com/affaan-m/ECC)、`ecc-universal` / `ecc-agentshield` npm 包、[GitHub App](https://github.com/apps/ecc-tools)、插件标识符 `ecc@ecc` 以及 [ecc.tools](https://ecc.tools)。第三方重新上传和镜像未经审查，可能包含恶意软件。
- **报告漏洞。** 使用 [SECURITY.md](SECURITY.md) 中的私有流程（GitHub 私有漏洞报告）。请不要为安全报告创建公开 issue。
- **内置防护。** GateGuard 在破坏性 shell 命令（包括 `rm`、强制/路径 `git checkout` 和破坏性的 `find -exec`）运行之前加以拦截；供应链 IOC 扫描器在 CI 中运行；[AgentShield](#agentshield--安全审计器) 审计你自己的 Agent、钩子、MCP、权限和密钥表面（`/security-scan`）。
- **深入阅读。** 参见[安全指南](./the-security-guide.md)。

---

## 赞助商 (Sponsors)

精选赞助商位列本 README 顶部 — 完整列表和层级请参见 [SPONSORS.md](SPONSORS.md)。[成为赞助者](https://github.com/sponsors/affaan-m)。

---

## 链接 (Links)

- **精简指南（从这里开始）：** [ECC 精简指南](https://x.com/affaan/status/2012378465664745795)
- **详细指南（高级）：** [ECC 详细指南](https://x.com/affaan/status/2014040193557471352)
- **安全指南：** [安全指南](./the-security-guide.md) | [推文链接](https://x.com/affaan/status/2033263813387223421)
- **关注：** [@affaan](https://x.com/affaan)

---

## 许可证 (License)

MIT — 自由使用、按需修改、尽力回馈。

---

**如果这个仓库对你有帮助，请给它加星标。阅读两个指南。做出一些伟大的东西。**
