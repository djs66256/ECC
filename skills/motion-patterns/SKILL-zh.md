---
name: motion-patterns
description: 适用于 React / Next.js 的生产级动画模式（motion patterns）— 按钮、模态框（modal）、Toast 通知、交错入场（stagger）、页面过渡（page transitions）、退出动画（exit animations）、滚动（scroll）和布局（layout）— 基于 motion-foundations 的 token（令牌）和 spring（弹簧动效）构建。
translated_from: "community"
translated_at: "2026-06-22"
version: 1.0
tags: [motion, animation, ui-patterns]
category: frontend
author: jeff
---

# Motion 动画模式

面向最常见 UI 动画需求的可复制粘贴模式。
这里每个模式都基于 `motion-foundations` 的 token 和 spring 构建。
不要在此定义新的时长或缓动值——请从 motion-foundations 导入它们。

## 何时激活

- 对按钮、卡片、模态框或 Toast 通知进行动画处理
- 使用交错入场构建列表进入效果
- 在 Next.js App Router 中设置页面过渡
- 为条件渲染内容添加入场或退场动画
- 实现滚动揭示（scroll-reveal）、滚动关联进度（scroll-linked progress）或粘性区块效果
- 构建展开卡片、手风琴（accordion）或共享元素过渡效果

## 产出

本技能产出：

- 符合无障碍标准、SSR（服务器端渲染）安全的通用 UI 组件动画
- 使用 `AnimatePresence` 包裹的条件渲染组件，具备正确的退场行为
- 适用于 Next.js App Router 的页面过渡包装组件
- 使用 `useScroll` + `useTransform` 的滚动揭示和滚动关联模式
- 用于展开和交叉淡变的布局动画模式（`layout`、`layoutId`）

## 原则

- 每个模式都从 `motion-foundations` 导入。不出现原始数值。
- 每个条件渲染都用 `AnimatePresence` 包裹，并带有 `key`。
- 退场动画始终与入场动画一同定义——绝不事后补加。
- `layout` 仅用于小型、孤立的位移。大型子树使用显式变换。

## 规则

1. **始终用 `AnimatePresence` 包裹条件渲染，并为其直接子节点添加 `key`。** 没有 key，退场动画永远不会触发。
2. **定义 `initial` + `animate` 时，始终同时定义 `exit`。** 没有退场的动画是不完整的。
3. **页面过渡使用 `mode="wait"`。** 入场必须在退场完成后才能开始。
4. **子树超过约 5 个子节点或 DOM 嵌套较深时，不要使用 `layout`。** 改用显式的 `x`/`y` 变换。
5. **交错间隔必须保持在 `0.05s` 到 `0.10s` 之间。** 低于此值感觉机械；高于此值感觉拖沓。
6. **模态框必须始终包含：** 焦点陷阱（focus trap）、Escape 键关闭、滚动锁定（scroll lock）、`role="dialog"`、`aria-modal="true"`。
7. **滚动揭示使用 `viewport={{ once: true }}`。** 滚动离开后重复显示会分散注意力，而非传达信息。
8. **所有 token 值均从 `motion-foundations` 导入。** 不使用内联数值。

## 决策指南

### 选择正确的模式

| 场景 | 模式 |
| ---------------------------------------- | ---------------------- |
| 元素显示/隐藏 | `AnimatePresence`      |
| 列表项按序加载 | 交错变体（Stagger variants）       |
| 在路由间导航 | 页面过渡包装器（Page transition wrapper）|
| 元素在原位改变大小 | `layout` 属性          |
| 同一元素在页面不同上下文间移动 | `layoutId`             |
| 元素滚动到视口时进入 | `whileInView`          |
| 与滚动位置绑定的值 | `useScroll` + `useTransform` |

### 何时使用 `mode="wait"` 与 `mode="sync"`

| 模式 | 使用场景 |
| ------- | --------------------------------------- |
| `wait` | 页面过渡、内容切换（一次一个） |
| `sync` | 堆叠通知、列表项（允许重叠） |
| `popLayout` | 从重排列表中移除的项目 |

## 核心概念

### AnimatePresence 约定

以下三个条件必须始终满足：

1. `AnimatePresence` 包裹条件渲染
2. 直接子节点有 `key`
3. 子节点有 `exit` 属性

缺少任意一个，退场动画将静默失败。

### layout 与 layoutId 的区别

- `layout` — 动画处理元素自身在原位的尺寸/位置变化
- `layoutId` — 关联两个独立元素，在渲染之间进行交叉淡变

在展开容器内的文本上使用 `layout="position"`，防止文本重排产生动画。

## 代码示例

### 按钮反馈

```tsx
"use client"
import { motion } from "motion/react"
import { springs, motionTokens } from "@/lib/motion-tokens"

<motion.button
  whileHover={{ scale: motionTokens.scale.pop }}
  whileTap={{ scale: motionTokens.scale.press }}
  transition={springs.snappy}
/>
```

### 交错列表

```tsx
"use client"
import { motion } from "motion/react"
import { motionTokens, springs } from "@/lib/motion-tokens"

const container = {
  hidden: {},
  visible: {
    transition: {
      staggerChildren: 0.08,   // within the 0.05–0.10 rule
      delayChildren: 0.1,
    },
  },
}

const item = {
  hidden:  { opacity: 0, y: motionTokens.distance.md },
  visible: { opacity: 1, y: 0, transition: springs.gentle },
}

<motion.ul variants={container} initial="hidden" animate="visible">
  {items.map((i) => (
    <motion.li key={i.id} variants={item} />
  ))}
</motion.ul>
```

### 模态框

```tsx
"use client"
import { motion, AnimatePresence } from "motion/react"
import { motionTokens, springs } from "@/lib/motion-tokens"

// Wrap at the call site:
// <AnimatePresence>{isOpen && <Modal key="modal" />}</AnimatePresence>

export function Modal({ onClose }: { onClose: () => void }) {
  return (
    <>
      {/* Overlay */}
      <motion.div
        className="fixed inset-0 bg-black/50"
        initial={{ opacity: 0 }}
        animate={{ opacity: 1 }}
        exit={{ opacity: 0 }}
        onClick={onClose}
      />

      {/* Panel — accessibility requirements: focus trap, Escape close,
          scroll lock, role="dialog", aria-modal="true" */}
      <motion.div
        role="dialog"
        aria-modal="true"
        className="fixed inset-x-4 top-1/2 -translate-y-1/2 rounded-xl bg-white p-6"
        initial={{
          opacity: 0,
          scale: motionTokens.scale.press,
          y: motionTokens.distance.sm,
        }}
        animate={{ opacity: 1, scale: 1, y: 0 }}
        exit={{
          opacity: 0,
          scale: motionTokens.scale.press,
          y: motionTokens.distance.sm,
        }}
        transition={springs.gentle}
      />
    </>
  )
}
```

### Toast 堆叠

```tsx
"use client"
import { motion, AnimatePresence } from "motion/react"
import { motionTokens, springs } from "@/lib/motion-tokens"

<AnimatePresence mode="sync">
  {toasts.map((t) => (
    <motion.div
      key={t.id}
      layout
      initial={{
        opacity: 0,
        x: motionTokens.distance.xl,
        scale: motionTokens.scale.subtle,
      }}
      animate={{ opacity: 1, x: 0, scale: 1 }}
      exit={{
        opacity: 0,
        x: motionTokens.distance.xl,
        scale: motionTokens.scale.subtle,
      }}
      transition={springs.snappy}
    />
  ))}
</AnimatePresence>
```

### 页面过渡（Next.js App Router）

```tsx
// components/page-transition.tsx
"use client"
import { motion, AnimatePresence } from "motion/react"
import { usePathname } from "next/navigation"
import { motionTokens } from "@/lib/motion-tokens"

const variants = {
  initial: { opacity: 0, y: motionTokens.distance.sm },
  enter:   { opacity: 1, y: 0 },
  exit:    { opacity: 0, y: -motionTokens.distance.sm },
}

export function PageTransition({ children }: { children: React.ReactNode }) {
  const pathname = usePathname()
  return (
    <AnimatePresence mode="wait">
      <motion.div
        key={pathname}
        variants={variants}
        initial="initial"
        animate="enter"
        exit="exit"
        transition={{
          duration: motionTokens.duration.normal,
          ease: motionTokens.easing.smooth,
        }}
      >
        {children}
      </motion.div>
    </AnimatePresence>
  )
}
```

### 滚动揭示

```tsx
"use client"
import { motion } from "motion/react"
import { motionTokens, springs } from "@/lib/motion-tokens"

<motion.div
  initial={{ opacity: 0, y: motionTokens.distance.lg }}
  whileInView={{ opacity: 1, y: 0 }}
  viewport={{ once: true, margin: "-80px" }}   // once: true — rule 7
  transition={{ duration: motionTokens.duration.slow, ease: motionTokens.easing.smooth }}
/>
```

### 滚动进度条

```tsx
"use client"
import { motion, useScroll } from "motion/react"

export function ScrollProgress() {
  const { scrollYProgress } = useScroll()
  return (
    <motion.div
      className="fixed top-0 left-0 h-1 bg-indigo-500 origin-left w-full"
      style={{ scaleX: scrollYProgress }}
    />
  )
}
```

### 展开卡片

```tsx
"use client"
import { useState } from "react"
import { motion, AnimatePresence } from "motion/react"
import { springs, motionTokens } from "@/lib/motion-tokens"

export function ExpandingCard({ title, body }: { title: string; body: string }) {
  const [expanded, setExpanded] = useState(false)

  return (
    <motion.div layout onClick={() => setExpanded(!expanded)} className="cursor-pointer">
      {/* layout="position" prevents text reflow from animating */}
      <motion.h2 layout="position" className="font-semibold">
        {title}
      </motion.h2>

      <AnimatePresence>
        {expanded && (
          <motion.p
            key="body"
            initial={{ opacity: 0 }}
            animate={{ opacity: 1 }}
            exit={{ opacity: 0 }}
            transition={{ duration: motionTokens.duration.fast }}
          >
            {body}
          </motion.p>
        )}
      </AnimatePresence>
    </motion.div>
  )
}
```

### 共享元素交叉淡变

```tsx
// Source context
<motion.img layoutId="hero-image" src={src} className="w-16 h-16 rounded" />

// Destination context (same layoutId — motion handles the transition)
<motion.img layoutId="hero-image" src={src} className="w-full rounded-xl" />
```

### 手风琴

```tsx
<motion.div
  initial={false}
  animate={{ opacity: open ? 1 : 0, scaleY: open ? 1 : 0 }}
  style={{ transformOrigin: "top", overflow: "hidden" }}
  transition={{
    duration: motionTokens.duration.normal,
    ease: motionTokens.easing.smooth,
  }}
> {children}
</motion.div>
```

## 端到端示例

一个在挂载时交步入场的列表，处理条件存在性，并尊重 reduced-motion（减少动效）偏好——结合了 token、spring、AnimatePresence 以及 `motion-foundations` 中的无障碍钩子：

```tsx
"use client"
import { useState } from "react"
import { motion, AnimatePresence } from "motion/react"
import { motionTokens, springs } from "@/lib/motion-tokens"
import { useSafeMotion } from "@/hooks/use-reduced-motion"

const containerVariants = {
  hidden: {},
  visible: {
    transition: { staggerChildren: 0.08, delayChildren: 0.1 },
  },
}

function ListItem({ label, onRemove }: { label: string; onRemove: () => void }) {
  const safe = useSafeMotion(motionTokens.distance.sm)
  return (
    <motion.li
      variants={{
        hidden:  safe.initial,
        visible: safe.animate,
      }}
      exit={safe.exit}
      transition={springs.gentle}
      className="flex items-center justify-between p-3 rounded-lg bg-white shadow-sm"
    >
      <span>{label}</span>
      <button onClick={onRemove}>Remove</button>
    </motion.li>
  )
}

export function AnimatedList({ items, onRemove }: {
  items: { id: string; label: string }[]
  onRemove: (id: string) => void
}) {
  return (
    <motion.ul
      variants={containerVariants}
      initial="hidden"
      animate="visible"
      className="space-y-2"
    >
      <AnimatePresence mode="popLayout">
        {items.map((item) => (
          <ListItem
            key={item.id}
            label={item.label}
            onRemove={() => onRemove(item.id)}
          />
        ))}
      </AnimatePresence>
    </motion.ul>
  )
}
```

## 约束 / 非目标

本技能**不**涵盖：

- Token 和 spring 定义 → 参见 `motion-foundations`
- 拖拽交互、滑动手势、可排序列表 → 参见 `motion-advanced`
- 文字动画（单词/字符揭示、计数器） → 参见 `motion-advanced`
- SVG 路径绘制或变形 → 参见 `motion-advanced`
- 自定义动画钩子 → 参见 `motion-advanced`
- 不使用 `motion/react` 的纯 CSS 过渡

## 反模式

| 反模式 | 违反的规则 | 修复方法 |
| -------------------------------------------- | ------- | ------------------------------------------ |
| `AnimatePresence` 子节点缺少 `key` | 规则 1 | 为直接子节点添加稳定的 `key` |
| 定义了 `initial` + `animate` 却没有 `exit` | 规则 2 | 始终三者同时定义 |
| 页面过渡未使用 `mode="wait"` | 规则 3 | 在 `AnimatePresence` 中添加 `mode="wait"` |
| 在 50 项的列表上使用 `layout` | 规则 4 | 使用 `mode="popLayout"` 或显式变换 |
| 10 项列表上使用 `staggerChildren: 0.2` | 规则 5 | 限制在 `0.08–0.10` |
| 模态框缺少焦点陷阱 | 规则 6 | 添加 `focus-trap-react` 或 Radix Dialog |
| `whileInView` 未配合 `viewport={{ once: true }}` | 规则 7 | 重复进入会分散注意力而非传达信息 |
| 内联 `transition={{ duration: 0.3 }}` | 规则 8 | 使用 `motionTokens.duration.normal` |

## 相关技能

- **`motion-foundations`** — 定义了所有 token、spring、`useSafeMotion` 钩子和 SSR 守卫，本技能中的每个模式都从中导入。需要优先设置。
- **`motion-advanced`** — 通过拖拽、手势、SVG、文字、自定义钩子和命令式序列扩展这些模式。不重新定义本技能中的任何模式。
