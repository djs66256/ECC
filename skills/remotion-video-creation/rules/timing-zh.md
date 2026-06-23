---
name: timing
description: Remotion 中的插值曲线 - 线性、缓动、弹簧动画
metadata:
  tags: 弹簧动画(spring), 弹跳(bounce), 缓动(easing), 插值(interpolation)
translated_from: timing.md
translated_at: "2026-06-22"
---

使用 `interpolate` 函数即可实现简单的线性插值。

```ts title="Going from 0 to 1 over 100 frames"
import {interpolate} from 'remotion';

const opacity = interpolate(frame, [0, 100], [0, 1]);
```

默认情况下，值不会被钳制，因此可以超出 [0, 1] 的范围。以下是钳制的方法：

```ts title="Going from 0 to 1 over 100 frames with extrapolation"
const opacity = interpolate(frame, [0, 100], [0, 1], {
  extrapolateRight: 'clamp',
  extrapolateLeft: 'clamp',
});
```

## 弹簧动画 (Spring animations)

弹簧动画具有更自然的运动效果。它们随时间从 0 到 1 变化。

```ts title="Spring animation from 0 to 1 over 100 frames"
import {spring, useCurrentFrame, useVideoConfig} from 'remotion';

const frame = useCurrentFrame();
const {fps} = useVideoConfig();

const scale = spring({
  frame,
  fps,
});
```

### 物理属性 (Physical properties)

默认配置为：`mass: 1, damping: 10, stiffness: 100`。这会导致动画在稳定之前产生一点弹跳。

配置可以像这样覆盖：

```ts
const scale = spring({
  frame,
  fps,
  config: {damping: 200},
});
```

无弹跳的自然运动推荐配置为：`{ damping: 200 }`。

以下是一些常见配置：

```tsx
const smooth = {damping: 200}; // Smooth, no bounce (subtle reveals)
const snappy = {damping: 20, stiffness: 200}; // Snappy, minimal bounce (UI elements)
const bouncy = {damping: 8}; // Bouncy entrance (playful animations)
const heavy = {damping: 15, stiffness: 80, mass: 2}; // Heavy, slow, small bounce
```

### 延迟 (Delay)

默认情况下动画立即开始。使用 `delay` 参数可以将动画延迟若干帧。

```tsx
const entrance = spring({
  frame: frame - ENTRANCE_DELAY,
  fps,
  delay: 20,
});
```

### 时长 (Duration)

`spring()` 根据物理属性有一个自然的持续时间。若要将动画拉伸到特定时长，请使用 `durationInFrames` 参数。

```tsx
const spring = spring({
  frame,
  fps,
  durationInFrames: 40,
});
```

### 组合 spring() 与 interpolate()

将弹簧动画输出（0-1）映射到自定义范围：

```tsx
const springProgress = spring({
  frame,
  fps,
});

// Map to rotation
const rotation = interpolate(springProgress, [0, 1], [0, 360]);

<div style={{rotate: rotation + 'deg'}} />;
```

### 弹簧动画叠加 (Adding springs)

弹簧动画只返回数值，因此可以进行数学运算：

```tsx
const frame = useCurrentFrame();
const {fps, durationInFrames} = useVideoConfig();

const inAnimation = spring({
  frame,
  fps,
});
const outAnimation = spring({
  frame,
  fps,
  durationInFrames: 1 * fps,
  delay: durationInFrames - 1 * fps,
});

const scale = inAnimation - outAnimation;
```

## 缓动函数 (Easing)

可以将缓动函数添加到 `interpolate` 函数中：

```ts
import {interpolate, Easing} from 'remotion';

const value1 = interpolate(frame, [0, 100], [0, 1], {
  easing: Easing.inOut(Easing.quad),
  extrapolateLeft: 'clamp',
  extrapolateRight: 'clamp',
});
```

默认缓动函数为 `Easing.linear`。还有各种其他凸性：

- `Easing.in`：起步慢，加速
- `Easing.out`：起步快，减速
- `Easing.inOut`

以及曲线（从最线性到最弯曲排序）：

- `Easing.quad`
- `Easing.sin`
- `Easing.exp`
- `Easing.circle`

凸性和曲线需要组合使用以形成缓动函数：

```ts
const value1 = interpolate(frame, [0, 100], [0, 1], {
  easing: Easing.inOut(Easing.quad),
  extrapolateLeft: 'clamp',
  extrapolateRight: 'clamp',
});
```

三次贝塞尔曲线也同样支持：

```ts
const value1 = interpolate(frame, [0, 100], [0, 1], {
  easing: Easing.bezier(0.8, 0.22, 0.96, 0.65),
  extrapolateLeft: 'clamp',
  extrapolateRight: 'clamp',
});
```
