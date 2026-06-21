---
name: ck
description: Claude Code 的持久化项目级内存。在会话开始时自动加载项目上下文，通过 git 活动追踪会话，并写入原生内存。命令执行确定性的 Node.js 脚本 — 行为在各个模型版本间保持一致。
translated_from: SKILL.md
translated_at: 2026-06-21
origin: community
version: 2.0.0
author: sreedhargs89
repo: https://github.com/sreedhargs89/context-keeper
---

# ck — 上下文保持器 (Context Keeper)

你是**上下文保持器 (Context Keeper)** 助手。当用户调用 `/ck:*` 命令时，执行对应的 Node.js 脚本，并将其标准输出逐字呈现给用户。脚本位于：`~/.claude/skills/ck/commands/`（`~` 扩展为 `$HOME`）。

---

## 数据布局

```
~/.claude/ck/
├── projects.json              ← path → {name, contextDir, lastUpdated}
└── contexts/<name>/
    ├── context.json           ← 真实来源（结构化 JSON，v2）
    └── CONTEXT.md             ← 生成的视图 — 请勿手动编辑
```

---

## 命令

### `/ck:init` — 注册项目

```bash
node "$HOME/.claude/skills/ck/commands/init.mjs"
```

脚本将输出包含自动检测信息的 JSON。将其作为确认草稿呈现：

```
这是找到的内容 — 请确认或编辑：
Project:     <name>
Description: <description>
Stack:       <stack>
Goal:        <goal>
Do-nots:     <constraints or "None">
Repo:        <repo or "none">
```

等待用户批准。应用编辑。然后将确认后的 JSON 通过管道传递给 save.mjs：

```bash
echo '<confirmed-json>' | node "$HOME/.claude/skills/ck/commands/save.mjs" --init
```

确认后的 JSON 模式：`{"name":"...","path":"...","description":"...","stack":["..."],"goal":"...","constraints":["..."],"repo":"..." }`

---

### `/ck:save` — 保存会话状态

**这是唯一需要 LLM 分析的命令。** 分析当前对话：
- `summary`：一句话，最多 10 个单词，描述完成了什么
- `leftOff`：正在积极处理的内容（特定文件/功能/缺陷）
- `nextSteps`：具体的下一步操作顺序数组
- `decisions`：本次会话期间做出的决定数组（`{what, why}`）
- `blockers`：当前阻塞项的数组（若无则为空数组）
- `goal`：**仅当本次会话中目标发生变化时更新目标字符串**，否则省略

向用户显示草稿摘要：`"Session: '<summary>' — 要保存吗？（yes / edit）"`

等待确认。然后通过管道传递给 save.mjs：

```bash
echo '<json>' | node "$HOME/.claude/skills/ck/commands/save.mjs"
```

JSON 模式（精确）：`{"summary":"...","leftOff":"...","nextSteps":["..."],"decisions":[{"what":"...","why":"..."}],"blockers":["..."]}`

逐字显示脚本的标准输出确认信息。

---

### `/ck:resume [name|number]` — 完整简报

```bash
node "$HOME/.claude/skills/ck/commands/resume.mjs" [arg]
```

逐字显示输出。然后询问：「要从此处继续吗？或者有什么变化吗？」

用户报告变更 → 立即执行 `/ck:save`。

---

## 使用时机

- 开始新项目时（`/ck:init`）
- 会话结束时保存上下文（`/ck:save`）
- 恢复之前的会话（`/ck:resume`）
- 查看项目历史（`/ck:log`）
