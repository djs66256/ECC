---
name: compositions
description: 定义组合（Composition）、静态帧（Still）、文件夹（Folder）、默认属性（Default Props）和动态元数据（Dynamic Metadata）
metadata:
  tags: composition, still, folder, props, metadata
translated_from: "skills/remotion-video-creation/rules/compositions.md"
translated_at: "2026-06-22"
---

`<Composition>` 用于定义一个可渲染视频的组件（component）、宽度（width）、高度（height）、帧率（fps）和时长（duration）。

通常放置在 `src/Root.tsx` 文件中。

```tsx
import { Composition } from "remotion";
import { MyComposition } from "./MyComposition";

export const RemotionRoot = () => {
  return (
    <Composition
      id="MyComposition"
      component={MyComposition}
      durationInFrames={100}
      fps={30}
      width={1080}
      height={1080}
    />
  );
};
```

## 默认属性 (Default Props)

通过 `defaultProps` 为组件提供初始值。
值必须是 JSON 可序列化的（支持 `Date`、`Map`、`Set` 和 `staticFile()`）。

```tsx
import { Composition } from "remotion";
import { MyComposition, MyCompositionProps } from "./MyComposition";

export const RemotionRoot = () => {
  return (
    <Composition
      id="MyComposition"
      component={MyComposition}
      durationInFrames={100}
      fps={30}
      width={1080}
      height={1080}
      defaultProps={{
        title: "Hello World",
        color: "#ff0000",
      } satisfies MyCompositionProps}
    />
  );
};
```

为属性使用 `type` 声明而非 `interface`，以确保 `defaultProps` 的类型安全。

## 文件夹 (Folders)

使用 `<Folder>` 在侧边栏中组织组合。
文件夹名称只能包含字母、数字和连字符。

```tsx
import { Composition, Folder } from "remotion";

export const RemotionRoot = () => {
  return (
    <>
      <Folder name="Marketing">
        <Composition id="Promo" /* ... */ />
        <Composition id="Ad" /* ... */ />
      </Folder>
      <Folder name="Social">
        <Folder name="Instagram">
          <Composition id="Story" /* ... */ />
          <Composition id="Reel" /* ... */ />
        </Folder>
      </Folder>
    </>
  );
};
```

## 静态帧 (Stills)

使用 `<Still>` 创建单帧图片。它不需要 `durationInFrames` 或 `fps` 属性。

```tsx
import { Still } from "remotion";
import { Thumbnail } from "./Thumbnail";

export const RemotionRoot = () => {
  return (
    <Still
      id="Thumbnail"
      component={Thumbnail}
      width={1280}
      height={720}
    />
  );
};
```

## 计算元数据 (Calculate Metadata)

使用 `calculateMetadata` 根据数据动态设置尺寸、时长或属性。

```tsx
import { Composition, CalculateMetadataFunction } from "remotion";
import { MyComposition, MyCompositionProps } from "./MyComposition";

const calculateMetadata: CalculateMetadataFunction<MyCompositionProps> = async ({
  props,
  abortSignal,
}) => {
  const data = await fetch(`https://api.example.com/video/${props.videoId}`, {
    signal: abortSignal,
  }).then((res) => res.json());

  return {
    durationInFrames: Math.ceil(data.duration * 30),
    props: {
      ...props,
      videoUrl: data.url,
    },
  };
};

export const RemotionRoot = () => {
  return (
    <Composition
      id="MyComposition"
      component={MyComposition}
      durationInFrames={100} // Placeholder, will be overridden
      fps={30}
      width={1080}
      height={1080}
      defaultProps={{ videoId: "abc123" }}
      calculateMetadata={calculateMetadata}
    />
  );
};
```

该函数可以返回 `props`、`durationInFrames`、`width`、`height`、`fps` 以及编解码器相关的默认值。它在渲染开始前运行一次。
