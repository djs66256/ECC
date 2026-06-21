---
translated_from: hook-bug-workarounds.md
translated_at: 2026-06-21
---

# Hook Bug 解决方案

经社区验证的当前 Claude Code Bug 解决方案，适用于可能影响 ECC 高钩子负载配置的问题。

本页面内容刻意保持精简：它从更长的故障排查资料中收集了信号最强的操作修复方法，不重复推测性或未经支持的配置建议。这些是上游 Claude Code 的行为，而非 ECC 的 Bug。

## 何时使用本页面

当你专门调试以下问题时使用本页面：

- 钩子运行成功但被错误标记为 `Hook Error`
- 比预期更早的压缩 (compaction)
- 看起来已验证但压缩后失败的 MCP 连接器
- 钩子编辑后无法热重载
- 在高钩子/工具负载下反复出现 `529 Overloaded` 响应

如需更全面的 ECC 故障排查内容，请参阅 [TROUBLESHOOTING.md](./TROUBLESHOOTING.md)。

## 高信号解决方案

### 误报 `Hook Error` 标签

有效方法：

- 在 shell 钩子开始时消耗标准输入（`input=$(cat)`）。
- 对于简单的允许/阻止钩子，保持标准输出 (stdout) 安静，除非你的钩子明确需要结构化 stdout。
- 将人类可读的诊断信息发送到标准错误输出 (stderr)。
- 使用正确的退出码：`0` 允许，`2` 阻止，其他非零值将被视为错误。

```bash
input=$(cat)
echo "[BLOCKED] Reason here" >&2
exit 2
```

### 比预期更早的压缩

有效方法：

- 如果降低 `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` 导致你的构建中出现更早的压缩，请移除它。
- 优先在自然的任务边界使用手动 `/compact`。
- 使用 ECC 的 `strategic-compact` 指南，而不是强制设置更低的阈值。

### MCP 认证看起来正常但压缩后失败

有效方法：

- 在压缩后将受影响的连接器关闭再重新打开。
- 如果你的 Claude Code 构建支持，添加一个轻量的 `PostCompact` 提醒钩子，告知你重新检查连接器认证。
- 将其视为恢复提醒，而非永久修复。

### 钩子编辑后无法热重载

有效方法：

- 在更改钩子后重启 Claude Code 会话。
- 高级用户有时会使用 shell 本地重载辅助工具，但 ECC 并未附带此类工具，因为这些方法依赖于 shell 和平台。

### 反复出现 `529 Overloaded`

有效方法：

- 如果你的配置支持，使用 `ENABLE_TOOL_SEARCH=auto:5` 减少工具定义压力。
- 对日常工作降低 `MAX_THINKING_TOKENS`。
- 将子代理工作路由到更便宜的模型（如 `CLAUDE_CODE_SUBAGENT_MODEL=haiku`），如果你的配置支持该设置。
- 按项目禁用未使用的 MCP 服务器。
- 在自然断点处手动压缩，而不是等待自动压缩。

## 相关 ECC 文档

- [TROUBLESHOOTING.md](./TROUBLESHOOTING.md)
- [token-optimization.md](./token-optimization.md)
- [hooks/README.md](../hooks/README.md)
- [issue #644](https://github.com/affaan-m/everything-claude-code/issues/644)
