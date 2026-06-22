---
translated_from: agents.md
translated_at: 2026-06-22
---

# Agent 编排 (Agent Orchestration)

## 现有 Agent

位于 `~/.claude/agents/` 目录中：

| Agent | 用途 | 何时使用 |
|-------|---------|-------------|
| planner | 应用规划 | 复杂功能、重构 |
| architect | 系统设计 | 架构决策 |
| tdd-guide | 测试驱动开发 | 新功能、错误修复 |
| code-reviewer | 代码审查 | 编写代码后 |
| security-reviewer | 安全分析 | 提交之前 |
| build-error-resolver | 构建错误修复 | 构建失败时 |
| e2e-runner | E2E 测试 | 关键用户流程 |
| refactor-cleaner | 死代码清理 | 代码维护 |
| doc-updater | 文档 | 更新文档 |
| rust-reviewer | Rust 代码审查 | Rust 项目 |

## 即时 Agent 使用

无需用户提示：
1. 复杂功能请求 - 使用 **planner** agent
2. 刚编写/修改的代码 - 使用 **code-reviewer** agent
3. 错误修复或新功能 - 使用 **tdd-guide** agent
4. 架构决策 - 使用 **architect** agent

## 并行任务执行

对于独立操作，始终使用并行 Task 执行：

```markdown
# İYİ: Paralel yürütme
3 agent'ı paralel başlat:
1. Agent 1: Auth modülü güvenlik analizi
2. Agent 2: Cache sistemi performans incelemesi
3. Agent 3: Utilities tip kontrolü

# KÖTÜ: Gereksiz sıralı yürütme
Önce agent 1, sonra agent 2, sonra agent 3
```

## 多视角分析

对于复杂问题，使用分工的子 agent：
- Factual reviewer（事实审查员）
- Senior engineer（高级工程师）
- Security expert（安全专家）
- Consistency reviewer（一致性审查员）
- Redundancy checker（冗余检查员）
