---
name: continuous-learning
description: "[已弃用 - 改用 continuous-learning-v2] 基于旧版 Stop 钩子的 Skill 提取器。v2 是基于直觉学习的严格超集，支持项目级范围和可靠钩子。请勿调用 v1；将学习持续学习、会话学习和模式提取请求引导至 continuous-learning-v2。"
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# 持续学习 Skill - 已弃用

> **于 2026-04-28 弃用。** 请改用 `continuous-learning-v2`。v2 是严格的超集：基于 Stop 钩子的观察升级为基于 PreToolUse/PostToolUse 钩子的观察，完整 skill 升级为带有置信度评分的原子化直觉，仅全局存储升级为项目级作用域存储加全局晋升。
>
> 此文件保留作为归档参考，并与现有安装保持向后兼容。

---

## 原始 v1 文档（归档）

在 Claude Code 会话结束时自动评估会话，提取可复用的模式，并将其保存为已学习的 skill。

## 适用场景

- 配置从 Claude Code 会话中自动提取模式
- 配置用于会话评估的 Stop 钩子
- 审阅或整理 `~/.claude/skills/learned/` 下的已学习 skill
- 调整提取阈值或模式分类
- 对比 v1（本版本）与 v2（基于直觉）的方法

## 状态

本 v1 skill 仍受支持，但 `continuous-learning-v2` 是新安装的首选路径。当明确需要更简单的 Stop 钩子提取流程，或需要与旧版已学习 skill 工作流保持兼容时，保留 v1。

## 工作原理

本 skill 在每个会话结束时作为 **Stop 钩子** 执行：

1. **会话评估**：检查会话是否有足够多的消息（默认为 10 条以上）
2. **模式检测**：从会话中识别可提取的模式
3. **Skill 提取**：将有价值的模式保存到 `~/.claude/skills/learned/`

## 配置

编辑 `config.json` 以自定义：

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

| 模式 | 描述 |
|--------|-------------|
| `error_resolution` | 特定错误是如何解决的 |
| `user_corrections` | 用户修正的模式 |
| `workarounds` | 框架/库特有问题的解决方案 |
| `debugging_techniques` | 有效的调试方法 |
| `project_specific` | 项目特定的约定 |

## 钩子配置

添加到你的 `~/.claude/settings.json`：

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

## 为什么选择 Stop 钩子？

- **轻量**：在会话结束时只执行一次
- **非阻塞**：不会给每条消息增加延迟
- **完整上下文**：能访问完整的会话记录

## 相关

- `/learn` — 在会话中手动提取模式

---

## 对比笔记（研究时间：2025 年 1 月）

### vs Homunculus

Homunculus v2 采用了更复杂的方法：

| 特性 | 我们的方法 | Homunculus v2 |
|----------------|-----------------|---------------|
| 观察方式 | Stop 钩子（会话结束时） | PreToolUse/PostToolUse 钩子（100% 可靠） |
| 分析 | 主上下文 | 后台 Agent（Haiku） |
| 粒度 | 完整的 skill | 原子化"直觉" |
| 置信度 | 无 | 加权 0.3-0.9 |
| 演进方式 | 直接转为 skill | 直觉 → 聚类 → skill/命令/Agent |
| 分享 | 无 | 导出/导入直觉 |

**Homunculus 的关键洞察：**
> "v1 依赖 skill 进行观察。skill 是概率性的——大约 50-80% 的时间会被触发。v2 使用钩子进行观察（100% 可靠），并以直觉作为学习行为的原子单元。"

### v2 的潜在改进

1. **基于直觉的学习** — 更小、更原子的行为，带有置信度评分
2. **后台观察者** — Haiku Agent 并行分析
3. **置信度衰减** — 直觉在受到反驳时降低置信度
4. **领域标签** — 代码风格（code-style）、测试（testing）、Git、调试（debugging）等
5. **演进路径** — 将相关直觉聚合成 skill/命令

参见：`docs/continuous-learning-v2-spec.md` 获取完整规范。
