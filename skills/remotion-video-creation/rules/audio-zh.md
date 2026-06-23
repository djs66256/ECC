---
name: audio
description: 在 Remotion 中使用音频和声音 - 导入、裁剪、音量、速度、音调
metadata:
  tags: audio, media, trim, volume, speed, loop, pitch, mute, sound, sfx
translated_from: "skills/remotion-video-creation/rules/audio.md"
translated_at: "2026-06-22"
---

# 在 Remotion 中使用音频 (Using Audio in Remotion)

## 前提条件 (Prerequisites)

首先，需要安装 @remotion/media 包。
如果尚未安装，请使用以下命令：

```bash
npx remotion add @remotion/media # If project uses npm
bunx remotion add @remotion/media # If project uses bun
yarn remotion add @remotion/media # If project uses yarn
pnpm exec remotion add @remotion/media # If project uses pnpm
```

## 导入音频 (Importing Audio)

使用 `@remotion/media` 中的 `<Audio>` 组件将音频添加到你的合成 (composition) 中。

```tsx
import { Audio } from "@remotion/media";
import { staticFile } from "remotion";

export const MyComposition = () => {
  return <Audio src={staticFile("audio.mp3")} />;
};
```

同时也支持远程 URL：

```tsx
<Audio src="https://remotion.media/audio.mp3" />
```

默认情况下，音频从开头开始播放，音量为最大，时长为完整长度。可以通过添加多个 `<Audio>` 组件来叠加多个音频轨道 (track)。

## 裁剪 (Trimming)

使用 `trimBefore` 和 `trimAfter` 来移除音频的部分内容。值的单位是帧 (frames)。

```tsx
const { fps } = useVideoConfig();

return (
  <Audio
    src={staticFile("audio.mp3")}
    trimBefore={2 * fps} // Skip the first 2 seconds
    trimAfter={10 * fps} // End at the 10 second mark
  />
);
```

音频仍然从合成 (composition) 的开头开始播放——只播放指定的部分。

## 延迟 (Delaying)

将音频包裹在 `<Sequence>` 中来延迟其开始时间：

```tsx
import { Sequence, staticFile } from "remotion";
import { Audio } from "@remotion/media";

const { fps } = useVideoConfig();

return (
  <Sequence from={1 * fps}>
    <Audio src={staticFile("audio.mp3")} />
  </Sequence>
);
```

音频将在 1 秒后开始播放。

## 音量 (Volume)

设置静态音量（0 到 1）：

```tsx
<Audio src={staticFile("audio.mp3")} volume={0.5} />
```

或者使用回调函数 (callback) 基于当前帧 (frame) 设置动态音量：

```tsx
import { interpolate } from "remotion";

const { fps } = useVideoConfig();

return (
  <Audio
    src={staticFile("audio.mp3")}
    volume={(f) =>
      interpolate(f, [0, 1 * fps], [0, 1], { extrapolateRight: "clamp" })
    }
  />
);
```

`f` 的值从音频开始播放时的 0 开始计算，而不是合成 (composition) 的帧数。

## 静音 (Muting)

使用 `muted` 来使音频静音。可以动态设置：

```tsx
const frame = useCurrentFrame();
const { fps } = useVideoConfig();

return (
  <Audio
    src={staticFile("audio.mp3")}
    muted={frame >= 2 * fps && frame <= 4 * fps} // Mute between 2s and 4s
  />
);
```

## 速度 (Speed)

使用 `playbackRate` 来改变播放速度：

```tsx
<Audio src={staticFile("audio.mp3")} playbackRate={2} /> {/* 2x speed */}
<Audio src={staticFile("audio.mp3")} playbackRate={0.5} /> {/* Half speed */}
```

不支持反向播放。

## 循环 (Looping)

使用 `loop` 来无限循环播放音频：

```tsx
<Audio src={staticFile("audio.mp3")} loop />
```

使用 `loopVolumeCurveBehavior` 来控制循环时帧数的行为：

- `"repeat"`：每次循环帧数重置为 0（默认）
- `"extend"`：帧数继续递增

```tsx
<Audio
  src={staticFile("audio.mp3")}
  loop
  loopVolumeCurveBehavior="extend"
  volume={(f) => interpolate(f, [0, 300], [1, 0])} // Fade out over multiple loops
/>
```

## 音调 (Pitch)

使用 `toneFrequency` 来调整音调而不影响速度。取值范围为 0.01 到 2：

```tsx
<Audio
  src={staticFile("audio.mp3")}
  toneFrequency={1.5} // Higher pitch
/>
<Audio
  src={staticFile("audio.mp3")}
  toneFrequency={0.8} // Lower pitch
/>
```

音调变化 (Pitch shifting) 仅在服务端渲染 (server-side rendering) 时生效，在 Remotion Studio 预览或 `<Player />` 中不起作用。
