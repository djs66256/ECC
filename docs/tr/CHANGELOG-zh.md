# 变更日志 (Değişiklik Günlüğü)

## 2.0.0-rc.1 - 2026-04-28

### 亮点 (Öne Çıkanlar)

- 为 Hermes 操作员故事添加了通用 ECC 2.0 发布候选版 (Release Candidate) 表面。
- ECC 被记录为可在 Claude Code、Codex、Cursor、OpenCode 和 Gemini 间重复使用的跨框架基础设施 (Cross-Harness Infrastructure)。
- 新增导出经过清理的 (Sanitized) Hermes 导入能力，而非发布原始操作员状态 (Operator State)。

### 发布面 (Sürüm Yüzeyi)

- 包、插件、市场 (Marketplace)、OpenCode、代理 (Agent) 和 README 元数据更新为 `2.0.0-rc.1`。
- 发布说明、社交媒体草稿、启动检查清单 (Launch Checklist)、交接文档 (Handoff Notes) 和演示提示词 (Demo Prompts) 归档至 `docs/releases/2.0.0-rc.1/`。
- 为 ECC/Hermes 边界添加了 `docs/architecture/cross-harness.md` 和回归测试覆盖范围。
- `ecc2/` 版本保持独立；除非版本工程部另有决定，否则仍作为 alpha 控制平面 (Control-Plane) 脚手架 (Scaffold)。

### 说明 (Notlar)

- 这是一个发布候选版；并不声称完全实现 ECC 2.0 控制平面路线图 (Roadmap)。
- 除非版本工程部另有决定，预发布 npm 发布应使用 `next` 分发标签 (Dist-Tag)。

## 1.10.0 - 2026-04-05

### 亮点 (Öne Çıkanlar)

- 通用仓库表面 (Repo Surface) 在数周的开源增长和积压合并 (Backlog Merge) 后与在线仓库同步。
- 操作员工作流管线 (Operator Workflow Pipeline) 通过语音 (Voice)、图排名 (Graph-Ranking)、计费 (Billing)、工作空间 (Workspace) 和对外 (Outbound) 技能进行了扩展。
- 媒体生产管线通过面向 Manim 和 Remotion 的发布工具进行了扩展。
- ECC 2.0 alpha 控制平面二进制文件现在通过 `ecc2/` 在本地构建，并提供了首个可用的 CLI/TUI 界面。

### 发布面 (Sürüm Yüzeyi)

- 插件、市场、Codex、OpenCode 和代理元数据更新为 `1.10.0`。
- 发布的统计数与在线 OSS 表面保持一致：38 个代理、156 个技能、72 个命令。
- 顶级安装文档和市场描述与当前仓库状态保持一致。

### 说明 (Notlar)

- Claude 插件受平台级规则分发限制；选择性安装 (Selective Install) / OSS 途径仍是最可靠的完整安装方式。
- 此版本是一次仓库表面修正和生态系统同步；并不声称完整实现 ECC 2.0 路线图。

## 1.9.0 - 2026-03-20

### 亮点 (Öne Çıkanlar)

- 基于清单 (Manifest) 的管线 (Pipeline) 和 SQLite 状态存储 (State Store) 实现的选择性安装架构。
- 通过 6 个新代理和语言特定规则扩展到 10 多个生态系统。
- 通过内存缩减、沙箱 (Sandbox) 修复和 5 层循环保护加固的 Observer 可靠性。
- 基于技能演化 (Skill Evolution) 和会话适配器 (Session Adapter) 的自我改进技能基础。

### 新增代理 (Yeni Ajanlar)

- `typescript-reviewer` — TypeScript/JavaScript 代码审查专家 (#647)
- `pytorch-build-resolver` — PyTorch 运行时、CUDA 和训练错误解决 (#549)
- `java-build-resolver` — Maven/Gradle 构建错误解决 (#538)
- `java-reviewer` — Java 和 Spring Boot 代码审查 (#528)
- `kotlin-reviewer` — Kotlin/Android/KMP 代码审查 (#309)
- `kotlin-build-resolver` — Kotlin/Gradle 构建错误解决 (#309)
- `rust-reviewer` — Rust 代码审查 (#523)
- `rust-build-resolver` — Rust 构建错误解决 (#523)
- `docs-lookup` — 文档和 API 参考研究 (#529)

### 新增技能 (Yeni Beceriler)

- `pytorch-patterns` — PyTorch 深度学习工作流 (#550)
- `documentation-lookup` — API 参考和库文档研究 (#529)
- `bun-runtime` — Bun 运行时模式 (#529)
- `nextjs-turbopack` — Next.js Turbopack 工作流 (#529)
- `mcp-server-patterns` — MCP 服务器设计模式 (#531)
- `data-scraper-agent` — AI 驱动的通用数据收集 (#503)
- `team-builder` — 团队组合技能 (#501)
- `ai-regression-testing` — AI 回归测试工作流 (#433)
- `claude-devfleet` — 多代理编排 (Multi-Agent Orchestration) (#505)
- `blueprint` — 多会话结构规划
- `everything-claude-code` — 自引用的 ECC 技能 (#335)
- `prompt-optimizer` — 提示词优化技能 (#418)
- 8 个 Evos 操作领域技能 (#290)
- 3 个 Laravel 技能 (#420)
- VideoDB 技能 (#301)

### 新增命令 (Yeni Komutlar)

- `/docs` — 文档搜索 (#530)
- `/aside` — 旁路对话 (#407)
- `/prompt-optimize` — 提示词优化 (#418)
- `/resume-session`、`/save-session` — 会话管理
- 基于检查清单 (Checklist) 的整体决策 (Holistic Decision) 对 `learn-eval` 进行的改进

### 新增规则 (Yeni Kurallar)

- Java 语言规则 (#645)
- PHP 规则包 (#389)
- Perl 语言规则和技能（模式、安全、测试）
- Kotlin/Android/KMP 规则 (#309)
- C++ 语言支持 (#539)
- Rust 语言支持 (#523)

### 基础设施 (Altyapı)

- 通过清单解析实现的选择性安装架构 (`install-plan.js`、`install-apply.js`) (#509、#512)
- 用于跟踪已安装组件的 SQLite 状态存储 (State Store) 及查询 CLI (#510)
- 用于结构化会话记录的会话适配器 (#511)
- 用于自我改进技能的技能演化基础 (#514)
- 具有确定性评分的编排框架 (Orchestration Harness) (#524)
- CI 中的目录计数检查 (#525)
- 所有 109 个技能的安装清单验证 (#537)
- PowerShell 安装程序包装器 (Installer Wrapper) (#532)
- 通过 `--target antigravity` 标志支持的 Antigravity IDE (#332)
- Codex CLI 自定义脚本 (#336)

### 错误修复 (Hata Düzeltmeleri)

- 解决 6 个文件中的 19 个 CI 测试错误 (#519)
- 修复安装管线 (Install Pipeline)、编排器 (Orchestrator) 和修复 (Repair) 中的 8 个测试错误 (#564)
- 通过缩减、重入保护 (Re-entry Protection) 和尾部采样 (Tail Sampling) 解决 Observer 内存爆炸问题 (#536)
- 修复 Haiku 调用的 Observer 沙箱 (Sandbox) 访问问题 (#661)
- 修复工作树 (Worktree) 项目 ID 不匹配问题 (#665)
- Observer 延迟启动 (Lazy-Start) 逻辑 (#508)
- Observer 5 层循环预防保护 (#399)
- Hook 可移植性和 Windows .cmd 支持
- Biome hook 优化 — 消除 npx 开销 (#359)
- InsAIts 安全 hook 改为选择加入 (Opt-In) (#370)
- Windows spawnSync 导出修复 (#431)
- instinct CLI 的 UTF-8 编码修复 (#353)
- Hook 中的敏感信息清理 (Secret Scrubbing) (#348)

### 翻译 (Çeviriler)

- 韩语 (ko-KR) 翻译 — README、代理、命令、技能、规则 (#392)
- 中文 (zh-CN) 文档同步 (#428)

### 贡献者 (Katkıda Bulunanlar)

- @ymdvsymd — observer sandbox 和工作树修复
- @pythonstrup — biome hook 优化
- @Nomadu27 — InsAIts 安全 hook
- @hahmee — 韩语翻译
- @zdocapp — 中文翻译同步
- @cookiee339 — Kotlin 生态系统
- @pangerlkr — CI 工作流修复
- @0xrohitgarg — VideoDB 技能
- @nocodemf — Evos 操作技能
- @swarnika-cmd — 社区贡献

## 1.8.0 - 2026-03-04

### 亮点 (Öne Çıkanlar)

- 以框架 (Harness) 优先的版本，专注于可靠性、评估纪律 (Eval Discipline) 和自主循环 (Autonomous Loop) 操作。
- Hook 运行时 (Runtime) 现在支持基于配置文件 (Profile) 的控制和针对性 Hook 禁用。
- NanoClaw v2 新增了模型路由 (Model Routing)、技能热加载 (Skill Hot-Load)、分支 (Branching)、搜索 (Search)、压缩 (Compression)、导出 (Export) 和指标 (Metrics)。

### 核心 (Çekirdek)

- 新增命令：`/harness-audit`、`/loop-start`、`/loop-status`、`/quality-gate`、`/model-route`。
- 新增技能：
  - `agent-harness-construction`
  - `agentic-engineering`
  - `ralphinho-rfc-pipeline`
  - `ai-first-engineering`
  - `enterprise-agent-ops`
  - `nanoclaw-repl`
  - `continuous-agent-loop`
- 新增代理：
  - `harness-optimizer`
  - `loop-operator`

### Hook 可靠性 (Hook Güvenilirliği)

- 修复了通过稳健后备搜索 (Fallback Search) 实现的 SessionStart 根解析 (Root Resolution)。
- 会话摘要持久化移至 `Stop`，此时转录负载 (Transcript Payload) 可用。
- 新增了质量门 (Quality-Gate) 和成本跟踪 (Cost-Tracker) hook。
- 将脆弱的内联 (Inline) hook 单行脚本替换为专用脚本文件。
- 新增 `ECC_HOOK_PROFILE` 和 `ECC_DISABLED_HOOKS` 控制。

### 跨平台 (Platformlar Arası)

- 改进了文档警告逻辑中的 Windows 安全路径处理。
- 加固了 Observer 循环行为以防止非交互式卡死。

### 说明 (Notlar)

- `autonomous-loops` 作为一个版本的兼容性别名 (Compatibility Alias) 保留；`continuous-agent-loop` 是规范名称 (Canonical Name)。

### 贡献者 (Katkıda Bulunanlar)

- 灵感来自 [zarazhangrui](https://github.com/zarazhangrui)
- 受 [humanplane](https://github.com/humanplane) 的 homunculus 启发
