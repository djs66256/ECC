---
translated_from: loop-status.md
translated_at: 2026-06-21
---

# 循环状态命令 (Loop Status Command)

检查当前循环状态、进度和失败信号。

## 使用方法

`/loop-status [--watch]`

## 报告内容

- 当前循环模式
- 当前阶段及上次成功检查点
- 失败的检查项（如有）
- 预估时间/成本偏差
- 推荐的干预措施（继续/暂停/停止）

## 监视模式 (Watch Mode)

当使用 `--watch` 参数时，会定期刷新状态并展示状态变更。

## 参数

$ARGUMENTS:
- `--watch` 可选
