---
name: ralphinho-rfc-pipeline
description: RFC驱动的多智能体DAG执行模式、质量门禁、合并队列、工作单元编排。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# Ralphinho RFC Pipeline

灵感来源于 [humanplane](https://github.com/humanplane) 风格的RFC分解模式和多单元编排工作流。

当单个智能体路径无法处理过大的功能时，需要将其拆分为可独立验证的工作单元，此时可使用此技能。

## Pipeline Stages (流水线阶段)

1. RFC intake (RFC接收)
2. DAG decomposition (DAG分解)
3. Unit assignment (单元分配)
4. Unit implementation (单元实现)
5. Unit validation (单元验证)
6. Merge queue and integration (合并队列与集成)
7. Final system verification (最终系统验证)

## Unit Spec Template (单元规格模板)

每个工作单元需包含：
- `id` (标识)
- `depends_on` (依赖项)
- `scope` (范围)
- `acceptance_tests` (验收测试)
- `risk_level` (风险等级)
- `rollback_plan` (回滚计划)

## Complexity Tiers (复杂度等级)

- Tier 1: isolated file edits, deterministic tests (孤立文件编辑，确定性测试)
- Tier 2: multi-file behavior changes, moderate integration risk (跨文件行为变更，中等集成风险)
- Tier 3: schema/auth/perf/security changes (模式/认证/性能/安全变更)

## Quality Pipeline per Unit (每个单元的质量流水线)

1. research (调研)
2. implementation plan (实现计划)
3. implementation (实现)
4. tests (测试)
5. review (审查)
6. merge-ready report (合并就绪报告)

## Merge Queue Rules (合并队列规则)

- Never merge a unit with unresolved dependency failures. (绝不合并存在未解决依赖失败的单元。)
- Always rebase unit branches on latest integration branch. (始终将单元分支变基到最新的集成分支。)
- Re-run integration tests after each queued merge. (每次队列合并后重新运行集成测试。)

## Recovery (恢复)

当单元发生 stall (停滞) 时：
- evict from active queue (从活动队列中驱逐)
- snapshot findings (快照当前发现)
- regenerate narrowed unit scope (重新生成收窄后的单元范围)
- retry with updated constraints (使用更新后的约束重试)

## Outputs (输出)

- RFC execution log (RFC执行日志)
- unit scorecards (单元评分卡)
- dependency graph snapshot (依赖关系图快照)
- integration risk summary (集成风险摘要)
