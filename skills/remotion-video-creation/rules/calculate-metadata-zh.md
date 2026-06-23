---
name: calculate-metadata
description: 动态设置合成（Composition）的时长（duration）、尺寸（dimensions）和属性（props）
metadata:
  tags: calculateMetadata, duration, dimensions, props, dynamic
translated_from: "skills/remotion-video-creation/rules/calculate-metadata.md"
translated_at: "2026-06-22"
---

# 使用 calculateMetadata

在 `<Composition>` 上使用 `calculateMetadata` 可以在渲染（render）前动态设置时长、尺寸以及转换属性（props）。

```tsx
<Composition id="MyComp" component={MyComponent} durationInFrames={300} fps={30} width={1920} height={1080} defaultProps={{videoSrc: 'https://remotion.media/video.mp4'}} calculateMetadata={calculateMetadata} />
```

## 根据视频设置时长

使用 `getMediaMetadata()` 函数（来自 mediabunny/metadata 技能）获取视频时长（duration）：

```tsx
import {CalculateMetadataFunction} from 'remotion';
import {getMediaMetadata} from '../get-media-metadata';

const calculateMetadata: CalculateMetadataFunction<Props> = async ({props}) => {
  const {durationInSeconds} = await getMediaMetadata(props.videoSrc);

  return {
    durationInFrames: Math.ceil(durationInSeconds * 30),
  };
};
```

## 匹配视频的尺寸

```tsx
const calculateMetadata: CalculateMetadataFunction<Props> = async ({props}) => {
  const {durationInSeconds, dimensions} = await getMediaMetadata(props.videoSrc);

  return {
    durationInFrames: Math.ceil(durationInSeconds * 30),
    width: dimensions?.width ?? 1920,
    height: dimensions?.height ?? 1080,
  };
};
```

## 根据多个视频设置时长

```tsx
const calculateMetadata: CalculateMetadataFunction<Props> = async ({props}) => {
  const metadataPromises = props.videos.map((video) => getMediaMetadata(video.src));
  const allMetadata = await Promise.all(metadataPromises);

  const totalDuration = allMetadata.reduce((sum, meta) => sum + meta.durationInSeconds, 0);

  return {
    durationInFrames: Math.ceil(totalDuration * 30),
  };
};
```

## 设置默认输出文件名 (defaultOutName)

根据属性（props）设置默认输出文件名：

```tsx
const calculateMetadata: CalculateMetadataFunction<Props> = async ({props}) => {
  return {
    defaultOutName: `video-${props.id}.mp4`,
  };
};
```

## 转换 Props

在渲染（render）前获取数据或转换属性（props）：

```tsx
const calculateMetadata: CalculateMetadataFunction<Props> = async ({props, abortSignal}) => {
  const response = await fetch(props.dataUrl, {signal: abortSignal});
  const data = await response.json();

  return {
    props: {
      ...props,
      fetchedData: data,
    },
  };
};
```

当 Studio 中的属性（props）发生变化时，`abortSignal` 会取消过期的请求。

## 返回值

所有字段均为可选。返回的值会覆盖 `<Composition>` 的属性（props）：

- `durationInFrames`：帧（frames）数量
- `width`：合成（Composition）宽度，单位为像素（pixels）
- `height`：合成（Composition）高度，单位为像素（pixels）
- `fps`：每秒帧数（Frames per second）
- `props`：传递给组件的已转换属性（Transformed props）
- `defaultOutName`：默认输出文件名
- `defaultCodec`：渲染（rendering）时使用的默认编解码器（default codec）
