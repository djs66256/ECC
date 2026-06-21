---
description: 获取hookify系统的帮助
translated_from: hookify-help.md
translated_at: 2026-06-21
---

显示hookify的完整文档。

## Hook系统概述

Hookify创建与Claude Code的Hook系统集成的规则文件，以防止不希望的行为。

### 事件类型 (Event Types)

- `bash`: 在使用Bash工具时触发，匹配命令模式
- `file`: 在使用Write/Edit工具时触发，匹配文件路径
- `stop`: 在会话结束时触发
- `prompt`: 在用户发送消息时触发，匹配输入模式
- `all`: 在所有事件中触发

### 规则文件格式

文件保存为 `.claude/hookify.{name}.local.md`:

```yaml
---
name: descriptive-name
enabled: true
event: bash|file|stop|prompt|all
action: block|warn
pattern: "マッチする正規表現パターン"
---
ルールがトリガーされた時に表示されるメッセージ。
複数行をサポートします。
```

### 命令

- `/hookify [描述]` 创建新规则，如果没有提供描述则自动分析对话
- `/hookify-list` 列出已配置的规则
- `/hookify-configure` 切换规则的开启/关闭

### 模式提示

- 使用正则表达式语法
- 对于 `bash`，匹配完整的命令字符串
- 对于 `file`，匹配文件路径
- 在部署前测试模式
