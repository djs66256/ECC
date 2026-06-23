---
name: motion-ui
description: "面向生产环境的 React/Next.js UI 动效系统。在实现动画、过渡或动效模式时使用。"
translated_from: "community"
translated_at: "2026-06-22"
metadata:
  origin: ECC
---

# Motion System v4.2

面向生产环境的 React / Next.js UI 动效系统。

专注于**性能、可访问性和可用性**——而非装饰。

## 何时使用 (When to Use)

在以下场景中使用本动效系统：

* 引导注意力（例如：新手引导、关键操作）
* 传达状态（加载中、成功、错误、过渡）
* 保持空间连续性（布局变化、导航）

### 适用场景 (Appropriate Scenarios)

* 交互式组件（按钮、模态框、菜单）
* 状态过渡（加载 → 加载完成，打开 → 关闭）
* 导航与布局连续性（共享元素、交叉淡入淡出）

### 注意事项 (Considerations)

* **可访问性 (Accessibility)**：始终支持减动画模式 (reduced motion)
* **设备适配 (Device adaptation)**：针对低端设备进行调整
* **性能权衡 (Performance trade-offs)**：优先保证响应性而非视觉流畅度

### 避免使用动效的场景 (Avoid Using Motion When)

* 纯装饰性用途
* 降低可用性或清晰度
* 对性能产生负面影响

---

## 工作原理 (How It Works)

### 核心原则 (Core Principle)

动效必须满足以下条件：

* 引导注意力
* 传达状态
* 保持空间连续性

若以上皆未满足 → 移除动效。

---

### 安装 (Installation)

```bash
npm install motion
```

---

### 版本 (Version)

* `motion/react` - 当前 Motion for React 项目的默认导入路径（包名：`motion`）
* `framer-motion` - 适用于仍依赖 Framer Motion 的旧项目的传统导入路径

**不要混用。** 混用会导致内部调度器冲突和 `AnimatePresence` 上下文损坏——来自不同包的组件将无法协调彼此的退出动画。

检查项目当前使用的版本：

```bash
cat package.json | grep -E '"motion"|"framer-motion"'
```

始终从同一来源一致地导入：

```ts
// 正确（现代方式）
import { motion, AnimatePresence } from "motion/react"

// 正确（传统方式）
import { motion, AnimatePresence } from "framer-motion"

// 切勿在同一项目中混用两者
```

---

### 动效令牌 (Motion Tokens)

```ts
// motionTokens.ts
export const motionTokens = {
  duration: {
    fast: 0.18,
    normal: 0.35,
    slow: 0.6
  },
  // 在 transition 对象中用作 ease 值：
  // transition={{ duration: motionTokens.duration.normal, ease: motionTokens.easing.smooth }}
  easing: {
    smooth: [0.22, 1, 0.36, 1] as [number, number, number, number],
    sharp:  [0.4,  0, 0.2, 1] as [number, number, number, number]
  },
  distance: {
    sm: 8,
    md: 16,
    lg: 24
  }
}
```

使用示例：

```tsx
import { motionTokens } from "@/lib/motionTokens"

<motion.div
  initial={{ opacity: 0, y: motionTokens.distance.md }}
  animate={{ opacity: 1, y: 0 }}
  transition={{
    duration: motionTokens.duration.normal,
    ease: motionTokens.easing.smooth
  }}
/>
```

---

### 性能规则 (Performance Rules)

**安全 (Safe)**

* transform
* opacity

**避免 (Avoid)**

* width / height
* top / left

规则：响应性 (responsiveness) > 流畅度 (smoothness)

---

### 设备适配 (Device Adaptation)

启发式方法结合了 CPU 核心数量**和**可用内存，以获得更可靠的信号。`deviceMemory` 在 Chrome/Android 上可用；回退方案覆盖 Safari 和 Firefox。

```ts
const isLowEnd =
  typeof navigator !== "undefined" && (
    // 低内存（仅 Chrome/Android；其他平台上为 undefined → 视为性能充足）
    (navigator.deviceMemory !== undefined && navigator.deviceMemory <= 2) ||
    // 核心数少且无内存 API（覆盖在低性能硬件上的 Safari/Firefox）
    (navigator.deviceMemory === undefined && navigator.hardwareConcurrency <= 4)
  )

const duration = isLowEnd ? 0.2 : 0.4
```

---

### 可访问性 (Accessibility)

#### JS (useReducedMotion)

```tsx
import { motion, useReducedMotion } from "motion/react"

export function FadeIn() {
  const reduce = useReducedMotion()

  return (
    <motion.div
      initial={{ opacity: 0, y: reduce ? 0 : 24 }}
      animate={{ opacity: 1, y: 0 }}
    />
  )
}
```

#### CSS

```css
@media (prefers-reduced-motion: reduce) {
  .motion-safe-transition {
    transition: opacity 0.2s;
  }

  .motion-reduce-transform {
    transform: none !important;
  }
}
```

#### Tailwind

```html
<div class="motion-safe:animate-fade motion-reduce:opacity-100"></div>
```

---

### 架构与模式 (Architecture & Patterns)

#### 核心模式 (Core Patterns)

| 场景 (Scenario) | 模式 (Pattern) |
|---|---|
| 悬停反馈 | `whileHover` |
| 点击/按压反馈 | `whileTap` |
| 滚动时显现 | `whileInView` |
| 与滚动关联的值 | `useScroll` + `useTransform` |
| 条件挂载/卸载 | `AnimatePresence` |
| 小范围布局偏移（单个元素，变化约 < 300px） | `layout` 属性 |
| 大范围布局偏移或全页面重排 | 避免使用 `layout`；改用 CSS 过渡或页面级路由 |
| 复杂的命令式动画序列 | `useAnimate` |

> **为什么避免在大容器上使用 `layout`？** Framer 的布局动画使用 `transform` 来协调位置，但在跨越整个视口或触发深层重排的元素上，测量成本会导致明显的卡顿 (jank) 和累积布局偏移 (CLS)。建议优先使用 CSS Grid/Flexbox 过渡，或仅在特定子元素上配合 `layoutId` 使用。

#### 布局与过渡 (Layout & Transitions)

* 共享元素过渡 → `layoutId`（每个已挂载实例必须唯一）
* 进入/退出过渡 → `AnimatePresence`（参见下方 `mode` 指引）

#### AnimatePresence 的 `mode`

始终显式指定 `mode`——默认值 (`"sync"`) 会让进入和退出动画同时运行，这在大多数 UI 模式中会导致视觉重叠。

| `mode` | 使用场景 (When to use) |
|---|---|
| `"wait"` | 退出动画完成后进入动画才开始。用于**模态框、提示消息、页面过渡**。 |
| `"sync"`（默认） | 进入和退出动画重叠。仅在有意重叠时使用（例如：交叉淡入淡出的轮播）。 |
| `"popLayout"` | 退出的元素立即脱离文档流；剩余项目动画填充空缺。用于**列表、标签页、可关闭的卡片**。 |

```tsx
// 模态框 —— 始终使用 "wait"
<AnimatePresence mode="wait">
  {open && <Modal key="modal" />}
</AnimatePresence>

// 可关闭的列表项 —— 使用 "popLayout"
<AnimatePresence mode="popLayout">
  {items.map(item => <Card key={item.id} />)}
</AnimatePresence>
```

---

### 高级模式（概念）(Advanced Patterns)

* 视差 (Parallax)（与滚动关联的变换）
* 滚动叙事（固定定位区块）
* 3D 倾斜（基于指针的变换）
* 交叉淡入淡出 (Crossfade)（共享 `layoutId`）
* 渐进式显现（clip-path）
* 骨架屏加载（循环透明度变化）
* 微交互 (Micro-interactions)（悬停/点击反馈）
* 弹簧系统 (Spring system)（基于物理的动效）

---

### 模态框要点 (Modal Essentials)

* 焦点陷阱 (Focus trap)
* Escape 键关闭
* 滚动锁定 (Scroll lock)
* ARIA 角色
* 使用 `AnimatePresence mode="wait"`，确保退出动画完成后下一个模态框才进入

#### 完整示例 (Full Example)

```tsx
import React, { useEffect, useRef, useState } from "react"
import { motion, AnimatePresence } from "motion/react"

function useFocusTrap(ref: React.RefObject<HTMLDivElement | null>, active: boolean) {
  useEffect(() => {
    if (!active || !ref.current) return
    const el = ref.current
    const focusable = el.querySelectorAll<HTMLElement>(
      'button, [href], input, select, textarea, [tabindex]:not([tabindex="-1"])'
    )
    const first = focusable[0]
    const last  = focusable[focusable.length - 1]

    function handleKey(e: KeyboardEvent) {
      if (e.key !== "Tab") return
      if (e.shiftKey && document.activeElement === first) {
        e.preventDefault()
        last?.focus()
      } else if (!e.shiftKey && document.activeElement === last) {
        e.preventDefault()
        first?.focus()
      }
    }

    el.addEventListener("keydown", handleKey)
    first?.focus()
    return () => el.removeEventListener("keydown", handleKey)
  }, [active, ref])
}

function useScrollLock(active: boolean) {
  useEffect(() => {
    if (!active) return
    const prev = document.body.style.overflow
    document.body.style.overflow = "hidden"
    return () => { document.body.style.overflow = prev }
  }, [active])
}

function Modal({ open, closeModal }: { open: boolean; closeModal: () => void }) {
  const ref = useRef<HTMLDivElement>(null)

  useFocusTrap(ref, open)
  useScrollLock(open)

  useEffect(() => {
    function onKey(e: KeyboardEvent) {
      if (e.key === "Escape") closeModal()
    }
    if (open) window.addEventListener("keydown", onKey)
    return () => window.removeEventListener("keydown", onKey)
  }, [open, closeModal])

  return (
    // mode="wait" ensures exit animation finishes before any new modal enters
    <AnimatePresence mode="wait">
      {open && (
        <motion.div
          role="dialog"
          aria-modal="true"
          aria-labelledby="modal-title"
          initial={{ opacity: 0 }}
          animate={{ opacity: 1 }}
          exit={{ opacity: 0 }}
          transition={{ duration: 0.2 }}
          className="fixed inset-0 flex items-center justify-center bg-black/40"
        >
          <motion.div
            ref={ref}
            initial={{ scale: 0.95, opacity: 0 }}
            animate={{ scale: 1,    opacity: 1 }}
            exit={{    scale: 0.95, opacity: 0 }}
            transition={{ duration: 0.2, ease: [0.22, 1, 0.36, 1] }}
            className="bg-white p-6 rounded"
          >
            <h2 id="modal-title">Dialog Title</h2>
            <button onClick={closeModal}>Close</button>
          </motion.div>
        </motion.div>
      )}
    </AnimatePresence>
  )
}

export function Example() {
  const [open, setOpen] = useState(false)

  return (
    <>
      <button onClick={() => setOpen(true)}>Open</button>
      <Modal open={open} closeModal={() => setOpen(false)} />
    </>
  )
}
```

---

### SSR 安全性 (SSR Safety)

* 确保服务端与客户端渲染的初始状态一致
* 避免隐式动画起点（始终显式设置 `initial`）
* 在 Next.js App Router 中，将动效组件包裹在 `"use client"` 指令内

---

### 调试 (Debugging)

检查以下问题：

* 错误的导入（混用 `motion/react` 和 `framer-motion`）
* Next.js App Router 中缺少 `"use client"` 指令
* `AnimatePresence` 的子元素缺少 `key` 属性
* 水合不匹配 (Hydration mismatch)（SSR 与客户端的初始状态不同）
* 在大容器上误用 `layout` 属性导致重排卡顿
* 状态驱动的动画未触发（检查依赖数组）

---

### 质量检查 (QA)

* 无 CLS (Cumulative Layout Shift) 累积布局偏移
* 键盘操作正常
* 模态框中焦点被正确锁定
* ARIA 角色正确（`role="dialog"`、`aria-modal="true"`）
* 减动画设置被尊重（`useReducedMotion` + CSS 媒体查询）
* Next.js 中无水合警告
* 卸载时动画干净停止（无内存泄漏）
* 所有使用 `AnimatePresence` 的地方都显式设置了 `mode`

---

### 反模式 (Anti-Patterns)

* 动画化布局属性（`width`、`height`、`top`、`left`）
* 无目的的无限循环动画（始终问：这个动画在传达什么状态？）
* 列表过度错开显示（保持 `staggerChildren` ≤ 0.1s；超过这个时间会感觉缓慢）
* 忽略用户减动画偏好
* 在大容器或全视口容器上使用 `layout`
* 省略 `AnimatePresence` 的 `mode`（默认 `"sync"` 会导致视觉重叠）
* 纯粹为装饰目的使用动效

---

### 理念 (Philosophy)

动效即交互设计 (Motion is interaction design)。

---

### 最终规则 (Final Rule)

> 如果动效不能改善用户体验 → 移除它。

---

## 示例 (Examples)

### 按钮交互 (Button Interaction)

```tsx
import { motion } from "motion/react"

export function Button() {
  return (
    <motion.button
      whileHover={{ scale: 1.02 }}
      whileTap={{ scale: 0.97 }}
      transition={{ duration: 0.15, ease: [0.4, 0, 0.2, 1] }}
    >
      Click me
    </motion.button>
  )
}
```

---

### 减动画示例 (Reduced Motion Example)

```tsx
import { motion, useReducedMotion } from "motion/react"

export function FadeIn() {
  const reduce = useReducedMotion()

  return (
    <motion.div
      initial={{ opacity: 0, y: reduce ? 0 : 24 }}
      animate={{ opacity: 1, y: 0 }}
      transition={{ duration: reduce ? 0.1 : 0.35, ease: [0.22, 1, 0.36, 1] }}
    />
  )
}
```

---

### 列表错开 (Stagger List)

```tsx
import { motion } from "motion/react"

const container = {
  hidden: {},
  visible: {
    transition: { staggerChildren: 0.08 } // keep ≤ 0.1s to avoid sluggishness
  }
}

const item = {
  hidden:  { opacity: 0, y: 10 },
  visible: { opacity: 1, y: 0,  transition: { duration: 0.3, ease: [0.22, 1, 0.36, 1] } }
}

export function List() {
  return (
    <motion.ul variants={container} initial="hidden" animate="visible">
      {[1, 2, 3].map(i => (
        <motion.li key={i} variants={item}>Item {i}</motion.li>
      ))}
    </motion.ul>
  )
}
```

---

### 带 AnimatePresence 的模态框 (Modal with AnimatePresence)

```tsx
import { motion, AnimatePresence } from "motion/react"

export function Modal({ open }: { open: boolean }) {
  return (
    <AnimatePresence mode="wait">
      {open && (
        <motion.div
          initial={{ opacity: 0, scale: 0.95 }}
          animate={{ opacity: 1, scale: 1    }}
          exit={{    opacity: 0, scale: 0.95 }}
          transition={{ duration: 0.2, ease: [0.22, 1, 0.36, 1] }}
        />
      )}
    </AnimatePresence>
  )
}
```

---

### 滚动视差 (Scroll Parallax)

```tsx
import { useScroll, useTransform, motion } from "motion/react"

export function Parallax() {
  const { scrollYProgress } = useScroll()
  const y = useTransform(scrollYProgress, [0, 1], [0, -80])

  return <motion.div style={{ y }} />
}
```

---

### 骨架屏加载 (Skeleton Loading)

```tsx
import { motion } from "motion/react"

export function Skeleton() {
  return (
    <motion.div
      className="bg-gray-200 h-6 w-full rounded"
      animate={{ opacity: [0.5, 1, 0.5] }}
      transition={{
        duration: 1.5,       // comfortable pulse — was missing, caused fast flash
        repeat: Infinity,
        ease: "easeInOut"
      }}
    />
  )
}
```

---

### 共享布局（交叉淡入淡出）(Shared Layout / Crossfade)

```tsx
import { motion } from "motion/react"

// layoutId must be unique per mounted instance.
// If multiple instances can exist simultaneously, append a unique id:
// layoutId={`shared-${item.id}`}
export function Shared() {
  return <motion.div layoutId="shared" />
}
```
