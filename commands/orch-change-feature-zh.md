---
description: 编排修改一个已有的、正常工作的功能以达到新的期望行为 —— 按新规格更新测试、修改实现、审查、门控提交。是 orch-change-feature skill 的包装命令。
translated_from: orch-change-feature.md
translated_at: 2026-06-21
---

# /orch-change-feature

手动启动 **orch-change-feature** 编排器：将已经正常工作的行为按新的期望规格进行修改，测试先行。

## 用法

```
/orch-change-feature <新的期望行为>
```

示例：

```
/orch-change-feature 让 nws-poller 在 2 次警告时告警，而不是 3 次
/orch-change-feature 改为按优先级排序，而不是按日期排序
```

## 功能说明

以 `$ARGUMENTS` 作为请求来调用 `orch-change-feature` skill。该 skill（通过共享的 `orch-pipeline` 引擎）将执行以下操作：

1. 对规模进行分类（默认下限：small）并声明等级。
2. 仅当新行为需要调研时才进行轻量级规划。→ **关卡 1 (GATE 1)**（审批变更后的测试计划）。
3. **更新已有的测试**以表达新行为，然后修改实现直到测试通过。（先修改测试是区别于修复的关键所在。）
4. 运行 `code-reviewer`（安全相关触发时额外运行 `security-reviewer`），然后提交。→ **关卡 2 (GATE 2)**。

仅当功能**工作正常**但需要改变行为时使用此命令——不适用于缺陷（使用 `/orch-fix-defect`）或全新功能（使用 `/orch-add-feature`）。

如果 `$ARGUMENTS` 为空，则询问用户哪些行为需要变更。
