---
description: 验证 Epic 就绪状态、依赖关系和协调策略。
translated_from: epic-validate.md
translated_at: 2026-06-21
---

# /epic-validate

在发布或移交审查之前，验证单个 Epic 议题。

```bash
node scripts/github-coordination.js validate <issue-number> --repo <owner/repo>
```

此命令检查以下内容：

1. 协调状态存在且可解析。
2. 验证状态满足策略要求。
3. 声明的依赖项已关闭。
4. Epic 已准备好进入下一工作流阶段。

兼容别名：

- `/quality-gate`
