---
name: github-ops
description: GitHub 仓库操作、自动化和管理。使用 gh CLI 进行问题分类、PR 管理、CI/CD 操作、发布管理和安全监控。当用户想要管理 GitHub 议题 (Issues)、拉取请求 (PRs)、CI 状态、发布版本、贡献者、过时项或任何超出简单 git 命令的 GitHub 运维任务时使用。
metadata:
  origin: ECC
translated_from: github-ops/SKILL.md
translated_at: 2026-06-22
---

# GitHub 操作 (GitHub Operations)

管理 GitHub 仓库，重点关注社区健康、CI 可靠性和贡献者体验 (contributor experience)。

## 何时激活 (When to Activate)

- 分类议题 (Issues)：分类、打标签、回复、去重
- 管理拉取请求 (PRs)：审查状态、CI 检查、过时 PR、合并准备
- 调试 CI/CD 失败
- 准备发布版本 (Releases) 和变更日志 (Changelogs)
- 监控 Dependabot 和安全警报
- 管理开源项目中的贡献者体验
- 用户说"检查 GitHub"、"分类议题"、"审查 PR"、"合并"、"发布"、"CI 坏了"

## 工具要求 (Tool Requirements)

- **gh CLI**：用于所有 GitHub API 操作
- 通过 `gh auth login` 配置的仓库访问权限

## 议题分类 (Issue Triage)

按类型和优先级对每个议题进行分类：

**类型 (Types)：** bug、feature-request、question、documentation、enhancement、duplicate、invalid、good-first-issue

**优先级 (Priority)：** critical（破坏性/安全性）、high（重大影响）、medium（锦上添花）、low（外观性）

### 分类工作流 (Triage Workflow)

1. 阅读议题标题、正文和评论
2. 检查是否与已有议题重复（按关键词搜索）
3. 通过 `gh issue edit --add-label` 添加适当的标签
4. 对于问题：起草并发布有帮助的回复
5. 对于需要更多信息的 Bug：要求提供复现步骤
6. 对于优秀的首个议题：添加 `good-first-issue` 标签
7. 对于重复项：回复并附上原议题链接，添加 `duplicate` 标签

```bash
# Search for potential duplicates
gh issue list --search "keyword" --state all --limit 20

# Add labels
gh issue edit <number> --add-label "bug,high-priority"

# Comment on issue
gh issue comment <number> --body "Thanks for reporting. Could you share reproduction steps?"
```

## PR 管理 (PR Management)

### 审查清单 (Review Checklist)

1. 检查 CI 状态：`gh pr checks <number>`
2. 检查是否可合并：`gh pr view <number> --json mergeable`
3. 检查时效和最近活动
4. 标记超过 5 天无人审查的 PR
5. 对于社区 PR：确保包含测试并遵循项目规范

### 过时策略 (Stale Policy)

- 14 天以上无活动的议题：添加 `stale` 标签，评论要求更新
- 7 天以上无活动的 PR：评论询问是否仍在进行
- 30 天后无回复自动关闭过时议题（添加 `closed-stale` 标签）

```bash
# Find stale issues (no activity in 14+ days)
gh issue list --label "stale" --state open

# Find PRs with no recent activity
gh pr list --json number,title,updatedAt --jq '.[] | select(.updatedAt < "2026-03-01")'
```

## CI/CD 操作 (CI/CD Operations)

当 CI 失败时：

1. 检查工作流运行：`gh run view <run-id> --log-failed`
2. 识别失败的步骤
3. 判断是不稳定测试 (flaky test) 还是真实失败
4. 对于真实失败：定位根本原因并建议修复
5. 对于不稳定测试：记录模式供后续调查

```bash
# List recent failed runs
gh run list --status failure --limit 10

# View failed run logs
gh run view <run-id> --log-failed

# Re-run a failed workflow
gh run rerun <run-id> --failed
```

## 发布管理 (Release Management)

准备发布时：

1. 检查 main 分支上所有 CI 均为绿色
2. 审查未发布的变更：`gh pr list --state merged --base main`
3. 从 PR 标题生成变更日志
4. 创建发布版本：`gh release create`

```bash
# List merged PRs since last release
gh pr list --state merged --base main --search "merged:>2026-03-01"

# Create a release
gh release create v1.2.0 --title "v1.2.0" --generate-notes

# Create a pre-release
gh release create v1.3.0-rc1 --prerelease --title "v1.3.0 Release Candidate 1"
```

## 安全监控 (Security Monitoring)

```bash
# Check Dependabot alerts
gh api repos/{owner}/{repo}/dependabot/alerts --jq '.[].security_advisory.summary'

# Check secret scanning alerts
gh api repos/{owner}/{repo}/secret-scanning/alerts --jq '.[].state'

# Review and auto-merge safe dependency bumps
gh pr list --label "dependencies" --json number,title
```

- 审查并自动合并安全的依赖项更新 (dependency bumps)
- 立即标记任何严重/高危警报
- 至少每周检查一次 Dependabot 新警报

## 质量门禁 (Quality Gate)

在完成任何 GitHub 运维任务之前：
- 所有已分类的议题都有适当的标签
- 不存在超过 7 天无审查或评论的 PR
- CI 失败已被调查（不仅仅是重新运行）
- 发布版本包含准确的变更日志
- 安全警报已被确认和跟踪
