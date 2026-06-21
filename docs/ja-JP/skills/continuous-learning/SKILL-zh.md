---
name: continuous-learning
description: 从Claude Code会话中自动提取可复用的模式，并将其作为已学习的技能保存以供将来使用。
translated_from: SKILL.md
translated_at: 2026-06-21
---

# 持续学习技能

在Claude Code会话结束时自动评估，提取可复用的模式并将其保存为已学习的技能。

## 工作原理

此技能在每个会话结束时作为**Stop钩子**执行：

1. **会话评估**：确认会话是否有足够消息（默认：10条以上）
2. **模式检测**：识别可从会话中提取的模式
3. **技能提取**：将有价值的模式保存到`~/.claude/skills/learned/`

## 配置

编辑`config.json`进行定制：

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
| `error_resolution` | 特定错误的解决方法 |
| `user_corrections` | 用户修正中的模式 |
| `workarounds` | 应对框架/库特性的解决方案 |
| `debugging_techniques` | 有效的调试方法 |
| `project_specific` | 项目特定约定 |

## 钩子配置

添加到`~/.claude/settings.json`：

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

## 使用Stop钩子的理由

- **轻量**：仅在会话结束时执行一次
- **非阻塞**：不会给所有消息增加延迟
- **完整上下文**：可访问整个会话的转录记录

## 相关参考

- [The Longform Guide](https://x.com/affaanmustafa/status/2014040193557471352) - 关于持续学习的章节
- `/learn`命令 - 会话中手动提取模式

---

## 对比笔记（调研时间：2025年1月）

### vs Homunculus

Homunculus v2采用了更精巧的方法：

| 功能 | 此方法 | Homunculus v2 |
|---------|--------------|---------------|
| 观察 | Stop钩子（会话结束时） | PreToolUse/PostToolUse钩子（100%可靠性） |
| 分析 | 主上下文 | 后台代理（Haiku） |
| 粒度 | 完整技能 | 原子化的"本能" |
| 可信度 | 无 | 0.3-0.9的权重 |
| 演进 | 直接到技能 | 本能 → 聚类 → 技能/命令/代理 |
| 共享 | 无 | 本能的导出/导入 |

**来自homunculus的重要洞察：**
> "v1依赖技能进行观察。技能是概率性的，触发率约为50-80%。v2使用钩子（100%可靠性）进行观察，并使用本能作为学习行为的原子单位。"

### v2的潜在改进方向

1. **基于本能的学习** - 带有可信度评分的更小、更原子化的行为
2. **后台观察者** - 并行分析的Haiku代理
3. **可信度衰减** - 出现矛盾时本能的可信度降低
4. **领域标签化** - 代码风格、测试、git、调试等
5. **演进路径** - 将相关的本能聚合成技能/命令

详情：请参阅`docs/continuous-learning-v2-spec.md`。
