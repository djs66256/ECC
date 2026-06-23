---
name: terminal-ops
description: 基于证据的仓库执行工作流，适用于 ECC。当用户希望执行命令、检查仓库、调试 CI 故障或推送精准修复并附带执行和验证的完整证据时使用。
metadata:
  origin: ECC
translated_from: SKILL.md
translated_at: "2026-06-22"
---

# Terminal Ops

当用户需要进行实际的仓库执行操作时使用此技能：运行命令、检查 git 状态、调试 CI 或构建、进行精准修复，并精确报告哪些内容已更改以及哪些内容已通过验证。

此技能有意限定在比一般编码指导更窄的范围内。它是一个面向"证据优先"（evidence-first）终端执行的操作者工作流（operator workflow）。

## 技能栈 (Skill Stack)

在相关情况下，将以下 ECC 原生技能纳入工作流：

- `verification-loop`：用于变更后的精确验证步骤
- `tdd-workflow`：当正确的修复需要回归测试（regression coverage）覆盖时
- `security-review`：当涉及密钥（secrets）、认证（auth）或外部输入时
- `github-ops`：当任务依赖于 CI 运行、PR 状态或发布状态时
- `knowledge-ops`：当需要将验证结果捕获到持久的项目上下文中时

## 何时使用 (When to Use)

- 用户说"修复"（fix）、"调试"（debug）、"运行这个"（run this）、"检查仓库"（check the repo）或"推送"（push it）
- 任务依赖于命令输出、git 状态、测试结果或已验证的本地修复
- 答案必须区分本地更改（changed locally）、本地已验证（verified locally）、已提交（committed）和已推送（pushed）

## 防护准则 (Guardrails)

- 先检查，再编辑
- 如果用户仅要求审计/审查，则保持只读
- 优先使用仓库本地脚本和辅助工具，而非临时拼凑的包装器（wrapper）
- 在验证命令重新运行之前，不得声称已修复
- 除非分支实际推送至远端，否则不得声称已推送

## 工作流 (Workflow)

### 1. 确定工作范围 (Resolve the working surface)

确认以下内容：

- 精确的仓库路径
- 分支（branch）
- 本地差异状态（local diff state）
- 请求的模式（requested mode）：
  - 检查（inspect）
  - 修复（fix）
  - 验证（verify）
  - 推送（push）

### 2. 先读取故障范围 (Read the failing surface first)

在进行任何更改之前：

- 检查错误
- 检查文件或测试
- 检查 git 状态
- 在盲目重新读取之前，先利用任何已提供的日志或上下文

### 3. 保持修复的精准性 (Keep the fix narrow)

每次解决一个主要故障：

- 首先使用最小的有用验证命令
- 仅在解决本地故障后才升级到更大的构建/测试流程
- 如果某个命令持续以相同特征失败，停止大范围重试并缩小范围

### 4. 报告精确的执行状态 (Report exact execution state)

使用精确的状态词汇：

- 已检查（inspected）
- 本地已更改（changed locally）
- 本地已验证（verified locally）
- 已提交（committed）
- 已推送（pushed）
- 已阻塞（blocked）

## 输出格式 (Output Format)

```text
SURFACE
- repo
- branch
- requested mode

EVIDENCE
- failing command / diff / test

ACTION
- what changed

STATUS
- inspected / changed locally / verified locally / committed / pushed / blocked
```

## 注意事项 (Pitfalls)

- 当可以读取实时仓库状态时，不要依赖过时的记忆
- 不要将精准修复扩大为仓库范围的混乱变更（churn）
- 不要使用破坏性 git 命令
- 不要忽略不相关的本地工作

## 验证 (Verification)

- 回复中指明验证命令或测试
- 与 git 相关的工作指明仓库路径和分支
- 任何关于推送的声明均包含目标分支和精确结果
