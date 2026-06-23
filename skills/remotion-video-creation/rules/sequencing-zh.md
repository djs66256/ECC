---
name: sequencing
description: Remotion 排序模式——延迟、裁剪、限制项目时长
metadata:
  tags: sequence（序列）, series（系列）, timing（时序）, delay（延迟）, trim（裁剪）
translated_from: sequencing.md
translated_at: "2026-06-22"
---

使用 `<Sequence>` 延迟元素在时间轴上的出现时机。

```tsx
import { Sequence } from "remotion";

const {fps} = useVideoConfig();

<Sequence from={1 * fps} durationInFrames={2 * fps} premountFor={1 * fps}>
  <Title />
</Sequence>
<Sequence from={2 * fps} durationInFrames={2 * fps} premountFor={1 * fps}>
  <Subtitle />
</Sequence>
```

默认情况下，这会将组件包裹在一个绝对定位的填充元素中。
如果不需要包裹元素，请使用 `layout` 属性：

```tsx
<Sequence layout="none">
  <Title />
</Sequence>
```

## 预挂载 (Premounting)

这会在组件实际播放之前将其加载到时间轴中。
始终预挂载任何 `<Sequence>`！

```tsx
<Sequence premountFor={1 * fps}>
  <Title />
</Sequence>
```

## 序列 (Series)

当元素需要无重叠地依次播放时，使用 `<Series>`。

```tsx
import {Series} from 'remotion';

<Series>
  <Series.Sequence durationInFrames={45}>
    <Intro />
  </Series.Sequence>
  <Series.Sequence durationInFrames={60}>
    <MainContent />
  </Series.Sequence>
  <Series.Sequence durationInFrames={30}>
    <Outro />
  </Series.Sequence>
</Series>;
```

与 `<Sequence>` 类似，使用 `<Series.Sequence>` 时，项目默认也会被包裹在绝对定位的填充元素中，除非将 `layout` 属性设置为 `none`。

### 重叠序列 (Series with overlaps)

使用负偏移量实现重叠序列：

```tsx
<Series>
  <Series.Sequence durationInFrames={60}>
    <SceneA />
  </Series.Sequence>
  <Series.Sequence offset={-15} durationInFrames={60}>
    {/* 在 SceneA 结束前 15 帧开始 */}
    <SceneB />
  </Series.Sequence>
</Series>
```

## 序列内部的帧引用 (Frame References Inside Sequences)

在序列内部，`useCurrentFrame()` 返回本地帧（从 0 开始）：

```tsx
<Sequence from={60} durationInFrames={30}>
  <MyComponent />
  {/* 在 MyComponent 内部，useCurrentFrame() 返回 0-29，而非 60-89 */}
</Sequence>
```

## 嵌套序列 (Nested Sequences)

序列可以嵌套以实现复杂的时间控制：

```tsx
<Sequence from={0} durationInFrames={120}>
  <Background />
  <Sequence from={15} durationInFrames={90} layout="none">
    <Title />
  </Sequence>
  <Sequence from={45} durationInFrames={60} layout="none">
    <Subtitle />
  </Sequence>
</Sequence>
```
