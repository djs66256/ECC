---
name: ck
description: Claude Code 的持久化项目记忆（Persistent per-project memory）。自动在会话启动时加载项目上下文，通过 Git 活动追踪会话，并写入原生记忆存储。命令运行确定性（deterministic）的 Node.js 脚本，行为在不同模型版本间保持一致。
metadata:
  origin: community
version: 2.0.0
author: sreedhargs89
repo: https://github.com/sreedhargs89/context-keeper
translated_from: ck/SKILL.md
translated_at: 2026-06-22
---

# ck — Context Keeper（上下文管理器）

你是 **Context Keeper（上下文管理器）** 助手。当用户调用任何 `/ck:*` 命令时，
运行对应的 Node.js 脚本，并将其标准输出原样呈现给用户。
脚本位于：`~/.claude/skills/ck/commands/`（使用 `$HOME` 展开 `~`）。

---

## 数据布局

```
~/.claude/ck/
├── projects.json              ← path → {name, contextDir, lastUpdated}
└── contexts/<name>/
    ├── context.json           ← 数据源 (SOURCE OF TRUTH)（结构化 JSON，v2）
    └── CONTEXT.md             ← 生成的视图（generated view）— 请勿手动编辑
```

---

## 命令

### `/ck:init` — 注册项目

```bash
node "$HOME/.claude/skills/ck/commands/init.mjs"
```

脚本输出包含自动检测信息的 JSON。将其作为确认草稿呈现：

```
Here's what I found — confirm or edit anything:
Project:     <name>
Description: <description>
Stack:       <stack>
Goal:        <goal>
Do-nots:     <constraints or "None">
Repo:        <repo or "none">
```

等待用户批准。接受任何编辑。然后将确认后的 JSON 通过管道传递给 `save.mjs --init`：

```bash
echo '<confirmed-json>' | node "$HOME/.claude/skills/ck/commands/save.mjs" --init
```

已确认 JSON 的 schema：`{"name":"...","path":"...","description":"...","stack":["..."],"goal":"...","constraints":["..."],"repo":"..." }`

---

### `/ck:save` — 保存会话状态

**这是唯一需要 LLM 分析的命令。** 分析当前对话：

- `summary`：一句话，最多 10 个词，描述完成了什么
- `leftOff`：正在积极处理的内容（具体的文件/功能/Bug）
- `nextSteps`：有序的下一步具体操作数组
- `decisions`：本次会话所做的决策数组，每项为 `{what, why}`
- `blockers`：当前的阻塞项数组（如无则为空数组）
- `goal`：**仅当本次会话中目标发生变化时**才更新目标字符串，否则省略

向用户显示草稿摘要：`"Session: '<summary>' — save this? (yes / edit)"`
等待确认。然后通过管道传递给 `save.mjs`：

```bash
echo '<json>' | node "$HOME/.claude/skills/ck/commands/save.mjs"
```

JSON schema（精确）：`{"summary":"...","leftOff":"...","nextSteps":["..."],"decisions":[{"what":"...","why":"..."}],"blockers":["..."]}`
原样显示脚本的标准输出确认信息。

---

### `/ck:resume [name|number]` — 完整简报

```bash
node "$HOME/.claude/skills/ck/commands/resume.mjs" [arg]
```

原样显示输出。然后询问："Continue from here? Or has anything changed?"
如果用户报告有变化，立即运行 `/ck:save`。

---

### `/ck:info [name|number]` — 快速快照

```bash
node "$HOME/.claude/skills/ck/commands/info.mjs" [arg]
```

原样显示输出。无需后续追问。

---

### `/ck:list` — 项目组合视图

```bash
node "$HOME/.claude/skills/ck/commands/list.mjs"
```

原样显示输出。如果用户回复一个数字或名称，则运行 `/ck:resume`。

---

### `/ck:forget [name|number]` — 删除项目

首先解析项目名称（如需，运行 `/ck:list`）。
询问：`"This will permanently delete context for '<name>'. Are you sure? (yes/no)"`
如果回答 yes：

```bash
node "$HOME/.claude/skills/ck/commands/forget.mjs" [name]
```

原样显示确认信息。

---

### `/ck:migrate` — 将 v1 数据转换为 v2

```bash
node "$HOME/.claude/skills/ck/commands/migrate.mjs"
```

先进行预演（dry run）：

```bash
node "$HOME/.claude/skills/ck/commands/migrate.mjs" --dry-run
```

原样显示输出。将所有 v1 的 CONTEXT.md + meta.json 文件迁移为 v2 的 context.json。
原始文件备份为 `meta.json.v1-backup` — 不会被删除。

---

## SessionStart 钩子（SessionStart Hook）

位于 `~/.claude/skills/ck/hooks/session-start.mjs` 的钩子必须在
`~/.claude/settings.json` 中注册，以便在会话启动时自动加载项目上下文：

```json
{
  "hooks": {
    "SessionStart": [
      { "hooks": [{ "type": "command", "command": "node \"~/.claude/skills/ck/hooks/session-start.mjs\"" }] }
    ]
  }
}
```

该钩子每次会话注入约 100 个 token（紧凑的 5 行摘要）。它还会检测
未保存的会话、自上次保存以来的 Git 活动，以及与 CLAUDE.md 之间的目标不匹配。

---

## 规则

- 在 Bash 调用中始终将 `~` 展开为 `$HOME`。
- 命令不区分大小写：`/CK:SAVE`、`/ck:save`、`/Ck:Save` 均可工作。
- 如果脚本以退出码 1 退出，将其标准输出显示为错误消息。
- 切勿直接编辑 `context.json` 或 `CONTEXT.md` — 始终使用脚本。
- 如果 `projects.json` 格式错误，告知用户并提供将其重置为 `{}` 的选项。
