# Hook 系统

## Hook 类型

- **PreToolUse**：工具执行前（参数验证、参数修改）
- **PostToolUse**：工具执行后（自动格式化、检查）
- **Stop**：会话结束时（最终检查）

## 自动接受权限

谨慎使用：
- 仅对明确定义且可信的计划启用
- 在探索性工作中禁用
- 绝不使用 `dangerously-skip-permissions` 标志
- 改为在 `~/.claude.json` 中配置 `allowedTools`

## TodoWrite 最佳实践

使用 TodoWrite 工具用于：
- 跟踪多步骤任务的进度
- 验证对指令的理解
- 允许实时重定向
- 显示细粒度的实施步骤

任务列表可以揭示：
- 步骤顺序错误
- 缺失的条目
- 多余的不必要的条目
- 粒度不当
- 要求理解错误
