---
name: can-decode
description: 检查视频是否可以被浏览器使用 Mediabunny 解码
metadata:
  tags: decode, validation, video, audio, compatibility, browser
translated_from: "skills/remotion-video-creation/rules/can-decode.md"
translated_at: "2026-06-22"
---

# 检查视频是否可以解码 (Checking if a video can be decoded)

在尝试播放视频之前，使用 Mediabunny 检查该视频是否可以被浏览器解码。

## `canDecode()` 函数

此函数可直接复制粘贴到任何项目中使用。

```tsx
import { Input, ALL_FORMATS, UrlSource } from "mediabunny";

export const canDecode = async (src: string) => {
  const input = new Input({
    formats: ALL_FORMATS,
    source: new UrlSource(src, {
      getRetryDelay: () => null,
    }),
  });

  try {
    await input.getFormat();
  } catch {
    return false;
  }

  const videoTrack = await input.getPrimaryVideoTrack();
  if (videoTrack && !(await videoTrack.canDecode())) {
    return false;
  }

  const audioTrack = await input.getPrimaryAudioTrack();
  if (audioTrack && !(await audioTrack.canDecode())) {
    return false;
  }

  return true;
};
```

## 使用方式 (Usage)

```tsx
const src = "https://remotion.media/video.mp4";
const isDecodable = await canDecode(src);

if (isDecodable) {
  console.log("Video can be decoded");
} else {
  console.log("Video cannot be decoded by this browser");
}
```

## 结合 Blob 使用 (Using with Blob)

对于文件上传或拖拽操作，请使用 `BlobSource`：

```tsx
import { Input, ALL_FORMATS, BlobSource } from "mediabunny";

export const canDecodeBlob = async (blob: Blob) => {
  const input = new Input({
    formats: ALL_FORMATS,
    source: new BlobSource(blob),
  });

  // Same validation logic as above
};
```
