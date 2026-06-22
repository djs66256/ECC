---
name: click-path-audit
description: "追踪每个用户可见的按钮/触点的完整状态变更序列，以发现函数单独正常但相互抵消、产生错误的最终状态、或让 UI 处于不一致状态的 Bug。使用场景：系统性调试未发现 Bug 但用户报告按钮失效，或任何涉及共享状态存储的重大重构之后。"
metadata:
  origin: community
translated_from: click-path-audit/SKILL.md
translated_at: 2026-06-22
---

# /click-path-audit — 行为流审计 (Behavioural Flow Audit)

发现静态代码阅读遗漏的 Bug：状态交互副作用 (side effects)、顺序调用之间的竞态条件 (race conditions)、以及相互静默撤销的处理器 (handlers)。

## 解决的问题

传统调试检查的是：
- 函数是否存在？（缺少连接）
- 是否会崩溃？（运行时错误）
- 是否返回正确类型？（数据流）

但它**不**检查：
- **最终 UI 状态是否与按钮标签所承诺的一致？**
- **函数 B 是否静默撤销了函数 A 刚做的操作？**
- **共享状态 (Zustand/Redux/context) 是否存在抵消预期操作的副作用？**

真实案例：一个"新建邮件"按钮先后调用了 `setComposeMode(true)` 和 `selectThread(null)`。两者各自都能正常工作。但 `selectThread` 有一个副作用会重置 `composeMode: false`。按钮最终什么也没做。系统性调试发现了 54 个 Bug——唯独这个被遗漏了。

---

## 工作原理

针对目标区域内**每一个**交互触点 (touchpoint)：

```
1. 识别处理器 (handler)：onClick、onSubmit、onChange 等
2. 按顺序追踪处理器中的每一个函数调用
3. 对每个函数调用：
   a. 它读取了什么状态？
   b. 它写入了什么状态？
   c. 它是否对共享状态有副作用？
   d. 它是否作为副作用重置/清除了任何状态？
4. 检查：是否有后续调用撤销了早期调用的状态变更？
5. 检查：最终状态是否与按钮标签所代表的用户期望一致？
6. 检查：是否存在竞态条件（异步调用以错误顺序 resolve）？
```

---

## 执行步骤

### 步骤 1：映射状态存储 (State Stores)

在审计任何触点之前，先构建每个状态存储动作的副作用映射：

```
对于范围内的每个 Zustand store / React context：
  对于每个 action/setter：
    - 它设置了哪些字段？
    - 它是否作为副作用重置了其他字段？
    - 记录：actionName → {sets: [...], resets: [...]}
```

这是关键的参考依据。"新建邮件"Bug 如果不了解 `selectThread` 会重置 `composeMode`，根本无从发现。

**输出格式：**
```
STORE: emailStore
  setComposeMode(bool) → sets: {composeMode}
  selectThread(thread|null) → sets: {selectedThread, selectedThreadId, messages, drafts, selectedDraft, summary} RESETS: {composeMode: false, composeData: null, redraftOpen: false}
  setDraftGenerating(bool) → sets: {draftGenerating}
  ...

危险重置（清除了不属于自己的状态的动作）：
  selectThread → resets composeMode（由 setComposeMode 拥有）
  reset → 重置所有内容
```

### 步骤 2：审计每个触点

针对目标区域内的每个按钮/开关/表单提交：

```
触点：[按钮标签] 位于 [组件名:行号]
  处理器：onClick → {
    调用 1：functionA() → sets {X: true}
    调用 2：functionB() → sets {Y: null} RESETS {X: false}  ← 冲突
  }
  预期：用户看到 [按钮标签所承诺的效果描述]
  实际：X 为 false，因为 functionB 将其重置
  结论：Bug — [描述]
```

**检查以下每种 Bug 模式：**

#### 模式 1：顺序撤销 (Sequential Undo)
```
handler() {
  setState_A(true)     // 设置 X = true
  setState_B(null)     // 副作用：重置 X = false
}
// 结果：X 为 false。第一次调用毫无意义。
```

#### 模式 2：异步竞态 (Async Race)
```
handler() {
  fetchA().then(() => setState({ loading: false }))
  fetchB().then(() => setState({ loading: true }))
}
// 结果：最终 loading 状态取决于哪个先 resolve
```

#### 模式 3：陈闭包 (Stale Closure)
```
const [count, setCount] = useState(0)
const handler = useCallback(() => {
  setCount(count + 1)  // 捕获了过期的 count
  setCount(count + 1)  // 同一个过期的 count — 只加 1，而不是 2
}, [count])
```

#### 模式 4：缺失状态转换 (Missing State Transition)
```
// 按钮显示"保存"但处理器只做校验，从不实际保存
// 按钮显示"删除"但处理器只设置了一个标志位而不调用 API
// 按钮显示"发送"但 API 端点已被移除/损坏
```

#### 模式 5：条件死路径 (Conditional Dead Path)
```
handler() {
  if (someState) {        // 此时 someState 始终为 false
    doTheActualThing()    // 永远不会执行到
  }
}
```

#### 模式 6：useEffect 干扰 (useEffect Interference)
```
// 按钮设置 stateX = true
// 某个 useEffect 监听 stateX 并将其重置为 false
// 用户看到没有任何反应
```

### 步骤 3：报告

对每个发现的 Bug：

```
CLICK-PATH-NNN：[严重程度：CRITICAL/HIGH/MEDIUM/LOW]
  触点：[按钮标签] 位于 [文件:行号]
  模式：[顺序撤销 / 异步竞态 / 陈闭包 / 缺失转换 / 死路径 / useEffect 干扰]
  处理器：[函数名或内联]
  跟踪：
    1. [调用] → 设置 {字段: 值}
    2. [调用] → 重置 {字段: 值}  ← 冲突
  预期：[用户期望的结果]
  实际：[实际发生的结果]
  修复：[具体修复方案]
```

---

## 范围控制

此项审计开销较大。请适当控制范围：

- **全应用审计：** 在发布或重大重构后使用。按页面并行启动多个 agent。
- **单页面审计：** 在构建新页面或用户报告按钮失效后使用。
- **存储聚焦审计：** 在修改某个 Zustand store 后使用——审计所有使用被修改动作的消费者。

### 全应用推荐的 agent 分工：

```
Agent 1：映射所有状态存储（步骤 1）—— 这是所有其他 agent 的共享上下文
Agent 2：仪表盘（Tasks、Notes、Journal、Ideas）
Agent 3：聊天（DanteChatColumn、JustChatPage）
Agent 4：邮件（ThreadList、DraftArea、EmailsPage）
Agent 5：项目（ProjectsPage、ProjectOverviewTab、NewProjectWizard）
Agent 6：CRM（所有子标签页）
Agent 7：个人资料、设置、Vault、通知
Agent 8：管理套件（所有页面）
```

Agent 1 必须首先完成。其输出是所有其他 agent 的输入。

---

## 何时使用

- 系统性调试发现"没有 Bug"但用户报告 UI 失效时
- 修改任何 Zustand store 动作后（检查所有调用方）
- 任何涉及共享状态的重构之后
- 发布前，针对关键用户流程
- 当按钮"什么也不做"时——这是解决该问题的首选工具

## 何时不使用

- API 级别 Bug（错误的响应结构、缺少端点）——使用系统性调试 (systematic-debugging)
- 样式/布局问题——视觉检查
- 性能问题——性能分析工具

---

## 与其他技能的集成

- 在 `/superpowers:systematic-debugging` **之后**运行（该技能发现其他 54 种 Bug 类型）
- 在 `/superpowers:verification-before-completion` **之前**运行（该技能验证修复是否有效）
- 输入至 `/superpowers:test-driven-development`——此处发现的每个 Bug 都应添加对应测试

---

## 示例：催生本技能的 Bug

**ThreadList.tsx "新建邮件"按钮：**
```
onClick={() => {
  useEmailStore.getState().setComposeMode(true)   // ✓ 设置 composeMode = true
  useEmailStore.getState().selectThread(null)      // ✗ 重置 composeMode = false
}}
```

Store 定义：
```
selectThread: (thread) => set({
  selectedThread: thread,
  selectedThreadId: thread?.id ?? null,
  messages: [],
  drafts: [],
  selectedDraft: null,
  summary: null,
  composeMode: false,     // ← 这个静默重置导致了按钮失效
  composeData: null,
  redraftOpen: false,
})
```

**系统性调试错过了它**，因为：
- 按钮有 onClick 处理器（没有死掉）
- 两个函数都存在（没有缺少连接）
- 两个函数都不会崩溃（没有运行时错误）
- 数据类型正确（没有类型不匹配）

**点击路径审计抓住了它**，因为：
- 步骤 1 映射出 `selectThread` 会重置 `composeMode`
- 步骤 2 追踪处理器：调用 1 设置为 true，调用 2 重置为 false
- 结论：顺序撤销 — 最终状态与按钮意图相矛盾
