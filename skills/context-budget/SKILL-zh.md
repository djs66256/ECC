---
name: context-budget
description: 审计 Claude Code 会话中代理 (agent)、技能 (skill)、MCP 服务器和规则 (rule) 的上下文窗口消耗。识别臃肿项和冗余组件，生成按优先级排序的令牌 (token) 节省建议。
metadata:
  origin: ECC
translated_from: context-budget/SKILL.md
translated_at: 2026-06-22
---

# 上下文预算 (Context Budget)

分析 Claude Code 会话中每个已加载组件的令牌开销，并呈现可操作的优化方案以回收上下文空间。

## 何时使用 (When to Use)

- 会话性能感觉迟钝或输出质量下降
- 你最近添加了大量技能、代理或 MCP 服务器
- 你想了解实际还剩多少上下文余量
- 计划添加更多组件，需要确认是否有足够空间
- 运行 `/context-budget` 命令（本技能为其提供支持）

## 工作原理 (How It Works)

### 阶段一：盘点 (Phase 1: Inventory)

扫描所有组件目录并估算令牌消耗：

**代理 (Agents)**（`agents/*.md`）
- 统计每个文件的行数和令牌数（单词数 × 1.3）
- 提取 `description` 前置元数据长度
- 标记：文件 >200 行（过重），描述 >30 个单词（前置元数据臃肿）

**技能 (Skills)**（`skills/*/SKILL.md`）
- 统计每个 SKILL.md 的令牌数
- 标记：文件 >400 行
- 检查 `.agents/skills/` 中是否存在重复副本 — 跳过相同副本以避免重复计数

**规则 (Rules)**（`rules/**/*.md`）
- 统计每个文件的令牌数
- 标记：文件 >100 行
- 检测同一语言模块内规则文件之间的内容重叠

**MCP 服务器 (MCP Servers)**（`.mcp.json` 或活动中的 MCP 配置）
- 统计已配置的服务器数量和工具总数
- 估算模式开销，约 500 令牌/工具
- 标记：工具数超过 20 的服务器，以及封装简单 CLI 命令（`gh`、`git`、`npm`、`supabase`、`vercel`）的服务器

**CLAUDE.md**（项目级 + 用户级）
- 统计 CLAUDE.md 链中每个文件的令牌数
- 标记：合计超过 300 行

### 阶段二：分类 (Phase 2: Classify)

将每个组件归入以下类别：

| 类别 | 判断标准 | 操作 |
|--------|----------|--------|
| **始终需要 (Always needed)** | 在 CLAUDE.md 中被引用、为活跃命令提供支持、或匹配当前项目类型 | 保留 |
| **有时需要 (Sometimes needed)** | 领域特定（如语言模式），未被 CLAUDE.md 引用 | 考虑按需激活 |
| **很少需要 (Rarely needed)** | 无命令引用、内容重叠、或无明显的项目匹配 | 移除或延迟加载 |

### 阶段三：检测问题 (Phase 3: Detect Issues)

识别以下问题模式：

- **臃肿的代理描述 (Bloated agent descriptions)** — 前置元数据中 description 超过 30 个单词，每次 Task 工具调用都会加载
- **过重的代理 (Heavy agents)** — 文件超过 200 行，每次生成时膨胀 Task 工具的上下文
- **冗余组件 (Redundant components)** — 技能与代理逻辑重复，规则与 CLAUDE.md 重复
- **MCP 过度订阅 (MCP over-subscription)** — 超过 10 个服务器，或封装了可免费使用的 CLI 工具的服务器
- **CLAUDE.md 臃肿 (CLAUDE.md bloat)** — 冗长的解释、过时的章节、应归为规则的指令

### 阶段四：报告 (Phase 4: Report)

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

在详细模式 (verbose mode) 下，额外输出每个文件的令牌计数、最重文件的逐行分解、重叠组件之间的特定冗余行，以及 MCP 工具列表及各工具的模式大小估算。

## 示例 (Examples)

**基础审计 (Basic audit)**
```
User: /context-budget
Skill: Scans setup → 16 agents (12,400 tokens), 28 skills (6,200), 87 MCP tools (43,500), 2 CLAUDE.md (1,200)
       Flags: 3 heavy agents, 14 MCP servers (3 CLI-replaceable)
       Top saving: remove 3 MCP servers → -27,500 tokens (47% overhead reduction)
```

**详细模式 (Verbose mode)**
```
User: /context-budget --verbose
Skill: Full report + per-file breakdown showing planner.md (213 lines, 1,840 tokens),
       MCP tool list with per-tool sizes, duplicated rule lines side by side
```

**扩张前检查 (Pre-expansion check)**
```
User: I want to add 5 more MCP servers, do I have room?
Skill: Current overhead 33% → adding 5 servers (~50 tools) would add ~25,000 tokens → pushes to 45% overhead
       Recommendation: remove 2 CLI-replaceable servers first to stay under 40%
```

## 最佳实践 (Best Practices)

- **令牌估算 (Token estimation)**：散文类内容使用 `words × 1.3`，代码密集型文件使用 `chars / 4`
- **MCP 是最大的杠杆 (MCP is the biggest lever)**：每个工具模式约花费 500 令牌；一个 30 工具的服务器比所有技能加起来的开销还大
- **代理描述始终被加载 (Agent descriptions are loaded always)**：即使代理从未被调用，其 description 字段也会出现在每次 Task 工具的上下文中
- **调试时使用详细模式 (Verbose mode for debugging)**：仅在需要精确定位导致开销的具体文件时使用，不要用于常规审计
- **变更后及时审计 (Audit after changes)**：添加任何代理、技能或 MCP 服务器后运行审计，及早发现膨胀
