---
name: trimming
description: Remotion 的裁剪模式 - 裁剪动画的开头或结尾部分
metadata:
  tags: 序列(sequence), 修剪(trim), 裁剪(clip), 剪切(cut), 偏移(offset)
translated_from: trimming
translated_at: "2026-06-22"
---

使用 `<Sequence>` 并传入负值的 `from` 属性来裁剪动画的开头部分。

## 裁剪开头

负值的 `from` 属性将时间向后推移，使动画从中间位置开始播放：

```tsx
import { Sequence, useVideoConfig } from "remotion";

const fps = useVideoConfig();

<Sequence from={-0.5 * fps}>
  <MyAnimation />
</Sequence>
```

动画从其进度的第 15 帧开始显示 - 前 15 帧被裁剪掉了。
在 `<MyAnimation>` 内部，`useCurrentFrame()` 从 15 开始而非 0。

## 裁剪结尾

使用 `durationInFrames` 在指定时长后卸载内容：

```tsx

<Sequence durationInFrames={1.5 * fps}>
  <MyAnimation />
</Sequence>
```

动画播放 45 帧后，组件卸载。

## 裁剪并延迟

嵌套序列可以同时裁剪开头和延迟出现时间：

```tsx
<Sequence from={30}>
  <Sequence from={-15}>
    <MyAnimation />
  </Sequence>
</Sequence>
```

内部序列从开头裁剪了 15 帧，外部序列将结果延迟了 30 帧。
