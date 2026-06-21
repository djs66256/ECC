---
description: 从 GitHub 同步史诗级议题（epic issue）的议题正文、标签和本地协调快照。
translated_from: epic-sync.md
translated_at: 2026-06-21
---

# /epic-sync

对史诗级议题（epic issue）运行确定性同步。

```bash
node scripts/github-coordination.js sync --repo <owner/repo>
```

功能说明：

1. 将议题正文作为规范的史诗状态（epic state）进行读取。
2. 将协调块（coordination block）与标签进行同步对齐。
3. 为每个史诗级议题（epic issue）写入新的本地快照。
4. 保持 SQLite 缓存与 GitHub 一致。

兼容性别名：

- `/projects`
- `/work-items sync-github`
