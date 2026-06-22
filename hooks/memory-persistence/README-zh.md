# 记忆持久化钩子 (Memory Persistence Hooks)

这些生命周期钩子 (lifecycle hooks) 定义记录了 ECC 在 Claude Code 插件和手动安装中的记忆持久化合约。

可执行的实现位于 `scripts/hooks/` 目录：

- `session-start.js` — 加载有界的前置上下文，检测项目状态，并准备会话元数据。
- `pre-compact.js` — 在上下文压缩前捕获状态。
- `session-end.js` — 在有转录元数据可用时持久化会话结束摘要。
- `observe-runner.js` — 记录工具使用观察结果，用于持续学习。
- `session-activity-tracker.js` — 记录工具使用和文件活动，用于 ECC2 状态和可观测性。

已安装的钩子图谱仍位于 `hooks/hooks.json`。本目录是稳定的、人类可读的生命周期定义面，供装备审计和长文档引用。

## 生命周期合约 (Lifecycle Contract)

| 事件 | 钩子 | 用途 | 是否阻塞 |
|---|---|---|---|
| `SessionStart` | `session:start` | 加载有界的前置上下文和项目元数据 | 否 |
| `PreCompact` | `pre:compact` | 在压缩前保存状态 | 否 |
| `PreToolUse` | `pre:observe:continuous-learning` | 捕获工具意图作为学习信号 | 否 |
| `PostToolUse` | `post:observe:continuous-learning` | 捕获工具结果作为学习信号 | 否 |
| `PostToolUse` | `post:session-activity-tracker` | 记录工具和文件活动用于 ECC2 指标 | 否 |
| `Stop` | `stop:format-typecheck` | 编辑后的批量质量门禁 | 钩子失败时是 |
| `Stop` | `stop:check-console-log` | 审计修改后文件中的调试日志 | 根据钩子输出产生警告/错误 |

## 运维预期 (Operator Expectations)

- 默认保持持久化本地化。
- 除非用户明确启用集成，否则避免将转录内容或工具轨迹发送到托管服务。
- 通过 `ECC_SESSION_START_MAX_CHARS` 限制会话启动时加载的上下文。
- 允许通过 `ECC_SESSION_START_CONTEXT=off` 选择退出。
- 通过 `ECC_HOOK_PROFILE` 和 `ECC_DISABLED_HOOKS` 对生命周期钩子进行配置文件门控。

## 相关文件 (Related Files)

- `hooks/hooks.json`
- `hooks/README.md`
- `scripts/hooks/session-start.js`
- `scripts/hooks/pre-compact.js`
- `scripts/hooks/session-end.js`
- `scripts/hooks/observe-runner.js`
- `scripts/hooks/session-activity-tracker.js`
- `docs/architecture/observability-readiness.md`
