---
name: agent-eval
description: 在自定义任务中头对头比较编码代理（Claude Code、Aider、Codex 等），衡量通过率、成本、时间和一致性指标
origin: ECC
tools: Read, Write, Edit, Bash, Grep, Glob
translated_from: SKILL.md
translated_at: 2026-06-21
---

# 代理评估技能 (Agent Evaluation Skill)

一个轻量级 CLI 工具，用于在可重现的任务中头对头比较编码代理。「哪个编码代理最好？」这类比较往往依赖直觉 — 这个工具将其系统化。

## 起用时机

- 在自己的代码库中比较编码代理（Claude Code、Aider、Codex 等）
- 在采用新工具或新模型之前衡量代理性能
- 在代理更新模型或工具时执行回归检查
- 为团队提供基于数据的代理选择决策依据

## 安装

> **注意:** agent-eval 请在确认源码后，从仓库安装。

## 核心概念

### YAML 任务定义

以声明方式定义任务。每个任务指定做什么、操作哪些文件以及如何判定成功：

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
commit: "abc1234"  # 为可重现性固定到特定提交
```

### Git 工作树隔离

每次代理执行获得独立的 git 工作树 — 无需 Docker。这提供了可重现的隔离，确保代理互不干扰，也不会破坏基础仓库。

### 收集的指标

| 指标 | 衡量内容 |
|--------|-----------------|
| 通过率 | 代理是否生成了通过评判的代码？ |
| 成本 | 每个任务的 API 费用（如有） |
| 时间 | 完成所需的挂钟秒数 |
| 一致性 | 重复执行中的通过率（例：3/3 = 100%） |

## 工作流

### 1. 定义任务

为每个任务创建一个 `tasks/` 目录，内含一个 YAML 文件：

```bash
mkdir tasks
# 创建任务定义（参见上述模板）
```

### 2. 运行代理

对任务运行代理：

```bash
agent-eval run --task tasks/add-retry-logic.yaml --agent claude-code --agent aider --runs 3
```

每次运行：
1. 从指定提交创建新的 git 工作树
2. 向代理传递提示词
3. 执行评判标准
4. 记录通过/失败、成本和时间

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

### 基于模型（LLM-as-judge）

```yaml
judge:
  - type: llm
    prompt: |
      Does this implementation correctly handle exponential backoff?
      Check for: max retries, increasing delays, jitter.
```

## 最佳实践

- **从 3~5 个任务开始** — 选择代表实际工作负载的任务，而非玩具示例
- **每个代理至少运行 3 次** — 代理具有非确定性，需了解其分布情况
- **在任务 YAML 中固定提交** — 确保跨天、跨周的结果可重现
- **每个任务至少包含一个确定性评判**（测试、构建）— LLM 评判会引入噪声
- **将成本与通过率一起追踪** — 成本高 10 倍但通过率 95% 的代理未必是最佳选择
- **对任务定义进行版本管理** — 它们是测试夹具，应作为代码对待

## 链接

- 仓库: [github.com/joaquinhuigomez/agent-eval](https://github.com/joaquinhuigomez/agent-eval)
