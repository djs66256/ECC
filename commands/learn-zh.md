---
description: 从当前会话中提取可复用的模式，并将其保存为候选技能或指导指南。
translated_from: learn.md
translated_at: 2026-06-21
---

# /learn - 提取可复用模式

分析当前会话，提取任何值得保存为技能的模式。

## 触发条件

在会话进行中的任何时刻，当你解决了一个非 trivial 的问题时，运行 `/learn`。

## 需要提取的内容

查找以下内容：

1. **错误解决模式**
   - 发生了什么错误？
   - 根本原因是什么？
   - 什么修复了它？
   - 这对类似错误是否可复用？

2. **调试技巧**
   - 非显而易见的调试步骤
   - 有效的工具组合
   - 诊断模式

3. **变通方案**
   - 库的怪异行为
   - API 限制
   - 特定版本的修复

4. **项目特定模式**
   - 发现的代码库约定
   - 做出的架构决策
   - 集成模式

## 输出格式

在 `~/.claude/skills/learned/[pattern-name].md` 创建一个技能文件：

```markdown
# [Descriptive Pattern Name]

**Extracted:** [Date]
**Context:** [Brief description of when this applies]

## Problem
[What problem this solves - be specific]

## Solution
[The pattern/technique/workaround]

## Example
[Code example if applicable]

## When to Use
[Trigger conditions - what should activate this skill]
```

## 流程

1. 审查会话，寻找可提取的模式
2. 确定最有价值/最可复用的洞察
3. 草拟技能文件
4. 在保存前询问用户确认
5. 保存到 `~/.claude/skills/learned/`

## 注意事项

- 不要提取琐碎的修复（拼写错误、简单的语法错误）
- 不要提取一次性问题（特定 API 中断等）
- 专注于能够在未来会话中节省时间的模式
- 保持技能聚焦——每个技能只包含一个模式
