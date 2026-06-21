# HUD 状态与会话控制契约 (HUD Status And Session Control Contract)

本契约定义了 ECC 用于本地操作员界面、交接以及未来 HUD 的可移植状态负载。它有意保持与 harness 无关：无论是 Claude Code 状态栏、Codex 面板、dmux 会话、OpenCode 运行还是纯终端工作流，都可以在不更改字段名的情况下发出部分数据。

规范示例位于
[`examples/hud-status-contract.json`](../../examples/hud-status-contract.json)。

## 负载结构 (Payload Shape)

每个状态负载使用 `schema_version: "ecc.hud-status.v1"`，并保持以下顶层节稳定：

| 字段 | 用途 | 主要来源 |
|---|---|---|
| `context` | 模型、harness、仓库、分支、工作目录、会话 ID 以及上下文窗口压力 | 状态栏标准输入、git、会话适配器 |
| `toolCalls` | 最近的工具调用次数、待处理调用、过期调用以及最近一次工具事件 | `loop-status`、`tool-usage.jsonl`、钩子桥接 |
| `activeAgents` | 当前的工作进程/子代理、运行时状态、分支、工作目录、目标以及交接路径 | dmux/编排快照 |
| `todos` | 当前进行中的任务和待办事项计数 | Claude 待办事项、本地任务文件、计划元数据 |
| `checks` | 本地和远程验证状态，附带可用时的命令/检查 URL | CI、本地命令、发布门控 |
| `cost` | 会话花费、令牌计数、预算及趋势 | 成本追踪器、指标桥接 |
| `risk` | 注意力状态、冲突压力、过期调用、脏工作目录以及人工审查标志 | 就绪门控、git、队列状态 |
| `queueState` | GitHub PR/问题/讨论计数、冲突队列、合并队列以及陈旧抢救队列 | GitHub 同步、工作项 |
| `sessionControls` | 当前目标支持的操作员操作 | ECC CLI、dmux、git/GitHub |
| `sync` | Linear、GitHub 以及交接发布状态 | 状态更新、工作项、交接写入器 |

当 harness 无法暴露某个信号时，字段可以为 `null`、空数组或 `"unknown"`。生产者不应发明不兼容的名称。消费者应将缺失的节渲染为不可用，而非绿色。

## 会话控制 (Session Controls)

最简会话控制词汇表如下：

| 控制项 | 含义 |
|---|---|
| `create` | 启动一个新的独立运行、工作目录或编排计划 |
| `resume` | 重新连接到现有会话或历史目标 |
| `status` | 发出当前负载，不改变状态 |
| `stop` | 请求优雅停止或将会话标记为已完成 |
| `diff` | 显示当前工作目录差异或工作进程差异 |
| `pr` | 打开或检查关联的拉取请求 |
| `mergeQueue` | 显示已就绪合并、被阻塞和等待检查的项目 |
| `conflictQueue` | 显示需要集成的脏/冲突 PR 或工作目录 |

`sessionControls.supported` 列出当前 harness 可用的控制项。`sessionControls.blocked` 解释不可用的控制项，例如缺少 GitHub 令牌、没有 tmux 会话或只读适配器。

## 同步契约 (Sync Contract)

同步节将持久追踪器分开：

- `Linear` 记录项目状态更新 ID、健康状态以及问题创建是否因工作区容量而被阻塞。
- `GitHub` 记录当前仓库、PR/问题/讨论队列计数，以及与当前会话关联的最新合并或打开的 PR。
- `handoff` 记录持久的 Markdown 交接路径，以及是否在最新批次之后已写入。

这使得实时进度追踪变得明确，而无需每次运行都创建 Linear 问题或 GitHub 评论。当 Linear 问题容量被阻塞时，状态负载仍可通过项目更新和仓库交接来证明进度。

## 当前实现 (Current Implementations)

- `ecc status --json` 从 SQLite 状态存储中暴露就绪状态、活动会话、技能运行、安装健康、治理以及关联的工作项。
- `ecc loop-status --json --write-dir <dir>` 为长时间运行的循环写入实时代理快照和注意力信号。
- `ecc session-inspect <target> --write <path>` 从 dmux 和 Claude 历史适配器发出规范的会话快照。
- `scripts/hooks/ecc-statusline.js` 在 Claude Code 内部渲染简洁的模型、任务、成本、工具、文件、持续时间、目录和上下文压力信号。

`ecc.hud-status.v1` 负载是这些界面在 ECC 发展出专用全屏 HUD 之前所共享的通用外部契约。
