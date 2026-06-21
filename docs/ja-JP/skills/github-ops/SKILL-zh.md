---
name: github-ops
description: GitHub 操作、自动化、API 集成以及 CI/CD 工作流。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# GitHub Operations (GitHub 操作)

Manage GitHub repositories with a focus on community health, CI reliability, and contributor experience.
管理 GitHub 仓库，重点关注社区健康、CI 可靠性和贡献者体验。

## When to Activate (何时激活)

- Triaging issues (classifying, labeling, responding, deduplicating) — 分类处理 Issue（归类、打标签、回复、去重）
- Managing PRs (review status, CI checks, stale PRs, merge readiness) — 管理 PR（审查状态、CI 检查、过期 PR、合并就绪度）
- Debugging CI/CD failures — 调试 CI/CD 失败
- Preparing releases and changelogs — 准备发布版本和变更日志
- Monitoring Dependabot and security alerts — 监控 Dependabot 和安全告警
- Managing contributor experience on open-source projects — 管理开源项目的贡献者体验
- User says "check GitHub", "triage issues", "review PRs", "merge", "release", "CI is broken" — 用户提及"检查 GitHub""处理 Issue""审查 PR""合并""发布""CI 挂了"

## Tool Requirements (工具要求)

- **gh CLI** for all GitHub API operations — 用于所有 GitHub API 操作
- Repository access configured via `gh auth login` — 通过 `gh auth login` 配置仓库访问权限

## Issue Triage (Issue 分类处理)

按类型和优先级对每个 Issue 进行分类：

**Types (类型):** bug, feature-request, question, documentation, enhancement, duplicate, invalid, good-first-issue

**Priority (优先级):** critical (致命/安全相关), high (重大影响), medium (锦上添花), low (外观美化)

### Triage Workflow (分类处理工作流)

1. Read the issue title, body, and comments — 阅读 Issue 标题、正文和评论
2. Check if it duplicates an existing issue (search by keywords) — 检查是否与现有 Issue 重复（通过关键词搜索）
3. Apply appropriate labels via `gh issue edit --add-label` — 通过 `gh issue edit --add-label` 应用合适的标签
4. For questions: draft and post a helpful response — 对于提问：起草并发布有帮助的回复
5. For bugs needing more info: ask for reproduction steps — 对于需要更多信息的 Bug：要求提供复现步骤
6. For good first issues: add `good-first-issue` label — 对于适合新手的 Issue：添加 `good-first-issue` 标签
7. For duplicates: comment with link to original, add `duplicate` label — 对于重复 Issue：附上原始 Issue 链接并添加 `duplicate` 标签

```bash
# Search for potential duplicates (搜索潜在的重复 Issue)
gh issue list --search "keyword" --state all --limit 20

# Add labels (添加标签)
gh issue edit <number> --add-label "bug,high-priority"

# Comment on issue (在 Issue 上评论)
gh issue comment <number> --body "Thanks for reporting. Could you share reproduction steps?"
```

## PR Management (PR 管理)

### Review Checklist (审查清单)

1. Check CI status: `gh pr checks <number>` — 检查 CI 状态
2. Check if mergeable: `gh pr view <number> --json mergeable` — 检查是否可合并
3. Check age and last activity — 检查存在时间和最后活动时间
4. Flag PRs >5 days with no review — 标记超过 5 天未审查的 PR
5. For community PRs: ensure they have tests and follow conventions — 对于社区 PR：确保其包含测试并遵循规范

### Stale Policy (过期策略)

- Issues with no activity in 14+ days: add `stale` label, comment asking for update — 超过 14 天无活动的 Issue：添加 `stale` 标签，评论询问更新
- PRs with no activity in 7+ days: comment asking if still active — 超过 7 天无活动的 PR：评论询问是否仍在活跃
- Auto-close stale issues after 30 days with no response (add `closed-stale` label) — 30 天无回复后自动关闭过期 Issue（添加 `closed-stale` 标签）

```bash
# Find stale issues (no activity in 14+ days) (查找过期 Issue：超过 14 天无活动)
gh issue list --label "stale" --state open

# Find PRs with no recent activity (查找近期无活动的 PR)
gh pr list --json number,title,updatedAt --jq '.[] | select(.updatedAt < "2026-03-01")'
```

## CI/CD Operations (CI/CD 操作)

当 CI 失败时：

1. Check the workflow run: `gh run view <run-id> --log-failed` — 检查工作流运行记录
2. Identify the failing step — 识别失败步骤
3. Check if it is a flaky test vs real failure — 判断是不稳定测试还是真正的失败
4. For real failures: identify the root cause and suggest a fix — 对于真正的失败：定位根因并提出修复方案
5. For flaky tests: note the pattern for future investigation — 对于不稳定测试：记录模式以便未来调查

```bash
# List recent failed runs (列出最近失败的运行记录)
gh run list --status failure --limit 10

# View failed run logs (查看失败运行的日志)
gh run view <run-id> --log-failed

# Re-run a failed workflow (重新运行失败的工作流)
gh run rerun <run-id> --failed
```

## Release Management (发布管理)

准备发布时：

1. Check all CI is green on main — 确认 main 分支上的所有 CI 均为绿色通过
2. Review unreleased changes: `gh pr list --state merged --base main` — 审查未发布的变更
3. Generate changelog from PR titles — 根据 PR 标题生成变更日志
4. Create release: `gh release create` — 创建发布版本

```bash
# List merged PRs since last release (列出上次发布以来已合并的 PR)
gh pr list --state merged --base main --search "merged:>2026-03-01"

# Create a release (创建发布版本)
gh release create v1.2.0 --title "v1.2.0" --generate-notes

# Create a pre-release (创建预发布版本)
gh release create v1.3.0-rc1 --prerelease --title "v1.3.0 Release Candidate 1"
```

## Security Monitoring (安全监控)

```bash
# Check Dependabot alerts (检查 Dependabot 告警)
gh api repos/{owner}/{repo}/dependabot/alerts --jq '.[].security_advisory.summary'

# Check secret scanning alerts (检查密钥扫描告警)
gh api repos/{owner}/{repo}/secret-scanning/alerts --jq '.[].state'

# Review and auto-merge safe dependency bumps (审查并自动合并不存在安全隐患的依赖升级)
gh pr list --label "dependencies" --json number,title
```

- Review and auto-merge safe dependency bumps — 审查并自动合并不存在安全隐患的依赖升级
- Flag any critical/high severity alerts immediately — 立即标记任何致命/高严重性告警
- Check for new Dependabot alerts weekly at minimum — 至少每周检查一次新的 Dependabot 告警

## Quality Gate (质量门禁)

完成任何 GitHub 操作任务前，确保：

- all issues triaged have appropriate labels — 所有已分类的 Issue 都有合适的标签
- no PRs older than 7 days without a review or comment — 没有任何超过 7 天未被审查或评论的 PR
- CI failures have been investigated (not just re-run) — CI 失败已进行调查（而非仅重新运行）
- releases include accurate changelogs — 发布版本包含准确的变更日志
- security alerts are acknowledged and tracked — 安全告警已确认并跟踪
