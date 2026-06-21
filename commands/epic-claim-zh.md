---
description: 认领一个史诗级 Issue，标记协调状态，并同步本地所有权。
translated_from: epic-claim.md
translated_at: 2026-06-21
---

# /epic-claim

将一个史诗级 Issue 认领为某一工作单元的唯一事实来源。

使用协调脚本：

```bash
node scripts/github-coordination.js claim <issue-number> --repo <owner/repo> --actor <login>
```

具体功能：

1. 加载 Issue 正文和协调块。
2. 在 GitHub Issue 状态中将该史诗标记为已认领。
3. 更新标签和本地 SQLite 缓存。
4. 追加一条认领的审计评论。

兼容别名：

- `/orch-add-feature`
- `/orch-change-feature`
- `/prp-implement`
