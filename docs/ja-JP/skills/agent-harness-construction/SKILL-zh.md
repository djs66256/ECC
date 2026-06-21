---
name: agent-harness-construction
description: 设计和优化 AI 代理的动作空间、工具定义和观测格式，以提高完成率。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# 代理框架构建 (Agent Harness Construction)

在需要改善代理的规划、工具调用、错误恢复以及收敛到完成时，请使用此技能。

## 核心模型

代理的输出质量受以下因素制约：
1. 动作空间 (Action Space) 的质量
2. 观测 (Observation) 的质量
3. 恢复 (Recovery) 的质量
4. 上下文预算 (Context Budget) 的质量

## 动作空间设计

1. 使用稳定且明确的工具名称。
2. 以输入模式 (Input Schema) 为先，进行精简。
3. 返回确定性的输出形状。
4. 除非无法拆分，否则避免使用全能型工具 (Catch-all Tool)。

## 粒度规则

- 高风险操作（部署、迁移、权限）应使用微工具 (Micro Tool)。
- 常规的编辑、读取、搜索循环应使用中规模工具 (Medium Tool)。
- 仅在往返开销占主导成本时使用宏工具 (Macro Tool)。

## 观测设计

所有工具响应应包含以下内容：
- `status`: success|warning|error
- `summary`: 一行结果摘要
- `next_actions`: 可执行的后续操作
- `artifacts`: 文件路径 / ID

## 错误恢复契约

所有错误路径应包含以下内容：
- 根本原因提示
- 安全的重试指引
- 明确的停止条件

## 上下文预算管理

1. 保持系统提示 (System Prompt) 简洁且不变。
2. 将大型指引移至按需加载的技能 (Skill) 中。
3. 优先使用文件引用，而非内联插入长文档。
4. 在阶段边界进行压缩，而非按任意 Token 阈值。

## 架构模式指南

- ReAct：适用于路径不确定的探索性任务。
- 函数调用 (Function Calling)：适用于结构化的确定性流程。
- 混合模式（推荐）：ReAct 规划 + 类型化工具执行。

## 基准指标

应追踪的指标：
- 完成率
- 每任务重试次数
- pass@1 和 pass@3
- 每成功任务的成本

## 反模式

- 语义重叠的工具过多。
- 没有恢复提示的不透明工具输出。
- 仅输出错误信息而无后续步骤。
- 用无关引用使上下文过载。
