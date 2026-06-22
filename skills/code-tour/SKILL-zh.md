---
name: code-tour
description: 创建 CodeTour `.tour` 文件 — 面向特定角色、带有真实文件和行锚点的逐步导览。适用于入职导览、架构讲解、PR 导览、根因分析导览以及结构化的"解释这是如何工作的"请求。
metadata:
  origin: ECC
translated_from: code-tour/SKILL.md
translated_at: 2026-06-22
---

# Code Tour（代码导览）

创建 **CodeTour（代码导览）** `.tour` 文件，用于代码库导览，可直接打开到真实文件和行范围。Tour 文件存放在 `.tours/` 目录中，采用 CodeTour 格式，而非临时的 Markdown 笔记。

一个好的导览是为特定读者讲述的故事：
- 他们在看什么
- 为什么重要
- 接下来应该走哪条路径

只创建 `.tour` JSON 文件。不要在此技能执行过程中修改源代码。

## 何时使用（When to Use）

在以下场景使用本技能：
- 用户请求代码导览、入职导览、架构讲解或 PR 导览
- 用户说"解释 X 是如何工作的"并且希望得到一个可复用的引导式产物
- 用户希望为新工程师或审查者提供一条上手路径
- 相比平铺式总结，引导式序列更能满足需求的任务

示例：
- 帮助新维护者上手
- 某个服务或包的架构导览
- 锚定到变更文件的 PR 审查导览
- 展示故障路径的根因分析（RCA）导览
- 安全审查导览，覆盖信任边界和关键检查点

## 何时不使用（When NOT to Use）

| 不适合使用 code-tour 的情况 | 应该使用 |
| --- | --- |
| 在对话中一次性解释即可 | 直接回答 |
| 用户想要文档叙述，而不是 `.tour` 产物 | `documentation-lookup` 或仓库文档编辑 |
| 任务是实现或重构 | 执行实现工作 |
| 任务是广泛的代码库入职，但不需要导览产物 | `codebase-onboarding` |

## 工作流（Workflow）

### 1. 探索（Discover）

在开始编写之前先探索仓库：
- README 和包/应用入口点
- 文件夹结构
- 相关配置文件
- 如果导览针对 PR，则查看变更文件

在理解代码结构之前，不要开始编写步骤。

### 2. 推断读者（Infer the reader）

根据请求确定读者角色和深度。

| 请求类型 | 角色（Persona） | 建议步数 |
| --- | --- | --- |
| "入职"、"新成员" | `new-joiner`（新成员） | 9-13 步 |
| "快速导览"、"感受氛围" | `vibecoder`（氛围编码者） | 5-8 步 |
| "架构" | `architect`（架构师） | 14-18 步 |
| "导览这个 PR" | `pr-reviewer`（PR 审查者） | 7-11 步 |
| "为什么这里出错了" | `rca-investigator`（根因分析调查者） | 7-11 步 |
| "安全审查" | `security-reviewer`（安全审查者） | 7-11 步 |
| "解释这个功能是如何工作的" | `feature-explainer`（功能讲解者） | 7-11 步 |
| "调试这个路径" | `bug-fixer`（Bug 修复者） | 7-11 步 |

### 3. 读取并验证锚点（Read and verify anchors）

每个文件路径和行锚点必须是真实的：
- 确认文件存在
- 确认行号在范围内
- 如果使用选区（selection），验证确切的代码块
- 如果文件内容易变，优先使用基于模式（pattern）的锚点

永远不要猜测行号。

### 4. 编写 `.tour` 文件（Write the `.tour`）

写入到：

```text
.tours/<persona>-<focus>.tour
```

保持路径确定性和可读性。

### 5. 验证（Validate）

在完成之前：
- 每个引用的路径都存在
- 每个行号或选区都有效
- 第一步锚定到真实的文件或目录
- 导览讲述的是一个连贯的故事，而不是罗列文件

## 步骤类型（Step Types）

### 纯内容（Content）

谨慎使用，通常只在结尾步骤：

```json
{ "title": "后续步骤", "description": "你现在可以端到端地追踪请求路径了。" }
```

不要让第一步成为纯内容步骤。

### 目录（Directory）

用于帮助读者定位到某个模块：

```json
{ "directory": "src/services", "title": "服务层", "description": "核心编排逻辑位于此处。" }
```

### 文件 + 行号（File + line）

这是默认的步骤类型：

```json
{ "file": "src/auth/middleware.ts", "line": 42, "title": "认证网关", "description": "每个受保护的请求首先经过这里。" }
```

### 选区（Selection）

当某个代码块比整个文件更重要时使用：

```json
{
  "file": "src/core/pipeline.ts",
  "selection": {
    "start": { "line": 15, "character": 0 },
    "end": { "line": 34, "character": 0 }
  },
  "title": "请求管道",
  "description": "此代码块串联了验证、认证和下游执行。"
}
```

### 模式（Pattern）

当精确的行号可能发生变化时使用：

```json
{ "file": "src/app.ts", "pattern": "export default class App", "title": "应用入口" }
```

### URI

在需要时用于 PR、Issue 或文档：

```json
{ "uri": "https://github.com/org/repo/pull/456", "title": "该 PR" }
```

## 编写规则：SMIG

每个描述应回答以下问题：
- **情境（Situation）**：读者在看什么
- **机制（Mechanism）**：它是如何工作的
- **含义（Implication）**：为什么这对该角色很重要
- **陷阱（Gotcha）**：聪明的读者可能会错过什么

保持描述简洁、具体，并立足于实际代码。

## 叙述结构（Narrative Shape）

除非任务明确需要不同的结构，否则使用以下叙述弧线：
1. 定位（orientation）
2. 模块地图（module map）
3. 核心执行路径（core execution path）
4. 边界情况或陷阱（edge case or gotcha）
5. 收尾 / 下一步（closing / next move）

导览应该感觉像一条路径，而不是一份清单。

## 示例（Example）

```json
{
  "$schema": "https://aka.ms/codetour-schema",
  "title": "API Service Tour",
  "description": "Walkthrough of the request path for the payments service.",
  "ref": "main",
  "steps": [
    {
      "directory": "src",
      "title": "Source Root",
      "description": "All runtime code for the service starts here."
    },
    {
      "file": "src/server.ts",
      "line": 12,
      "title": "Entry Point",
      "description": "The server boots here and wires middleware before any route is reached."
    },
    {
      "file": "src/routes/payments.ts",
      "line": 8,
      "title": "Payment Routes",
      "description": "Every payments request enters through this router before hitting service logic."
    },
    {
      "title": "Next Steps",
      "description": "You can now follow any payment request end to end with the main anchors in place."
    }
  ]
}
```

## 反模式（Anti-Patterns）

| 反模式 | 修正方案 |
| --- | --- |
| 平铺式文件罗列 | 讲述一个故事，步骤之间要有依赖关系 |
| 泛泛的描述 | 指明具体的代码路径或模式 |
| 猜测的锚点 | 先验证每个文件和行号 |
| 快速导览步骤过多 | 大刀阔斧地删减 |
| 第一步是纯内容 | 第一步锚定到真实文件或目录 |
| 角色不匹配 | 为实际读者编写，而不是泛泛的工程师 |

## 最佳实践（Best Practices）

- 步骤数与仓库规模及角色深度成比例
- 使用目录步骤进行定位，文件步骤展示实质内容
- 对于 PR 导览，首先覆盖变更的文件
- 对于 monorepo（单体仓库），限定到相关包，而不是导览所有内容
- 以读者现在可以做什么来收尾，而不是重述

## 相关技能（Related Skills）

- `codebase-onboarding`
- `coding-standards`
- `council`
- 官方上游格式：`microsoft/codetour`
