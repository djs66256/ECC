# 钩子系统 (Sistema de Hooks)

## 钩子类型 (Tipos de Hook)

- **PreToolUse**: 工具执行前（验证、参数修改）
- **PostToolUse**: 工具执行后（自动格式化、检查）
- **Stop**: 会话结束时（最终检查）

## 自动接受权限 (Permissões de Auto-Aceite)

谨慎使用：
- 对可信且定义明确的计划启用
- 对探索性工作禁用
- 绝不使用 dangerously-skip-permissions 标志
- 改为在 `~/.claude.json` 中配置 `allowedTools`

## TodoWrite 最佳实践 (Melhores Práticas para TodoWrite)

使用 TodoWrite 工具来：
- 跟踪多步骤任务的进度
- 验证对指令的理解
- 启用实时指导
- 展示细粒度的实施步骤

任务列表可揭示：
- 步骤顺序错误
- 缺少的项目
- 不必要的额外项目
- 粒度不正确
- 需求被误解
