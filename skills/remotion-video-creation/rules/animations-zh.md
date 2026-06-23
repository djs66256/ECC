---
name: animations
description: Remotion 基础动画技能
metadata:
  tags: animations, transitions, frames, useCurrentFrame
translated_from: "skills/remotion-video-creation/rules/animations.md"
translated_at: "2026-06-22"
---

所有动画都**必须**由 `useCurrentFrame()` 钩子 (hook) 驱动。
以秒为单位编写动画，然后乘以 `useVideoConfig()` 中的 `fps` 值。

```tsx
import { useCurrentFrame } from "remotion";

export const FadeIn = () => {
  const frame = useCurrentFrame();
  const { fps } = useVideoConfig();

  const opacity = interpolate(frame, [0, 2 * fps], [0, 1], {
    extrapolateRight: 'clamp',
  });

  return (
    <div style={{ opacity }}>Hello World!</div>
  );
};
```

禁止使用 CSS 过渡和动画 (transitions or animations) - 它们无法正确渲染。
禁止使用 Tailwind 动画类名 (animation class names) - 它们无法正确渲染。
