---
translated_from: CHANGELOG.md
translated_at: 2026-06-21
---

# 变更履历

## 2.0.0-rc.1 - 2026-04-28

### 亮点

- 为 Hermes 操作员故事（Operator Story）添加了公共 ECC 2.0 发布候选（Release Candidate）表面。
- 将 ECC 记录为可在 Claude Code、Codex、Cursor、OpenCode、Gemini 之间复用的跨框架（Cross-Harness）基础。
- 添加了经过消毒的 Hermes 导入技能表面，代替暴露私有操作员状态。

### 发布表面

- 将包、插件、市场、OpenCode、Agent、README 的元数据更新至 `2.0.0-rc.1`。
- 在 `docs/releases/2.0.0-rc.1/` 中添加了发布说明、社交媒体草稿、上线检查清单、交接说明和演示提示词。
- 添加了 `docs/architecture/cross-harness.md` 以及 ECC/Hermes 边界的回归覆盖。
- `ecc2/` 的版本号目前保持独立；除非发布工程另行决定，否则仍作为 alpha 控制平面的脚手架。

### 备注

- 这是一个发布候选版本，并非完整的 ECC 2.0 控制平面路线图的 GA（General Availability）声明。
- 预发布 npm 发布应使用 `next` dist 标签，除非发布工程明确另行选择。

## 1.10.0 - 2026-04-05

### 亮点

- 经过数周的 OSS 增长和积压合并后，与实时仓库同步的公共发布表面。
- 操作员工作流通道在语音、图排名（Graph Ranking）、计费、工作区、对外技能方面得到扩展。
- 媒体生成通道通过 Manim、Remotion 优先的启动工具得到扩展。
- ECC 2.0 alpha 控制平面二进制文件可从 `ecc2/` 本地构建，并公开了首个可用的 CLI/TUI 表面。

### 发布表面

- 将插件、市场、Codex、OpenCode、Agent 的元数据更新至 `1.10.0`。
- 公开数量与实时 OSS 表面同步：38 个 Agent、156 个技能、72 个命令。
- 更新了顶层安装文档和市场说明，以匹配当前仓库状态。

### 新的工作流通道

- `brand-voice` — 规范来源衍生的写作风格系统。
- `social-graph-ranker` — 加权暖介绍图排名（Graph Ranking）原语。
- `connections-optimizer` — 基于图排名的网络整理/添加工流程。
- `customer-billing-ops`、`google-workspace-ops`、`project-flow-ops`、`workspace-surface-audit`。
- `manim-video`、`remotion-video-creation`、`nestjs-patterns`。

### ECC 2.0 Alpha

- `cargo build --manifest-path ecc2/Cargo.toml` 在仓库基线中通过。
- `ecc-tui` 当前公开了 `dashboard`、`start`、`sessions`、`status`、`stop`、`resume`、`daemon`。
- Alpha 版本可用于本地实验，但更广泛的控制平面路线图尚未完成，不应视为 GA。

### 备注

- Claude 插件仍受平台级规则分发限制；选择性安装 / OSS 路径仍是目前最可靠的完整安装方式。
- 本次发布是仓库表面的修正和生态系统同步，并非声明完整的 ECC 2.0 路线图已完成。

## 1.9.0 - 2026-03-20

### 亮点

- 基于清单驱动的管道（Pipeline）和 SQLite 状态存储的选择性安装架构。
- 语言覆盖范围通过 6 个新的 Agent 和语言特定规则扩展到 10 多个生态系统。
- 通过内存节流、沙箱修复和 5 层循环保护增强了观测器（Observer）的可靠性。
- 基于技能进化（Skill Evolution）和会话适配器（Session Adapter）的自我改进技能基础。

### 新的 Agent

- `typescript-reviewer` — TypeScript/JavaScript 代码审查专家 (#647)
- `pytorch-build-resolver` — PyTorch 运行时、CUDA、训练错误解决 (#549)
- `java-build-resolver` — Maven/Gradle 构建错误解决 (#538)
- `java-reviewer` — Java 和 Spring Boot 代码审查 (#528)
- `kotlin-reviewer` — Kotlin/Android/KMP 代码审查 (#309)
- `kotlin-build-resolver` — Kotlin/Gradle 构建错误 (#309)
- `rust-reviewer` — Rust 代码审查 (#523)
- `rust-build-resolver` — Rust 构建错误解决 (#523)
- `docs-lookup` — 文档和 API 参考调查 (#529)

### 新的技能

- `pytorch-patterns` — PyTorch 深度学习工作流 (#550)
- `documentation-lookup` — API 参考和库文档调查 (#529)
- `bun-runtime` — Bun 运行时模式 (#529)
- `nextjs-turbopack` — Next.js Turbopack 工作流 (#529)
- `mcp-server-patterns` — MCP 服务器设计模式 (#531)
- `data-scraper-agent` — AI 驱动的公共数据收集 (#503)
- `team-builder` — 团队组建技能 (#501)
- `ai-regression-testing` — AI 回归测试工作流 (#433)
- `claude-devfleet` — 多 Agent 编排 (#505)
- `blueprint` — 多会话构建计划
- `everything-claude-code` — 自引用 ECC 技能 (#335)
- `prompt-optimizer` — 提示词优化技能 (#418)
- 8 个 Evos 运营领域技能 (#290)
- 3 个 Laravel 技能 (#420)
- VideoDB 技能 (#301)

### 新的命令

- `/docs` — 文档查找 (#530)
- `/aside` — 侧边对话 (#407)
- `/prompt-optimize` — 提示词优化 (#418)
- `/resume-session`、`/save-session` — 会话管理
- 基于检查表的综合评估改进了 `learn-eval`

### 新的规则

- Java 语言规则 (#645)
- PHP 规则包 (#389)
- Perl 语言规则和技能（模式、安全、测试）
- Kotlin/Android/KMP 规则 (#309)
- C++ 语言支持 (#539)
- Rust 语言支持 (#523)

### 基础设施

- 基于清单解析的选择性安装架构（`install-plan.js`、`install-apply.js`）(#509, #512)
- 带查询 CLI 的 SQLite 状态存储，用于跟踪已安装组件 (#510)
- 用于结构化会话记录的会话适配器 (#511)
- 用于自我改进技能的技能进化基础 (#514)
- 确定性评分的编排框架（Orchestration Harness）(#524)
- CI 中的目录计数强制 (#525)
- 所有 109 个技能的安装清单验证 (#537)
- PowerShell 安装程序包装器 (#532)
- 支持 `--target antigravity` 标志的 Antigravity IDE (#332)
- Codex CLI 自定义脚本 (#336)

### 错误修复

- 解决了 6 个文件中的 19 个 CI 测试失败 (#519)
- 修复了安装管道、编排器、修复中的 8 个测试失败 (#564)
- 通过节流、重入保护、尾部采样解决观测器的内存爆炸问题 (#536)
- 修复 Haiku 调用的观测器沙箱访问问题 (#661)
- 修复工作树项目 ID 不匹配问题 (#665)
- 观测器延迟启动逻辑 (#508)
- 观测器 5 层循环防保护 (#399)
- 钩子可移植性和 Windows .cmd 支持
- Biome 钩子优化 — 消除 npx 开销 (#359)
- InsAIts 安全钩子改为可选加入 (#370)
- Windows spawnSync 导出修复 (#431)
- instinct CLI 的 UTF-8 编码修复 (#353)
- 钩子中的密钥清理 (#348)

### 翻译

- 韩语（ko-KR）翻译 — README、Agent、命令、技能、规则 (#392)
- 中文（zh-CN）文档同步 (#428)

### 致谢

- @ymdvsymd — 观测器沙箱和工作树修复
- @pythonstrup — Biome 钩子优化
- @Nomadu27 — InsAIts 安全钩子
- @hahmee — 韩语翻译
- @zdocapp — 中文翻译同步
- @cookiee339 — Kotlin 生态系统
- @pangerlkr — CI 工作流修复
- @0xrohitgarg — VideoDB 技能
- @nocodemf — Evos 运营技能
- @swarnika-cmd — 社区贡献

## 1.8.0 - 2026-03-04

### 亮点

- 以可靠性、评估纪律和自主循环操作为重点的框架优先（Harness-First）发布。
- 钩子运行时支持基于配置文件（Profile）的控制和有针对性的钩子禁用。
- NanoClaw v2 增加了模型路由、技能热加载、分支、搜索、压缩、导出和指标。

### 核心

- 新增命令：`/harness-audit`、`/loop-start`、`/loop-status`、`/quality-gate`、`/model-route`。
- 新增技能：
  - `agent-harness-construction`
  - `agentic-engineering`
  - `ralphinho-rfc-pipeline`
  - `ai-first-engineering`
  - `enterprise-agent-ops`
  - `nanoclaw-repl`
  - `continuous-agent-loop`
- 新增 Agent：
  - `harness-optimizer`
  - `loop-operator`

### 钩子可靠性

- 修复了 SessionStart 路由解析，支持健壮的回退查找。
- 将会话摘要持久化移到 Transcript 负载可用的 `Stop` 阶段。
- 新增质量门（Quality Gate）和成本跟踪器钩子。
- 将脆弱的单行内联钩子替换为专用脚本文件。
- 增加了 `ECC_HOOK_PROFILE` 和 `ECC_DISABLED_HOOKS` 控制。

### 跨平台

- 改进了文档警告逻辑中的 Windows 安全路径处理。
- 增强了观测器循环行为以避免非交互式挂起。

### 备注

- `autonomous-loops` 保留一个版本的兼容性别名；`continuous-agent-loop` 为正式名称。

### 致谢

- 灵感来自 [zarazhangrui](https://github.com/zarazhangrui)
- 灵感来自 [humanplane](https://github.com/humanplane) 的 homunculus
