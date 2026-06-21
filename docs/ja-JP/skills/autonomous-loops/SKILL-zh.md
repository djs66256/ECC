---
name: autonomous-loops
description: "自动 Claude Code 循环的模式与架构 — 从简单的顺序管道到 RFC 驱动的多智能体 DAG 系统。"
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# 自动循环技能 (Autonomous Loops Skill)

> 兼容性说明（v1.8.0）：`autonomous-loops` 将保留一个版本。
> 正式技能名称为 `continuous-agent-loop`。新的循环指导
> 应在该技能下创建。本技能保留可用以避免破坏现有工作流。

在循环中自动运行 Claude Code 的模式、架构和参考实现。涵盖从简单的 `claude -p` 管道到完整的 RFC 驱动多智能体 DAG 编排的所有内容。

## 使用时机 (When to Use)

- 设置无需人工干预即可执行的自动化开发工作流
- 针对问题选择正确的循环架构（简单 vs. 复杂）
- 构建 CI/CD 风格的持续开发管道
- 运行带有合并协调的并行智能体
- 实现跨循环迭代的上下文持久化
- 在自动化工作流中添加质量门和清理路径

## 循环模式光谱 (Loop Pattern Spectrum)

从最简单到最复杂的模式：

| Pattern | Complexity | Best For |
|---------|-----------|----------|
| 顺序管道 (Sequential Pipeline) | 低 | 每日开发步骤、脚本化工作流 |
| NanoClaw REPL | 低 | 交互式持久会话 |
| 无限智能体循环 (Infinite Agent Loop) | 中 | 并行内容生成、规范驱动型任务 |
| 持续 Claude PR 循环 (Continuous Claude PR Loop) | 中 | 带 CI 门控的多日迭代项目 |
| De-Sloppify 模式 (De-Sloppify Pattern) | 附加 | 任意实现步骤后的质量清理 |
| Ralphinho / RFC 驱动 DAG (RFC-Driven DAG) | 高 | 大规模功能、带合并队列的多单元并行工作 |

---

## 1. 顺序管道 (`claude -p`)

**最简单的循环。** 将每日开发拆解为一组非交互式的 `claude -p` 调用序列。每次调用都是一个焦点明确的步骤，带有清晰的提示。

### 核心见解 (Core Insight)

> 如果你不理解这种循环，那么即使在交互模式下，你也无法驱动 LLM 进行代码修改。

`claude -p` 标志使 Claude Code 以非交互模式运行提示，并在完成后退出。通过链式调用来构建管道：

```bash
#!/bin/bash
# daily-dev.sh — 功能分支的顺序管道

set -e

# 步骤1：实现功能
claude -p "阅读 docs/auth-spec.md 中的规范。在 src/auth/ 中实现 OAuth2 登录。请先编写测试，遵循 TDD。不要创建新的文档文件。"

# 步骤2：De-sloppify（清理路径）
claude -p "检查上次提交更改的所有文件。删除不必要的类型测试、过度防御性检查或测试语言功能的代码（例如测试 TypeScript 泛型是否工作的代码）。保留实际的业务逻辑测试。清理后运行测试套件。"

# 步骤3：验证
claude -p "运行完整的构建、lint、类型检查和测试套件。修复失败项。不要添加新功能。"

# 步骤4：提交
claude -p "为所有已暂存的更改创建符合 conventional commit 规范的提交。使用「feat: add OAuth2 login flow」作为提交信息。"
```

### 关键设计原则 (Key Design Principles)

1. **各步骤相互隔离** — 每次 `claude -p` 调用都有全新的上下文窗口，意味着步骤之间不会发生上下文泄漏。
2. **顺序至关重要** — 步骤按顺序执行，每一步都基于前一步留下的文件系统状态。
3. **否定性指令有风险** — 不要说「不要测试类型系统」。相反，添加一个单独的清理步骤（参见 De-Sloppify 模式）。
4. **退出码会传播** — `set -e` 会在失败时停止管道执行。

## 模型路由和其他高级功能

有关详细信息，请参阅文档。
