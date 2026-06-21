---
description: 编排一次保持行为的代码重构——确认测试通过、在不改变行为的前提下重组结构、保持测试通过、审查、门控提交。orch-refine-code 技能的包装器。
translated_from: orch-refine-code.md
translated_at: 2026-06-21
---

# /orch-refine-code

手动启动 **orch-refine-code** 编排器：在保持行为完全一致的前提下改善代码结构，以现有测试套件作为安全网。

## 使用方法

```
/orch-refine-code <要重构的内容>
```

示例：

```
/orch-refine-code 将 NWS HTTP 客户端从 poller.py 中提取出来
/orch-refine-code 移除仪表盘模块中的死代码和重复代码
```

## 功能说明

以 `$ARGUMENTS` 作为请求调用 `orch-refine-code` 技能。该技能
（通过共享的 `orch-pipeline` 引擎）将执行以下操作：

1. 评估规模（默认下限：标准——重构会涉及多个文件）。
2. 确认相关测试存在且在修改代码之前处于**通过状态**；如果覆盖率不足，则先添加表征测试。制定重构计划。→ **关卡 1 (GATE 1)**。
3. 以小步骤进行重构，每步之后重新运行测试（无需新增行为测试——现有测试套件即可证明行为未变）。死代码/重复代码清理委托给 `refactor-cleaner`。
4. 经 `code-reviewer` 审查后，以 `refactor:` 类型提交（差异必须保持行为中立）。→ **关卡 2 (GATE 2)**。

仅当行为**不得**改变时使用此命令。如果需要改变行为，请使用 `/orch-change-feature` 或 `/orch-fix-defect`。

如果 `$ARGUMENTS` 为空，向用户询问需要优化什么内容。
