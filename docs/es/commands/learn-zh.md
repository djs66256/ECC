---
description: 从当前会话中提取可复用的模式，并将其保存为候选 skills 或指南。
translated_from: learn.md
translated_at: 2026-06-21
---

# /learn - 提取可复用模式 (Extract Reusable Patterns)

分析当前会话，提取值得保存为 skills 的任何模式。

## 触发时机 (Trigger)

在会话期间的任何时候，当解决了一个非琐碎的问题时，执行 `/learn`。

## 提取内容 (What to Extract)

查找以下内容：

1. **错误解决模式 (Error Resolution Patterns)**
   - 发生了什么错误？
   - 根本原因是什么？
   - 什么方法解决了它？
   - 该模式是否可复用于类似错误？

2. **调试技巧 (Debugging Techniques)**
   - 非显而易见的调试步骤
   - 有效的工具组合
   - 诊断模式

3. **解决方案变通 (Workarounds)**
   - 库的特殊行为
   - API 限制
   - 特定版本的修复方法

4. **项目特定模式 (Project-Specific Patterns)**
   - 发现的代码库约定
   - 做出的架构决策
   - 集成模式

## 输出格式 (Output Format)

在 `~/.claude/skills/learned/[pattern-name].md` 创建 skill 文件：

```markdown
# [模式的描述性名称]

**提取日期:** [日期]
**上下文:** [适用场景的简要描述]

## 问题
[该模式解决的问题 — 要具体]

## 解决方案
[模式/技巧/变通方案]

## 示例
[代码示例（如适用）]

## 何时使用
[触发条件 — 什么情况下应激活此 skill]
```

## 流程 (Process)

1. 检查会话中是否有可提取的模式
2. 识别最有价值/最可复用的见解
3. 起草 skill 文件
4. 请求用户确认后再保存
5. 保存到 `~/.claude/skills/learned/`

## 注意事项 (Notes)

- 不要提取琐碎的修复（拼写错误、简单的语法错误）
- 不要提取一次性问题（特定 API 中断等）
- 专注于能节省未来会话时间的模式
- 保持 skill 的专注性 — 一个模式对应一个 skill
