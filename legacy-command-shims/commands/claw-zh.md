---
description: nanoclaw-repl 技能的旧版斜杠命令入口垫片。建议直接使用该技能本身。
translated_from: claw.md
translated_at: 2026-06-22
---

# Claw 命令（旧版垫片）

仅当您仍习惯性地使用 `/claw` 时才使用此命令。维护中的实现在 `skills/nanoclaw-repl/SKILL.md` 中。

## 推荐用法

- 建议直接使用 `nanoclaw-repl` 技能。
- 在命令优先用法退役期间，仅保留此文件作为兼容性入口。

## 参数

`$ARGUMENTS`

## 委派

应用 `nanoclaw-repl` 技能，并将回复重点放在操作或扩展 `scripts/claw.js` 上。
- 如果用户想要运行它，请使用 `node scripts/claw.js` 或 `npm run claw`。
- 如果用户想要扩展它，请保持零依赖和基于 markdown 的会话模型。
- 如果请求实际上涉及长时间运行编排而非 NanoClaw 本身，请重定向到 `dmux-workflows` 或 `autonomous-agent-harness`。
