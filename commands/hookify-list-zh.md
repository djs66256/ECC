---
description: 列出所有已配置的 hookify 规则
translated_from: hookify-list.md
translated_at: 2026-06-21
---

查找并以格式化表格展示所有 hookify 规则。

## 步骤

1. 查找所有 `.claude/hookify.*.local.md` 文件
2. 读取每个文件的前置元数据：
   - `name`（名称）
   - `enabled`（是否启用）
   - `event`（事件）
   - `action`（动作）
   - `pattern`（模式）
3. 以表格形式展示：

| Rule（规则） | Enabled（启用） | Event（事件） | Pattern（模式） | File（文件） |
|------|---------|-------|---------|------|

4. 显示规则数量，并提醒用户后续可通过 `/hookify-configure` 更改状态。
