---
description: "钩子系统：类型、自动接受权限、TodoWrite 最佳实践"
alwaysApply: true
translated_from: common-hooks.md
translated_at: 2026-06-21
---

# 钩子系统 (Hooks System)

## 钩子类型 (Hook Types)

- **PreToolUse**：工具执行前（验证、参数修改）
- **PostToolUse**：工具执行后（自动格式化、检查）
- **Stop**：会话结束时（最终验证）

## 自动接受权限 (Auto-Accept Permissions)

谨慎使用：
- 仅对可信且定义完善的计划启用
- 探索性工作时禁用
- 切勿使用 dangerously-skip-permissions 标志
- 改用 `~/.claude.json` 中的 `allowedTools` 配置

## TodoWrite 最佳实践 (TodoWrite Best Practices)

使用 TodoWrite 工具来：
- 跟踪多步骤任务的进度
- 验证对指令的理解
- 实现实时引导
- 展示细粒度的实现步骤

待办清单揭示：
- 顺序错乱的步骤
- 遗漏的事项
- 多余不必要的项目
- 粒度过粗或过细
- 误解的需求
