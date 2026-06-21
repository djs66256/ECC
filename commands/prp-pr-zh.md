---
description: "从当前分支创建GitHub PR，包含未推送的提交——自动发现模板、分析变更、推送代码"
argument-hint: "[base-branch] (default: main)"
translated_from: prp-pr.md
translated_at: 2026-06-21
---

# 创建 Pull Request

> 改编自 PRPs-agentic-eng by Wirasm。属于 PRP 工作流系列的一部分。

**输入**：`$ARGUMENTS` — 可选，可包含基础分支名称和/或标志（例如 `--draft`）。

**解析 `$ARGUMENTS`**：
- 提取所有已识别的标志（`--draft`）
- 将剩余的非标志文本视为基础分支名称
- 如果未指定，默认基础分支为 `main`

---

## 阶段 1 — 验证 (VALIDATE)

检查前置条件：

```bash
git branch --show-current
git status --short
git log origin/<base>..HEAD --oneline
```

| 检查项 | 条件 | 失败时操作 |
|---|---|---|
| 不在基础分支上 | 当前分支 ≠ 目标分支 | 停止："请先切换到功能分支。" |
| 工作目录干净 | 无未提交变更 | 警告："你有未提交的变更。请先提交或暂存。使用 `/prp-commit` 提交。" |
| 有待推送的提交 | `git log origin/<base>..HEAD` 不为空 | 停止："当前没有领先于 `<base>` 的提交。无需创建 PR。" |
| 不存在已有 PR | `gh pr list --head <branch> --json number` 为空 | 停止："PR 已存在：#<number>。使用 `gh pr view <number> --web` 打开。" |

如果所有检查通过，继续执行。

---

## 阶段 2 — 发现 (DISCOVER)

### PR 模板

按顺序搜索 PR 模板：

1. `.github/PULL_REQUEST_TEMPLATE/` 目录 — 如果存在，列出文件让用户选择（或使用 `default.md`）
2. `.github/PULL_REQUEST_TEMPLATE.md`
3. `.github/pull_request_template.md`
4. `docs/pull_request_template.md`

如果找到，读取模板并将其结构用于 PR 正文。

### 提交分析

```bash
git log origin/<base>..HEAD --format="%h %s" --reverse
```

分析提交以确定：
- **PR 标题**：使用常规提交格式，包含类型前缀 — `feat: ...`、`fix: ...` 等。
  - 如果涉及多种类型，使用主导类型
  - 如果只有单个提交，直接使用其消息
- **变更摘要**：按类型/领域对提交进行分组

### 文件分析

```bash
git diff origin/<base>..HEAD --stat
git diff origin/<base>..HEAD --name-only
```

对变更文件进行分类：源代码、测试、文档、配置、迁移。

### PRP 产物

检查相关 PRP 产物：
- `.claude/PRPs/reports/` — 实施报告
- `.claude/PRPs/plans/` — 已执行的计划
- `.claude/PRPs/prds/` — 相关 PRD

如果存在，在 PR 正文中引用这些内容。

---

## 阶段 3 — 推送 (PUSH)

```bash
git push -u origin HEAD
```

如果推送因分支分歧而失败：
```bash
git fetch origin
git rebase origin/<base>
git push -u origin HEAD
```

如果变基发生冲突，停止并告知用户。

---

## 阶段 4 — 创建 (CREATE)

### 使用模板

如果在阶段 2 中找到了 PR 模板，使用提交和文件分析结果填充每个章节。保留所有模板章节 — 如果某部分不适用，则填写 "N/A"（不适用）而非删除。

### 无模板时

使用以下默认格式：

```markdown
## 摘要 (Summary)

<1-2 句话描述此 PR 的内容及原因>

## 变更 (Changes)

<按领域分组的变更列表>

## 变更文件 (Files Changed)

<变更文件列表，包含变更类型：新增/修改/删除>

## 测试 (Testing)

<描述变更的测试方式，或填写 "需要测试">

## 相关问题 (Related Issues)

<关联的问题，使用 Closes/Fixes/Relates to #N，或填写 "无">
```

### 创建 PR

```bash
gh pr create \
  --title "<PR title>" \
  --base <base-branch> \
  --body "<PR body>"
  # 如果从 $ARGUMENTS 中解析到 --draft 标志，则添加 --draft
```

---

## 阶段 5 — 验证 (VERIFY)

```bash
gh pr view --json number,url,title,state,baseRefName,headRefName,additions,deletions,changedFiles
gh pr checks --json name,status,conclusion 2>/dev/null || true
```

---

## 阶段 6 — 输出 (OUTPUT)

向用户报告：

```
PR #<number>: <title>
URL: <url>
分支: <head> → <base>
变更: +<additions> -<deletions> 涉及 <changedFiles> 个文件

CI 检查: <状态摘要 或 "等待中" 或 "未配置">

引用的产物:
  - <PR 正文中链接的任何 PRP 报告/计划>

后续步骤:
  - gh pr view <number> --web   → 在浏览器中打开
  - /code-review <number>       → 审查该 PR
  - gh pr merge <number>        → 准备就绪时合并
```

---

## 边界情况 (Edge Cases)

- **未安装 `gh` CLI**：停止并提示："需要 GitHub CLI (`gh`)。安装地址：<https://cli.github.com/>"
- **未认证**：停止并提示："请先运行 `gh auth login`。"
- **需要强制推送**：如果远程分支已分歧且已完成变基，使用 `git push --force-with-lease`（绝不使用 `--force`）。
- **多个 PR 模板**：如果 `.github/PULL_REQUEST_TEMPLATE/` 包含多个文件，列出它们并让用户选择。
- **大型 PR（超过 20 个文件）**：警告 PR 规模过大。如果变更在逻辑上可分离，建议拆分为多个 PR。
