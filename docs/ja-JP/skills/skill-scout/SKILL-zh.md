---
name: skill-scout
description: 在创建新技能之前，搜索本地、市场、GitHub 和 Web 上的现有技能。用于创建、构建、复刻或搜索技能时使用。
origin: community
translated_from: SKILL.md
translated_at: 2026-06-21
---

# 技能侦察员 (Skill Scout)

在创建新技能之前请使用此技能。目的是在采用外部成果之前进行充分审查，同时避免重复造轮子，重复已有的社区或市场成果。

出处：来自社区成员 `redminwang` 的旧 PR #1232，经改编后复用。

## 使用时机

- 当用户提到"创建技能"、"构建技能"、"制作技能"或"新技能"时。
- 当用户询问"有没有关于 X 的技能？"或"是否存在执行 Y 的技能？"时。
- 当用户描述工作流，并倾向于建议创建新技能时。
- 当用户想要复刻或扩展现有技能时。

如果用户明确指示跳过搜索、直接从头创建，请确认后继续执行所请求的创建工作流。

## 工作原理

### 步骤 1 - 理解意图

提取以下信息：

- 技能应执行的任务。
- 使用技能的触发条件。
- 相关的领域、工具、框架或数据源。
- 3-5 个搜索关键词及有用的同义词。

### 步骤 2 - 搜索本地来源

首先搜索已安装和市场的技能名称。本地来源已包含在用户环境中，因此优先考虑。

```bash
find ~/.claude/skills -maxdepth 2 -name SKILL.md 2>/dev/null | grep -iE "keyword|synonym"
find ~/.claude/plugins/marketplaces -path '*/skills/*/SKILL.md' 2>/dev/null | grep -iE "keyword|synonym"
```

接着搜索 frontmatter 中的描述：

```bash
grep -RilE "keyword|synonym" ~/.claude/skills ~/.claude/plugins/marketplaces 2>/dev/null
```

### 步骤 3 - 搜索远程来源

使用可用的 GitHub 和 Web 搜索工具。优先使用简洁的查询：

```bash
gh search repos "claude code skill keyword" --limit 10 --sort stars
gh search code "name: keyword" --filename SKILL.md --limit 10
```

Web 搜索最多使用 3 个目标查询（例如）：

```text
"claude code skill" keyword
"SKILL.md" keyword
"everything-claude-code" keyword
```

### 步骤 4 - 审查外部匹配

在推荐采用或复刻外部技能之前：

- 阅读 `SKILL.md` 的 frontmatter 和步骤说明。
- 检查是否存在意外的 shell 命令、文件写入、网络调用、凭据处理或包安装。
- 确认仓库是否处于维护状态。
- 优先复制到新的本地分支而非直接修改市场原版，并检查差异。

### 步骤 5 - 对结果排序

按以下顺序对候选者进行排名：

1. 技能名称的完整关键词匹配。
2. 描述中的关键词或同义词匹配。
3. 本地已安装或市场来源。
4. 近期有活跃维护的 GitHub 来源。
5. 仅在 Web 上被提及。

最终列表限制为 10 条。

### 步骤 6 - 提供决策选项

向用户展示简短的表格：

| 选项 | 含义 |
| --- | --- |
| 使用现有 | 直接调用或安装匹配的技能。 |
| 复刻或扩展 | 复制最接近的技能并进行修改。 |
| 新建 | 确认没有接近的匹配后，构建新技能。 |

仅当用户选择了相应路径，或搜索未找到接近的匹配时，才创建新技能。

## 示例

### 结果表格

```markdown
| # | 技能 | 来源 | 匹配理由 | 差距 |
| --- | --- | --- | --- | --- |
| 1 | article-writing | 本地 ECC | 起草文章和指南 | 未专注于发布说明 |
| 2 | content-engine | 本地 ECC | 多格式内容工作流 | 比所需更重 |
| 3 | blog-writer | GitHub | 有近期提交的博客写作技能 | 需要安全审查 |
```

### 给用户的摘要

```markdown
找到 2 个接近的本地匹配和 1 个外部候选。最接近的是
`article-writing`。它涵盖起草和修改功能，
但未包含您所需的发布说明清单。您可以选择直接使用、
复刻为发布说明变体，或创建新技能。
```

## 反模式

- 在搜索可以找到合适结果的情况下，不要直接跳转到创建新技能。
- 不要未经阅读就安装外部技能。
- 不要展示较弱的匹配结果的长列表（未经排序）。
- 不要将仅在 Web 上被提及的内容视为可靠来源。
- 不要直接修改已安装的市场原版文件。

## 相关资源

- `search-first` — 在构建之前先搜索的通用工作流。
- `skill-stocktake` — 对已安装技能的运行状况、重复和缺口进行审计。
- `agent-sort` — 对现有 agent 和技能进行分类与整理。
