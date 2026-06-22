---
description: 用于 agent-sort 技能的旧版斜杠命令填充器。请优先直接使用该技能。
translated_from: agent-sort.md
translated_at: 2026-06-22
---

# Agent Sort（旧版填充器）

如果你仍在使用 `/agent-sort` 命令，才需要使用此文件。受维护的工作流位于 `skills/agent-sort/SKILL.md`。

## 规范接口

- 优先直接使用 `agent-sort` 技能。
- 保留本文件仅作为兼容入口点。

## 参数

`$ARGUMENTS`

## 委托

应用 `agent-sort` 技能。
- 结合具体的仓库证据对 ECC 表面进行分类。
- 将结果限定为 DAILY 与 LIBRARY 两类。
- 如果之后需要变更安装配置，请交由 `configure-ecc` 处理，而非在此重新实现安装逻辑。
