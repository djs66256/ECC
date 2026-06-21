# /learn - 提取可复用模式

分析当前会话并提取值得保存为 skill 的模式。

## 触发条件

在会话的任何时刻，当你解决了一个非平凡问题后，运行 `/learn`。

## 提取内容

寻找以下内容：

1. **错误解决模式**
   - 发生了哪个错误？
   - 根本原因是什么？
   - 什么修复了它？
   - 这对类似错误可复用吗？

2. **调试技巧**
   - 非显而易见的调试步骤
   - 有效的工具组合
   - 诊断模式

3. **临时解决方案 (Workarounds)**
   - 库的特殊行为
   - API 限制
   - 特定版本的修复

4. **项目特定模式**
   - 发现的代码库约定
   - 做出的架构决策
   - 集成模式

## 输出格式

在 `~/.claude/skills/learned/[pattern-name].md` 创建一个 skill 文件：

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

1. 审查会话以识别可提取的模式
2. 识别最有价值/可复用的洞见
3. 草拟 skill 文件
4. 在保存前请求用户确认
5. 保存到 `~/.claude/skills/learned/`

## 备注

- 不提取琐碎的修复（拼写错误、简单语法错误）
- 不提取一次性问题（特定 API 不可用等）
- 专注于能在未来会话中节省时间的模式
- 保持 skill 聚焦——每个 skill 一个模式
