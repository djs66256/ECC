---
name: terminal-ops
description: ECC的以证据为先的仓库执行工作流。当用户需要执行命令、检查仓库、调试CI失败、推送带有精确执行和验证证明的窄幅修复时使用。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# 终端操作 (Terminal Operations)

当用户需要实际的仓库执行时使用此技能：执行命令、检查 git 状态、调试 CI 或构建、进行窄幅修复、准确报告变更和验证内容。

此技能在范围上刻意比通用编码指导更窄。这是一个以证据优先的终端执行操作工作流 (evidence-prioritized terminal execution ops workflow)。

## 技能栈 (Skill Stack)

在相关情况下，将这些 ECC 原生技能 (ECC native skills) 纳入工作流：

* `verification-loop` 用于变更后的精确验证步骤
* `tdd-workflow` 用于当正确修复需要回归覆盖率时
* `security-review` 用于涉及密钥、认证或外部输入时
* `github-ops` 用于任务依赖于 CI 运行、PR 状态或发布状态时
* `knowledge-ops` 用于需要将验证结果保存到持久项目上下文时

## 适用场景 (When to Use)

* 当用户说「修复」「调试」「运行这个」「检查仓库」「推送」时
* 当任务依赖于命令输出、git 状态、测试结果或已验证的本地修改时
* 当答案需要区分以下状态时：本地已修改、本地已验证、已提交、已推送

## 安全措施 (Safeguards)

* 编辑前先确认
* 如果用户仅要求审计/审查，则保持只读
* 优先使用仓库本地的脚本和辅助工具，而非临时包装器
* 在验证命令重新执行之前，不声称已修复
* 在分支实际推送到上游之前，不声称已推送

## 工作流 (Workflow)

### 1. 明确工作表面 (Identify the Work Surface)

明确以下信息：

* 精确的仓库路径
* 分支
* 本地差异的状态
* 请求的模式：
  * 确认
  * 修复
  * 验证
  * 推送

### 2. 首先读取失败表面 (Read the Failure Surface First)

在做出任何更改之前：

* 确认错误
* 确认文件或测试
* 确认 git 状态
* 在盲目重新加载之前，使用提供的日志或上下文

### 3. 保持修复在窄幅范围内 (Keep Fixes Narrow)

一次只处理一个主要失败：

* 首先使用最小有用的验证命令
* 仅在本地失败解决后才升级到更大的构建/测试流程
* 如果命令以相同特性持续失败，则停止广泛重试并进行缩小

### 4. 报告精确的执行状态 (Report Accurate Execution State)

使用精确的状态词语：

* 已确认
* 本地已修改
* 本地已验证
* 已提交
* 已推送
* 已阻塞

## 输出格式 (Output Format)

```text
表面 (Surface)
- 仓库 (Repository)
- 分支 (Branch)
- 请求的模式 (Requested Mode)

证据 (Evidence)
- 失败的命令 / 差异 / 测试 (Failed command / Diff / Test)

操作 (Action)
- 变更内容 (What was changed)

状态 (Status)
- 已确认 / 本地已修改 / 本地已验证 / 已提交 / 已推送 / 已阻塞 (Confirmed / Locally Modified / Locally Verified / Committed / Pushed / Blocked)
```

## 陷阱 (Pitfalls)

* 在可以读取实时仓库状态时，不要依赖过时的记忆
* 不要将窄幅修复扩展为整个仓库的变更
* 不要使用破坏性 git 命令
* 不要忽视不相关的本地工作

## 验证 (Verification)

* 响应中应包含验证命令或测试
* 与 git 相关的工作应显示仓库路径和分支
* 推送声明应包含目标分支和精确结果
