---
description: 根据设计/规格文档编排引导可用的 MVP 工作 — 包括内容提取、分片、脚手架搭建、TDD、审查和门控提交（复用 GAN 框架）。是 orch-build-mvp skill 的包装命令。
translated_from: orch-build-mvp.md
translated_at: 2026-06-21
---

# /orch-build-mvp

手动启动 **orch-build-mvp** 编排器：将 SDD/PRD/系统设计文档转化为可运行的垂直切片（vertical slice）。

## 使用方法

```
/orch-build-mvp <设计/规格文档路径>
```

示例：

```
/orch-build-mvp civicpulse/docs/SDD-v0.6.md
```

## 功能说明

以 `$ARGUMENTS` 作为文档路径调用 `orch-build-mvp` skill。该 skill（通过共享的 `orch-pipeline` 引擎，包含完整的脚手架搭建流程）将：

1. 读取规格文档；提取范围、已锁定的决策以及按**薄垂直切片**（thin vertical slices，优先实现一条端到端路径）排序的功能列表。→ **门控 1（GATE 1）**（审批切片计划）。
2. 为第一个端到端切片搭建脚手架。
3. 复用 GAN 框架：将 SDD 翻译为 `gan-harness/spec.md` + `eval-rubric.md`，然后驱动 `/gan-build "<brief>" --skip-planner`（生成器→评估器循环），直到分数达标或趋于平稳。
4. `code-reviewer`（+ 任何安全相关切片上的 `security-reviewer`），然后将脚手架和每个切片作为独立的 `feat:` 提交提交。→ **门控 2（GATE 2）**。

如果 `$ARGUMENTS` 为空，则向用户询问设计/规格文档的路径。
