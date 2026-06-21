---
description: "从当前分支创建 GitHub PR — 自动发现模板、分析变更、推送并创建"
argument-hint: "[base-branch] (默认: main)"
translated_from: pr.md
translated_at: 2026-06-21
---

# 创建拉取请求

**输入**：`$ARGUMENTS` — 可选，可包含基础分支名称和/或标志（例如 `--draft`）。

**解析 `$ARGUMENTS`**：
- 提取任何被识别的标志（`--draft`）
- 将剩余的非标志文本视为基础分支名称
- 如果未指定，默认基础分支为 `main`

---

## 阶段 1 — 验证

检查前置条件：

```bash
git branch --show-current
git status --short
git log origin/<base>..HEAD --oneline
```

| 检查项 | 条件 | 失败时的处理 |
|---|---|---|
| 不在基础分支上 | 当前分支 ≠ 基础分支 | 停止："请先切换到一个功能分支。" |
| 工作区干净 | 无未提交的更改 | 警告："你有未提交的更改。请先提交或暂存。" |
| 有待推送的提交 | `git log origin/<base>..HEAD` 不为空 | 停止："没有领先于 `<base>` 的提交。无需创建 PR。" |
| 不存在已有 PR | `gh pr list --head <branch> --json number` 为空 | 停止："PR 已存在：#<number>。使用 `gh pr view <number> --web` 打开。" |

如果所有检查通过，则继续。

---

## 阶段 2 — 发现

### PR 模板

按顺序搜索 PR 模板：

1. `.github/PULL_REQUEST_TEMPLATE/` 目录 — 如果存在，列出文件让用户选择（或使用 `default.md`）
2. `.github/PULL_REQUEST_TEMPLATE.md`
3. `.github/pull_request_template.md`
4. `docs/pull_request_template.md`

如果找到，读取并使用其结构作为 PR 正文。

### 提交分析

```bash
git log origin/<base>..HEAD --format="%h %s" --reverse
```

分析提交以确定：
- **PR 标题**：使用 Conventional Commit 格式加类型前缀 — `feat: ...`、`fix: ...` 等。
  - 如果有多种类型，使用占主导地位的类型
  - 如果是单个提交，直接使用其消息
- **变更摘要**：按类型/领域对提交进行分组

### 文件分析

```bash
git diff origin/<base>..HEAD --stat
git diff origin/<base>..HEAD --name-only
```

对变更文件进行分类：源代码、测试、文档、配置、迁移。

### 规划产物

检查 `/plan-prd`、`/plan` 或旧版 PRP 工作流产生的相关产物：
- `.claude/prds/` — 本 PR 实现其里程碑的 PRD 文档
- `.claude/plans/` — 本 PR 执行的实现计划
- `.claude/PRPs/prds/` — 旧版 PRP 的 PRD 文档
- `.claude/PRPs/plans/` — 旧版 PRP 的实现计划
- `.claude/PRPs/reports/` — 旧版 PRP 的实现报告

如果存在，在 PR 正文中引用这些内容。

---

## 阶段 3 — 推送

```bash
git push -u origin HEAD
```

如果推送因分叉而失败：
```bash
git fetch origin
git rebase origin/<base>
git push -u origin HEAD
```

如果 rebase 出现冲突，停止并告知用户。

---

## 阶段 4 — 创建

### 使用模板

如果在阶段 2 中找到了 PR 模板，使用提交和文件分析结果填写每个部分。保留所有模板部分 — 如果不适用则将部分留为"不适用 (N/A)"，而不是删除它们。

### 无模板时

使用以下默认格式：

```markdown
## 摘要

<1-2 句话描述此 PR 做了什么及原因>

## 变更

<按领域分组的变更列表>

## 变更文件

<变更文件表格或列表，附带变更类型：新增/修改/删除>

## 测试

<如何测试变更的描述，或"需要测试">

## 相关问题

<关联的问题，使用 Closes/Fixes/Relates to #N，或"无">
```

### 创建 PR

```bash
gh pr create \
  --title "<PR 标题>" \
  --base <base-branch> \
  --body "<PR 正文>"
  # 如果从 $ARGUMENTS 中解析到 --draft 标志，则添加 --draft
```

---

## 阶段 5 — 验证

```bash
gh pr view --json number,url,title,state,baseRefName,headRefName,additions,deletions,changedFiles
gh pr checks --json name,status,conclusion 2>/dev/null || true
```

---

## 阶段 6 — 输出

向用户报告：

```
PR #<number>: <title>
URL: <url>
Branch: <head> → <base>
Changes: +<additions> -<deletions> across <changedFiles> files

CI Checks: <status summary or "pending" or "none configured">

Artifacts referenced:
  - <any PRDs/plans linked in PR body>

Next steps:
  - gh pr view <number> --web   → open in browser
  - /code-review <number>       → review the PR
  - gh pr merge <number>        → merge when ready
```

---

## 边界情况

- **无 `gh` CLI**：停止并提示："需要 GitHub CLI (`gh`)。安装地址：<https://cli.github.com/>"
- **未认证**：停止并提示："请先运行 `gh auth login`。"
- **需要强制推送**：如果远程已分叉且执行了 rebase，使用 `git push --force-with-lease`（绝不使用 `--force`）。
- **多个 PR 模板**：如果 `.github/PULL_REQUEST_TEMPLATE/` 有多个文件，列出供用户选择。
- **超大 PR（超过 20 个文件）**：警告 PR 规模过大。如果变更在逻辑上可分离，建议拆分为多个 PR。
