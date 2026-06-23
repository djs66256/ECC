---
name: nanoclaw-repl
description: 操作和扩展 NanoClaw v2，ECC 基于 `claude -p` 构建的零依赖、会话感知的 REPL（交互式解释器）。
translated_from: "community"
translated_at: "2026-06-22"
metadata:
  origin: ECC
---

# NanoClaw REPL

在运行或扩展 `scripts/claw.js` 时使用此技能（skill）。

## 功能

- 基于 Markdown 的持久化会话（persistent markdown-backed sessions）
- 使用 `/model` 切换模型（model switching）
- 使用 `/load` 动态加载技能（dynamic skill loading）
- 使用 `/branch` 创建会话分支（session branching）
- 使用 `/search` 跨会话搜索（cross-session search）
- 使用 `/compact` 压缩历史记录（history compaction）
- 使用 `/export` 导出为 md/json/txt 格式
- 使用 `/metrics` 查看会话指标（session metrics）

## 操作指引

1. 将会话聚焦于当前任务。
2. 在高风险变更前创建分支。
3. 在完成重要里程碑后进行压缩。
4. 在分享或归档前进行导出。

## 扩展规则

- 保持零外部运行时依赖（zero external runtime dependencies）
- 保持 Markdown 即数据库（markdown-as-database）的兼容性
- 保持命令处理程序（command handlers）的确定性和本地化
