---
description: 通过对话分析或明确指令创建钩子，防止不良行为
translated_from: hookify.md
translated_at: 2026-06-21
---

通过分析对话模式或用户明确指令，创建钩子规则以防止不良的 Claude Code 行为。

## 用法

`/hookify [要防止的行为描述]`

如果未提供参数，则分析当前对话以查找值得防止的行为。

## 工作流

### 第 1 步：收集行为信息

- 有参数：解析用户对不良行为的描述
- 无参数：使用 `conversation-analyzer` agent 查找：
  - 明确的纠正
  - 对重复错误的挫败反应
  - 被撤销的更改
  - 重复出现的类似问题

### 第 2 步：呈现发现

向用户展示：

- 行为描述
- 建议的事件类型
- 建议的模式或匹配器
- 建议的操作

### 第 3 步：生成规则文件

为每个批准的规则，在 `.claude/hookify.{name}.local.md` 创建文件：

```yaml
---
name: rule-name
enabled: true
event: bash|file|stop|prompt|all
action: block|warn
pattern: "regex pattern"
---
规则触发时显示的消息。
```

### 第 4 步：确认

报告已创建的规则，以及如何通过 `/hookify-list` 和 `/hookify-configure` 管理它们。
