---
name: context-budget
description: 审计跨 Agent、Skill、MCP 服务器和规则层面的 Claude Code 上下文窗口消耗。识别臃肿、冗余的组件，并生成按优先级排序的令牌节约建议。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# 上下文预算 (Context Budget)

分析 Claude Code 会话中加载的所有组件的令牌开销，并提供可操作的优化建议以回收上下文空间。

## 使用时机

- 会话性能下降或输出质量降低时
- 添加了大量 Skill、Agent 或 MCP 服务器之后
- 想要了解实际可用的上下文余量时
- 计划添加组件并想确认是否有足够空间时
- 执行 `/context-budget` 命令时（本 Skill 为该命令提供支持）

## 工作原理

### 阶段 1: 清单盘点 (Inventory)

扫描所有组件目录以估算令牌消耗：

**Agent** (`agents/*.md`)
- 统计每个文件的行数和令牌数（单词数 x 1.3）
- 提取 `description` 前置元数据 (frontmatter) 的长度
- 标记：超过 200 行的文件（沉重）、description 超过 30 个单词的文件（臃肿的前置元数据）

**Skill** (`skills/*/SKILL.md`)
- 统计每个 SKILL.md 的令牌数
- 标记：超过 400 行的文件
- 检查 `.agents/skills/` 中的重复副本 — 跳过相同副本以避免重复计数

**规则** (`rules/**/*.md`)
- 统计每个文件的令牌数
- 标记：超过 100 行的文件
- 检测同一语言模块内规则文件之间的内容重复

**MCP 服务器** (`.mcp.json` 或活跃的 MCP 配置)
- 统计已配置的服务器数量和工具总数
- 估算每个工具约 500 令牌的模式 (schema) 开销
- 标记：拥有 20 个以上工具的服务器、包装简单 CLI 命令（`gh`、`git`、`npm`、`supabase`、`vercel`）的服务器

**CLAUDE.md**（项目级 + 用户级）
- 统计 CLAUDE.md 链中每个文件的令牌数
- 标记：总计超过 300 行

### 阶段 2: 分类 (Categorization)

将所有组件归入以下桶：

| 桶 (Bucket) | 标准 | 操作 |
|--------|----------|--------|
| **始终需要** | 在 CLAUDE.md 中被引用、支持活跃命令或与当前项目类型匹配 | 保留 |
| **偶尔需要** | 领域特定（如语言模式）、未在 CLAUDE.md 中被引用 | 考虑按需激活 |
| **很少需要** | 无命令引用、内容重复或无明显项目匹配 | 删除或延迟加载 |

### 阶段 3: 问题检测 (Issue Detection)

识别以下问题模式：

- **臃肿的 Agent description** — 前置元数据中超过 30 个单词的 description 会在每次 Task 工具调用时被加载
- **沉重的 Agent** — 超过 200 行的文件会在每次生成 (spawn) 时膨胀 Task 工具的上下文
- **冗余的组件** — 复制 Agent 逻辑的 Skill、复制 CLAUDE.md 的规则
- **MCP 过度订阅** — 10 个以上的服务器，或包装了免费可用 CLI 工具的服务器
- **CLAUDE.md 臃肿** — 冗长的描述、过时的章节、本应是规则 (rule) 的指令

### 阶段 4: 报告 (Report)

生成上下文预算报告：

```
Context Budget Report
═══════════════════════════════════════

Total estimated overhead: ~XX,XXX tokens
Context model: Claude Sonnet (200K window)
Effective available context: ~XXX,XXX tokens (XX%)

Component Breakdown:
┌─────────────────┬────────┬───────────┐
│ Component       │ Count  │ Tokens    │
├─────────────────┼────────┼───────────┤
│ Agents          │ N      │ ~X,XXX    │
│ Skills          │ N      │ ~X,XXX    │
│ Rules           │ N      │ ~X,XXX    │
│ MCP tools       │ N      │ ~XX,XXX   │
│ CLAUDE.md       │ N      │ ~X,XXX    │
└─────────────────┴────────┴───────────┘

WARNING: Issues Found (N):
[ranked by token savings]

Top 3 Optimizations:
1. [action] → save ~X,XXX tokens
2. [action] → save ~X,XXX tokens
3. [action] → save ~X,XXX tokens

Potential savings: ~XX,XXX tokens (XX% of current overhead)
```

详细模式下，还会输出每个文件的令牌数、最重文件的行级明细、重复组件之间的特定冗余行、以及包含每个工具模式大小估算的 MCP 工具列表。

## 示例

**基本审计**
```
User: /context-budget
Skill: Scans setup → 16 agents (12,400 tokens), 28 skills (6,200), 87 MCP tools (43,500), 2 CLAUDE.md (1,200)
       Flags: 3 heavy agents, 14 MCP servers (3 CLI-replaceable)
       Top saving: remove 3 MCP servers → -27,500 tokens (47% overhead reduction)
```

**详细模式**
```
User: /context-budget --verbose
Skill: Full report + per-file breakdown showing planner.md (213 lines, 1,840 tokens),
       MCP tool list with per-tool sizes, duplicated rule lines side by side
```

**扩展前确认**
```
User: I want to add 5 more MCP servers, do I have room?
Skill: Current overhead 33% → adding 5 servers (~50 tools) would add ~25,000 tokens → pushes to 45% overhead
       Recommendation: remove 2 CLI-replaceable servers first to stay under 40%
```

## 最佳实践

- **令牌估算**: 散文使用 `单词数 x 1.3`，代码较多的文件使用 `字符数 / 4`
- **MCP 是最大的杠杆**: 每个工具模式大约消耗 500 令牌。一个 30 工具的服务器消耗比整个 Skill 还多
- **Agent description 始终被加载**: 即使 Agent 未被调用，其 description 字段也会出现在每次 Task 工具调用的上下文中
- **调试时使用详细模式**: 当你需要精确定位是哪些特定文件驱动了开销时使用，日常审计不必使用
- **变更后审计**: 添加 Agent、Skill 或 MCP 服务器后执行审计，以便尽早发现膨胀
