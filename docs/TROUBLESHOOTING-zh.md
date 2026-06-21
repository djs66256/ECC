# 故障排除 (Troubleshooting)

社区报告的可影响 ECC 用户的当前 Claude Code 漏洞的解决方法。

这些属于上游 Claude Code 的行为，而非 ECC 的缺陷。以下条目总结了在 [issue #644](https://github.com/affaan-m/everything-claude-code/issues/644) 中收集的经生产环境测试的解决方法，适用于 Claude Code `v2.1.79`（macOS、大量钩子使用、启用 MCP 连接器）。在上游修复落地之前，请将其视为实用的临时方案。

## 针对已公开 Claude Code 漏洞的社区解决方法

### 成功的钩子被误标记为"Hook Error"

**症状：** 钩子成功运行，但 Claude Code 仍在对话记录中显示 `Hook Error`。

**缓解方法：**

- 在钩子开头消耗标准输入（stdin）（shell 钩子中使用 `input=$(cat)`），以便父进程不会看到未消耗的管道。
- 对于简单的允许/阻止钩子，将人类可读的诊断信息发送到标准错误输出（stderr），并保持标准输出（stdout）静默，除非你的钩子实现明确要求结构化标准输出。
- 当不可操作时，将嘈杂的子进程标准错误输出重定向。
- 使用正确的退出码：`0` 表示允许，`2` 表示阻止，其他非零退出被视为错误。

**示例：**

```bash
# 正确做法：通过 stderr 消息阻止并退出码 2
input=$(cat)
echo "[BLOCKED] 原因在此" >&2
exit 2
```

### 使用 `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` 时压缩提前发生

**症状：** 降低 `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` 会导致压缩更早发生，而非更晚。

**缓解方法：**

- 在某些当前 Claude Code 构建版本中，较低的值可能会降低压缩阈值，而非延长它。
- 如果你希望获得更多工作空间，请移除 `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE`，并优先在逻辑任务边界手动使用 `/compact`。
- 使用 ECC 的 `strategic-compact` 指导，而非强制设置较低的自动压缩阈值。

### MCP 连接器显示已连接但压缩后失效

**症状：** Gmail 或 Google Drive 的 MCP 工具在压缩后失效，即使连接器在 UI 中仍显示已验证。

**缓解方法：**

- 在压缩后，将受影响的连接器关闭再重新打开。
- 如果你的 Claude Code 构建版本支持，添加一个 `PostCompact` 提醒钩子，在压缩后警告你重新检查连接器认证状态。
- 将其视为认证状态恢复步骤，而非永久性修复。

### 钩子编辑后未热重载

**症状：** 对 `settings.json` 中钩子的修改在重新启动会话之前不会生效。

**缓解方法：**

- 修改钩子后重新启动 Claude Code 会话。
- 高级用户有时会围绕 `kill -HUP $PPID` 编写本地 `/reload` 命令脚本，但 ECC 不包含该功能，因为它依赖于 shell 且并非普遍可靠。

### 频繁出现 `529 Overloaded` 响应

**症状：** 在高钩子/工具/上下文压力下，Claude Code 开始出现故障。

**缓解方法：**

- 如果你的环境支持，使用 `ENABLE_TOOL_SEARCH=auto:5` 减少工具定义压力。
- 对于日常工作，降低 `MAX_THINKING_TOKENS`。
- 如果你的环境暴露了该控制项，将子代理工作路由到更便宜的模型，例如 `CLAUDE_CODE_SUBAGENT_MODEL=haiku`。
- 按项目禁用未使用的 MCP 服务器。
- 在自然断点处手动压缩，而非等待自动压缩。

## 相关 ECC 文档

- [hook-bug-workarounds.md](./hook-bug-workarounds.md) — 较短的钩子/压缩/MCP 恢复检查清单。
- [hooks/README.md](../hooks/README.md) — ECC 已文档化的钩子生命周期和退出码行为。
- [token-optimization.md](./token-optimization.md) — 成本和上下文管理设置。
- [issue #644](https://github.com/affaan-m/everything-claude-code/issues/644) — 原始报告和测试环境。
