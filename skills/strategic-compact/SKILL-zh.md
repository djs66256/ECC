---
name: strategic-compact
description: 建议在逻辑间隔处手动进行上下文压缩（context compaction），以便在任务阶段间保持上下文，而非依赖任意的自动压缩。
metadata:
  origin: ECC
translated_from: SKILL.md
translated_at: "2026-06-22"
---

# 策略性压缩技能 (Strategic Compact Skill)

建议在工作流的策略性节点手动执行 `/compact`，而非依赖任意的自动压缩（auto-compaction）。

## 何时激活 (When to Activate)

- 运行接近上下文限制的长会话（20万+ tokens）
- 处理多阶段任务（研究 → 规划 → 实现 → 测试）
- 在同一会话中切换不相干的任务
- 完成一个重要里程碑（milestone）并开始新工作后
- 当响应变慢或变得不太连贯时（上下文压力，context pressure）

## 为什么采用策略性压缩？ (Why Strategic Compaction?)

自动压缩在任意节点触发：
- 通常处于任务中间，丢失重要上下文
- 不了解逻辑任务边界
- 可能中断复杂的多步骤操作

在逻辑边界进行策略性压缩：
- **在探索之后、执行之前** — 压缩研究上下文，保留实现计划
- **完成里程碑之后** — 为下一阶段全新开始
- **在重大上下文切换之前** — 清空探索上下文，为不同任务做准备

## 工作原理 (How It Works)

`suggest-compact.js` 脚本在 PreToolUse（Edit/Write）上运行，结合两种信号：

1. **上下文大小（主要信号）** — 从会话转录（`transcript_path` 在钩子负载中）读取最新的 `usage` 记录，并将 `input_tokens + cache_read_input_tokens + cache_creation_input_tokens` 相加（该轮次的真实上下文大小）。在窗口缩放阈值（window-scaled threshold）下建议 `/compact` — 在 20 万窗口中为 16 万 tokens，在 1M 窗口中为 25 万 tokens（通过 `[1m]` 模型标记检测，或在观测到 tokens 已超过 20 万时推断）— 并在上下文每增长 6 万 tokens 后重新提醒
2. **工具调用次数（次要信号）** — 统计会话中的工具调用次数；在可配置阈值（默认：50 次调用）时建议，之后每 25 次调用再次建议

仅靠工具调用次数作为窗口压力的代理指标并不准确：少数大文件读取或 MCP 响应可能在极少调用次数下就已填满窗口，而许多微小调用可能在窗口几乎为空时就已超过 50 次。上下文大小信号在真正需要时才会触发。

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
- `COMPACT_CONTEXT_THRESHOLD` — 触发上下文大小建议前的上下文 tokens 数（默认：20 万窗口下为 160000，1M 窗口下为 250000；设为 `0` 可禁用上下文信号）
- `COMPACT_CONTEXT_INTERVAL` — 建议重复前的额外上下文 tokens 数（默认：60000）
- `COMPACT_STATE_TTL_DAYS` — 临时目录中每个会话过时状态文件被清理前的天数（默认：14）

## 压缩决策指南 (Compaction Decision Guide)

使用下表决定何时压缩：

| 阶段转换 | 压缩？ | 原因 |
|---------|--------|------|
| 研究 → 规划 | 是 | 研究上下文体积大；规划是提炼后的输出 |
| 规划 → 实现 | 是 | 规划已写入 TodoWrite 或文件；为代码腾出上下文 |
| 实现 → 测试 | 视情况 | 如果测试引用最近的代码则保留；如果切换关注点则压缩 |
| 调试 → 下一个功能 | 是 | 调试痕迹会污染不相关工作所需的上下文 |
| 实现过程中 | 否 | 丢失变量名、文件路径和部分状态代价高昂 |
| 失败方案之后 | 是 | 在尝试新方案前清除死胡同式的推理 |

## 压缩后保留的内容 (What Survives Compaction)

了解哪些内容会持久保留有助于你放心地压缩：

| 保留 | 丢失 |
|-------|------|
| CLAUDE.md 指令 | 中间推理过程和分析 |
| TodoWrite 任务列表 | 之前读取过的文件内容 |
| 记忆文件（`~/.claude/memory/`） | 多步骤对话上下文 |
| Git 状态（提交、分支） | 工具调用历史和计数 |
| 磁盘上的文件 | 口头表达过的细微用户偏好 |

## 最佳实践 (Best Practices)

1. **规划后压缩** — 一旦规划在 TodoWrite 中最终确定，立即压缩以全新开始
2. **调试后压缩** — 在继续之前清除错误解决上下文
3. **不要在实现过程中压缩** — 为相关变更保留上下文
4. **阅读建议** — 钩子告诉你*何时*，由你决定*是否*压缩
5. **在压缩前写入** — 将重要上下文保存到文件或记忆后再压缩
6. **在 `/compact` 中使用摘要** — 添加自定义消息：`/compact Focus on implementing auth middleware next`

## 令牌优化模式 (Token Optimization Patterns)

### 触发器表格懒加载 (Trigger-Table Lazy Loading)

无需在会话开始时加载完整的技能内容，而是使用一个将关键词映射到技能路径的触发器表格（trigger table）。技能仅在触发时加载，将基线上下文减少 50% 以上：

| 触发词 | 技能 | 加载时机 |
|--------|------|---------|
| "test"、"tdd"、"coverage" | tdd-workflow | 用户提到测试时 |
| "security"、"auth"、"xss" | security-review | 安全相关工作 |
| "deploy"、"ci/cd" | deployment-patterns | 部署上下文 |

### 上下文组成感知 (Context Composition Awareness)

监控上下文窗口的消耗情况：
- **CLAUDE.md 文件** — 始终加载，保持精简
- **已加载的技能** — 每个技能增加 1-5K tokens
- **对话历史** — 每次交互都会增长
- **工具结果** — 文件读取、搜索结果增加体积

### 重复指令检测 (Duplicate Instruction Detection)

常见的重复上下文来源：
- 同时存在于 `~/.claude/rules/` 和项目 `.claude/rules/` 中的相同规则
- 重复 CLAUDE.md 指令的技能
- 覆盖重叠领域的多个技能

### 上下文优化工具 (Context Optimization Tools)

- `token-optimizer` MCP — 通过内容去重实现 95% 以上的 token 缩减
- `context-mode` — 上下文虚拟化（已展示从 315KB 降至 5.4KB）

## 相关资源 (Related)

- [长篇指南 (The Longform Guide)](https://x.com/affaanmustafa/status/2014040193557471352) — 令牌优化章节 (Token optimization section)
- 记忆持久化钩子 (Memory persistence hooks) — 用于在压缩后仍保持的状态
- `continuous-learning` 技能 (skill) — 在会话结束前提取模式
