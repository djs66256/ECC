---
description: 检查活动循环状态、进度、失败信号及建议的干预措施。
translated_from: loop-status.md
translated_at: 2026-06-21
---

# 循环状态命令 (Loop Status Command)

检查活动循环状态、进度和失败信号。

此斜杠命令只能在当前会话将其出队后运行。如果需要检查卡死或兄弟会话的状态，请从另一个终端运行打包的 CLI：

```bash
npx --package ecc-universal ecc loop-status --json
```

该 CLI 会扫描 `~/.claude/projects/**` 下的本地 Claude 转录 JSONL 文件，并报告过期的 `ScheduleWakeup` 调用或没有匹配 `tool_result` 的 `Bash` 工具调用。

## 用法 (Usage)

`/loop-status [--watch]`

## 报告内容 (What to Report)

- 活动循环模式 (active loop pattern)
- 当前阶段和最后成功的检查点
- 失败的检查（如有）
- 预估的时间/成本偏差
- 建议的干预措施（继续/暂停/停止）

## 跨会话 CLI (Cross-Session CLI)

- `ecc loop-status --json` 输出机器可读的近期本地 Claude 转录状态。
- `ecc loop-status --home <dir>` 在检查另一个本地配置文件或挂载的工作区时扫描不同的主目录。
- `ecc loop-status --transcript <session.jsonl>` 直接检查单个转录文件。
- `ecc loop-status --bash-timeout-seconds 1800` 调整陈旧 Bash 调用的阈值。
- `ecc loop-status --exit-code` 在发现陈旧循环或工具信号时退出码为 `2`，无法扫描转录时退出码为 `1`。
- `--exit-code` 与 `--watch` 一起使用时需要 `--watch-count`，以确保看门狗脚本不会无限等待进程退出。
- `ecc loop-status --watch` 持续刷新状态直到被中断。
- `ecc loop-status --watch --watch-count 3 --exit-code` 在有限次数内刷新，然后以观察到的最高状态码退出。
- `ecc loop-status --watch --watch-count 3` 输出有限次数的刷新流，适用于脚本和交接场景。
- `ecc loop-status --watch --write-dir ~/.claude/loops` 维护 `index.json` 和每个会话的 JSON 快照，供兄弟终端或看门狗脚本使用。

## 监视模式 (Watch Mode)

当使用 `--watch` 时，会定期刷新状态。与 `--json` 结合使用时，每次刷新以每行一个 JSON 对象的形式输出，以便另一个终端或脚本可以消费该流。

## 快照文件 (Snapshot Files)

当需要单独的进程检查循环状态而不必等待当前 Claude 会话将 `/loop-status` 出队时，使用 `--write-dir <dir>`。CLI 会写入：

- `index.json` — 每个被检查的会话对应一行。
- `<session-id>.json` — 该会话的完整状态负载。

这些文件是本地转录分析的快照。它们不会控制或超时 Claude Code 运行时工具调用。

## 参数 (Arguments)

$ARGUMENTS:
- `--watch` 可选
