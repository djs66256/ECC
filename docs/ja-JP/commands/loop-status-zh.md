---
description: 检查活动循环的状态、进度、故障信号以及建议的干预措施。
translated_from: loop-status.md
translated_at: 2026-06-21
---

# 循环状态命令 (Loop Status Command)

检查活动循环的状态、进度和故障信号。

这个斜杠命令只能在当前会话出队后执行。如果需要检查卡住的会话或兄弟会话，请从另一个终端运行打包的 CLI：

```bash
npx --package ecc-universal ecc loop-status --json
```

CLI 会扫描 `~/.claude/projects/**` 下的本地 Claude 转录 JSONL 文件，并报告过时的 `ScheduleWakeup` 调用以及没有匹配 `tool_result` 的 `Bash` 工具调用。

## 使用方法

`/loop-status [--watch]`

## 报告内容

- 活动循环模式
- 当前阶段与最后一个成功检查点
- 失败的检查（如有）
- 预估时间/成本偏差
- 建议的干预措施（continue/pause/stop）

## 跨会话 CLI

- `ecc loop-status --json` 输出最近本地 Claude 转录的机器可读状态。
- `ecc loop-status --home <dir>` 扫描另一个主目录（用于检查其他本地配置文件或挂载的工作区）。
- `ecc loop-status --transcript <session.jsonl>` 直接检查单个转录文件。
- `ecc loop-status --bash-timeout-seconds 1800` 调整旧 Bash 调用的阈值。
- `ecc loop-status --exit-code` 检测到旧循环或工具信号时以 `2` 退出，转录文件无法扫描时以 `1` 退出。
- 同时使用 `--exit-code` 和 `--watch` 时需要 `--watch-count`（以防止看门狗脚本无限等待进程退出）。
- `ecc loop-status --watch` 持续更新状态直到被中断。
- `ecc loop-status --watch --watch-count 3 --exit-code` 更新指定次数后，以确认的最高状态码退出。
- `ecc loop-status --watch --watch-count 3` 输出用于脚本或交接的限定监视流。
- `ecc loop-status --watch --write-dir ~/.claude/loops` 为兄弟终端或看门狗脚本维护 `index.json` 和每个会话的 JSON 快照。

## 监视模式

当指定了 `--watch` 时，会定期更新状态。与 `--json` 一起使用时，每次更新将以每行一个 JSON 对象的形式输出，其他终端或脚本可以消费该流。

## 快照文件

如果另一个进程需要在不等候当前 Claude 会话 `/loop-status` 出队的情况下检查循环状态，请使用 `--write-dir <dir>`。CLI 会写入以下内容：

- 每个被检查的会话对应一行的 `index.json`。
- 包含该会话完整状态负载的 `<session-id>.json`。

这些文件是本地转录分析的快照。它们不会控制或超时 Claude Code 运行时的工具调用。

## 参数

$ARGUMENTS:
- `--watch` 选项
