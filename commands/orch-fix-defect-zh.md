---
description: 编排修复 Bug 的流程 —— 将 Bug 重现为失败的回归测试，修复至通过，审查，门控提交。orch-fix-defect 技能的外层封装。
translated_from: orch-fix-defect.md
translated_at: 2026-06-21
---

# /orch-fix-defect

手动启动 **orch-fix-defect** 编排器：先通过红（失败）测试证明 Bug，再修复至通过（绿灯）。

## 使用方法

```
/orch-fix-defect <问题描述>
```

示例：

```
/orch-fix-defect poller crashes on empty NWS response
/orch-fix-defect login returns 500 when email has a plus sign
```

## 功能说明

以 `$ARGUMENTS` 作为请求来调用 `orch-fix-defect` 技能。该技能（通过共享的 `orch-pipeline` 引擎）将：

1. 评估问题规模（默认下限：small，通常为琐碎问题）；若原因不明确，使用 `code-explorer` 确定根本原因范围。
2. **编写新的失败回归测试** 重现 Bug，然后修复至测试通过。（先证明 Bug 的存在，这才是修复而非胡乱调整。）
3. `code-reviewer`（如果缺陷涉及敏感路径，还会加上 `security-reviewer`）。
4. 以常规 `fix:` 提交的方式提交。→ **关卡 2**（提交前确认）。

仅在行为 **出现损坏/错误** 时使用 —— 不适用于有意的变更（`/orch-change-feature`）或添加新功能（`/orch-add-feature`）。

如果 `$ARGUMENTS` 为空，请用户描述缺陷。
