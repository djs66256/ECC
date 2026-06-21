---
description: "从当前分支创建GitHub PR（含未推送的提交）— 模板检测、变更分析、推送"
argument-hint: "[base-branch]（默认: main）"
translated_from: prp-pr.md
translated_at: 2026-06-21
---

# 拉取请求 (Pull Request) 的创建

> 由 PRPs-agentic-eng 的 Wirasm 改编。PRP 工作流系列的一部分。

**输入**: `$ARGUMENTS` — 可选。可能包含基础分支名或标志（例如 `--draft`）。

**`$ARGUMENTS` 解析**:
- 提取已识别的标志（`--draft`）
- 将剩余的非标志文本作为基础分支名处理
- 若未指定，基础分支默认为 `main`

---

## 阶段 1 — VALIDATE

检查前置条件:

```bash
git branch --show-current
git status --short
git log origin/<base>..HEAD --oneline
```

| 检查项 | 条件 | 失败时的操作 |
|---|---|---|
| 不在基础分支上 | 当前分支 ≠ base | 停止: "请先切换到功能分支。" |
| 工作目录干净 | 没有未提交的更改 | 警告: "存在未提交的更改。请提交或暂存。使用 `/prp-commit` 进行提交。" |
| 存在领先提交 | `git log origin/<base>..HEAD` 不为空 | 停止: "没有领先于 `<base>` 的提交。没有内容可创建 PR。" |
| 不存在已有 PR | `gh pr list --head <branch> --json number` 为空 | 停止: "PR 已存在: #<number>。使用 `gh pr view <number> --web` 打开。" |

所有检查通过则继续。

---

## 阶段 2 — DISCOVER

### PR 模板

按顺序查找 PR 模板:

1. `.github/PULL_REQUEST_TEMPLATE/` 目录 — 若存在，列出文件让用户选择（或使用 default.md）
2. `.github/PULL_REQUEST_TEMPLATE.md`
3. `.github/pull_request_template.md`
4. `docs/pull_request_template.md`

若找到，读取并用于 PR 正文的结构。

### 提交分析

```bash
git log origin/<base>..HEAD --format="%h %s" --reverse
```

分析提交以确定:
- **PR 标题**: 使用带类型前缀的 conventional commit 格式 — `feat: ...`、`fix: ...` 等
  - 若存在多种类型，使用主导类型
  - 若为单一提交，直接使用该提交信息
- **变更摘要**: 按类型/领域对提交进行分组

### 文件分析

```bash
git diff origin/<base>..HEAD --stat
git diff origin/<base>..HEAD --name-only
```

将变更文件分类: 源代码、测试、文档、配置、迁移。

### PRP 产物

检查相关的 PRP 产物:
- `.claude/PRPs/reports/` — 实现报告
- `.claude/PRPs/plans/` — 已执行的计划
- `.claude/PRPs/prds/` — 相关 PRD

若存在，在 PR 正文中引用。

---

## 阶段 3 — PUSH

```bash
git push -u origin HEAD
```

若因分叉 (divergence) 导致推送失败:
```bash
git fetch origin
git rebase origin/<base>
git push -u origin HEAD
```

若发生变基冲突，停止并通知用户。

---

## 阶段 4 — CREATE

### 有模板

若在阶段 2 中找到 PR 模板，则使用提交和文件分析填写每个部分。保留模板的所有部分 — 不相关的部分不删除，标记为 "N/A"。

### 无模板

使用以下默认格式:

```markdown
## Summary

<简述此 PR 的内容和原因，1-2 句话>

## Changes

<按领域分组的变更列表>

## Files Changed

<带变更类型的变更文件表格或列表: Added/Modified/Deleted>

## Testing

<说明如何测试这些变更，或填写 "Needs testing">

## Related Issues

<使用 Closes/Fixes/Relates to #N 链接的问题，或填写 "None">
```

### 创建 PR

```bash
gh pr create \
  --title "<PR 标题>" \
  --base <base-branch> \
  --body "<PR 正文>"
  # 若从 $ARGUMENTS 中解析出 --draft 标志，则添加 --draft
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
  - <PR 正文中链接的 PRP 报告/计划>

Next steps:
  - gh pr view <number> --web   → 在浏览器中打开
  - /code-review <number>       → 审查 PR
  - gh pr merge <number>        → 准备就绪后合并
```

---

## 边界情况

- **缺少 `gh` CLI**: 停止: "需要 GitHub CLI (`gh`)。安装: <https://cli.github.com/>"
- **未认证**: 停止: "请先运行 `gh auth login`。"
- **需要强制推送**: 若远程已分叉且执行了变基，使用 `git push --force-with-lease`（不要使用 `--force`）。
- **多个 PR 模板**: 若 `.github/PULL_REQUEST_TEMPLATE/` 下有多个文件，列出让用户选择。
- **大型 PR（超过 20 个文件）**: 警告 PR 的大小。若变更在逻辑上可分离，建议拆分。
