---
name: agent-introspection-debugging
description: 针对 AI Agent 故障的结构化自调试工作流，包含捕获、诊断、受控恢复和内省报告。
metadata:
  origin: ECC
  translated_from: en
  translated_at: 2026-06-22
---

# Agent 内省调试 (Agent Introspection Debugging)

当 Agent 运行反复失败、消耗 Token 却无进展、在相同工具上循环、或偏离预期任务时，使用本 skill。

这是一个工作流 (workflow) skill，而非隐藏运行时。它教会 Agent 在升级给人类之前系统地进行自调试。

## 何时激活 (When to Activate)

- 达到最大工具调用次数 / 循环限制 (loop-limit) 失败
- 反复重试但没有任何进展
- 上下文 (context) 膨胀或提示偏移 (prompt drift) 开始降低输出质量
- 文件系统或环境状态与预期不符
- 可通过诊断和小幅纠正操作恢复的工具故障

## 范围边界 (Scope Boundaries)

激活本 skill 用于：
- 在盲目重试前捕获故障状态
- 诊断常见的 Agent 特有故障模式
- 执行受控的恢复操作
- 生成结构化的、人类可读的调试报告

不要将本 skill 作为以下场景的主要来源：
- 代码变更后的功能验证；请使用 `verification-loop`
- 当已有更窄的 ECC skill 时的框架特定调试
- 当前运行时框架 (harness) 无法自动执行的运行时承诺

## 四阶段循环 (Four-Phase Loop)

### 阶段 1：故障捕获 (Failure Capture)

在尝试恢复之前，精确记录故障。

捕获以下内容：
- 错误类型、消息和堆栈跟踪（如有）
- 最后一次有意义的工具调用序列
- Agent 当时试图做什么
- 当前上下文压力：重复的提示、过大的粘贴日志、重复的计划或失控的笔记
- 当前环境假设：当前工作目录 (cwd)、分支、相关服务状态、预期文件

最小捕获模板：

```markdown
## Failure Capture
- Session / task:
- Goal in progress:
- Error:
- Last successful step:
- Last failed tool / command:
- Repeated pattern seen:
- Environment assumptions to verify:
```

### 阶段 2：根本原因诊断 (Root-Cause Diagnosis)

在做出任何更改之前，将故障与已知模式进行匹配。

| 模式 (Pattern) | 可能原因 (Likely Cause) | 检查方法 (Check) |
| --- | --- | --- |
| 达到最大工具调用次数 / 重复相同命令 | 循环 (loop) 或无出口的观察者路径 (observer path) | 检查最近 N 次工具调用是否有重复 |
| 上下文溢出 / 推理能力下降 | 无限制的笔记、重复的计划、过大的日志 | 检查近期上下文中是否有重复和低信号量的大块内容 |
| `ECONNREFUSED` / 超时 | 服务不可用或端口错误 | 验证服务健康状态、URL 和端口假设 |
| `429` / 配额耗尽 | 重试风暴或缺少退避 (backoff) | 统计重复调用次数并检查重试间隔 |
| 写入后文件缺失 / diff 过期 | 竞态条件 (race)、错误的当前工作目录 (cwd) 或分支漂移 (branch drift) | 重新检查路径、当前工作目录、git 状态和实际文件是否存在 |
| "修复"后测试仍然失败 | 错误的假设 | 隔离具体失败的测试并重新推导 Bug |

诊断问题：
- 这是逻辑故障、状态故障、环境故障还是策略故障？
- Agent 是否丢失了真实目标并开始优化错误的子任务？
- 故障是确定性的还是瞬态的？
- 能够验证诊断的最小可逆操作是什么？

### 阶段 3：受控恢复 (Contained Recovery)

使用能改变诊断面的最小操作进行恢复。

安全恢复操作：
- 停止重复重试并重新陈述假设
- 裁剪低信号量的上下文，仅保留当前目标、阻碍因素和证据
- 重新检查实际的文件系统 / 分支 / 进程状态
- 将任务缩小到一个失败的命令、一个文件或一个测试
- 从推测性推理切换到直接观察
- 当故障风险较高或被外部阻塞时，升级给人类

除非你确实在当前环境中通过真实工具执行了这些操作，否则不要声称执行了不受支持的自动恢复操作，例如"重置 Agent 状态"或"更新运行时框架配置"。

受控恢复检查清单：

```markdown
## Recovery Action
- Diagnosis chosen:
- Smallest action taken:
- Why this is safe:
- What evidence would prove the fix worked:
```

### 阶段 4：内省报告 (Introspection Report)

以一份报告结束，使恢复过程对下一个 Agent 或人类可读。

```markdown
## Agent Self-Debug Report
- Session / task:
- Failure:
- Root cause:
- Recovery action:
- Result: success | partial | blocked
- Token / time burn risk:
- Follow-up needed:
- Preventive change to encode later:
```

## 恢复启发式方法 (Recovery Heuristics)

按顺序优先采用以下干预措施：

1. 用一句话重新陈述真正的目标。
2. 验证实际世界状态，而不是相信记忆。
3. 缩小失败范围。
4. 执行一次区分性检查。
5. 然后才重试。

不良模式：
- 用略有不同的措辞重试相同操作三次

良好模式：
- 捕获故障
- 分类模式
- 执行一次直接检查
- 仅在检查支持时才更改计划

## 与 ECC 集成 (Integration with ECC)

- 如果在恢复后修改了代码，使用 `verification-loop`。
- 当故障模式值得转化为直觉或后续 skill 时，使用 `continuous-learning-v2`。
- 当问题不是技术故障而是决策模糊时，使用 `council`。
- 如果故障源于冲突的本地状态或仓库漂移 (repo drift)，使用 `workspace-surface-audit`。

## 输出标准 (Output Standard)

当本 skill 激活时，不要仅以"我已修复"结束。

始终提供：
- 故障模式
- 根本原因假设
- 恢复操作
- 证明情况已好转或仍然受阻的证据
