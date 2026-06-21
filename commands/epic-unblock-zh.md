---
description: 扫描被阻塞的史诗级问题，并将其依赖已关闭的问题重新打开。
translated_from: epic-unblock.md
translated_at: 2026-06-21
---

# /epic-unblock

扫描已声明依赖全部完成的被阻塞史诗级问题（epic）。

```bash
node scripts/github-coordination.js unblock --repo <owner/repo>
```

功能说明：

1. 扫描仓库中的史诗级问题（epic issues）。
2. 检查每个被阻塞史诗的依赖列表。
3. 将完全解除阻塞的史诗移至就绪状态。
4. 更新标签、评论和本地快照。

兼容别名：

- `/loop-status`
