---
description: 编排多个Agent处理复杂任务
agent: everything-claude-code:planner
subtask: true
translated_from: orchestrate.md
translated_at: 2026-06-21
---

# 编排命令

为此复杂任务编排多个专业Agent：$ARGUMENTS

## 你的任务

1. **分析任务复杂度**并分解为子任务
2. **为每个子任务确定最优Agent**
3. **创建包含依赖关系的执行计划**
4. **协调执行**——尽可能并行
5. **综合结果**为统一输出

## 可用Agent

| Agent | 专长 | 用途 |
|-------|------|------|
| planner | 实施规划 | 复杂功能设计 |
| architect | 系统设计 | 架构决策 |
| code-reviewer | 代码质量 | 审查变更 |
| security-reviewer | 安全分析 | 漏洞检测 |
| tdd-guide | 测试驱动开发 | 功能实现 |
| build-error-resolver | 构建修复 | TypeScript/构建错误 |
| e2e-runner | E2E测试 | 用户流程测试 |
| doc-updater | 文档编写 | 更新文档 |
| refactor-cleaner | 代码清理 | 死代码移除 |
| go-reviewer | Go代码审查 | Go专项审查 |
| go-build-resolver | Go构建修复 | Go构建错误 |
| database-reviewer | 数据库审查 | 查询优化 |

## 编排模式

### 串行执行
```
planner → tdd-guide → code-reviewer → security-reviewer
```
适用场景：后续任务依赖前置结果

### 并行执行
```
┌→ security-reviewer
planner →├→ code-reviewer
└→ architect
```
适用场景：任务相互独立

### 扇出/扇入
```
         ┌→ agent-1 ─┐
planner →├→ agent-2 ─┼→ synthesizer
         └→ agent-3 ─┘
```
适用场景：需要多角度分析

## 执行计划格式

### 阶段 1：[名称]
- Agent：[agent-name]
- 任务：[具体任务]
- 依赖：[无 或 前一阶段]

### 阶段 2：[名称]（并行）
- Agent A：[agent-name]
  - 任务：[具体任务]
- Agent B：[agent-name]
  - 任务：[具体任务]
- 依赖：阶段 1

### 阶段 3：综合
- 合并阶段 2 的结果
- 生成统一输出

## 协调规则

1. **先计划后执行**——首先创建完整的执行计划
2. **减少交接**——降低上下文切换成本
3. **尽可能并行**——独立任务并行处理
4. **明确边界**——每个Agent有特定范围
5. **单一事实来源**——每个制品由一个Agent负责

---

**注意**：复杂任务适合多Agent编排。简单任务应直接使用单个Agent。
