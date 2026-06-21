---
description: 端到端编排全新功能的构建流程 —— 调研、规划、TDD、审查、门控提交。调用 orch-add-feature skill 的包装器命令。
translated_from: orch-add-feature.md
translated_at: 2026-06-21
---

# /orch-add-feature

手动启动 **orch-add-feature** 编排器：一个带有门控机制的 调研 → 规划 → TDD → 审查 → 提交 流水线，用于构建全新功能。

## Usage

```
/orch-add-feature <what to add>
```

示例：

```
/orch-add-feature add OAuth2 login to nws-poller
/orch-add-feature support CSV export in the dashboard
```

## 功能说明

以 `$ARGUMENTS` 为请求参数调用 `orch-add-feature` skill。该 skill（通过共享的 `orch-pipeline` 引擎）将执行以下操作：

1. 评估任务规模并在一行中说明其层级。
2. 调研现有的库或模式，然后规划一个 `task_list`。→ **关卡 1**（审批计划）。
3. 对每个任务执行 TDD（新的失败测试 → 通过），然后运行 `code-reviewer`（如果涉及安全触发器，则额外运行 `security-reviewer`）。
4. 以 conventional commit 格式的 `feat:` 提交。→ **关卡 2**（提交前确认）。

请遵守两个关卡 —— 在关卡 1 之前不要编写实现代码，在关卡 2 之前不要进行提交。

如果 `$ARGUMENTS` 为空，询问用户要添加什么功能。
