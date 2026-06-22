# Agent 编排 (Agent Orchestration)

## 可用 Agent (Available Agents)

位于 `~/.claude/agents/`：

| Agent | 用途 | 何时使用 |
|-------|------|----------|
| planner | 实现规划 | 复杂功能、重构 |
| architect | 系统设计 | 架构决策 |
| tdd-guide | 测试驱动开发 | 新功能、Bug 修复 |
| code-reviewer | 代码审查 | 编写代码后 |
| security-reviewer | 安全分析 | 提交前 |
| build-error-resolver | 修复构建错误 | 构建失败时 |
| e2e-runner | 端到端测试 | 关键用户流程 |
| refactor-cleaner | 死代码清理 | 代码维护 |
| doc-updater | 文档更新 | 更新文档时 |
| rust-reviewer | Rust 代码审查 | Rust 项目 |
| harmonyos-app-resolver | HarmonyOS 应用开发 | HarmonyOS/ArkTS 项目 |

## 即时 Agent 使用 (Immediate Agent Usage)

无需用户提示：
1. 复杂功能请求 — 使用 **planner** Agent
2. 刚刚编写/修改的代码 — 使用 **code-reviewer** Agent
3. Bug 修复或新功能 — 使用 **tdd-guide** Agent
4. 架构决策 — 使用 **architect** Agent

## 并行任务执行 (Parallel Task Execution)

对于独立操作，**始终**使用并行任务执行：

```markdown
# 正确：并行执行
同时启动 3 个 Agent：
1. Agent 1：认证模块安全分析
2. Agent 2：缓存系统性能审查
3. Agent 3：工具类类型检查

# 错误：不必要地串行执行
先 Agent 1，再 Agent 2，再 Agent 3
```

## 多视角分析 (Multi-Perspective Analysis)

对于复杂问题，使用拆分角色的子 Agent：
- 事实审查员 (Factual reviewer)
- 高级工程师 (Senior engineer)
- 安全专家 (Security expert)
- 一致性审查员 (Consistency reviewer)
- 冗余检查员 (Redundancy checker)
