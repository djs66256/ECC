---
name: assets
description: 在 Remotion 中导入图片、视频、音频和字体
metadata:
  tags: assets, staticFile, images, fonts, public
translated_from: "skills/remotion-video-creation/rules/assets.md"
translated_at: "2026-06-22"
---

# 在 Remotion 中导入资源 (Importing Assets)

## public 文件夹

将资源放置在项目根目录的 `public/` 文件夹中。

## 使用 staticFile()

你必须使用 `staticFile()` 来引用 `public/` 文件夹中的文件：

```tsx
import {Img, staticFile} from 'remotion';

export const MyComposition = () => {
  return <Img src={staticFile('logo.png')} />;
};
```

该函数返回一个编码后的 URL（Encoded URL），在部署到子目录时能正常工作。

## 与组件一起使用

**图片 (Images)：**

```tsx
import {Img, staticFile} from 'remotion';

<Img src={staticFile('photo.png')} />;
```

**视频 (Videos)：**

```tsx
import {Video} from '@remotion/media';
import {staticFile} from 'remotion';

<Video src={staticFile('clip.mp4')} />;
```

**音频 (Audio)：**

```tsx
import {Audio} from '@remotion/media';
import {staticFile} from 'remotion';

<Audio src={staticFile('music.mp3')} />;
```

**字体 (Fonts)：**

```tsx
import {staticFile} from 'remotion';

const fontFamily = new FontFace('MyFont', `url(${staticFile('font.woff2')})`);
await fontFamily.load();
document.fonts.add(fontFamily);
```

## 远程 URL (Remote URLs)

远程 URL（Remote URL）可以直接使用，无需 `staticFile()`：

```tsx
<Img src="https://example.com/image.png" />
<Video src="https://remotion.media/video.mp4" />
```

## 重要说明

- Remotion 组件（`<Img>`、`<Video>`、`<Audio>`）确保资源在渲染前已完全加载
- 文件名中的特殊字符（`#`、`?`、`&`）会被自动编码
