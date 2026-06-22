---
description: prompt-optimizer skill 的旧版斜杠命令入口。推荐直接使用该 skill。
translated_from: prompt-optimize.md
translated_at: 2026-06-22
---

# Prompt Optimize（旧版入口）

仅当你仍在使用 `/prompt-optimize` 调用时，才需要用到此文件。维护中的工作流位于 `skills/prompt-optimizer/SKILL.md`。

## 标准入口

- 推荐直接使用 `prompt-optimizer` skill。
- 保留此文件仅作为兼容性入口点。

## 参数

`$ARGUMENTS`

## 委派

应用 `prompt-optimizer` skill。
- 保持仅为建议性质：优化提示词，不执行任务。
- 返回推荐的 ECC 组件及一个可直接运行的提示词。
- 如果用户实际上想要直接执行，请如实告知，并建议其发起普通任务请求，而非继续留在该入口中。
