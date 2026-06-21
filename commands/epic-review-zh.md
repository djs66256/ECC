---
description: 将史诗（Epic）审查标记为已请求、已批准或需要修改。
translated_from: epic-review.md
translated_at: 2026-06-21
---

# /epic-review

协调史诗（Epic）问题的审查状态。

```bash
node scripts/github-coordination.js review <issue-number> --repo <owner/repo> --review approved
```

功能说明：

1. 更新协调块中的审查状态。
2. 将审查标签同步到 GitHub。
3. 在审计评论中记录审查结果。
4. 使本地缓存与问题正文保持一致。

兼容别名：

- `/review-pr`
- `/code-review`
