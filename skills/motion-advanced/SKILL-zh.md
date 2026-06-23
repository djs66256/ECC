---
name: motion-advanced
description: React / Next.js 的高级动效模式 — drag & drop（拖放）、手势、文本动画、SVG 路径绘制、自定义钩子（custom hooks）、命令式序列（imperative sequences，使用 useAnimate）、加载器及完整 API 决策树。需要先配置 motion-foundations。
translated_from: "community"
translated_at: "2026-06-22"
version: 1.0
tags: [motion, animation, advanced, gestures, svg]
category: frontend
author: jeff
---

# Motion Advanced

复杂、交互式和基于物理的动画模式。
需要先设置 `motion-foundations`。
当 `motion-patterns` 不足以满足需求时使用这些模式。

## When to Activate（何时激活）

- 构建 drag-to-dismiss（拖拽关闭）面板、swipe（滑动）手势或 reorderable lists（可重排列表）
- 按词、按字符或作为 live counter（实时计数器）制作文本动画
- 绘制 SVG 路径、morphing icons（变形图标）或制作环形进度动画
- 编写自定义动画钩子（`useScrollReveal`（滚动显示钩子）、磁性按钮、cursor follower（光标跟随器））
- 使用 `useAnimate`（动画钩子）以命令式方式编排多步骤动画序列
- 构建 spinners（加载动画）、shimmer skeletons（闪烁骨架屏）、pulse indicators（脉冲指示器）或按钮加载状态

## Outputs（输出）

本技能产生以下成果：

- Drag（拖拽）交互：可拖拽卡片、drag-to-dismiss 面板、`Reorder.Group`（重排组）列表
- Gesture（手势）钩子：滑动检测、长按、缩放手势大纲
- 文本动画组件：word reveal（单词揭示）、character typewriter（字符打字机）、number counter（数字计数器）
- SVG 动画：path draw-on（路径绘制）、icon morph（图标变形）、stroke progress ring（描边进度环）
- 自定义钩子：`useScrollReveal`、`useHoverScale`、`useNavigationDirection`、`useInViewOnce`
- 通过 `useAnimate` 实现的命令式序列，支持可中断的 `async/await`
- Loader（加载器）组件：spinner、shimmer、pulse dot（脉冲点）、progress bar（进度条）、按钮加载状态

## Principles（原则）

- 基于物理的运动（`useSpring`（弹簧动画钩子）、`springs.*`）在直接交互操作中总是比基于持续时间的动画更自然。
- `useMotionValue`（运动值钩子）+ `useTransform`（变换钩子）可在不触发重渲染的情况下计算派生值。
- `useAnimate` 序列是命令式的且可中断——在动画进行中调用 `animate()` 会自动取消前一个动画。
- 运动值（`useMotionValue`、`useSpring`）支持 SSR，不会导致 hydration（水合）错误。

## Rules（规则）

1. **拖拽交互必须在触屏设备上测试**，而不仅限于鼠标。`drag` 属性在两者上均可工作，但手感和阈值不同。
2. **无限循环动画必须在 `document.visibilityState === "hidden"` 时暂停。** 后台标签页不得消耗 GPU/CPU 资源。
3. **滑动阈值必须明确指定。** 切勿仅凭速度推断意图；应结合 `offset`（偏移量）+ `velocity`（速度）检查。
4. **`useAnimate` 的作用域引用必须挂载到已挂载的 DOM 元素上。** 在挂载前调用 `animate()` 会静默失败。
5. **运动值不得在渲染时重新创建。** 在组件体内使用 `useMotionValue(0)` 是正确的；在渲染过程中使用 `new MotionValue(0)` 则不正确。
6. **所有 token（令牌）值均从 `motion-foundations` 导入。** 不允许使用内联数字。
7. **自定义钩子必须处理清理工作。** 每个 `window.addEventListener` 都需要在对应的 `useEffect` 返回中匹配 `removeEventListener`。
8. **SVG 变形要求路径命令数量相等。** 命令结构不同的路径会直接跳变而非插值过渡。

## Decision Guidance（决策指南）

### 选择正确的高级 API

| 场景 | API |
| ------------------------------ | -------------------------------- |
| 释放时带物理效果的拖拽 | `drag` + `dragTransition: springs.release` |
| 有序的可拖拽重排列表 | `Reorder.Group` + `Reorder.Item` |
| 按拖拽偏移量关闭 | `drag="y"` + `onDragEnd` offset 检查 |
| 左/右滑动 | `drag="x"` + `onDragEnd` offset 检查 |
| 长按 | `useLongPress` 钩子 |
| 随时间平滑变化的值 | `useSpring` |
| 从另一个值派生出的值 | `useTransform` |
| 多步骤序列 | `useAnimate` 配合 `async/await` |
| 一次性命令式动画 | `motion` 的 `animate()` |
| 逐词进入的文本 | 在 `inline-block` spans 上使用 stagger（错开效果） |
| SVG 路径绘制 | `pathLength` 从 0 到 1 |
| SVG 变形 | `d` 属性 tween（补间动画）（命令数量相等） |
| 环形进度 | `strokeDashoffset` tween（补间动画） |

### 何时使用 `useSpring` vs spring transition（弹簧过渡）

| | `useSpring` | `transition: springs.*` |
| -------------- | ---------------------------------------- | ----------------------- |
| 用于 | cursor follower（光标跟随器）、指针跟踪值 | 离散状态变化 |
| 更新方式 | 连续，逐帧更新 | 由状态变化触发 |
| 中断方式 | 平滑——物理引擎从当前速度接管 | 从当前值重新开始 |

## Core Concepts（核心概念）

### useMotionValue + useTransform

无重渲染的响应式计算：

```tsx
const x = useMotionValue(0)
const opacity = useTransform(x, [-200, 0, 200], [0, 1, 0])
// opacity 逐帧更新，随 x 变化而变化——无需 setState，无需重新渲染
```

### useAnimate

返回 `[scope, animate]`。scope ref（作用域引用）必须附加到 DOM 元素上。
`animate()` 调用是可中断的——在动画进行中调用会自动取消前一次运行。

```tsx
const [scope, animate] = useAnimate()

async function play() {
  await animate(".step-1", { opacity: 1 }, { duration: 0.3 })
  await animate(".step-2", { x: 0 },       { duration: 0.4 })
        animate(".step-3", { scale: 1 },    { duration: 0.25 })  // 触发后不等待
}

return <div ref={scope}>...</div>
```

## Code Examples（代码示例）

### Draggable card（可拖拽卡片）

```tsx
"use client"
import { motion } from "motion/react"
import { springs, motionTokens } from "@/lib/motion-tokens"

<motion.div
  drag
  dragConstraints={{ left: -100, right: 100, top: -100, bottom: 100 }}
  dragElastic={0.1}
  whileDrag={{
    scale: motionTokens.scale.pop,
    boxShadow: "0 16px 40px rgba(0,0,0,0.2)",
  }}
  dragTransition={springs.release}
/>
```

### Drag-to-dismiss sheet（拖拽关闭面板）

```tsx
"use client"
import { motion, useMotionValue, useTransform } from "motion/react"

export function BottomSheet({ onClose }: { onClose: () => void }) {
  const y = useMotionValue(0)
  const opacity = useTransform(y, [0, 200], [1, 0])

  return (
    <motion.div
      drag="y"
      dragConstraints={{ top: 0 }}
      style={{ y, opacity }}
      onDragEnd={(_, info) => {
        // Rule 3: 结合 offset + velocity
        if (info.offset.y > 120 || info.velocity.y > 500) onClose()
      }}
    />
  )
}
```

### Reorderable list（可重排列表）

```tsx
"use client"
import { Reorder } from "motion/react"

export function SortableList() {
  const [items, setItems] = useState(initialItems)
  return (
    <Reorder.Group axis="y" values={items} onReorder={setItems}>
      {items.map((item) => (
        <Reorder.Item key={item.id} value={item}>
          {item.label}
        </Reorder.Item>
      ))}
    </Reorder.Group>
  )
}
```

### Swipe detection（滑动检测）

```tsx
"use client"
import { motion } from "motion/react"

const OFFSET_THRESHOLD  = 50
const VELOCITY_THRESHOLD = 300

<motion.div
  drag="x"
  dragConstraints={{ left: 0, right: 0 }}
  onDragEnd={(_, info) => {
    const swipedRight = info.offset.x > OFFSET_THRESHOLD  || info.velocity.x > VELOCITY_THRESHOLD
    const swipedLeft  = info.offset.x < -OFFSET_THRESHOLD || info.velocity.x < -VELOCITY_THRESHOLD
    if (swipedRight) onSwipeRight()
    if (swipedLeft)  onSwipeLeft()
  }}
/>
```

### Long press hook（长按钩子）

```tsx
import { useRef } from "react"

export function useLongPress(callback: () => void, ms = 600) {
  const timerRef = useRef<ReturnType<typeof setTimeout>>()
  return {
    onPointerDown:  () => { timerRef.current = setTimeout(callback, ms) },
    onPointerUp:    () => clearTimeout(timerRef.current),
    onPointerLeave: () => clearTimeout(timerRef.current),
  }
}
```

### Word-by-word reveal（逐词揭示）

```tsx
"use client"
import { motion } from "motion/react"
import { springs } from "@/lib/motion-tokens"

export function AnimatedText({ text }: { text: string }) {
  return (
    <motion.p
      variants={{ visible: { transition: { staggerChildren: 0.05 } } }}
      initial="hidden"
      animate="visible"
    >
      {text.split(" ").map((word, i) => (
        <motion.span
          key={i}
          className="inline-block mr-1"
          variants={{
            hidden:  { opacity: 0, y: 12 },
            visible: { opacity: 1, y: 0, transition: springs.gentle },
          }}
        >
          {word}
        </motion.span>
      ))}
    </motion.p>
  )
}
```

### Number counter（数字计数器）

```tsx
"use client"
import { useRef, useEffect } from "react"
import { animate } from "motion"
import { motionTokens } from "@/lib/motion-tokens"

export function Counter({ to }: { to: number }) {
  const nodeRef = useRef<HTMLSpanElement>(null)

  useEffect(() => {
    const controls = animate(0, to, {
      duration: motionTokens.duration.crawl,
      ease: motionTokens.easing.smooth,
      onUpdate: (v) => {
        if (nodeRef.current) nodeRef.current.textContent = Math.round(v).toString()
      },
    })
    return controls.stop   // Rule 7: 清理
  }, [to])

  return <span ref={nodeRef} />
}
```

### SVG path draw-on（SVG 路径绘制）

```tsx
"use client"
import { motion } from "motion/react"
import { motionTokens } from "@/lib/motion-tokens"

<motion.path
  d="M 0 100 Q 50 0 100 100"
  initial={{ pathLength: 0, opacity: 0 }}
  animate={{ pathLength: 1, opacity: 1 }}
  transition={{ duration: motionTokens.duration.slow, ease: motionTokens.easing.smooth }}
/>
```

### Stroke progress ring（描边进度环）

```tsx
"use client"
import { motion } from "motion/react"
import { motionTokens } from "@/lib/motion-tokens"

const CIRCUMFERENCE = 2 * Math.PI * 40   // r=40

export function ProgressRing({ progress }: { progress: number }) {
  return (
    <svg width="100" height="100" viewBox="0 0 100 100">
      <circle cx="50" cy="50" r="40" fill="none" stroke="#e5e7eb" strokeWidth="8" />
      <motion.circle
        cx="50" cy="50" r="40"
        fill="none" stroke="#6366f1" strokeWidth="8"
        strokeLinecap="round"
        strokeDasharray={CIRCUMFERENCE}
        animate={{ strokeDashoffset: CIRCUMFERENCE - (progress / 100) * CIRCUMFERENCE }}
        transition={{ duration: motionTokens.duration.normal, ease: motionTokens.easing.smooth }}
        style={{ rotate: -90, transformOrigin: "center" }}
      />
    </svg>
  )
}
```

### useScrollReveal hook（滚动显示钩子）

```tsx
"use client"
import { useRef } from "react"
import { useScroll, useTransform } from "motion/react"
import { motionTokens } from "@/lib/motion-tokens"

export function useScrollReveal() {
  const ref = useRef(null)
  const { scrollYProgress } = useScroll({ target: ref, offset: ["start end", "end start"] })
  const opacity = useTransform(scrollYProgress, [0, 0.3], [0, 1])
  const y       = useTransform(scrollYProgress, [0, 0.3], [motionTokens.distance.lg, 0])
  return { ref, style: { opacity, y } }
}

// 使用方式
const { ref, style } = useScrollReveal()
<motion.section ref={ref} style={style} />
```

### Cursor follower（光标跟随器）

```tsx
"use client"
import { useEffect } from "react"
import { motion, useMotionValue, useSpring } from "motion/react"
import { springs } from "@/lib/motion-tokens"

export function CursorFollower() {
  const x = useMotionValue(-100)
  const y = useMotionValue(-100)
  const sx = useSpring(x, springs.gentle)
  const sy = useSpring(y, springs.gentle)

  useEffect(() => {
    const move = (e: MouseEvent) => { x.set(e.clientX); y.set(e.clientY) }
    window.addEventListener("mousemove", move)
    return () => window.removeEventListener("mousemove", move)   // Rule 7
  }, [])

  return (
    <motion.div
      className="fixed top-0 left-0 w-6 h-6 rounded-full bg-indigo-500
                 pointer-events-none -translate-x-1/2 -translate-y-1/2 z-50"
      style={{ x: sx, y: sy }}
    />
  )
}
```

### Shimmer skeleton（闪烁骨架屏）

```tsx
"use client"
import { useEffect } from "react"
import { motion, useAnimation } from "motion/react"
import { motionTokens } from "@/lib/motion-tokens"

export function ShimmerSkeleton({ className = "" }: { className?: string }) {
  const controls = useAnimation()

  useEffect(() => {
    const play = () =>
      controls.start({
        x: ["-100%", "100%"],
        transition: {
          repeat: Infinity,
          duration: motionTokens.duration.crawl,
          ease: motionTokens.easing.linear,
        },
      })

    const handleVisibility = () => {
      if (document.visibilityState === "hidden") controls.stop()
      else void play()
    }

    void play()
    document.addEventListener("visibilitychange", handleVisibility)
    return () => {
      controls.stop()
      document.removeEventListener("visibilitychange", handleVisibility)
    }
  }, [controls])

  return (
    <div className={`relative overflow-hidden bg-gray-200 rounded ${className}`}>
      <motion.div
        className="absolute inset-0 bg-gradient-to-r from-transparent via-white/60 to-transparent"
        initial={{ x: "-100%" }}
        animate={controls}
      />
    </div>
  )
}
```

### Button loading state（按钮加载状态）

```tsx
"use client"
import { motion, AnimatePresence } from "motion/react"
import { motionTokens, springs } from "@/lib/motion-tokens"

export function LoadingButton({
  loading,
  label,
  onClick,
}: {
  loading: boolean
  label: string
  onClick: () => void
}) {
  return (
    <motion.button
      onClick={onClick}
      animate={{ opacity: loading ? 0.7 : 1 }}
      whileTap={loading ? {} : { scale: motionTokens.scale.press }}
      transition={springs.snappy}
      disabled={loading}
    >
      <AnimatePresence mode="wait">
        {loading ? (
          <motion.span
            key="loading"
            initial={{ opacity: 0 }} animate={{ opacity: 1 }} exit={{ opacity: 0 }}
            transition={{ duration: motionTokens.duration.fast }}
          >
            …
          </motion.span>
        ) : (
          <motion.span
            key="label"
            initial={{ opacity: 0 }} animate={{ opacity: 1 }} exit={{ opacity: 0 }}
            transition={{ duration: motionTokens.duration.fast }}
          >
            {label}
          </motion.span>
        )}
      </AnimatePresence>
    </motion.button>
  )
}
```

### Infinite animation with visibility pause（带可见性暂停的无限动画）

```tsx
"use client"
import { useEffect } from "react"
import { motion, useAnimation } from "motion/react"
import { motionTokens } from "@/lib/motion-tokens"

export function PulseDot() {
  const controls = useAnimation()

  useEffect(() => {
    const pulse = () =>
      controls.start({
        scale: [1, 1.4, 1],
        opacity: [1, 0.6, 1],
        transition: { repeat: Infinity, duration: motionTokens.duration.crawl },
      })

    // Rule 2: 标签页隐藏时暂停
    const handleVisibility = () => {
      if (document.visibilityState === "hidden") controls.stop()
      else void pulse()
    }

    void pulse()
    document.addEventListener("visibilitychange", handleVisibility)
    // Rule 7: 卸载时停止控制并移除监听器
    return () => {
      controls.stop()
      document.removeEventListener("visibilitychange", handleVisibility)
    }
  }, [controls])

  return <motion.span className="w-2 h-2 rounded-full bg-green-400" animate={controls} />
}
```

## End-to-End Example（端到端示例）

Drag-to-dismiss 面板，包含闪烁内容、加载状态和减少动效支持
——结合使用了 `useMotionValue`、`useTransform`、`useSafeMotion`（安全运动钩子）、
`AnimatePresence` 及来自 `motion-foundations` 的令牌：

```tsx
"use client"
import { useState } from "react"
import { motion, AnimatePresence, useMotionValue, useTransform } from "motion/react"
import { springs, motionTokens } from "@/lib/motion-tokens"
import { useSafeMotion } from "@/hooks/use-reduced-motion"
import { ShimmerSkeleton } from "./shimmer-skeleton"

export function DismissibleSheet({
  isOpen,
  onClose,
  loading,
  children,
}: {
  isOpen: boolean
  onClose: () => void
  loading: boolean
  children: React.ReactNode
}) {
  const safe = useSafeMotion(motionTokens.distance.xl)
  const y = useMotionValue(0)
  const opacity = useTransform(y, [0, 200], [1, 0])

  return (
    <AnimatePresence>
      {isOpen && (
        <>
          {/* 背景遮罩 */}
          <motion.div
            key="backdrop"
            className="fixed inset-0 bg-black/40"
            initial={{ opacity: 0 }}
            animate={{ opacity: 1 }}
            exit={{ opacity: 0 }}
            onClick={onClose}
          />

          {/* 面板 — drag-to-dismiss */}
          <motion.div
            key="sheet"
            className="fixed bottom-0 inset-x-0 rounded-t-2xl bg-white p-6"
            drag="y"
            dragConstraints={{ top: 0 }}
            style={{ y, opacity }}
            onDragEnd={(_, info) => {
              if (info.offset.y > 120 || info.velocity.y > 500) onClose()
            }}
            initial={safe.initial}
            animate={safe.animate}
            exit={safe.exit}
            transition={springs.gentle}
          >
            {loading ? (
              <div className="space-y-3">
                <ShimmerSkeleton className="h-4 w-3/4" />
                <ShimmerSkeleton className="h-4 w-1/2" />
                <ShimmerSkeleton className="h-20 w-full" />
              </div>
            ) : children}
          </motion.div>
        </>
      )}
    </AnimatePresence>
  )
}
```

## Constraints / Non-Goals（约束/非目标）

本技能**不**涵盖以下内容：

- Token 和 spring 定义 → 参见 `motion-foundations`
- 标准 UI 模式（按钮、弹窗、错开效果、页面过渡） → 参见 `motion-patterns`
- 纯 CSS 动画或未使用 `motion/react` 的 Tailwind `animate-*`
- Canvas 或 WebGL 动画（Three.js、Pixi 等）
- 使用外部状态管理器的完整拖放系统（dnd-kit、react-beautiful-dnd）
- 游戏循环或逐帧动画

## Anti-Patterns（反模式）

| 反模式 | 违反的规则 | 修复方案 |
| ---------------------------------------------- | ------- | ------------------------------------------------ |
| `drag` 仅在桌面端测试 | Rule 1 | 在触屏模拟器和真实设备上测试 |
| `animate={{ repeat: Infinity }}` 未暂停 | Rule 2 | 添加 `visibilitychange` 监听器 |
| `onDragEnd` 仅检查 offset，未检查 velocity | Rule 3 | 同时检查 `info.offset` 和 `info.velocity` |
| 在 `useEffect` 之前调用 `animate(scope, ...)` | Rule 4 | 仅在挂载后调用 `animate()` |
| 在渲染中使用 `const x = new MotionValue(0)` | Rule 5 | 使用 `const x = useMotionValue(0)` |
| 内联 `transition={{ duration: 1.2 }}` | Rule 6 | 使用 `motionTokens.duration.crawl` |
| `useEffect` 未清理 | Rule 7 | 返回 `removeEventListener` / `controls.stop` |
| 在命令数量不同的路径之间进行 SVG 变形 | Rule 8 | 在进行动画之前规范化路径命令 |

## Related Skills（相关技能）

- **`motion-foundations`** — 定义了本技能导入的所有 tokens、springs、`useSafeMotion` 和 SSR 守卫。在使用本技能之前必须先配置。
- **`motion-patterns`** — 处理标准 UI 模式（按钮、弹窗、错开效果、页面过渡、滚动揭示）。在需要使用此处高级模式之前，优先使用它。
