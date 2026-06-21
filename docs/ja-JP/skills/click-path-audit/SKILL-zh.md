---
name: click-path-audit
description: "跟踪面向用户的按钮/触摸点，通过完整的变更状态序列，发现那些单独工作正常但相互取消、产生错误最终状态、或使 UI 停留在不一致状态的 bug。适用于：系统性调试定位到 bug 但用户报告按钮失效，或涉及共享状态存储的重大重构之后。"
origin: community
translated_from: SKILL.md
translated_at: 2026-06-21
---

# /click-path-audit — 行动流程审计

发现静态代码阅读遗漏的 bug：状态交互的副作用、有序调用之间的竞态条件，以及相互静默撤销的处理程序。

## 这解决什么问题

传统的调试检查：
- 函数是否存在？（缺失的连线）
- 是否会崩溃？（运行时错误）
- 是否返回正确的类型？（数据流）

但它**不**检查：
- **最终 UI 状态是否与按钮标签承诺的一致？**
- **函数 B 是否静默撤销了函数 A 刚刚完成的操作？**
- **共享状态（Zustand/Redux/context）是否存在取消预期操作的副作用？**

真实案例："新邮件"按钮调用了 `setComposeMode(true)`，然后又调用了 `selectThread(null)`。两者各自都能正常工作。但 `selectThread` 有一个副作用会将 `composeMode` 重置为 `false`。按钮什么也没做。54 个 bug 已经通过系统性调试找到——但这个被遗漏了。

---

## 运作方式

针对目标区域中所有可交互的触摸点：

```
1. 识别处理程序（onClick、onSubmit、onChange 等）
2. 按**顺序**跟踪处理程序的所有函数调用
3. 针对**每个**函数调用：
   a. 它读取了哪些状态？
   b. 它写入了哪些状态？
   c. 是否有共享状态的副作用？
   d. 是否作为副作用重置/清除了状态？
4. 检查：后面的调用是否撤销了前面调用的状态变更？
5. 检查：最终状态是否与用户从按钮标签预期的一致？
6. 检查：是否存在竞态条件（异步调用以错误的顺序解析）？
```

---

## 执行步骤

### 步骤 1：绘制状态存储映射图

在审计任何触摸点之前，构建所有状态存储动作的副作用映射：

```
对于范围内的每个 Zustand store / React context：
  每个动作/setter：
    - 设置了哪些字段？
    - 是否作为副作用重置了其他字段？
    - 文档：actionName → {sets: [...], resets: [...]}
```

这是一个关键参考信息。"新邮件" bug 如果不了解 `selectThread` 重置了 `composeMode`，就无法被发现。

**输出格式：**
```
STORE: emailStore
  setComposeMode(bool) → sets: {composeMode}
  selectThread(thread|null) → sets: {selectedThread, selectedThreadId, messages, drafts, selectedDraft, summary} RESETS: {composeMode: false, composeData: null, redraftOpen: false}
  setDraftGenerating(bool) → sets: {draftGenerating}
  ...

DANGEROUS RESETS（清除不归自己管理的状态的动作）：
  selectThread → 重置 composeMode（由 setComposeMode 持有）
  reset → 全部重置
```

### 步骤 2：审计每个触摸点

针对目标区域中的每个按钮/切换开关/表单提交：

```
TOUCHPOINT: [按钮标签] in [Component:line]
处理程序：[函数调用的完整序列]
最终状态：[应达成的状态]
```

详见文档。
