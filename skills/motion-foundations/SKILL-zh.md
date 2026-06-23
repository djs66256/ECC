---
name: motion-foundations
description: 用于 React / Next.js 的 motion/react 动画令牌（tokens）、弹簧预设（spring presets）、性能规则、设备适配、无障碍（accessibility）强制规范和 SSR（服务端渲染）安全。基础层——所有其他 motion 技能都依赖于此。
translated_from: "community"
translated_at: "2026-06-22"
version: 1.0
tags: [motion, animation, performance, accessibility]
category: frontend
author: jeff
---

# Motion 基础（Motion Foundations）

motion 系统的基础层。定义了所有下游技能（`motion-patterns`、`motion-advanced`）继承的每个值、约束和规则。在任何动画工作开始前加载此技能。

## 何时激活（When to Activate）

- 从头开始创建任何动画组件时
- 设置令牌（tokens）、弹簧预设（spring presets）或缓动值（easing values）时
- 实现 `prefers-reduced-motion` 支持时
- 调试由动画初始状态引起的 hydration（水合）不匹配时
- 评估某个动画是否应该存在时

## 输出（Outputs）

此技能产出：

- 一个共享的 `motionTokens` 对象（duration、easing、distance、scale）
- 一个共享的 `springs` 预设映射表（5 种命名配置）
- 所有组件使用的 `shouldAnimate()` 门控函数
- 通过 `useReducedMotion` 实现的无障碍（accessibility）合规动画默认值
- SSR 安全的初始状态，零 hydration 警告

## 原则（Principles）

动画必须满足以下至少一项，否则必须移除：

- 引导注意力（Guide attention）
- 传达状态（Communicate state）
- 保持空间连续性（Preserve spatial continuity）

响应性永远优先于流畅性。一个造成输入延迟的 60 fps 动画比没有动画更糟糕。

## 规则（Rules）

以下规则不可协商。它们适用于系统中的每个组件。

1. **仅使用 `motion/react`。** 永远不要从 `framer-motion` 导入。永远不要在同一个组件树中混用两者。
2. **`initial` 必须与服务端渲染输出一致。** 如果服务端渲染了 `opacity: 1`，那么 `initial` 属性也必须是 `opacity: 1`。没有例外。
3. **减少动画（Reduced motion）覆盖一切。** 当 `useReducedMotion()` 返回 `true` 或 `prefersReduced` 为 `true` 时，所有变换（transforms）均被禁用。仅允许 ≤ 0.2s 的纯透明度（opacity）渐变作为回退方案。
4. **永远不要对布局属性（layout properties）做动画。** 禁止在 `animate` 中使用 `width`、`height`、`top`、`left`、`margin`、`padding`。只能使用 `transform` 和 `opacity`。
5. **所有令牌值（token values）都来自 `motionTokens`。** 禁止在组件文件中硬编码 durations 和 easings。
6. **所有弹簧配置（spring configs）都来自 `springs` 映射表。** 禁止使用内联的 `stiffness`/`damping` 值。
7. **每个从 `motion/react` 导入的文件都需要 `"use client"`**。
8. **永远不要在模块级别读取 `window` 或 `navigator`。** 始终使用 `typeof window !== "undefined"` 进行守卫。

## 决策指南（Decision Guidance）

### 选择时长（duration）

| 令牌（Token） | 使用场景 |
| --------- | -------------------------------------------- |
| `instant` | 工具提示显示/隐藏、焦点环、徽章更新 |
| `fast` | 按钮反馈、图标切换、标签切换 |
| `normal` | 弹窗打开、卡片展开、页面元素进入 |
| `slow` | 首屏大图入场、全页过渡 |
| `crawl` | 有意的叙事性动画；谨慎使用 |

### 选择弹簧（spring）

| 预设（Preset） | 使用场景 |
| --------- | ------------------------------------------ |
| `snappy` | 默认 UI——按钮、标签、导航项 |
| `gentle` | 卡片、弹窗、面板柔和着陆 |
| `bouncy` | 趣味时刻——空状态、新手引导 |
| `instant` | 工具提示、弹出框、下拉菜单 |
| `release` | 拖拽释放——自然的物理手感 |

### 何时完全禁用动画

当以下情况时禁用（使 `shouldAnimate()` 返回 `false`）：

- `prefersReduced` 为 `true`
- `isLowEnd` 为 `true` 且动画非必要
- 元素在屏幕外且永远不会进入视口（viewport）
- 动画纯装饰性，无 UX（用户体验）目的

## 核心概念（Core Concepts）

### 令牌系统（Token system）

```ts
// lib/motion-tokens.ts
export const motionTokens = {
  duration: {
    instant: 0.08,
    fast:    0.18,
    normal:  0.35,
    slow:    0.6,
    crawl:   1.0,
  },
  easing: {
    smooth: [0.22, 1, 0.36, 1],
    sharp:  [0.4, 0, 0.2, 1],
    bounce: [0.34, 1.56, 0.64, 1],
    linear: [0, 0, 1, 1],
  },
  distance: {
    xs: 4,
    sm: 8,
    md: 16,
    lg: 24,
    xl: 48,
  },
  scale: {
    subtle: 0.98,
    press:  0.95,
    pop:    1.04,
  },
}

export const springs = {
  snappy:  { type: "spring", stiffness: 300, damping: 30 },
  gentle:  { type: "spring", stiffness: 120, damping: 14 },
  bouncy:  { type: "spring", stiffness: 400, damping: 10 },
  instant: { type: "spring", stiffness: 600, damping: 35 },
  release: { type: "spring", stiffness: 200, damping: 20, restDelta: 0.001 },
}
```

### 运行时标志（Runtime flags）

```ts
// lib/motion-config.ts
export const motionConfig = {
  isLowEnd() {
    return (
      typeof navigator !== "undefined" &&
      navigator.hardwareConcurrency <= 4
    )
  },

  prefersReduced() {
    return (
      typeof window !== "undefined" &&
      window.matchMedia("(prefers-reduced-motion: reduce)").matches
    )
  },

  shouldAnimate({ essential = false } = {}) {
    if (this.prefersReduced()) return false
    if (!essential && this.isLowEnd()) return false
    return true
  },

  duration() {
    return this.isLowEnd() || this.prefersReduced()
      ? motionTokens.duration.instant
      : motionTokens.duration.normal
  },
}
```

### 无障碍（Accessibility）

**优先级顺序（从高到低）：**

1. `prefers-reduced-motion: reduce` — 禁用所有变换（transforms），限制透明度过渡（opacity transitions）至 ≤ 0.2s
2. 低端设备检测 — 缩短时长，移除非必要动画
3. 设计偏好 — 其他所有情况

动画必须优雅降级（degrade gracefully）。绝不允许以导致布局偏移（layout shift）或混淆方向感的方式突然消失。

```tsx
// hooks/use-reduced-motion.tsx
"use client"
import { useReducedMotion } from "motion/react"

export function useSafeMotion(fullY: number = 16) {
  const reduce = useReducedMotion()
  return {
    initial: { opacity: 0, y: reduce ? 0 : fullY },
    animate: { opacity: 1, y: 0 },
    exit:    { opacity: 0, y: reduce ? 0 : -fullY },
  }
}
```

```css
/* globals.css */
@media (prefers-reduced-motion: reduce) {
  .motion-safe-transition  { transition: opacity 0.15s; }
  .motion-reduce-transform { transform: none !important; }
}
```

```html
<!-- Tailwind -->
<div class="motion-safe:animate-fade motion-reduce:opacity-100"></div>
```

### SSR / hydration 安全（SSR / hydration safety）

**规则：`initial` 必须始终与服务端渲染的输出一致。**

```tsx
// 错误 — 服务端渲染 opacity:1 但 initial 为 0 → hydration 不匹配
<motion.div initial={{ opacity: 0 }} animate={{ opacity: 1 }} />

// 正确 — 使用 AnimatePresence 或推迟到客户端挂载
"use client"
const [mounted, setMounted] = useState(false)
useEffect(() => setMounted(true), [])

<motion.div
  initial={{ opacity: mounted ? 0 : 1 }}
  animate={{ opacity: 1 }}
/>
```

## 代码示例（Code Examples）

### 端到端：令牌（tokens）+ 弹簧（springs）+ 无障碍（accessibility）+ SSR 守卫（SSR guard）

```tsx
// components/fade-in-card.tsx
"use client"

import { useState, useEffect } from "react"
import { motion } from "motion/react"
import { motionTokens, springs } from "@/lib/motion-tokens"
import { useSafeMotion } from "@/hooks/use-reduced-motion"
import { motionConfig } from "@/lib/motion-config"

interface FadeInCardProps {
  children: React.ReactNode
  delay?: number
}

export function FadeInCard({ children, delay = 0 }: FadeInCardProps) {
  // SSR guard — initial must match server output (opacity: 1)
  const [mounted, setMounted] = useState(false)
  useEffect(() => setMounted(true), [])

  // Accessibility — disables transform when reduced motion is preferred
  const safeMotion = useSafeMotion(motionTokens.distance.md)

  // Device gate — skip animation on low-end hardware
  if (!motionConfig.shouldAnimate() || !mounted) {
    return <div>{children}</div>
  }

  return (
    <motion.div
      initial={safeMotion.initial}
      animate={safeMotion.animate}
      exit={safeMotion.exit}
      transition={{
        ...springs.gentle,
        delay,
      }}
      whileHover={{ scale: motionTokens.scale.pop }}
      whileTap={{ scale: motionTokens.scale.press }}
    >
      {children}
    </motion.div>
  )
}
```

## 约束 / 非目标（Constraints / Non-Goals）

此技能**不**涵盖：

- UI 组件模式（按钮、弹窗、交错动画） → 参见 `motion-patterns`
- 拖拽、手势、SVG、文本动画、自定义钩子 → 参见 `motion-advanced`
- 纯 CSS 动画或没有 `motion/react` 的 Tailwind `animate-*` 类
- 第三方动画库（GSAP、anime.js 等）
- 动效设计决策（何时动画、强调什么）——这是设计问题，而非代码约束

## 反模式（Anti-Patterns）

| 反模式（Anti-pattern） | 违反规则 | 修复方法 |
| --------------------------------------- | ------- | ------------------------------- |
| `import { motion } from "framer-motion"` | 规则 1 | 使用 `motion/react` |
| SSR 组件上的 `initial={{ opacity: 0 }}` | 规则 2 | 添加挂载守卫（mount guard） |
| 跳过 `useReducedMotion` 检查 | 规则 3 | 使用 `useSafeMotion` 钩子 |
| `animate={{ width: "100%" }}` | 规则 4 | 改用 `scaleX` 变换（transform） |
| 内联 `transition={{ duration: 0.4 }}` | 规则 5 | 使用 `motionTokens.duration.normal` |
| 内联 `{ stiffness: 300, damping: 30 }` | 规则 6 | 使用 `springs.snappy` |
| 缺少 `"use client"` 指令 | 规则 7 | 在文件顶部添加 |
| 在模块级别使用 `navigator.hardwareConcurrency` | 规则 8 | 用 `typeof navigator !== "undefined"` 包裹 |

## 相关技能（Related Skills）

- **`motion-patterns`** — 使用此处定义的令牌（tokens）和弹簧（springs）来构建按钮、弹窗、交错动画、页面过渡和滚动模式。不重新定义任何值。
- **`motion-advanced`** — 使用此处定义的令牌（tokens）和弹簧（springs）来实现拖拽、SVG、文本和手势模式。在此基础之上添加 `useAnimate` 序列和自定义钩子（hooks）。
