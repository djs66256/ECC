---
name: hookify-rules
description: 自动钩子实现、事件驱动执行以及规则驱动工作流。
translated_from: SKILL.md
translated_at: 2026-06-21
---

# 编写 Hookify 规则 (Writing Hookify Rules)

## 概述 (Overview)

Hookify 规则是带有 YAML 前置元数据 (frontmatter) 的 Markdown 文件，用于定义要监视的模式以及当这些模式匹配时要显示的消息。规则存储在 `.claude/hookify.{rule-name}.local.md` 文件中。

## 规则文件格式 (Rule File Format)

### 基本结构 (Basic Structure)

```markdown
---
name: rule-identifier
enabled: true
event: bash|file|stop|prompt|all
pattern: regex-pattern-here
---

Message to show Claude when this rule triggers.
Can include markdown formatting, warnings, suggestions, etc.
```

### 前置元数据字段 (Frontmatter Fields)

| 字段 | 必需 | 值 | 描述 |
|-------|----------|--------|-------------|
| name | 是 | kebab-case 字符串 | 唯一标识符（动词优先：warn-*, block-*, require-*) |
| enabled | 是 | true/false | 切换开启/关闭，无需删除 |
| event | 是 | bash/file/stop/prompt/all | 触发此规则的钩子事件 |
| action | 否 | warn/block | warn（默认）显示消息；block 阻止操作 |
| pattern | 是* | 正则表达式字符串 | 要匹配的模式（*或对复杂规则使用 conditions） |

### 高级格式（多条件）(Advanced Format - Multiple Conditions)

```markdown
---
name: warn-env-api-keys
enabled: true
event: file
conditions:
  - field: file_path
    operator: regex_match
    pattern: \.env$
  - field: new_text
    operator: contains
    pattern: API_KEY
---

You're adding an API key to a .env file. Ensure this file is in .gitignore!
```

**按事件划分的条件字段 (Condition fields by event):**
- bash：`command`
- file：`file_path`、`new_text`、`old_text`、`content`
- prompt：`user_prompt`

**操作符 (Operators):** `regex_match`、`contains`、`equals`、`not_contains`、`starts_with`、`ends_with`

所有条件必须全部匹配才会触发规则。

## 事件类型指南 (Event Type Guide)

### bash 事件 (bash Events)
匹配 Bash 命令模式：
- 危险命令：`rm\s+-rf`、`dd\s+if=`、`mkfs`
- 权限提升：`sudo\s+`、`su\s+`
- 权限问题：`chmod\s+777`

### file 事件 (file Events)
匹配编辑/写入/多重编辑操作：
- 调试代码：`console\.log\(`、`debugger`
- 安全风险：`eval\(`、`innerHTML\s*=`
- 敏感文件：`\.env$`、`credentials`、`\.pem$`

### stop 事件 (stop Events)
完成检查和提醒。模式 `.*` 表示始终匹配。

### prompt 事件 (prompt Events)
匹配用户提示内容，用于工作流强制执行。

## 模式编写技巧 (Pattern Writing Tips)

### 正则表达式基础 (Regex Basics)
- 转义特殊字符：`.` 转 `\.`、`(` 转 `\(`
- `\s` 空白字符、`\d` 数字、`\w` 单词字符
- `+` 一个或多个、`*` 零个或多个、`?` 可选
- `|` OR 操作符

### 常见陷阱 (Common Pitfalls)
- **过于宽泛**：`log` 会匹配 "login"、"dialog" —— 应使用 `console\.log\(`
- **过于具体**：`rm -rf /tmp` —— 应使用 `rm\s+-rf`
- **YAML 转义**：使用未引用的模式；带引号的字符串需要使用 `\\s`

### 测试 (Testing)
```bash
python3 -c "import re; print(re.search(r'your_pattern', 'test text'))"
```

## 文件组织 (File Organization)

- **位置**：项目根目录的 `.claude/` 目录
- **命名**：`.claude/hookify.{descriptive-name}.local.md`
- **Git 忽略**：将 `.claude/*.local.md` 添加到 `.gitignore`

## 命令 (Commands)

- `/hookify [description]` - 创建新规则（无参数时自动分析对话）
- `/hookify-list` - 以表格形式查看所有规则
- `/hookify-configure` - 交互式开启/关闭规则
- `/hookify-help` - 完整文档

## 快速参考 (Quick Reference)

最小可行规则：
```markdown
---
name: my-rule
enabled: true
event: bash
pattern: dangerous_command
---
Warning message here
```
