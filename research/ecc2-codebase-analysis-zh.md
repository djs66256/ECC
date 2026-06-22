# ECC2 代码库研究报告 (ECC2 Codebase Research Report)

**日期：** 2026-03-26
**主题：** `ecc-tui` v0.1.0 — 智能体化 IDE 控制平面 (Agentic IDE Control Plane)
**总行数：** 15 个 `.rs` 文件共计 4,417 行

## 1. 架构概览 (Architecture Overview)

ECC2 是一个用 Rust 编写的 TUI 应用程序，用于编排 AI 编码智能体会话。它使用了以下技术：
- **ratatui 0.29** + **crossterm 0.28** 提供终端 UI
- **rusqlite 0.32**（bundled 模式）实现本地状态持久化
- **tokio 1**（full 特性）实现异步运行时
- **clap 4**（derive 模式）提供 CLI

### 模块分解 (Module Breakdown)

| 模块 (Module) | 行数 (Lines) | 用途 (Purpose) |
|--------|------:|---------|
| `session/` | 1,974 | 会话生命周期、持久化、运行时、输出 |
| `tui/` | 1,613 | 仪表盘、应用循环、自定义控件 |
| `observability/` | 409 | 工具调用风险评分与日志记录 |
| `config/` | 144 | 配置（TOML 文件） |
| `main.rs` | 142 | CLI 入口点 |
| `worktree/` | 99 | Git 工作树管理 |
| `comms/` | 36 | 智能体间消息传递（仅发送） |

### 关键架构模式 (Key Architectural Patterns)

- **DbWriter 线程** — 位于 `session/runtime.rs`，是一个专用的操作系统线程，通过 `mpsc::unbounded_channel` 配合一次性确认机制，在异步上下文中执行 SQLite 写操作。这是解决"异步中操作 SQLite"问题的干净方案。
- **会话状态机** — 具有强制状态转换规则：`Pending -> {Running, Failed, Stopped}`，`Running -> {Idle, Completed, Failed, Stopped}` 等。
- **环形缓冲区** — 用于会话输出，每个会话限制 `OUTPUT_BUFFER_LIMIT = 1000` 行并支持自动淘汰。
- **工具调用风险评分** — 四维分析（基础工具风险、文件敏感性、影响范围、不可逆性），生成 0.0–1.0 的综合评分，并附带建议操作（允许/审查/要求确认/阻止）。

## 2. 代码质量指标 (Code Quality Metrics)

| 指标 (Metric) | 值 (Value) |
|--------|-------|
| 总行数 | 4,417 |
| 测试函数数 | 29 |
| `unwrap()` 调用次数 | 3 |
| `unsafe` 代码块数 | 0 |
| TODO/FIXME 注释数 | 0 |
| 最大文件大小 | 1,273 行（`dashboard.rs`） |

**评估：** 代码库整体干净。仅有 3 处 `unwrap()` 调用（2 处位于测试中，1 处位于 config 的 `default()` 中），`unsafe` 代码块为零，所有模块均正确使用了 `anyhow::Result` 进行错误传播。`dashboard.rs` 文件有 1,273 行，超过了仓库 800 行的最大文件指导线，但在当前范围内仍可管理。

## 3. 已识别的差距 (Identified Gaps)

### 3.1 通信模块 (Comms) — 有发送无接收

`comms/mod.rs`（36 行）实现了 `send()` 但没有 `receive()`、`poll()`、`inbox()` 或 `subscribe()`。`messages` 表已在 SQLite 中存在，但没有任何代码从中读取数据。智能体间消息传递功能只完成了一半。

**影响：** 智能体之间无法协调工作。`TaskHandoff`（任务移交）、`Query`（查询）、`Response`（响应）和 `Conflict`（冲突）等消息类型已经定义，但无法使用。

### 3.2 新建会话对话框 — 存根状态

`dashboard.rs:495` — `new_session()` 函数记录了 `"New session dialog requested"` 日志，但没有任何实际操作。用户必须通过 CLI（`ecc start --task "..."`）创建会话；TUI 仪表盘无法做到这一点。

### 3.3 仅支持单一智能体

`session/manager.rs` — `agent_program()` 函数仅支持 `"claude"`。CLI 接受 `--agent` 参数，但任何非 `"claude"` 的值都会失败。不支持 codex、opencode 或自定义智能体。

### 3.4 配置 — 仅支持文件读取

`Config::load()` 只能读取 `~/.claude/ecc2.toml`。实现中缺少环境变量覆盖支持（例如 `ECC_DB_PATH`、`ECC_WORKTREE_ROOT`）以及用于配置的 CLI 标志。

### 3.5 潜在的遗留依赖：`git2`

`git2 = "0.20"` 仍在 `Cargo.toml` 中声明，但 `worktree` 模块实际是通过调用 `git` CLI 来工作的。这使得 `git2` 成为一个强烈建议移除的候选依赖，而非已完成清理的状态。

### 3.6 缺少指标聚合

`SessionMetrics` 记录了每个会话的令牌数、成本、时长、工具调用次数和文件变更数。但没有聚合视图：跨会话的总成本、平均会话时长、按使用频率排序的工具等。仪表盘中的指标面板仅显示单个会话的详细信息。

### 3.7 守护进程 — 无健康报告

`session/daemon.rs` 运行一个无限循环来检查会话超时。没有健康检查端点、没有日志轮转、没有 PID 文件、没有用于优雅关闭的信号处理。在守护进程模式下按 `Ctrl+C` 会以不干净的方式终止进程。

## 4. 测试覆盖分析 (Test Coverage Analysis)

10 个源模块中共有 34 个测试函数：

| 模块 (Module) | 测试数 (Tests) | 覆盖重点 (Coverage Focus) |
|--------|------:|----------------|
| `main.rs` | 1 | CLI 解析 |
| `config/mod.rs` | 5 | 默认值、反序列化、遗留配置回退 |
| `observability/mod.rs` | 5 | 风险评分、持久化、分页 |
| `session/daemon.rs` | 2 | 崩溃恢复 / 活跃度处理 |
| `session/manager.rs` | 4 | 会话生命周期、恢复、停止、最新状态 |
| `session/output.rs` | 2 | 环形缓冲区、广播 |
| `session/runtime.rs` | 1 | 输出捕获持久化/事件 |
| `session/store.rs` | 3 | 缓冲区窗口、迁移、状态转换 |
| `tui/dashboard.rs` | 8 | 渲染、选择、面板导航、滚动 |
| `tui/widgets.rs` | 3 | 令牌计量表渲染与阈值 |

**直接的覆盖缺口：**
- `comms/mod.rs` — 0 个测试
- `worktree/mod.rs` — 0 个测试

核心的 I/O 密集型路径现在不再是完全没有测试覆盖了：`manager.rs`、`runtime.rs` 和 `daemon.rs` 各自有针对性的测试。剩余的缺口主要体现在广度而非完全缺失上，特别是 `comms/`、`worktree/` 以及更多对抗性进程/工作树故障场景。

## 5. 安全观察 (Security Observations)

- **代码中无硬编码密钥。** 配置从 TOML 文件读取，没有硬编码的凭据。
- **进程创建** 使用了 `tokio::process::Command` 并显式指定了 `Stdio::piped()` — 不存在 shell 注入向量。
- **风险评分** 是一个强大的功能 — 能够捕捉 `rm -rf`、`git push --force origin main`、对 `.env`/密钥等文件的访问。
- **会话任务字符串未做输入净化。** 任务字符串被直接传递给 `claude --print`。如果任务中包含 shell 元字符，则可能根据 `Command` 对参数引号的处理方式而被利用。目前是安全的（参数不会被 shell 解释），但仍值得审计。

## 6. 依赖健康度 (Dependency Health)

| Crate | 当前版本 (Version) | 最新版本 (Latest) | 备注 (Notes) |
|-------|---------|--------|-------|
| ratatui | 0.29 | **0.30.0** | 有可用更新 |
| crossterm | 0.28 | **0.29.0** | 有可用更新 |
| rusqlite | 0.32 | **0.39.0** | 有可用更新 |
| tokio | 1 | **1.50.0** | 有可用更新 |
| serde | 1 | **1.0.228** | 有可用更新 |
| clap | 4 | **4.6.0** | 有可用更新 |
| chrono | 0.4 | **0.4.44** | 有可用更新 |
| uuid | 1 | **1.22.0** | 有可用更新 |

`git2` 仍然出现在 `Cargo.toml` 中，尽管 `worktree` 模块是通过调用 `git` CLI 来工作的。多个其他依赖也已过时。建议在下个版本发布前要么移除 `git2`，要么开始实际使用它。

## 7. 建议（按优先级排序）(Recommendations, Prioritized)

### P0 — 速赢项 (Quick Wins)

1. **为 `Config::load()` 添加环境变量支持** — `ECC_DB_PATH`、`ECC_WORKTREE_ROOT`、`ECC_DEFAULT_AGENT`。这是 CLI 工具的标准做法。

### P1 — 功能补全 (Feature Completions)

2. **实现 `comms::receive()` / `comms::poll()`** — 从 `messages` 表中读取未读消息，可选择通过 `broadcast` 通道实现实时投递。将其接入仪表盘。
3. **在 TUI 中构建新建会话对话框** — 包含任务输入、智能体选择器、工作树开关的模态表单。应调用 `session::manager::create_session()`。
4. **添加聚合指标** — 总成本、平均会话时长、工具调用频率、每次会话成本。在指标面板中显示。

### P2 — 健壮性 (Robustness)

5. **扩展 `manager.rs`、`runtime.rs` 和 `daemon.rs` 的集成测试覆盖** — 仓库现在有了基线测试，但仍需覆盖进程崩溃、超时和清理边界场景等故障路径。
6. **为 `worktree/mod.rs` 和 `comms/mod.rs` 添加首方测试** — 这两个模块仍未覆盖，但它们支撑着重要的编排功能。
7. **添加守护进程健康报告** — PID 文件、结构化日志、通过信号处理器优雅关闭。
8. **任务字符串安全审计** — 会话任务通过 `tokio::process::Command` 使用 `claude --print`。验证参数永远不会被 shell 解释。检查清单：确认 `Command` 参数用法、元字符注入威胁建模、输入验证/转义策略、原始输入日志记录，以及自动化测试。如果调用代码发生变更，请重新审计。
9. **拆分 `dashboard.rs`** — 将 SessionsPane、OutputPane、MetricsPane、LogPane 提取到 `tui/panes/` 下的独立文件中。

### P3 — 可扩展性 (Extensibility)

10. **多智能体支持** — 使 `agent_program()` 可插拔。添加 `codex`、`opencode`、`custom` 等智能体类型。
11. **配置校验** — 验证风险阈值求和正确、预算值为正、路径存在。

## 8. 与 Ratatui 0.29 最佳实践对比 (Comparison with Ratatui 0.29 Best Practices)

该代码库较好地遵循了 ratatui 的约定：
- 使用 `TableState` 实现有状态选择（正确模式）
- 为 `TokenMeter` 实现了自定义 `Widget` trait（符合惯用法）
- 使用 `tick()` 方法进行周期性状态同步（标准做法）
- 使用 `broadcast::channel` 实现实时输出事件（适当选择）

**轻微偏差：**
- `Dashboard` 结构体直接持有 `StateStore`（SQLite 连接）。Ratatui 的最佳实践是将状态存储放在 `Arc<Mutex<>>` 后面，以支持后台更新。目前 TUI 独占数据库连接，这阻碍了添加后台指标刷新任务。
- 在渲染帮助覆盖层时未使用 `Clear` 控件 — 可能导致某些终端上出现渲染伪影。

## 9. 风险评估 (Risk Assessment)

| 风险 (Risk) | 可能性 (Likelihood) | 影响 (Impact) | 缓解措施 (Mitigation) |
|------|-----------|--------|------------|
| 仪表盘文件超过 1500 行（预计） | 高 | 中 | 目前为 1,273 行（第 2 节）；在进一步增长之前将面板提取为独立模块 |
| SQLite 锁争用 | 低 | 高 | DbWriter 模式已处理此问题 |
| 缺乏智能体多样性 | 中 | 中 | 可插拔的智能体支持 |
| 任务字符串处理假设随时间偏离 | 中 | 中 | 保持 `Command` 参数处理无 shell 化，记录威胁模型，为包含元字符的任务输入添加回归测试 |

---

**总结：** ECC2 是一个结构良好的 Rust 项目，具有清晰的错误处理、良好的关注点分离和强大的安全特性（风险评分）。主要的差距在于功能尚未完成（通信模块、新建会话对话框、单一智能体），而非架构性问题。代码库已在坚实的基础上为功能开发做好了准备。
