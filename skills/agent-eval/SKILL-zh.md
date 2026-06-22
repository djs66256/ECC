---
name: agent-eval
description: 在自定义任务上对编码智能体（Claude Code、Aider、Codex 等）进行正面比较，包含通过率、成本、耗时和一致性指标
metadata:
  origin: ECC
tools: Read, Write, Edit, Bash, Grep, Glob
translated_from: SKILL.md
translated_at: 2026-06-22
---

# Agent Eval 技能

一个轻量级 CLI 工具，用于在可复现的任务上对编码智能体进行正面比较。每个"哪个编码智能体最好"的比较都依靠感觉——而这个工具将其系统化。

## 何时激活

- 在您自己的代码库上比较编码智能体（Claude Code、Aider、Codex 等）
- 在采用新工具或模型之前衡量智能体性能
- 当智能体更新其模型或工具时运行回归检查
- 为团队提供数据驱动的智能体选择决策

## 安装

> **注意：** 请先审阅源码后，从其仓库安装 agent-eval。

## 核心概念

### YAML 任务定义

声明式地定义任务。每个任务指定要做什么、涉及哪些文件以及如何判断成功：

```yaml
name: add-retry-logic
description: Add exponential backoff retry to the HTTP client
repo: ./my-project
files:
  - src/http_client.py
prompt: |
  Add retry logic with exponential backoff to all HTTP requests.
  Max 3 retries. Initial delay 1s, max delay 30s.
judge:
  - type: pytest
    command: pytest tests/test_http_client.py -v
  - type: grep
    pattern: "exponential_backoff|retry"
    files: src/http_client.py
commit: "abc1234"  # pin to specific commit for reproducibility
```

### Git 工作树隔离

每个智能体运行拥有自己独立的 git 工作树——无需 Docker。这提供了可复现性隔离，确保智能体之间不会相互干扰，也不会损坏基础仓库。

### 收集的指标

| 指标 | 衡量内容 |
|------|---------|
| 通过率 | 智能体是否生成了能通过评判的代码？ |
| 成本 | 每个任务的 API 花费（可用时） |
| 耗时 | 到完成所经过的挂钟秒数 |
| 一致性 | 多次运行的通过率（例如，3/3 = 100%） |

## 工作流

### 1. 定义任务

创建一个 `tasks/` 目录，其中包含 YAML 文件，每个任务一个文件：

```bash
mkdir tasks
# Write task definitions (see template above)
```

### 2. 运行智能体

针对您的任务执行智能体：

```bash
agent-eval run --task tasks/add-retry-logic.yaml --agent claude-code --agent aider --runs 3
```

每次运行：
1. 从指定提交创建一个全新的 git 工作树
2. 将提示交给智能体
3. 执行评判标准
4. 记录通过/失败、成本和耗时

### 3. 比较结果

生成比较报告：

```bash
agent-eval report --format table
```

```
Task: add-retry-logic (3 runs each)
┌──────────────┬───────────┬────────┬────────┬─────────────┐
│ Agent        │ Pass Rate │ Cost   │ Time   │ Consistency │
├──────────────┼───────────┼────────┼────────┼─────────────┤
│ claude-code  │ 3/3       │ $0.12  │ 45s    │ 100%        │
│ aider        │ 2/3       │ $0.08  │ 38s    │  67%        │
└──────────────┴───────────┴────────┴────────┴─────────────┘
```

## 评判类型

### 基于代码（确定性）

```yaml
judge:
  - type: pytest
    command: pytest tests/ -v
  - type: command
    command: npm run build
```

### 基于模式

```yaml
judge:
  - type: grep
    pattern: "class.*Retry"
    files: src/**/*.py
```

### 基于模型（LLM 作为评判）

```yaml
judge:
  - type: llm
    prompt: |
      Does this implementation correctly handle exponential backoff?
      Check for: max retries, increasing delays, jitter.
```

## 最佳实践

- **从 3-5 个任务开始**，这些任务应代表您的实际工作负载，而非玩具示例
- **每个智能体至少运行 3 次试验**以捕捉方差——智能体是非确定性的
- **在任务 YAML 中锁定提交**，使结果在数天/数周内可复现
- **每个任务至少包含一个确定性评判**（测试、构建）——LLM 评判会引入噪声
- **同时跟踪成本和通过率**——一个成本高 10 倍但通过率 95% 的智能体可能并非正确选择
- **对任务定义进行版本管理**——它们是测试夹具，请像对待代码一样对待它们

## 链接

- 仓库：[github.com/joaquinhuigomez/agent-eval](https://github.com/joaquinhuigomez/agent-eval)
