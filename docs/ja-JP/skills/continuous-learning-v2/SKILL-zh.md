---
name: continuous-learning-v2
description: 通过 Hook 观察会话，创建带置信度评分的原子性本能（Instinct），并将其演化为技能/命令/Agent 的本能驱动学习系统。
version: 2.0.0
translated_from: SKILL.md
translated_at: 2026-06-21
---

# Continuous Learning v2 - 本能驱动架构 (Instinct-Based Architecture)

通过置信度评分的微型学习行为——"本能（Instinct）"——将 Claude Code 会话转化为可复用知识的高级学习系统。

## v2 的新特性

| 功能 | v1 | v2 |
|---------|----|----|
| 观察 | Stop Hook（会话结束时） | PreToolUse/PostToolUse（100% 可靠性） |
| 分析 | 主上下文 | 后台 Agent（Haiku） |
| 粒度 | 完整技能 | 原子性"本能（Instinct）" |
| 置信度 | 无 | 0.3-0.9 权重 |
| 演化 | 直接生成技能 | 本能 -> 聚类 -> 技能/命令/Agent |
| 共享 | 无 | 本能的导出/导入 |

## 本能模型 (Instinct Model)

本能是小型的学习行为：

```yaml
---
id: prefer-functional-style
trigger: "when writing new functions"
confidence: 0.7
domain: "code-style"
source: "session-observation"
---

# 优先使用函数式风格

## Action
在适当情况下优先使用函数式模式而非类。

## Evidence
- 观察到函数式模式被优先选择了 5 次
- 用户于 2025-01-15 将基于类的方法改为函数式
```

**属性：**
- **原子性 (Atomic)** — 一个触发器，一个动作
- **置信度加权 (Confidence Weighted)** — 0.3 = 暂定，0.9 = 几乎确定
- **带领域标签 (Domain Tagged)** — code-style、testing、git、debugging、workflow 等
- **基于证据 (Evidence-Based)** — 追踪创建该本能的观察记录

## 工作原理

```
会话活动
      │
      │ Hook 捕获提示 + 工具使用（100% 可靠性）
      ▼
┌─────────────────────────────────────────┐
│         observations.jsonl              │
│   （提示、工具调用、结果）               │
└─────────────────────────────────────────┘
      │
      │ Observer Agent 读取（后台、Haiku）
      ▼
┌─────────────────────────────────────────┐
│          模式检测                        │
│   • 用户修正 -> 本能                     │
│   • 错误解决 -> 本能                     │
│   • 重复工作流 -> 本能                   │
└─────────────────────────────────────────┘
      │
      │ 创建/更新
      ▼
┌─────────────────────────────────────────┐
│         instincts/personal/             │
│   • prefer-functional.md (0.7)          │
│   • always-test-first.md (0.9)          │
│   • use-zod-validation.md (0.6)         │
└─────────────────────────────────────────┘
      │
      │ /evolve 聚类
      ▼
┌─────────────────────────────────────────┐
│              evolved/                   │
│   • commands/new-feature.md             │
│   • skills/testing-workflow.md          │
│   • agents/refactor-specialist.md       │
└─────────────────────────────────────────┘
```

## 快速开始

### 1. 启用观察 Hook

添加到 `~/.claude/settings.json`。

**作为插件安装时**（推荐）：

```json
插件的 `hooks/hooks.json` 会在 Claude Code v2.1+ 中被自动加载，因此 `~/.claude/settings.json` 中无需额外的 hook 配置。`observe.sh` 已在其中注册。

如果之前已将 `observe.sh` 复制到 `~/.claude/settings.json`，请删除重复的 `PreToolUse` / `PostToolUse` 块。重复注册会导致双重执行和 `${CLAUDE_PLUGIN_ROOT}` 解析错误。此变量仅在插件管理的 `hooks/hooks.json` 中被展开。

**手动安装到 `~/.claude/skills` 时**：

```json
{
  "hooks": {
    "PreToolUse": [{
      "matcher": "*",
      "hooks": [{
        "type": "command",
        "command": "~/.claude/skills/continuous-learning-v2/hooks/observe.sh"
      }]
    }],
    "PostToolUse": [{
      "matcher": "*",
      "hooks": [{
        "type": "command",
        "command": "~/.claude/skills/continuous-learning-v2/hooks/observe.sh"
      }]
    }]
  }
}
```

### 2. 初始化目录结构

Python CLI 会自动创建，但也可以手动创建：

```bash
mkdir -p ~/.claude/homunculus/{instincts/{personal,inherited},evolved/{agents,skills,commands}}
touch ~/.claude/homunculus/observations.jsonl
```

### 3. 使用本能命令

```bash
/instinct-status     # 显示带有置信度分数的已学习本能
/evolve              # 将相关的本能聚类为技能/命令
/instinct-export     # 导出本能以供共享
/instinct-import     # 从他人处导入本能
```

## 命令

| 命令 | 说明 |
|---------|-------------|
| `/instinct-status` | 显示所有已学习本能及其置信度 |
| `/evolve` | 将相关本能聚类为技能/命令 |
| `/instinct-export` | 导出本能以供共享 |
| `/instinct-import <file>` | 从他人处导入本能 |

## 配置

编辑 `config.json`：

```json
{
  "version": "2.0",
  "observation": {
    "enabled": true,
    "store_path": "~/.claude/homunculus/observations.jsonl",
    "max_file_size_mb": 10,
    "archive_after_days": 7
  },
  "instincts": {
    "personal_path": "~/.claude/homunculus/instincts/personal/",
    "inherited_path": "~/.claude/homunculus/instincts/inherited/",
    "min_confidence": 0.3,
    "auto_approve_threshold": 0.7,
    "confidence_decay_rate": 0.05
  },
  "observer": {
    "enabled": true,
    "model": "haiku",
    "run_interval_minutes": 5,
    "patterns_to_detect": [
      "user_corrections",
      "error_resolutions",
      "repeated_workflows",
      "tool_preferences"
    ]
  },
  "evolution": {
    "cluster_threshold": 3,
    "evolved_path": "~/.claude/homunculus/evolved/"
  }
}
```

## 文件结构

```
~/.claude/homunculus/
├── identity.json           # 个人资料、技术水平
├── observations.jsonl      # 当前会话观察
├── observations.archive/   # 已处理的观察
├── instincts/
│   ├── personal/           # 自动学习的本能
│   └── inherited/          # 从他人处导入
└── evolved/
    ├── agents/             # 生成的专项 Agent
    ├── skills/             # 生成的技能
    └── commands/           # 生成的命令
```

## 与 Skill Creator 的集成

使用 [Skill Creator GitHub App](https://skill-creator.app) 时，**两者**都会被生成：
- 传统的 SKILL.md 文件（为了向后兼容）
- 本能集合（用于 v2 学习系统）

来自仓库分析的本能带有 `source: "repo-analysis"`，并包含源仓库 URL。

## 置信度评分 (Confidence Scoring)

置信度随时间演化：

| 分数 | 含义 | 行为 |
|-------|---------|----------|
| 0.3 | 暂定 | 被建议但不强制执行 |
| 0.5 | 中等 | 在相关时应用 |
| 0.7 | 强 | 应用被自动批准 |
| 0.9 | 几乎确定 | 核心行为 |

**置信度上升**的情况：
- 模式被重复观察
- 用户未修正建议的行为
- 来自其他来源的类似本能匹配

**置信度下降**的情况：
- 用户明确修正了行为
- 模式长时间未被观察到
- 出现矛盾证据

## 为什么使用 Hook 而非技能进行观察？

> 「v1 依赖技能进行观察。技能是概率性的，基于 Claude 的判断，大约有 50-80% 的概率触发。」

Hook 以 **100% 的概率** 确定性触发。这意味着：
- 所有工具调用都会被观察
- 模式不会被遗漏
- 学习是全面的

## 向后兼容性

v2 与 v1 完全兼容：
- 现有的 `~/.claude/skills/learned/` 技能继续可用
- Stop Hook 继续执行（同时也会反馈到 v2）
- 渐进式迁移路径：两者可并行运行

## 隐私

- 观察在机器上**本地**保留
- 仅可导出**本能**（模式）
- 不会共享实际代码或对话内容
- 您可以控制导出的内容

## 相关链接

- [Skill Creator](https://skill-creator.app) - 从仓库历史生成本能
- Homunculus - v2 架构的灵感来源（原子观察、置信度评分、本能演化流水线）
- [The Longform Guide](https://x.com/affaanmustafa/status/2014040193557471352) - 持续学习章节

---

*本能驱动学习：一次一个观察，教会 Claude 你的模式。*
