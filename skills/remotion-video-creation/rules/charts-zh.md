---
name: charts
description: Remotion 的图表与数据可视化模式。适用于创建条形图、饼图、直方图、进度条或任何数据驱动的动画。
metadata:
  tags: charts, data, visualization, bar-chart, pie-chart, graphs
translated_from: "skills/remotion-video-creation/rules/charts.md"
translated_at: "2026-06-22"
---

# Remotion 中的图表 (Charts)

你可以使用常规的 React 代码在 Remotion 中创建条形图 - 同时支持 HTML、SVG 以及 D3.js。

## 禁用非 `useCurrentFrame()` 驱动的动画

禁用所有第三方库的动画。它们会在渲染过程中导致闪烁。请改用 `useCurrentFrame()` 驱动所有动画。

## 条形图动画 (Bar Chart Animations)

参考[条形图示例](assets/charts/bar-chart.tsx)了解基本实现。

### 交错条形 (Staggered Bars)

你可以像这样为条形的高度添加动画，并使其交错出现：

```tsx
const STAGGER_DELAY = 5;
const frame = useCurrentFrame();
const {fps} = useVideoConfig();

const bars = data.map((item, i) => {
  const delay = i * STAGGER_DELAY;
  const height = spring({
    frame,
    fps,
    delay,
    config: {damping: 200},
  });
  return <div style={{height: height * item.value}} />;
});
```

## 饼图动画 (Pie Chart Animation)

使用 stroke-dashoffset 从 12 点钟方向开始为扇区添加动画。

```tsx
const frame = useCurrentFrame();
const {fps} = useVideoConfig();

const progress = interpolate(frame, [0, 100], [0, 1]);

const circumference = 2 * Math.PI * radius;
const segmentLength = (value / total) * circumference;
const offset = interpolate(progress, [0, 1], [segmentLength, 0]);

<circle r={radius} cx={center} cy={center} fill="none" stroke={color} strokeWidth={strokeWidth} strokeDasharray={`${segmentLength} ${circumference}`} strokeDashoffset={offset} transform={`rotate(-90 ${center} ${center})`} />;
```
