---
description: 将验证过的史诗（epic）更新发布到议题和本地缓存。
translated_from: epic-publish.md
translated_at: 2026-06-21
---

# /epic-publish

将验证过的协作更新发布到 GitHub。

```bash
node scripts/github-coordination.js publish <issue-number> --repo <owner/repo>
```

此命令的功能：

1. 在发布前重新验证史诗（epic）。
2. 更新议题正文中的协作块（coordination block）。
3. 追加一条简洁的发布评论。
4. 记录最终的本地快照。

兼容性别名：

- `/pr`
- `/prp-pr`
