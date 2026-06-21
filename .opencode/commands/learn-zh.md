---
description: 从当前会话中提取模式和经验
agent: everything-claude-code:build
translated_from: learn.md
translated_at: 2026-06-21
---

# 学习指令 (Learn Command)

从当前会话中提取模式、经验和可复用的洞见：$ARGUMENTS

## 你的任务 (Your Task)

分析对话和代码变更，提取以下内容：

1. **发现的模式** — 重复出现的解决方案或方法
2. **应用的最佳实践** — 效果良好的技术
3. **需避免的错误** — 遇到的问题及解决方案
4. **可复用的代码片段** — 值得保存的代码模式

## 输出格式 (Output Format)

### 发现的模式 (Patterns Discovered)

**模式：[名称] (Pattern: [Name])**
- 上下文：何时使用此模式
- 实现方式：如何应用
- 示例：代码片段

### 应用的最佳实践 (Best Practices Applied)

1. [实践名称]
   - 为何有效
   - 何时应用

### 需避免的错误 (Mistakes to Avoid)

1. [错误描述]
   - 出了什么问题
   - 如何预防

### 建议的技能更新 (Suggested Skill Updates)

如果模式具有重要意义，建议更新以下内容：
- `skills/coding-standards/SKILL.md`
- `skills/[domain]/SKILL.md`
- `rules/[category].md`

## 本能格式（用于持续学习 v2）(Instinct Format (for continuous-learning-v2))

```json
{
  "trigger": "[situation that triggers this learning]",
  "action": "[what to do]",
  "confidence": 0.7,
  "source": "session-extraction",
  "timestamp": "[ISO timestamp]"
}
```

---

**提示**：在长时间会话中定期运行 `/learn`，以便在上下文压缩之前捕获洞见。
