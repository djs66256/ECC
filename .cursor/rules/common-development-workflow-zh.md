---
description: "开发工作流：规划、TDD、审查、提交流程"
alwaysApply: true
translated_from: common-development-workflow.md
translated_at: 2026-06-21
---
# 开发工作流 (Development Workflow)

> 本规则在 git 工作流规则的基础上，扩展了 git 操作之前的完整功能开发流程。

功能实施工作流 (Feature Implementation Workflow) 描述了开发管道：规划、TDD、代码审查，然后提交到 git。

## 功能实施工作流 (Feature Implementation Workflow)

1. **先规划 (Plan First)**
   - 使用 **planner** agent 创建实施计划
   - 识别依赖项和风险
   - 分解为多个阶段

2. **TDD 方法 (TDD Approach)**
   - 使用 **tdd-guide** agent
   - 先编写测试 (RED)
   - 实现代码使测试通过 (GREEN)
   - 重构 (IMPROVE)
   - 验证 80% 以上的覆盖率

3. **代码审查 (Code Review)**
   - 编写代码后立即使用 **code-reviewer** agent
   - 处理 CRITICAL 和 HIGH 级别的问题
   - 尽可能修复 MEDIUM 级别的问题

4. **提交与推送 (Commit & Push)**
   - 编写详细的提交信息
   - 遵循 conventional commits 格式
   - 有关提交信息格式和 PR 流程，请参阅 git 工作流规则
