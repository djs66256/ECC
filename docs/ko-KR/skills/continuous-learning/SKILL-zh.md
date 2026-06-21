---
name: continuous-learning
description: 从 Claude Code 会话中自动提取可复用的模式，将其保存为经过学习的技能以供将来使用。
translated_from: SKILL.md
translated_at: 2026-06-21
origin: ECC
---

# 持续学习技能 (Continuous Learning Skill)

在 Claude Code 会话结束时自动进行评估，提取可复用的模式并将其保存为经过学习的技能。

## 激活时机

- 在 Claude Code 会话中设置自动模式提取时
- 配置用于会话评估的 Stop Hook (停止钩子) 时
- 在 `~/.claude/skills/learned/` 中审查或筛选经过学习的技能时
- 调整提取阈值或模式类别时
- 比较 v1（当前方式）与 v2（基于本能）两种方法时

## 工作原理

该技能在每个会话结束时作为 **Stop Hook** 执行：

1. **会话评估**：确认会话是否有足够多的消息（默认：10 条以上）
2. **模式检测**：识别会话中可提取的模式
3. **技能提取**：将有价值的模式保存到 `~/.claude/skills/learned/`

## 配置

编辑 `config.json` 进行自定义：

```json
{
  "min_session_length": 10,
  "extraction_threshold": "medium",
  "auto_approve": false,
  "learned_skills_path": "~/.claude/skills/learned/",
  "patterns_to_detect": [
    "error_resolution",
    "user_corrections",
    "workarounds",
    "debugging_techniques",
    "project_specific"
  ],
  "ignore_patterns": [
    "simple_typos",
    "one_time_fixes",
    "external_api_issues"
  ]
}
```

## 模式类型

| 模式 | 说明 |
|---------|-------------|
| `error_resolution` | 特定错误是如何解决的 |
| `user_corrections` | 来自用户修正的模式 |
| `workarounds` | 针对框架/库特殊情况的解决方案 |
| `debugging_techniques` | 有效的调试方法 |
| `project_specific` | 项目特有的约定 |

## Hook 设置

添加到 `~/.claude/settings.json`：

```json
{
  "hooks": {
    "Stop": [{
      "matcher": "*",
      "hooks": [{
        "type": "command",
        "command": "~/.claude/skills/continuous-learning/evaluate-session.sh"
      }]
    }]
  }
}
```

## 示例

### 自动模式提取配置示例

```json
{
  "min_session_length": 10,
  "extraction_threshold": "medium",
  "auto_approve": false,
  "learned_skills_path": "~/.claude/skills/learned/"
}
```

### Stop Hook 连接示例

```json
{
  "hooks": {
    "Stop": [{
      "matcher": "*",
      "hooks": [{
        "type": "command",
        "command": "~/.claude/skills/continuous-learning/evaluate-session.sh"
      }]
    }]
  }
}
```

## 为什么使用 Stop Hook

- **轻量**：仅在会话结束时执行一次
- **非阻塞**：不会给每条消息增加延迟
- **完整上下文**：可以访问完整会话记录

## 相关条目

- [The Longform Guide](https://x.com/affaanmustafa/status/2014040193557471352) - 持续学习部分
- `/learn` 命令 - 会话期间的手动模式提取

---

## 比较说明 (研究时间：2025年1月)

### vs Homunculus

Homunculus v2 采用了更精细的方法：

| 特性 | 我们的方法 | Homunculus v2 |
|---------|--------------|---------------|
| 观察 | Stop Hook（会话结束时） | PreToolUse/PostToolUse Hook（100% 可靠） |
| 分析 | 主上下文 | 后台代理 (Haiku) |
| 粒度 | 完整技能 | 原子化"本能" |
| 置信度 | 无 | 0.3-0.9 权重 |
| 进化 | 直接成为技能 | 本能 -> 聚类 -> 技能/命令/代理 |
| 共享 | 无 | 本能导出/导入 |

**Homunculus 的核心洞察：**
> "v1 依赖观察来形成技能。技能是概率性的，大约 50-80% 的概率会被执行。v2 使用 Hook（100% 可靠）进行观察，并将本能作为学习行为的原子单位。"

### 潜在的 v2 改进方向

1. **基于本能的学习 (Instinct-based Learning)** - 带有置信度分数的更小、更原子化的行为
2. **后台观察者 (Background Observer)** - 并行分析的 Haiku 代理
3. **置信度衰减 (Confidence Decay)** - 被反驳时降低本能的置信度
4. **领域标记 (Domain Tagging)** - code-style、testing、git、debugging 等
5. **进化路径 (Evolution Path)** - 将相关本能聚类为技能/命令

详细规范请参阅 [`continuous-learning-v2-spec.md`](../../../continuous-learning-v2-spec.md)。
