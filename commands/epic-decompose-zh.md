---
description: 将一个大型 epic issue 分解为子任务，且不创建任务分支。
translated_from: epic-decompose.md
translated_at: 2026-06-21
---

# /epic-decompose

对单个 epic issue 进行任务分解的协调与同步。

```bash
node scripts/github-coordination.js decompose <issue-number> --repo <owner/repo>
```

功能说明：

1. 读取 epic issue 正文中的任务清单和依赖引用。
2. 将分解结果存储到协调区块中。
3. 避免将任务分支引入工作流。
4. 附加一条简洁的审计评论。

兼容别名：

- `/plan`
- `/prp-plan`
