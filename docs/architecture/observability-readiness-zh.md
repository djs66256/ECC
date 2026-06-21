# ECC 2.0 可观测性就绪度 (Observability Readiness)

ECC 2.0 在变得更加自主之前应当具备可观测性。本地默认采用一种可选加入的、仓库自持的就绪度门控机制，用于检查核心信号是否存在，而无需将遥测数据发送到任何地方。

运行：

```bash
npm run observability:ready
node scripts/observability-readiness.js --format json
```

该门控是确定性的，可安全地在 CI 中运行。它仅检查仓库文件，并报告发布面 (release surface) 是否能够暴露运维人员所需的信号。

## 信号模型 (Signal Model)

- **实时状态 (Live status)**：`scripts/loop-status.js` 可以输出 JSON、监视活动循环，并为仪表板或交接场景写入快照。
- **HUD/状态契约 (HUD/status contract)**：`docs/architecture/hud-status-session-control.md` 和 `examples/hud-status-contract.json` 定义了用于上下文、工具调用、活跃智能体、待办事项、检查、成本、风险、队列、会话控制和追踪同步的可移植负载。
- **会话追踪 (Session traces)**：`scripts/session-inspect.js` 可以检查 Claude、dmux 和适配器支持的会话，然后写入规范快照。
- **Harness 基线 (Harness baseline)**：`scripts/harness-audit.js` 为工具覆盖率、上下文效率、质量门控、内存持久化、评估覆盖率、安全防护和成本效率提供可重复的评分卡。
- **工具活动 (Tool activity)**：`scripts/hooks/session-activity-tracker.js` 记录本地的 `tool-usage.jsonl` 事件，ECC2 可以同步这些事件。
- **风险账本 (Risk ledger)**：`ecc2/src/observability/mod.rs` 对工具调用进行评分，并存储可供审查的分页账本。
- **进度同步 (Progress sync)**：`docs/architecture/progress-sync-contract.md` 定义了 GitHub、Linear、本地交接、仓库路线图和 `scripts/work-items.js` 如何在合并批次和发布门控审查期间保持对齐。
- **发布安全 (Release safety)**：在发布公开标签、npm 包、插件提交或公告操作之前，必须确保以下内容就绪：`docs/releases/2.0.0-rc.1/publication-readiness.md`、强化后证据、供应链安全事件响应、工作流安全验证、npm pack 检查以及发布面测试。

## 参考趋势 (Reference Pressure)

当前的智能体工具生态正在向相同的运维需求收敛：

- **dmux、Orca 和 Superset** 强调隔离的工作树，同时提供一个统一视图来查看智能体状态并进行合并/审查工作。
- **Claude HUD** 使上下文、工具活动、智能体活动和待办进度在编码循环内变得可见。
- **Autocontext** 将每次运行记录为持久化的追踪、报告、工件和可复用的改进。
- **Meta-Harness** 将 harness 本身视为可评估和改进的对象，这需要清晰的提议者行为和结果日志。
- **Zed 和 OpenCode** 强调智能体控制面、可审查的变更，以及应在保留可移植项目知识的同时支持 harness 特定配置。

ECC 的解决方案默认不依赖于托管的分析服务。第一个候选发布门控是本地的、基于文件的。托管的遥测可以在以后引入，但前提是本地的实践模型已经足够可靠。

## 运维工作流 (Operator Workflow)

1. 运行 `npm run observability:ready`。
2. 运行 `npm run harness:audit -- --format json` 获取更全面的 harness 评分卡。
3. 在较长的自主批处理过程中，运行 `node scripts/loop-status.js --json --write-dir .ecc/loop-status`。
4. 在接入新的 HUD 或运维仪表板之前，审查 `examples/hud-status-contract.json`。
5. 运行 `node scripts/session-inspect.js --list-adapters` 确认哪些会话面可用。
6. 在依赖本地工作项状态管理追踪仓库之前，运行 `node scripts/work-items.js sync-github --repo <owner/repo>`。
7. 在提高自主性之前，使用 ECC2 工具日志进行高风险操作、冲突分析和交接审查。
8. 在任何公开发布操作之前重新运行发布安全证据检查：发布就绪度、供应链安全事件响应、工作流安全验证、包面和发布面测试。

最终状态是务实的：在要求 ECC 运行更大的多智能体循环之前，运维人员可以证明系统具备实时状态、持久化的会话追踪、基线评分卡、本地风险账本以及一个能够防止 GitHub、Linear、交接和路线图证据相互脱节的进度同步契约。
