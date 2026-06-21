---
name: strategic-compact
description: 建议在逻辑间隔点手动压缩上下文，以跨任务阶段保留上下文，而非依赖任意的自动压缩。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# 战略压缩技能 (Strategic Compact Skill)

建议在工作流中的战略节点手动执行 `/compact`，而不是依赖任意的自动压缩。

## 何时激活 (When to Activate)

- 运行接近上下文限制（200K+ tokens）的长会话时
- 处理多阶段任务时（调研 → 规划 → 实现 → 测试）
- 在同一会话中切换不相关任务时
- 完成一个重要里程碑并开始新工作时
- 响应变慢或变得不连贯时（上下文压力）

## 为什么采用战略压缩？(Why Strategic Compaction?)

自动压缩在任意点触发：
- 通常在中途触发，丢失重要上下文
- 不了解逻辑任务边界
- 可能中断复杂的多步骤操作

在逻辑边界进行战略压缩：
- **探索完成后、执行开始前** — 压缩调研上下文，保留实现计划
- **里程碑完成后** — 为下一阶段全新开始
- **重大上下文切换前** — 在开始不同任务前清除探索上下文

## 工作原理 (How It Works)

`suggest-compact.js` 脚本在 PreToolUse（Edit/Write）时运行，并执行以下操作：

1. **追踪工具调用次数** — 统计会话中的工具调用次数
2. **阈值检测** — 在可配置的阈值（默认：50 次调用）时给出建议
3. **周期性提醒** — 超过阈值后每 25 次调用提醒一次

## 钩子设置 (Hook Setup)

添加到你的 `~/.claude/settings.json`：

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Edit",
        "hooks": [{ "type": "command", "command": "node ~/.claude/scripts/hooks/suggest-compact.js" }]
      },
      {
        "matcher": "Write",
        "hooks": [{ "type": "command", "command": "node ~/.claude/scripts/hooks/suggest-compact.js" }]
      }
    ]
  }
}
```

## 配置 (Configuration)

环境变量：
- `COMPACT_THRESHOLD` — 首次建议前的工具调用次数（默认：50）

## 压缩决策指南 (Compaction Decision Guide)

使用此表来决定何时压缩：

| 阶段转换 | 压缩？ | 原因 |
|---------|--------|------|
| 调研 → 规划 | 是 | 调研上下文较庞大；规划是提炼后的产出 |
| 规划 → 实现 | 是 | 规划已写入 TodoWrite 或文件中；为代码腾出上下文空间 |
| 实现 → 测试 | 可能 | 如果测试引用近期代码则保留；如果切换关注点则压缩 |
| 调试 → 下一功能 | 是 | 调试跟踪会污染不相关工作的上下文 |
| 实现中途 | 否 | 丢失变量名、文件路径和部分状态代价高昂 |
| 失败方案后 | 是 | 在尝试新方案前清除走入死胡同的推理过程 |

## 哪些内容在压缩后得以保留 (What Survives Compaction)

了解哪些内容会持久存在有助于你放心进行压缩：

| 保留 | 丢失 |
|------|------|
| CLAUDE.md 指令 | 中间推理和分析 |
| TodoWrite 任务列表 | 之前读取过的文件内容 |
| 记忆文件（`~/.claude/memory/`） | 多步对话上下文 |
| Git 状态（提交、分支） | 工具调用历史和次数 |
| 磁盘上的文件 | 口头表达的用户细微偏好 |

## 最佳实践 (Best Practices)

1. **规划完成后压缩** — 一旦规划在 TodoWrite 中最终确定，进行压缩以便全新开始
2. **调试完成后压缩** — 在继续之前清除错误解决上下文
3. **不要中途压缩实现过程** — 保留相关变更的上下文
4. **阅读建议** — 钩子告诉你*何时*压缩，你决定*是否*压缩
5. **压缩前先保存** — 将重要上下文保存到文件或记忆中，然后再压缩
6. **使用带摘要的 `/compact`** — 添加自定义消息：`/compact Focus on implementing auth middleware next`

## Token 优化模式 (Token Optimization Patterns)

### 触发器表懒加载 (Trigger-Table Lazy Loading)

无需在会话开始时加载完整技能内容，而是使用一个将关键词映射到技能路径的触发器表。技能仅在触发时加载，将基线上下文减少 50% 以上：

| 触发器 | 技能 | 加载时机 |
|---------|------|---------|
| "test"、"tdd"、"coverage" | tdd-workflow | 用户提到测试时 |
| "security"、"auth"、"xss" | security-review | 与安全相关的工作 |
| "deploy"、"ci/cd" | deployment-patterns | 部署相关上下文 |

### 上下文组成感知

监控上下文窗口的占用情况：
- **CLAUDE.md 文件** — 始终加载，保持精简
- **已加载的技能** — 每个技能增加 1-5K tokens
- **对话历史** — 每次交互后增长
- **工具结果** — 文件读取、搜索结果增加体量

### 重复指令检测

重复上下文的常见来源：
- 同时存在于 `~/.claude/rules/` 和项目 `.claude/rules/` 中的相同规则
- 重复 CLAUDE.md 指令的技能
- 覆盖重叠领域的多个技能

### 上下文优化工具

- `token-optimizer` MCP — 通过内容去重实现 95% 以上的 token 自动缩减
- `context-mode` — 上下文虚拟化（已演示从 315KB 降至 5.4KB）

## 相关资源 (Related)

- [长篇指南 (The Longform Guide)](https://x.com/affaanmustafa/status/2014040193557471352) — Token 优化章节
- 记忆持久化钩子 — 用于在压缩后保留状态
- `continuous-learning` 技能 — 在会话结束前提取模式
