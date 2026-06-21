---
description: 列出所有已配置的 hookify 规则
translated_from: hookify-list.md
translated_at: 2026-06-21
---

搜索所有 hookify 规则并以格式化表格显示。

## 步骤

1. 搜索所有 `.claude/hookify.*.local.md` 文件
2. 读取每个文件的 frontmatter：
   - `name`
   - `enabled`
   - `event`
   - `action`
   - `pattern`
3. 以表格形式显示：

| 规则 | 启用 | 事件 | 模式 | 文件 |
|--------|------|---------|---------|---------|

4. 显示规则数量，并通知可通过 `/hookify-configure` 稍后更改状态。
