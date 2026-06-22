# Hooks 系统 (Hooks Sistemi)

## Hook 类型 (Hook Tipleri)

- **PreToolUse**：工具执行前（验证、参数修改）
- **PostToolUse**：工具执行后（自动格式化、检查）
- **Stop**：会话结束时（最终验证）

## 自动接受权限 (Auto-Accept)

谨慎使用：
- 为可靠、定义明确的计划启用
- 探索性工作时禁用
- 绝不使用 dangerously-skip-permissions 标志
- 改为在 `~/.claude.json` 中配置 `allowedTools`

## TodoWrite 最佳实践

TodoWrite 工具用于：
- 跟踪多步骤任务的进度
- 确认指令已被理解
- 启用实时引导
- 展示详细的实施步骤

Todo 列表揭示：
- 顺序异常的步骤
- 缺失的项
- 多余的项
- 错误的详细程度
- 被误解的需求
