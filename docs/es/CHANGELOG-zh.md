# 变更日志

## 2.0.0-rc.1 - 2026-04-28

### 亮点

- 为 Hermes 操作员历史增加了 ECC 2.0 候选发布版的公共表面。
- 将 ECC 记录为 Claude Code、Codex、Cursor、OpenCode 和 Gemini 的可复用跨平台 (cross-harness) 基础层。
- 增加了清理后的 Hermes 导入 skill 表面，而非发布私有操作员状态。

### 发布表面

- 更新了包、插件、市场、OpenCode、代理和 README 的元数据至 `2.0.0-rc.1`。
- 新增 `docs/releases/2.0.0-rc.1/`，包含发布说明、社交媒体草稿、发布清单、迁移说明和演示提示词。
- 新增 `docs/architecture/cross-harness.md` 以及 ECC/Hermes 边界的回归覆盖。
- `ecc2/` 的版本管理暂时保持独立；除非发布工程另有决定，否则它仍是控制平面的 alpha 脚手架。

### 说明

- 这是一个候选发布版，并非 ECC 2.0 完整控制平面路线图的 GA 声明。
- 预发布版的 npm 发布应使用 `next` 分发标签，除非发布工程明确选择其他方案。

## 1.10.0 - 2026-04-05

### 亮点

- 公共发布表面与活跃仓库同步，经过数周的 OSS 增长和积压合并。
- 扩展了操作员工作流通道，新增语音、图谱排序、计费、工作区和输出相关 skill。
- 扩展了媒体生成通道，新增基于 Manim 和 Remotion 的发布工具。
- ECC 2.0 alpha 控制平面二进制文件现已可从 `ecc2/` 本地编译，并暴露出首批可用的 CLI/TUI 表面。

### 发布表面

- 更新了插件、市场、Codex、OpenCode 和代理的元数据至 `1.10.0`。
- 同步公开发布数量与活跃 OSS 表面：38 个代理、156 个 skill、72 个命令。
- 更新了顶层安装文档和市场描述以匹配仓库当前状态。

### 新增工作流通道

- `brand-voice` — 从规范来源衍生的写作风格系统。
- `social-graph-ranker` — 加权暖启动图谱排序原语。
- `connections-optimizer` — 基于图谱排序的网络修剪/添加工作流。
- `customer-billing-ops`、`google-workspace-ops`、`project-flow-ops`、`workspace-surface-audit`。
- `manim-video`、`remotion-video-creation`、`nestjs-patterns`。

### ECC 2.0 Alpha

- `cargo build --manifest-path ecc2/Cargo.toml` 在仓库基线中通过。
- `ecc-tui` 目前暴露 `dashboard`、`start`、`sessions`、`status`、`stop`、`resume` 和 `daemon`。
- alpha 版本是真实的，可用于本地实验，但更广泛的控制平面路线图仍不完整，不应视为 GA。

### 说明

- Claude 插件仍受平台级规则分发限制的约束；选择性安装/OSS 路径仍然是最可靠的完整安装方式。
- 本次发布是对仓库表面的修正和生态系统同步，并非 ECC 2.0 完整路线图已完成的声明。

## 1.9.0 - 2026-03-20

### 亮点

- 选择性安装架构，基于清单的流水线和 SQLite 状态存储。
- 语言覆盖扩展到 10 多个生态系统，新增 6 个代理和语言特定规则。
- 观察者可靠性增强：内存限流、沙箱修复和 5 层循环防护。
- 为自我改进型 skill 奠定基础，支持 skill 演进和会话适配器。

### 新增代理

- `typescript-reviewer` — TypeScript/JavaScript 代码审查专家 (#647)
- `pytorch-build-resolver` — PyTorch 运行时、CUDA 和训练错误解决 (#549)
- `java-build-resolver` — Maven/Gradle 构建错误解决 (#538)
- `java-reviewer` — Java 和 Spring Boot 代码审查 (#528)
- `kotlin-reviewer` — Kotlin/Android/KMP 代码审查 (#309)
- `kotlin-build-resolver` — Kotlin/Gradle 构建错误 (#309)
- `rust-reviewer` — Rust 代码审查 (#523)
- `rust-build-resolver` — Rust 构建错误解决 (#523)
- `docs-lookup` — 文档研究和 API 参考 (#529)

### 新增 Skill

- `pytorch-patterns` — 使用 PyTorch 的深度学习工作流 (#550)
- `documentation-lookup` — API 参考和库文档研究 (#529)
- `bun-runtime` — Bun 运行时模式 (#529)
- `nextjs-turbopack` — 使用 Next.js 的 Turbopack 工作流 (#529)
- `mcp-server-patterns` — MCP 服务器设计模式 (#531)
- `data-scraper-agent` — AI 辅助的公共数据收集 (#503)
- `team-builder` — 团队组合 skill (#501)
- `ai-regression-testing` — AI 回归测试工作流 (#433)
- `claude-devfleet` — 多代理编排 (#505)
- `blueprint` — 多会话构建规划
- `everything-claude-code` — ECC 自引用 skill (#335)
- `prompt-optimizer` — 提示词优化 skill (#418)
- 8 个 Evos 运营领域 skill (#290)
- 3 个 Laravel skill (#420)
- VideoDB skill (#301)

### 新增命令

- `/docs` — 文档搜索 (#530)
- `/aside` — 侧边对话 (#407)
- `/prompt-optimize` — 提示词优化 (#418)
- `/resume-session`、`/save-session` — 会话管理
- `learn-eval` 改进，新增基于清单的整体判定

### 新增规则

- Java 语言规则 (#645)
- PHP 规则包 (#389)
- Perl 语言规则和 skill（模式、安全、测试）
- Kotlin/Android/KMP 规则 (#309)
- C++ 语言支持 (#539)
- Rust 语言支持 (#523)

### 基础设施

- 选择性安装架构，含清单解析 (`install-plan.js`、`install-apply.js`) (#509, #512)
- SQLite 状态存储，含可查询 CLI，用于跟踪已安装组件 (#510)
- 会话适配器，支持结构化会话录制 (#511)
- 自我改进型 skill 演进基础 (#514)
- 确定性评分配置的编排框架 (#524)
- CI 中的目录计数应用 (#525)
- 所有 109 个 skill 的安装清单验证 (#537)
- PowerShell 安装包装器 (#532)
- 通过 `--target antigravity` 标志支持 Antigravity IDE (#332)
- Codex CLI 自定义脚本 (#336)

### 错误修复

- 修复了 6 个文件中的 19 个 CI 测试失败 (#519)
- 修复了安装流水线、编排器和修复中的 8 个测试失败 (#564)
- 观察者内存爆炸问题：限流、重入防护和队列采样 (#536)
- 修复观察者沙箱访问问题，支持 Haiku 调用 (#661)
- 修复 worktree 中的项目 ID 不匹配 (#665)
- 观察者延迟启动逻辑 (#508)
- 观察者 5 层循环预防防护 (#399)
- 钩子可移植性和 Windows .cmd 支持
- Biome 钩子优化 — 消除了 npx 开销 (#359)
- InsAIts 安全钩子改为可选加入 (#370)
- 修复 Windows 上 spawnSync 的导出问题 (#431)
- 修复 instints CLI 的 UTF-8 编码问题 (#353)
- 钩子中的密钥清理 (#348)

### 翻译

- 韩语翻译 (ko-KR) — README、代理、命令、skill、规则 (#392)
- 中文文档同步 (zh-CN) (#428)

### 致谢

- @ymdvsymd — 观察者沙箱和 worktree 修复
- @pythonstrup — Biome 钩子优化
- @Nomadu27 — InsAIts 安全钩子
- @hahmee — 韩语翻译
- @zdocapp — 中文文档同步
- @cookiee339 — Kotlin 生态系统
- @pangerlkr — CI 工作流修复
- @0xrohitgarg — VideoDB skill
- @nocodemf — Evos 运营 skill
- @swarnika-cmd — 社区贡献

## 1.8.0 - 2026-03-04

### 亮点

- 首个以平台 (harness) 为中心的发布，专注于可靠性、评估纪律和自主循环操作。
- 钩子运行时现在支持基于配置文件的控制以及选择性钩子禁用。
- NanoClaw v2 新增模型路由、skill 热加载、分支、搜索、压缩、导出和指标功能。

### 核心

- 新增命令：`/harness-audit`、`/loop-start`、`/loop-status`、`/quality-gate`、`/model-route`。
- 新增 skill：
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

### 钩子可靠性

- 修复了 SessionStart 根目录解析问题，提供稳健的回退搜索。
- 将会话摘要持久化移至 `Stop` 阶段，此时转录负载可用。
- 新增 quality-gate 和 cost-tracker 钩子。
- 将脆弱的单行内联钩子替换为专用脚本文件。
- 新增 `ECC_HOOK_PROFILE` 和 `ECC_DISABLED_HOOKS` 控制。

### 跨平台

- 改进了增强文档警告逻辑中的 Windows 安全路径处理。
- 加强了观察者循环行为以防止非交互式阻塞。

### 说明

- `autonomous-loops` 作为兼容性别名保留一个发布周期；`continuous-agent-loop` 是规范名称。

### 致谢

- 灵感来自 [zarazhangrui](https://github.com/zarazhangrui)
- homunculus 灵感来自 [humanplane](https://github.com/humanplane)
