---
description: 管理 Claude Code 的会话历史记录、别名和会话元数据。
translated_from: sessions.md
translated_at: 2026-06-21
---

# sessions 命令

管理 Claude Code 的会话历史记录——列出、加载、创建别名以及编辑存储在 `~/.claude/session-data/` 中的会话，并可兼容读取 `~/.claude/sessions/` 中的旧数据。

## 用法

`/sessions [list|load|alias|info|help] [选项]`

## 操作

### 列出会话 (List Sessions)

显示所有会话的元数据，支持过滤和分页。

```bash
/sessions                              # 列出所有会话（默认）
/sessions list                         # 同上
/sessions list --limit 10              # 显示 10 条会话
/sessions list --date 2026-02-01       # 按日期过滤
/sessions list --search abc            # 按会话 ID 搜索
```

### 加载会话 (Load Session)

加载并显示某个会话的内容（按 ID 或别名）。

```bash
/sessions load <id|别名>               # 加载会话
/sessions load 2026-02-01              # 按日期（针对无 ID 的会话）
/sessions load a1b2c3d4                # 按短 ID
/sessions load my-alias                # 按别名名称
```

### 创建别名 (Create Alias)

为会话创建易记的别名。

```bash
/sessions alias <id> <名称>            # 创建别名
/sessions alias 2026-02-01 hoy-trabajo # 创建名为 "hoy-trabajo" 的别名
```

### 删除别名 (Delete Alias)

删除一个已有的别名。

```bash
/sessions alias --remove <名称>        # 删除别名
/sessions unalias <名称>               # 同上
```

### 会话信息 (Session Info)

显示某个会话的详细信息。

```bash
/sessions info <id|别名>              # 显示会话详情
```

### 列出别名 (List Aliases)

显示所有会话别名。

```bash
/sessions aliases                      # 列出所有别名
```

## 操作说明

- 会话文件会在头部保留 `Project`、`Branch` 和 `Worktree` 信息，以便 `/sessions info` 区分 tmux/worktree 的并行执行。
- 如需搭建类似指挥中心 (command-center) 的监控面板，可将 `/sessions info`、`git diff --stat` 以及 `scripts/hooks/cost-tracker.js` 输出的成本指标结合使用。

## 参数

$ARGUMENTS:
- `list [选项]` — 列出会话
  - `--limit <n>` — 最多显示会话数（默认：50）
  - `--date <YYYY-MM-DD>` — 按日期过滤
  - `--search <模式>` — 按会话 ID 搜索
- `load <id|别名>` — 加载会话内容
- `alias <id> <名称>` — 为会话创建别名
- `alias --remove <名称>` — 删除别名
- `unalias <名称>` — 等同于 `--remove`
- `info <id|别名>` — 显示会话统计信息
- `aliases` — 列出所有别名
- `help` — 显示此帮助信息

## 示例

```bash
# 列出所有会话
/sessions list

# 为今天的会话创建别名
/sessions alias 2026-02-01 hoy

# 按别名加载会话
/sessions load hoy

# 显示会话信息
/sessions info hoy

# 删除别名
/sessions alias --remove hoy

# 列出所有别名
/sessions aliases
```

## 备注

- 会话以 Markdown 文件形式存储在 `~/.claude/session-data/` 中，并可兼容读取 `~/.claude/sessions/` 中的旧数据
- 别名存储在 `~/.claude/session-aliases.json`
- 会话 ID 可以缩写（通常前 4-8 个字符足以保证唯一性）
- 为频繁引用的会话使用别名
