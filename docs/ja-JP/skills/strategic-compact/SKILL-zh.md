---
name: strategic-compact
description: 建议在逻辑节点上进行手动压缩（Manual Compaction），而非任意自动压缩（Automatic Compaction），以在整个任务阶段保持上下文。
translated_from: SKILL.md
translated_at: 2026-06-21
---

# Strategic Compact 技能

不依赖任意的自动压缩（Automatic Compaction），而是在工作流的战略节点上建议手动执行`/compact`。

## 为什么要战略压缩 (Strategic Compaction)？

自动压缩（Automatic Compaction）会在任意时间点触发：
- 通常在任务进行中，丢失重要上下文（Context）
- 无法识别任务的逻辑边界
- 可能中断复杂的多步骤操作

在逻辑边界进行战略压缩：
- **探索之后、执行之前** — 压缩研究上下文，保留实现计划
- **里程碑完成后** — 为下一阶段重新开始
- **主要上下文切换之前** — 在不同任务之前清除探索上下文

## 工作原理

`suggest-compact.js`脚本在PreToolUse（Edit/Write）中执行：

1. **追踪工具调用** — 统计会话（Session）内的工具调用次数
2. **阈值检测** — 在可配置的阈值时给出建议（默认：50次）
3. **定期提醒** — 阈值过后每25次提醒一次

## 钩子 (Hook) 配置

添加到`~/.claude/settings.json`：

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

## 配置

环境变量：
- `COMPACT_THRESHOLD` — 首次建议前的工具调用次数（默认：50）

## 最佳实践

1. **计划后压缩** — 计划确定后，执行压缩重新开始
2. **调试后压缩** — 在继续之前清除错误解决上下文
3. **实现过程中不压缩** — 为相关更改保留上下文
4. **阅读建议** — 钩子告诉你*何时*压缩，但*是否*压缩由你自己决定

## 相关链接

- [The Longform Guide](https://x.com/affaanmustafa/status/2014040193557471352) — 令牌优化（Token Optimization）章节
- 内存持久化钩子（Memory Persistence Hook） — 用于在压缩后依然保持状态
