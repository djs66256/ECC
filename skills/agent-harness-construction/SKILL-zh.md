---
name: agent-harness-construction
description: 设计并优化 AI 智能体 (Agent) 的动作空间 (Action Space)、工具定义 (Tool Definition) 和观察格式化 (Observation Formatting)，以提高任务完成率。
metadata:
  origin: ECC
  translated_from: en
  translated_at: 2026-06-22
---

# 智能体框架构建 (Agent Harness Construction)

当你正在改进智能体 (Agent) 的规划方式、工具调用、错误恢复以及最终收敛完成任务时，可使用本技能。

## 核心模型 (Core Model)

智能体 (Agent) 的输出质量受以下因素约束：
1. 动作空间质量 (Action Space Quality)
2. 观察质量 (Observation Quality)
3. 恢复质量 (Recovery Quality)
4. 上下文预算质量 (Context Budget Quality)

## 动作空间设计 (Action Space Design)

1. 使用稳定且明确的工具名称。
2. 保持输入以模式 (Schema) 优先且范围窄小。
3. 返回确定性的输出形状。
4. 避免使用全能工具 (Catch-all Tool)，除非无法隔离。

## 粒度规则 (Granularity Rules)

- 对高风险操作（部署、迁移、权限）使用微工具 (Micro-tool)。
- 对常见的编辑/读取/搜索循环使用中等工具 (Medium Tool)。
- 仅在往返开销 (Round-trip Overhead) 占主导成本时使用宏工具 (Macro-tool)。

## 观察设计 (Observation Design)

每个工具响应应包含：
- `status`：success（成功）|warning（警告）|error（错误）
- `summary`：一行结果摘要
- `next_actions`：可操作的后续步骤
- `artifacts`：文件路径 / ID

## 错误恢复契约 (Error Recovery Contract)

对每条错误路径，包含：
- 根本原因提示
- 安全重试指令
- 明确的停止条件

## 上下文预算管理 (Context Budgeting)

1. 保持系统提示词 (System Prompt) 最小且不变。
2. 将大型指导内容移至按需加载的技能 (Skill) 文件中。
3. 优先使用文件引用，而非内联长文档。
4. 在阶段边界进行压缩，而非依据任意令牌 (Token) 阈值。

## 架构模式指导 (Architecture Pattern Guidance)

- ReAct：最适合路径不确定的探索性任务。
- Function-calling（函数调用）：最适合结构化的确定性流程。
- 混合模式（推荐）：ReAct 规划 + 类型化工具执行 (Typed Tool Execution)。

## 基准测试 (Benchmarking)

追踪以下指标：
- 完成率 (Completion Rate)
- 每任务重试次数 (Retries Per Task)
- pass@1 和 pass@3
- 每成功任务成本 (Cost Per Successful Task)

## 反模式 (Anti-Patterns)

- 工具过多且语义重叠。
- 工具输出不透明，且缺乏恢复提示。
- 仅输出错误信息，无后续步骤。
- 上下文过载，包含大量无关引用。
