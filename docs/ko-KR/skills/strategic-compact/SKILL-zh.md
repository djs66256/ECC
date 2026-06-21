---
name: strategic-compact
description: 在逻辑间隙手动压缩上下文，而非依赖自动压缩，从而在工作步骤中保留上下文。
translated_from: SKILL.md
translated_at: 2026-06-21
origin: ECC
---

# 战略压缩技能 (Strategic Compact Skill)

在无需依赖任意自动压缩的情况下，在工作流的战略节点上建议手动 `/compact`。

## 激活时机

- 运行接近上下文限制的长会话时（200K+ 令牌）
- 执行多步骤任务时（调研 -> 规划 -> 实现 -> 测试）
- 在同一会话中切换不相关任务时
- 完成主要里程碑并开始新任务时
- 响应变慢或不一致时（上下文压力）

## 为何需要战略压缩

自动压缩会在任意节点触发：
- 常常在任务中途执行，导致丢失关键上下文
- 无法识别逻辑任务边界
- 可能中断复杂的多步骤任务

在逻辑边界进行战略压缩：
- **调研之后、执行之前** -- 压缩调研上下文，保留实现计划
- **里程碑完成后** -- 为下一步提供全新起点
- **主要上下文切换前** -- 在开始其他任务前清理调研上下文

## 工作原理

`suggest-compact.js` 脚本在 PreToolUse（Edit/Write）时执行，完成以下工作：

1. **追踪工具调用** -- 统计会话内的工具调用次数
2. **阈值检测** -- 在可配置的阈值处提出建议（默认：50 次）
3. **周期性提醒** -- 阈值之后每 25 次提醒一次

## Hook 配置

添加到 `~/.claude/settings.json`：

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "node \"${CLAUDE_PLUGIN_ROOT}/scripts/hooks/run-with-flags.js\" \"pre:edit-write:suggest-compact\" \"scripts/hooks/suggest-compact.js\" \"standard,strict\""
          }
        ],
        "description": "Suggest manual compaction at logical intervals"
      }
    ]
  }
}
```

## 配置

环境变量：
- `COMPACT_THRESHOLD` -- 首次建议前的工具调用次数（默认：50）

## 压缩决策指南

使用此表来决定何时压缩：

| 阶段转换 | 压缩？ | 理由 |
|-----------------|----------|-----|
| 调研 -> 规划 | 是 | 调研上下文体积大，规划是提炼后的成果 |
| 规划 -> 实现 | 是 | 规划已在 TodoWrite 或文件中，为代码腾出上下文 |
| 实现 -> 测试 | 视情况而定 | 测试需引用最新代码则保留；焦点切换时压缩 |
| 调试 -> 下一个功能 | 是 | 调试追踪会污染无关任务的上下文 |
| 实现中途 | 否 | 丢失变量名、文件路径、部分状态代价高昂 |
| 失败方案后 | 是 | 尝试新方法前，清理死胡同的推理过程 |

## 压缩中保留的内容

了解什么会被保留，有助于您自信地进行压缩：

| 保留 | 丢失 |
|----------|------|
| CLAUDE.md 指引 | 中间推理和分析 |
| TodoWrite 任务列表 | 之前读取的文件内容 |
| 记忆文件 (`~/.claude/memory/`) | 多步骤对话上下文 |
| Git 状态（提交、分支） | 工具调用历史及次数 |
| 磁盘上的文件 | 口头提及的细微用户偏好 |

## 最佳实践

1. **规划后压缩** -- 规划在 TodoWrite 中确定后，压缩以重新开始
2. **调试后压缩** -- 在继续之前清理错误解决上下文
3. **实现中途不要压缩** -- 保留相关变更的上下文
4. **留意建议** -- Hook 告知您*何时*压缩，而*是否*压缩由您决定
5. **压缩前记录** -- 在压缩前将重要上下文保存到文件或记忆中
6. **配合摘要使用 `/compact`** -- 添加自定义消息：`/compact Focus on implementing auth middleware next`

## 相关链接

- [The Longform Guide](https://x.com/affaanmustafa/status/2014040193557471352) -- 令牌优化章节
- 记忆持久性 Hook -- 用于在压缩中存活的状态
- `continuous-learning`（持续学习）技能 -- 在会话结束前提取模式
