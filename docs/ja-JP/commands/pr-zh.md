---
description: "从当前分支未推送的提交创建GitHub PR — 检测模板、分析变更、推送"
argument-hint: "[base-branch]（默认: main）"
translated_from: pr.md
translated_at: 2026-06-21
---

# 创建拉取请求 (Pull Request)

**输入**: `$ARGUMENTS` — 可选。可能包含基础分支名称或标志（例如: `--draft`）。

**`$ARGUMENTS`的解析**:
- 提取已识别的标志（`--draft`）
- 剩余的非标志文本作为基础分支名称处理
- 如未指定，基础分支默认为`main`

---

## 阶段 1 — VALIDATE

检查前提条件:

```bash
git branch --show-current
git status --short
git log origin/<base>..HEAD --oneline
```

| 检查项 | 条件 | 失败时的操作 |
|---|---|---|
| 不在基础分支上 | 当前分支 ≠ base | 停止: "请先切换到功能分支。" |
| 工作目录干净 | 没有未提交的更改 | 警告: "存在未提交的更改。请提交或暂存。" |
| 存在领先提交 | `git log origin/<base>..HEAD`不为空 | 停止: "没有比`<base>`更领先的提交。没有可形成PR的内容。" |
| 不存在已有PR | `gh pr list --head <branch> --json number`为空 | 停止: "PR已存在: #<number>。请通过`gh pr view <number> --web`打开。" |

所有检查通过则继续。

---

## 阶段 2 — DISCOVER

### PR模板

按顺序查找PR模板:

1. `.github/PULL_REQUEST_TEMPLATE/`目录 — 如果存在，列出文件并让用户选择（或使用default.md）
2. `.github/PULL_REQUEST_TEMPLATE.md`
3. `.github/pull_request_template.md`
4. `docs/pull_request_template.md`

如果找到，读取并用作文本结构。

### 提交分析

```bash
git log origin/<base>..HEAD --format="%h %s" --reverse
```

分析提交以确定:
- **PR标题**: 使用带类型前缀的conventional commit格式 — `feat: ...`、`fix: ...`等
  - 存在多种类型时，使用主导类型
  - 单个提交时，直接使用该提交消息
- **变更摘要**: 按类型/领域对提交进行分组

### 文件分析

```bash
git diff origin/<base>..HEAD --stat
git diff origin/<base>..HEAD --name-only
```

将变更文件分类: 源码、测试、文档、配置、迁移。

### 计划制品

检查通过`/plan-prd`、`/plan`或传统PRP工作流创建的相关制品:
- `.claude/prds/` — 此PR实现里程碑的PRD
- `.claude/plans/` — 此PR执行的计划
- `.claude/PRPs/prds/` — 传统PRP PRD
- `.claude/PRPs/plans/` — 传统PRP实施计划
- `.claude/PRPs/reports/` — 传统PRP实施报告

如果存在，在PR正文中引用。

---

## 阶段 3 — PUSH

```bash
git push -u origin HEAD
```

如果因分叉导致推送失败:
```bash
git fetch origin
git rebase origin/<base>
git push -u origin HEAD
```

如果发生变基冲突，停止并通知用户。

---

## 阶段 4 — CREATE

### 有模板

如果在阶段2找到了PR模板，则使用提交和文件分析填写各章节。保留模板的所有章节 — 不删除不适用的章节，标记为"N/A"。

### 无模板

使用以下默认格式:

```markdown
## Summary

<1-2句话说明此PR做了什么及其原因>

## Changes

<按领域分组变更的要点列表>

## Files Changed

<带变更类型的变更文件表格或列表: Added/Modified/Deleted>

## Testing

<说明如何测试变更，或"Needs testing">

## Related Issues

<通过Closes/Fixes/Relates to #N链接的问题，或"None">
```

### 创建PR

```bash
gh pr create \
  --title "<PR标题>" \
  --base <base-branch> \
  --body "<PR正文>"
  # 如果从$ARGUMENTS解析到--draft标志，则添加--draft
```

---

## 阶段 5 — VERIFY

```bash
gh pr view --json number,url,title,state,baseRefName,headRefName,additions,deletions,changedFiles
gh pr checks --json name,status,conclusion 2>/dev/null || true
```

---

## 阶段 6 — OUTPUT

向用户报告:

```
PR #<number>: <title>
URL: <url>
Branch: <head> → <base>
Changes: +<additions> -<deletions> across <changedFiles> files

CI Checks: <状态摘要 or "pending" or "none configured">

Artifacts referenced:
  - <PR正文中引用的PRD/计划>

Next steps:
  - gh pr view <number> --web   → 在浏览器中打开
  - /code-review <number>       → 审查PR
  - gh pr merge <number>        → 准备就绪后合并
```

---

## 边缘情况

- **没有`gh` CLI**: 停止: "需要GitHub CLI (`gh`)。安装: <https://cli.github.com/>"
- **未认证**: 停止: "请先运行 `gh auth login`。"
- **需要强制推送**: 如果远程已分叉且执行了变基，使用`git push --force-with-lease`（不使用`--force`）。
- **多个PR模板**: 如果`.github/PULL_REQUEST_TEMPLATE/`中有多个文件，列出并让用户选择。
- **大型PR（超过20个文件）**: 警告PR大小。如果变更可以逻辑上分开，建议拆分。
