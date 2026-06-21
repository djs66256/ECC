---
description: 通过对话分析或明确指示，创建防止不良行为的钩子
translated_from: hookify.md
translated_at: 2026-06-21
---

通过分析对话模式或用户明确指示，创建防止不良 Claude Code 行为的钩子规则。

## 用法

`/hookify [要防止的行为描述]`

如果未提供参数，将分析当前对话以检测应防止的行为。

## 工作流程

### 步骤 1: 收集行为信息

- 有参数: 解析用户对不良行为的描述
- 无参数: 使用 `conversation-analyzer` 代理检测以下内容:
  - 明确的修正
  - 对重复错误的挫败反应
  - 已撤销的更改
  - 重复出现的类似问题

### 步骤 2: 展示发现

向用户展示以下内容:

- 行为描述
- 建议的事件类型
- 建议的模式或匹配器
- 建议的操作

### 步骤 3: 生成规则文件

对于每个批准的规则，在 `.claude/hookify.{name}.local.md` 中创建文件:

```yaml
---
name: rule-name
enabled: true
event: bash|file|stop|prompt|all
action: block|warn
pattern: "regex pattern"
---
规则被触发时显示的消息。
```

### 步骤 4: 确认

报告已创建的规则以及如何使用 `/hookify-list` 和 `/hookify-configure` 进行管理。
