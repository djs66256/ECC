---
name: skill-scout
description: 在创建新技能之前，搜索现有的本地、市场、GitHub 和网络技能来源。当用户想要创建、构建、派生或寻找某个工作流的技能时使用。
metadata:
  origin: community
translated_from: SKILL.md
translated_at: "2026-06-22"
---

# Skill Scout（技能侦察兵）

在创建新技能之前使用此技能。其目标是避免重复已有的社区或市场成果，
同时在采用外部内容之前对其进行审查。

来源：来自 `redminwang` 提交的过时社区 PR #1232。

## 何时使用 (When to Use)

- 用户说"创建一个技能 (skill)"、"构建一个技能"、"制作一个技能"或"新技能"。
- 用户问"有没有用于 X 的技能？"或"是否存在一个能做 Y 的技能？"
- 用户描述了一个工作流 (workflow)，而你正准备建议创建一个新技能。
- 用户想要派生 (fork) 或扩展现有技能。

如果用户明确表示跳过搜索或从头创建，请确认该意图并继续执行所请求的创建工作流。

## 工作原理 (How It Works)

### 第 1 步 — 捕获意图 (Capture Intent)

提取以下内容：

- 该技能应执行的任务。
- 使用该技能的触发条件。
- 涉及的领域、工具、框架或数据源。
- 三到五个搜索关键词及有用的同义词。

### 第 2 步 — 搜索本地来源 (Search Local Sources)

首先搜索已安装和市场 (marketplace) 技能的名称。本地来源是首选，
因为它们已经是用户环境的一部分。

```bash
find ~/.claude/skills -maxdepth 2 -name SKILL.md 2>/dev/null | grep -iE "keyword|synonym"
find ~/.claude/plugins/marketplaces -path '*/skills/*/SKILL.md' 2>/dev/null | grep -iE "keyword|synonym"
```

然后搜索 frontmatter 描述：

```bash
grep -RilE "keyword|synonym" ~/.claude/skills ~/.claude/plugins/marketplaces 2>/dev/null
```

### 第 3 步 — 搜索远程来源 (Search Remote Sources)

使用可用的 GitHub 和网络搜索工具。优先使用简洁的查询语句：

```bash
gh search repos "claude code skill keyword" --limit 10 --sort stars
gh search code "name: keyword" --filename SKILL.md --limit 10
```

对于网络搜索，最多使用三个针对性查询，例如：

```text
"claude code skill" keyword
"SKILL.md" keyword
"everything-claude-code" keyword
```

### 第 4 步 — 审查外部匹配项 (Vet External Matches)

在推荐采用或派生任何外部技能之前：

- 阅读 `SKILL.md` 的 frontmatter 和说明。
- 检查是否存在意外的 shell 命令、文件写入、网络调用、凭据
  处理或软件包安装。
- 检查仓库 (repository) 是否处于维护状态。
- 优先将内容复制到新的本地分支并审查差异 (diff)，而非直接编辑市场原始文件。

### 第 5 步 — 对结果排序 (Rank Results)

按以下标准对候选结果排序：

1. 技能名称中的精确关键词匹配。
2. 描述中的关键词或同义词匹配。
3. 本地已安装或市场来源。
4. 有近期活动的、维护中的 GitHub 来源。
5. 仅网络提及。

最终列表上限为 10 个结果。

### 第 6 步 — 提供决策选项 (Present Decision Options)

向用户提供一个简短的表格：

| 选项 (Option) | 含义 (Meaning) |
| --- | --- |
| 使用现有的 (Use existing) | 按原样调用或安装匹配的技能。 |
| 派生或扩展 (Fork or extend) | 复制最接近的技能并进行修改。 |
| 新建 (Create fresh) | 在确认没有接近的匹配项后构建新技能。 |

只有在用户选择该路径，或搜索未找到接近匹配项之后，才创建新技能。

## 示例 (Examples)

### 结果表格 (Result Table)

```markdown
| # | Skill | Source | Why it matches | Gap |
| --- | --- | --- | --- | --- |
| 1 | article-writing | Local ECC | Drafts articles and guides | Not focused on release notes |
| 2 | content-engine | Local ECC | Multi-format content workflow | Heavier than needed |
| 3 | blog-writer | GitHub | Blog writing skill with recent commits | Needs security review |
```

### 面向用户的摘要 (User-Facing Summary)

```markdown
I found two close local matches and one external candidate. The closest fit is
`article-writing`; it covers drafting and revision, but it does not include the
release-note checklist you asked for. I can either use it as-is, fork it into a
release-note variant, or create a fresh skill.
```

## 反模式 (Anti-Patterns)

- 在合理的搜索可行时，不要直接跳转到创建新技能。
- 在未经审查之前，不要安装外部技能。
- 不要呈现一长串未经排序的弱匹配项列表。
- 不要将仅网络提及的内容视为可信来源。
- 不要直接编辑已安装的市场原始文件。

## 相关 (Related)

- `search-first` — 通用的先搜索后构建 (search-before-building) 工作流。
- `skill-stocktake` — 审计已安装技能的健康状况、重复项和缺口。
- `agent-sort` — 对现有代理 (agent) 和技能进行分类和整理。
