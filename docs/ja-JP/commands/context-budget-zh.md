---
description: 分析智能体（Agent）、技能（Skill）、MCP 服务器和规则之间的上下文窗口使用情况，寻找优化机会。有助于减少 Token 开销并避免性能警告。
translated_from: context-budget.md
translated_at: 2026-06-21
---

# 上下文预算优化工具

分析 Claude Code 配置中的上下文窗口消耗量，提供减少 Token 开销的实用建议。

## 使用方法

```
/context-budget [--verbose]
```

* 默认模式：提供摘要和主要建议
* `--verbose`：提供每个组件的完整明细

$ARGUMENTS

## 操作步骤

**context-budget** 技能（`skills/context-budget/SKILL.md`）执行时，输入以下内容：

1. 如果 `$ARGUMENTS` 中存在 `--verbose` 标志，则传入该标志
2. 除非用户另行指定，否则假定为 200K 上下文窗口（Claude Sonnet 默认值）
3. 遵循技能的四个阶段：清单（Inventory）→ 分类（Classification）→ 问题检测（Problem Detection）→ 报告（Report）
4. 向用户输出格式化后的上下文预算报告

所有扫描逻辑、Token 估算、问题检测和报告格式均由技能负责。
