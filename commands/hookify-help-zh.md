---
description: 获取 hookify 系统的帮助
translated_from: hookify-help.md
translated_at: 2026-06-21
---

显示全面的 hookify 文档。

## Hook 系统概述 (Hook System Overview)

Hookify 创建规则文件，与 Claude Code 的 hook 系统集成，以防止不想要的行为。

### 事件类型 (Event Types)

- `bash`：在 Bash 工具使用时触发，匹配命令模式
- `file`：在 Write/Edit 工具使用时触发，匹配文件路径
- `stop`：在会话结束时触发
- `prompt`：在用户消息提交时触发，匹配输入模式
- `all`：在所有事件上触发

### 规则文件格式 (Rule File Format)

文件存储为 `.claude/hookify.{name}.local.md`：

```yaml
---
name: descriptive-name
enabled: true
event: bash|file|stop|prompt|all
action: block|warn
pattern: "regex pattern to match"
---
Message to display when rule triggers.
Supports multiple lines.
```

### 命令 (Commands)

- `/hookify [description]` 创建新规则，未提供描述时自动分析对话
- `/hookify-list` 列出已配置的规则
- `/hookify-configure` 开启或关闭规则

### 模式编写技巧 (Pattern Tips)

- 使用正则表达式语法
- 对于 `bash`，对完整的命令字符串进行匹配
- 对于 `file`，对文件路径进行匹配
- 在部署前先测试模式
