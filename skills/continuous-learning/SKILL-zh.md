---
name: continuous-learning
description: "[已弃用 - 请使用 continuous-learning-v2] 旧版 v1 stop-hook 技能提取器。v2 是严格的超集，提供基于直觉 (instinct)、限定项目范围、钩子可靠 (hook-reliable) 的学习方式。请勿调用 v1；将持续学习、会话学习和模式提取请求路由到 continuous-learning-v2。"
metadata:
  origin: ECC
translated_from: continuous-learning/SKILL.md
translated_at: 2026-06-22
---

# 持续学习技能 - 已弃用 (Continuous Learning Skill - DEPRECATED)

> **已于 2026-04-28 弃用。** 请使用 `continuous-learning-v2` 替代。v2 是严格的超集：stop-hook 观察变为 PreToolUse/PostToolUse 观察，完整技能变为带有置信度评分 (confidence scoring) 的原子化直觉 (atomic instincts)，仅全局存储变为限定项目范围加全局提升 (project-scoped plus global promotion)。
>
> 此文件保留用于存档参考以及与现有安装的向后兼容性 (backward compatibility)。

---

## 原始 v1 文档（存档）

自动评估 Claude Code 会话结束时的内容，提取可复用的模式，并将其保存为已学习的技能 (learned skills)。

## 激活时机 (When to Activate)

- 设置从 Claude Code 会话中自动提取模式
- 配置用于会话评估的 Stop 钩子 (Stop hook)
- 审查或整理 `~/.claude/skills/learned/` 中的已学习技能
- 调整提取阈值或模式类别
- 比较 v1（本版本）与 v2（基于直觉）的方法

## 状态 (Status)

此 v1 技能仍受支持，但 `continuous-learning-v2` 是新安装的首选路径。当你明确需要更简单的 Stop-hook 提取流程，或需要与旧的已学习技能工作流保持兼容性时，可以保留 v1。

## 工作原理 (How It Works)

该技能作为 **Stop 钩子 (Stop hook)** 在每个会话结束时运行：

1. **会话评估 (Session Evaluation)**：检查会话是否包含足够数量的消息（默认：10 条以上）
2. **模式检测 (Pattern Detection)**：从会话中识别可提取的模式
3. **技能提取 (Skill Extraction)**：将有用的模式保存到 `~/.claude/skills/learned/`

## 配置 (Configuration)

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

## 模式类型 (Pattern Types)

| 模式 (Pattern) | 说明 (Description) |
|---------|-------------|
| `error_resolution` | 特定错误的解决方式 |
| `user_corrections` | 来自用户纠正的模式 |
| `workarounds` | 框架/库问题的解决方案 |
| `debugging_techniques` | 有效的调试方法 |
| `project_specific` | 项目特定的约定 |

## 钩子设置 (Hook Setup)

添加至你的 `~/.claude/settings.json`：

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

## 为什么选择 Stop Hook？

- **轻量 (Lightweight)**：仅在会话结束时运行一次
- **非阻塞 (Non-blocking)**：不会为每条消息增加延迟
- **完整上下文 (Complete context)**：可访问完整的会话记录

## 相关 (Related)

- [长篇指南 (The Longform Guide)](https://x.com/affaanmustafa/status/2014040193557471352) - 关于持续学习的章节
- `/learn` 命令 - 会话中的手动模式提取

---

## 对比说明（研究：2025 年 1 月）

### 对比 Homunculus

Homunculus v2 采用了更复杂的方法：

| 特性 (Feature) | 我们的方法 (Our Approach) | Homunculus v2 |
|---------|--------------|---------------|
| 观察方式 (Observation) | Stop 钩子（会话结束时） | PreToolUse/PostToolUse 钩子（100% 可靠） |
| 分析方式 (Analysis) | 主上下文 | 后台代理 (Background agent, Haiku) |
| 粒度 (Granularity) | 完整技能 | 原子化"直觉" (Atomic instincts) |
| 置信度 (Confidence) | 无 | 0.3-0.9 加权 |
| 演化方式 (Evolution) | 直接生成技能 | 直觉 → 聚类 → 技能/命令/代理 |
| 分享方式 (Sharing) | 无 | 导出/导入直觉 |

**来自 homunculus 的关键洞察：**
> "v1 依赖技能来观察。技能是概率性的——大约 50-80% 的概率触发。v2 使用钩子进行观察（100% 可靠），并以直觉 (instincts) 作为学习行为的原子单位。"

### 潜在的 v2 增强功能 (Potential v2 Enhancements)

1. **基于直觉的学习 (Instinct-based learning)** - 更小、原子的行为，带有置信度评分
2. **后台观察者 (Background observer)** - Haiku 代理并行分析
3. **置信度衰减 (Confidence decay)** - 直觉在被矛盾时降低置信度
4. **领域标记 (Domain tagging)** - 代码风格、测试、git、调试等
5. **演化路径 (Evolution path)** - 将相关直觉聚类为技能/命令

完整规范请参阅：`docs/continuous-learning-v2-spec.md`
