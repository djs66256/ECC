---
description: 通过分析 Git 历史生成 Skill 文件
agent: everything-claude-code:build
translated_from: skill-create.md
translated_at: 2026-06-21
---

# Skill Create 命令

分析 Git 历史以生成 Claude Code Skill：$ARGUMENTS

## 你的任务

1. **分析提交** - 从历史记录中进行模式识别
2. **提取模式** - 常见实践和约定
3. **生成 SKILL.md** - 结构化的 Skill 文档
4. **创建直觉** - 用于 continuous-learning-v2

## 分析流程

### 第一步：收集提交数据
```bash
# 最近提交
git log --oneline -100

# 按文件类型统计提交
git log --name-only --pretty=format: | sort | uniq -c | sort -rn

# 变更最多的文件
git log --pretty=format: --name-only | sort | uniq -c | sort -rn | head -20
```

### 第二步：识别模式

**提交信息模式 (Commit Message Patterns)**：
- 常见前缀（feat, fix, refactor）
- 命名约定
- 共同作者模式

**代码模式 (Code Patterns)**：
- 文件结构约定
- 导入组织方式
- 错误处理方法

**审查模式 (Review Patterns)**：
- 常见审查反馈
- 反复出现的修复类型
- 质量门禁

### 第三步：生成 SKILL.md

```markdown
# [Skill 名称]

## 概述
[本 Skill 教授的内容]

## 模式

### 模式 1：[名称]
- 何时使用
- 实现方式
- 示例

### 模式 2：[名称]
- 何时使用
- 实现方式
- 示例

## 最佳实践

1. [实践 1]
2. [实践 2]
3. [实践 3]

## 常见错误

1. [错误 1] - 如何避免
2. [错误 2] - 如何避免

## 示例

### 好示例
```[language]
// 代码示例
```

### 反模式
```[language]
// 不应做的事
```
```

### 第四步：生成直觉

用于 continuous-learning-v2：

```json
{
  "instincts": [
    {
      "trigger": "[场景]",
      "action": "[响应]",
      "confidence": 0.8,
      "source": "git-history-analysis"
    }
  ]
}
```

## 输出

创建以下文件：
- `skills/[name]/SKILL.md` - Skill 文档
- `skills/[name]/instincts.json` - 直觉集合

---

**提示**：运行 `/skill-create --instincts` 还可以为持续学习生成直觉。
