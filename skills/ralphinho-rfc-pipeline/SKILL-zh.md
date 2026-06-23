---
name: ralphinho-rfc-pipeline
description: 基于 RFC 的多智能体 DAG（有向无环图）执行模式，包含质量门禁（quality gates）、合并队列（merge queues）和工作单元编排（work unit orchestration）。
metadata:
  origin: ECC
  translated_from: en
  translated_at: 2026-06-22
---

# Ralphinho RFC 管道

灵感来源于 [humanplane](https://github.com/humanplane) 风格的 RFC（请求意见稿）分解模式和多单元编排工作流。

当一个功能对于单次智能体处理来说过大，必须拆分为可独立验证的工作单元时，使用此技能。

## 管道阶段

1. RFC 输入
2. DAG（有向无环图）分解
3. 单元分配
4. 单元实现
5. 单元验证
6. 合并队列与集成
7. 最终系统验证

## 单元规格模板

每个工作单元应包含：
- `id`（标识符）
- `depends_on`（依赖项）
- `scope`（范围）
- `acceptance_tests`（验收测试）
- `risk_level`（风险等级）
- `rollback_plan`（回滚计划）

## 复杂度层级

- 第 1 级：独立文件编辑，确定性测试
- 第 2 级：多文件行为变更，中等集成风险
- 第 3 级：模式/认证/性能/安全变更

## 每个单元的质量管道

1. 调研
2. 实施计划
3. 实施
4. 测试
5. 审查
6. 可合并报告

## 合并队列规则

- 绝不合并存在未解决依赖失败的单元。
- 始终将单元分支变基到最新的集成分支上。
- 每次队列合并后重新运行集成测试。

## 恢复

如果某个单元停滞：
- 从活跃队列中移除
- 快照当前发现
- 重新生成缩小后的单元范围
- 使用更新后的约束重试

## 输出

- RFC 执行日志
- 单元评分卡
- 依赖关系图快照
- 集成风险摘要
