# 更新日志 (Changelog)

## 未发布 (Unreleased)

### 变更 (Changed)

- 根据新连接器策略 (`docs/MCP-CONNECTOR-POLICY.md`)，默认 MCP 连接器 (connector) 集合缩减为单一连接器 (`chrome-devtools`)。之前的六个默认连接器 (`github`, `context7`, `exa`, `memory`, `playwright`, `sequential-thinking`) 在 2026 年 6 月审计后已被移除：它们的功能已由包装 CLI/REST API 的技能（`github-ops`、`documentation-lookup`、`exa-search`、e2e 技能）或 harness 原生功能（内存、扩展思考、网络搜索）所覆盖。所有六个连接器仍可通过 `mcp-configs/mcp-servers.json` 选择加入。

## 2.0.0 - 2026-06-09

### 新增 (Added)

- Discord 社区上线：包含服务器、GitHub PR/issue/release 信息流、`release-announce.yml` 工作流（公告 + 置顶 + Discussions 交叉发布），以及一个无依赖的社区机器人 (`scripts/discord/ecc-bot.mjs`)，支持 `/ecc`、`/help`、`/skill`、`/docs`、`/release` 命令。
- `orch-*` 编排器 (orchestrator) 技能族及动态工作流团队编排 (dynamic workflow team orchestration)。
- `kubernetes-patterns` 技能、工作树生命周期服务、MCP 清单 (`ecc.mcp.v1`)、codex-worktree 和 opencode 会话适配器 (session adapter)。

### 修复 (Fixed)

- 插件钩子在 Node 21+ 上无声无操作 (`require.main` 在 `node -e` 下未定义)。
- Windows 可靠性修复：`CLAUDE_PLUGIN_ROOT` 规范化、标准输入提示传递、符号链接/chmod 测试防护。
- 会话结束时的 `$` 序列损坏、项目检测边界匹配、安装清单缺口、损坏的旧版垫片截断。

### 变更 (Changed)

- 版本升级至稳定的 2.0.0，涵盖包、插件、市场、OpenCode 和 agent 元数据。
- 缩小了默认 OpenCode 安装范围；`rules/zh` 已从始终加载的默认安装中移除。

## 2.0.0-rc.1 - 2026-04-28

### 亮点 (Highlights)

- 为 Hermes 操作者 (operator) 故事添加了公开的 ECC 2.0 发布候选版本 (release-candidate) 范围。
- 将 ECC 记录为跨 Claude Code、Codex、Cursor、OpenCode 和 Gemini 的可复用跨 harness 基础平台 (reusable cross-harness substrate)。
- 添加了经过清理的 Hermes 导入技能范围，而非发布私有操作者状态。

### 发布范围 (Release Surface)

- 更新了包、插件、市场、OpenCode、agent 和 README 元数据至 `2.0.0-rc.1`。
- 新增了 `docs/releases/2.0.0-rc.1/` 目录，包含发布说明、社交媒体草稿、上线清单、交接说明和演示提示词。
- 新增了 `docs/architecture/cross-harness.md` 及 ECC/Hermes 边界的回归测试覆盖。
- 暂时保持 `ecc2/` 版本独立；除非发布工程团队另有决定，它仍是阿尔法 (alpha) 控制面板脚手架。

### 说明 (Notes)

- 这是一个发布候选版本，并非完整 ECC 2.0 控制面板路线图的通用可用性 (GA) 声明。
- 预发布 npm 发布应使用 `next` 分发标签，除非发布工程团队明确另有选择。

## 1.10.0 - 2026-04-05

### 亮点 (Highlights)

- 经过数周的开源增长和积压合并后，公开发布范围与实时仓库同步。
- 操作者工作流通道扩展了语音、图谱排序、计费、工作区和出站技能。
- 媒体生成通道扩展了 Manim 和以 Remotion 为先的发布工具。
- ECC 2.0 阿尔法控制面板二进制文件现可从 `ecc2/` 本地构建，并暴露了首个可用的 CLI/TUI 界面。

### 发布范围 (Release Surface)

- 更新了插件、市场、Codex、OpenCode 和 agent 元数据至 `1.10.0`。
- 将已发布数量与实时开源范围同步：38 个 agent、156 个技能、72 个命令。
- 刷新了顶级的面向安装的文档和市场描述，以匹配当前仓库状态。

### 新增工作流通道 (New Workflow Lanes)

- `brand-voice` — 基于规范来源的写作风格系统。
- `social-graph-ranker` — 加权暖引荐图谱排序原语。
- `connections-optimizer` — 在图谱排序基础上的网络修剪/添加工作流。
- `customer-billing-ops`、`google-workspace-ops`、`project-flow-ops`、`workspace-surface-audit`。
- `manim-video`、`remotion-video-creation`、`nestjs-patterns`。

### ECC 2.0 阿尔法版 (ECC 2.0 Alpha)

- `cargo build --manifest-path ecc2/Cargo.toml` 在仓库基线 (baseline) 上通过。
- `ecc-tui` 当前暴露了 `dashboard`、`start`、`sessions`、`status`、`stop`、`resume` 和 `daemon` 命令。
- 阿尔法版是真实可用的，可用于本地实验，但更广泛的控制面板路线图仍不完整，不应被视为通用可用性 (GA)。

### 说明 (Notes)

- Claude 插件仍然受平台级规则分发限制的约束；选择性安装 / 开源路径仍然是最可靠的完整安装方式。
- 本次发布是仓库范围修正和生态系统同步，并非声称完整 ECC 2.0 路线图已完成。

## 1.9.0 - 2026-03-20

### 亮点 (Highlights)

- 选择性安装架构 (selective install architecture)，采用清单驱动流水线和 SQLite 状态存储。
- 语言覆盖扩展至 10+ 生态系统，新增 6 个 agent 和语言特定规则。
- 观察者 (Observer) 可靠性通过内存限制、沙箱修复和 5 层循环防护得到强化。
- 自改进技能基础，具备技能进化和会话适配器。

### 新增 Agent (New Agents)

- `typescript-reviewer` — TypeScript/JavaScript 代码审查专家 (#647)
- `pytorch-build-resolver` — PyTorch 运行时、CUDA 和训练错误解析 (#549)
- `java-build-resolver` — Maven/Gradle 构建错误解析 (#538)
- `java-reviewer` — Java 和 Spring Boot 代码审查 (#528)
- `kotlin-reviewer` — Kotlin/Android/KMP 代码审查 (#309)
- `kotlin-build-resolver` — Kotlin/Gradle 构建错误解析 (#309)
- `rust-reviewer` — Rust 代码审查 (#523)
- `rust-build-resolver` — Rust 构建错误解析 (#523)
- `docs-lookup` — 文档和 API 参考研究 (#529)

### 新增技能 (New Skills)

- `pytorch-patterns` — PyTorch 深度学习工作流 (#550)
- `documentation-lookup` — API 参考和库文档研究 (#529)
- `bun-runtime` — Bun 运行时模式 (#529)
- `nextjs-turbopack` — Next.js Turbopack 工作流 (#529)
- `mcp-server-patterns` — MCP 服务器设计模式 (#531)
- `data-scraper-agent` — 人工智能驱动的公共数据收集 (#503)
- `team-builder` — 团队组合技能 (#501)
- `ai-regression-testing` — AI 回归测试工作流 (#433)
- `claude-devfleet` — 多 agent 编排 (#505)
- `blueprint` — 多会话构建规划
- `everything-claude-code` — 自指 ECC 技能 (#335)
- `prompt-optimizer` — 提示词优化技能 (#418)
- 8 个 Evos 运营领域技能 (#290)
- 3 个 Laravel 技能 (#420)
- VideoDB 技能 (#301)

### 新增命令 (New Commands)

- `/docs` — 文档查询 (#530)
- `/aside` — 侧边对话 (#407)
- `/prompt-optimize` — 提示词优化 (#418)
- `/resume-session`、`/save-session` — 会话管理
- `learn-eval` 改进，新增基于清单的整体评估

### 新增规则 (New Rules)

- Java 语言规则 (#645)
- PHP 规则包 (#389)
- Perl 语言规则和技能（模式、安全性、测试）
- Kotlin/Android/KMP 规则 (#309)
- C++ 语言支持 (#539)
- Rust 语言支持 (#523)

### 基础设施 (Infrastructure)

- 选择性安装架构，带清单解析 (`install-plan.js`、`install-apply.js`) (#509, #512)
- SQLite 状态存储，带查询 CLI 用于跟踪已安装组件 (#510)
- 会话适配器，用于结构化会话记录 (#511)
- 技能进化基础，用于自改进技能 (#514)
- 编排 harness，带确定性评分 (#524)
- CI 中的目录计数强制检查 (#525)
- 所有 109 个技能的安装清单验证 (#537)
- PowerShell 安装器包装器 (#532)
- 通过 `--target antigravity` 标志支持 Antigravity IDE (#332)
- Codex CLI 定制脚本 (#336)

### Bug 修复 (Bug Fixes)

- 修复了 6 个文件中的 19 个 CI 测试失败 (#519)
- 修复了安装流水线、编排器和修复中的 8 个测试失败 (#564)
- 观察者内存爆炸问题，通过限制、重入防护和尾部采样解决 (#536)
- 修复观察者在 Haiku 调用中的沙箱访问问题 (#661)
- 修复工作树项目 ID 不匹配问题 (#665)
- 观察者延迟启动逻辑 (#508)
- 观察者 5 层循环防护 (#399)
- Hook 可移植性和 Windows .cmd 支持
- Biome hook 优化 — 消除了 npx 开销 (#359)
- InsAIts 安全钩子改为可选加入 (#370)
- Windows spawnSync 导出修复 (#431)
- 直觉 CLI 的 UTF-8 编码修复 (#353)
- 钩子中的机密擦除 (#348)

### 翻译 (Translations)

- 韩语 (ko-KR) 翻译 — README、agent、命令、技能、规则 (#392)
- 中文 (zh-CN) 文档同步 (#428)

### 致谢 (Credits)

- @ymdvsymd — 观察者沙箱和工作树修复
- @pythonstrup — Biome hook 优化
- @Nomadu27 — InsAIts 安全钩子
- @hahmee — 韩语翻译
- @zdocapp — 中文翻译同步
- @cookiee339 — Kotlin 生态系统
- @pangerlkr — CI 工作流修复
- @0xrohitgarg — VideoDB 技能
- @nocodemf — Evos 运营技能
- @swarnika-cmd — 社区贡献

## 1.8.0 - 2026-03-04

### 亮点 (Highlights)

- 以 harness 为先的发布，专注于可靠性、评估纪律和自主循环操作。
- Hook 运行时现支持基于配置文件的控制和目标性钩子禁用。
- NanoClaw v2 新增模型路由、技能热加载、分支、搜索、压缩、导出和指标。

### 核心 (Core)

- 新增命令：`/harness-audit`、`/loop-start`、`/loop-status`、`/quality-gate`、`/model-route`。
- 新增技能：
  - `agent-harness-construction`
  - `agentic-engineering`
  - `ralphinho-rfc-pipeline`
  - `ai-first-engineering`
  - `enterprise-agent-ops`
  - `nanoclaw-repl`
  - `continuous-agent-loop`
- 新增 agent：
  - `harness-optimizer`
  - `loop-operator`

### Hook 可靠性 (Hook Reliability)

- 修复了 SessionStart 根目录解析问题，采用了稳健的 fallback 搜索。
- 将会话摘要持久化移至 `Stop` 阶段，此时转录负载 (payload) 可用。
- 新增了 quality-gate 和 cost-tracker 钩子。
- 替换了脆弱的单行内联钩子为专用脚本文件。
- 新增了 `ECC_HOOK_PROFILE` 和 `ECC_DISABLED_HOOKS` 控制。

### 跨平台 (Cross-Platform)

- 改进了文档警告逻辑中的 Windows 安全路径处理。
- 强化了观察者循环行为，避免非交互式挂起。

### 说明 (Notes)

- `autonomous-loops` 作为一个兼容性别名保留一个版本；`continuous-agent-loop` 是规范名称。

### 致谢 (Credits)

- 灵感来源于 [zarazhangrui](https://github.com/zarazhangrui)
- homunculus 灵感来源于 [humanplane](https://github.com/humanplane)
