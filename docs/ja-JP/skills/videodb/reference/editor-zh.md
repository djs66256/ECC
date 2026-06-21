# 时间线编辑指南

VideoDB 提供非破坏性的时间线编辑器，用于合成多个剪辑的视频、添加文本和图像叠加、混合音轨以及修剪剪辑——所有操作均在服务器端完成，无需重新编码或使用本地工具。可用于修剪、合并剪辑、在视频上叠加音频/音乐、添加字幕以及添加文本或图像叠加。

## 前提条件

视频、音频和图像**必须已上传到集合**中才能用作时间线资源。对于字幕叠加，视频还需要**已建立语音单词索引**。

## 核心概念

### 时间线 (Timeline)

`Timeline` 是一个虚拟合成图层。资源可以**内联**（按顺序放置在主轨道上）或**叠加**（作为图层放置在特定时间戳）放置到时间线上。原始媒体不会被修改；最终流按需编译。

```python
from videodb.timeline import Timeline

timeline = Timeline(conn)
```

### 资源 (Asset)

时间线上的每个元素都是一个**资源 (Asset)**。VideoDB 提供 5 种资源类型：

| 资源 (Asset) | 导入方式 | 主要用途 |
|-------|--------|-------------|
| `VideoAsset` | `from videodb.asset import VideoAsset` | 视频剪辑（修剪、排序） |
| `AudioAsset` | `from videodb.asset import AudioAsset` | 音乐、音效、旁白 |
| `ImageAsset` | `from videodb.asset import ImageAsset` | 标志、缩略图、叠加 |
| `TextAsset` | `from videodb.asset import TextAsset, TextStyle` | 标题、字幕、下方三分之一区域文字 (lower third) |
| `CaptionAsset` | `from videodb.editor import CaptionAsset` | 自动渲染字幕（编辑器 API） |

## 构建时间线

### 内联添加视频剪辑

内联资源会按顺序在主视频轨道上播放。`add_inline` 方法仅接受 `VideoAsset`：

```python
from videodb.asset import VideoAsset

video_a = coll.get_video(video_id_a)
video_b = coll.get_video(video_id_b)

timeline = Timeline(conn)
timeline.add_inline(VideoAsset(asset_id=video_a.id))
timeline.add_inline(VideoAsset(asset_id=video_b.id))

stream_url = timeline.generate_stream()
```

### 修剪 / 子剪辑 (Subclip)

使用 `VideoAsset` 的 `start` 和 `end` 提取部分片段：

```python
# 仅从源视频中截取第 10-30 秒
clip = VideoAsset(asset_id=video.id, start=10, end=30)
timeline.add_inline(clip)
```

### VideoAsset 参数

| 参数 | 类型 | 默认值 | 说明 |
|-----------|------|---------|-------------|
| `asset_id` | `str` | 必填 | 视频媒体 ID |
| `start` | `float` | `0` | 修剪开始时间（秒） |
| `end` | `float\|None` | `None` | 修剪结束时间（`None` = 完整视频） |

> **警告：** SDK 不会验证负时间戳。传入 `start=-5` 会被静默接受，但会产生损坏或意外的输出。在创建 `VideoAsset` 之前，请始终确保 `start >= 0`、`start < end`、`end <= video.length`。

## 文本叠加

在时间线的任意位置添加标题、下方三分之一区域文字 (lower third) 或标注：

```python
from videodb.asset import TextAsset, TextStyle

title = TextAsset(
    text="Welcome to the Demo",
    duration=5,
    style=TextStyle(
        fontsize=36,
        fontcolor="white",
        boxcolor="black",
        alpha=0.8,
        font="Sans",
    ),
)

# 在开头 (t=0) 叠加标题
timeline.add_overlay(0, title)
```

### TextStyle 参数

| 参数 | 类型 | 默认值 | 说明 |
|-----------|------|---------|-------------|
| `fontsize` | `int` | `24` | 字体大小（像素） |
| `fontcolor` | `str` | `"black"` | CSS 颜色名称或十六进制值 |
| `fontcolor_expr` | `str` | `""` | 动态字体颜色表达式 |
| `alpha` | `float` | `1.0` | 文本不透明度（0.0 ~ 1.0） |
| `font` | `str` | `"Sans"` | 字体系列 |
| `box` | `bool` | `True` | 启用背景框 |
| `boxcolor` | `str` | `"white"` | 背景框颜色 |
| `boxborderw` | `str` | `"10"` | 框的边框宽度 |
| `boxw` | `int` | `0` | 框宽度覆盖 |
| `boxh` | `int` | `0` | 框高度覆盖 |
| `line_spacing` | `int` | `0` | 行间距 |
| `text_align` | `str` | `"T"` | 框内文本对齐方式 |
| `y_align` | `str` | `"text"` | 垂直对齐基准 |
| `borderw` | `int` | `0` | 文本边框宽度 |
| `bordercolor` | `str` | `"black"` | 文本边框颜色 |
| `expansion` | `str` | `"normal"` | 文本展开模式 |
| `basetime` | `int` | `0` | 基于时间的表达式基准时间 |
| `fix_bounds` | `bool` | `False` | 固定文本边界 |
| `text_shaping` | `bool` | `True` | 启用文本整形 |
| `shadowcolor` | `str` | `"black"` | 阴影颜色 |
| `shadowx` | `int` | `0` | 阴影 X 偏移 |
| `shadowy` | `int` | `0` | 阴影 Y 偏移 |
| `tabsize` | `int` | `4` | 制表符大小（空格数） |
| `x` | `str` | `"(main_w-text_w)/2"` | 水平位置表达式 |
| `y` | `str` | `"(main_h-text_h)/2"` | 垂直位置表达式 |

## 音频叠加

在主视频轨道上叠加背景音乐、音效或旁白：

```python
from videodb.asset import AudioAsset

music = coll.get_audio(music_id)

audio_layer = AudioAsset(
    asset_id=music.id,
    disable_other_tracks=False,
    fade_in_duration=2,
    fade_out_duration=2,
)

# 在 t=0 处开始播放音乐，叠加在视频轨道上
timeline.add_overlay(0, audio_layer)
```

### AudioAsset 参数

| 参数 | 类型 | 默认值 | 说明 |
|-----------|------|---------|-------------|
| `asset_id` | `str` | 必填 | 音频媒体 ID |
| `start` | `float` | `0` | 修剪开始时间（秒） |
| `end` | `float\|None` | `None` | 修剪结束时间（`None` = 完整音频） |
| `disable_other_tracks` | `bool` | `True` | 为 True 时静音其他音轨 |
| `fade_in_duration` | `float` | `0` | 淡入秒数（最大 5） |
| `fade_out_duration` | `float` | `0` | 淡出秒数（最大 5） |

## 图像叠加

添加标志、水印或生成的图像作为叠加：

```python
from videodb.asset import ImageAsset

logo = coll.get_image(logo_id)

logo_overlay = ImageAsset(
    asset_id=logo.id,
    duration=10,
    width=120,
    height=60,
    x=20,
    y=20,
)

timeline.add_overlay(0, logo_overlay)
```

### ImageAsset 参数

| 参数 | 类型 | 默认值 | 说明 |
|-----------|------|---------|-------------|
| `asset_id` | `str` | 必填 | 图像媒体 ID |
| `width` | `int\|str` | `100` | 显示宽度 |
| `height` | `int\|str` | `100` | 显示高度 |
| `x` | `int` | `80` | 水平位置（距左侧的像素数） |
| `y` | `int` | `20` | 垂直位置（距顶部的像素数） |
| `duration` | `float\|None` | `None` | 显示时长（秒） |

## 字幕叠加

为视频添加字幕有两种方式。

### 方法 1：字幕工作流（最简单）

使用 `video.add_subtitle()` 直接将字幕烧录到视频流中。内部使用 `videodb.timeline.Timeline`：

```python
from videodb import SubtitleStyle

# 视频必须先建立语音单词索引（force=True 表示如果已索引则跳过）
video.index_spoken_words(force=True)

# 使用默认样式添加字幕
stream_url = video.add_subtitle()

# 或者自定义字幕样式
stream_url = video.add_subtitle(style=SubtitleStyle(
    font_name="Arial",
    font_size=22,
    primary_colour="&H00FFFFFF",
    bold=True,
))
```

### 方法 2：编辑器 API（高级）

编辑器 API（`videodb.editor`）提供了一个基于轨道 (Track) 的合成系统，包含 `CaptionAsset`、`Clip`、`Track` 和独立的 `Timeline`。这是与上述 `videodb.timeline.Timeline` 相互独立的 API。

```python
from videodb.editor import (
    CaptionAsset,
    Clip,
    Track,
    Timeline as EditorTimeline,
    FontStyling,
    BorderAndShadow,
    Positioning,
    CaptionAnimation,
)

# 视频必须先建立语音单词索引（force=True 表示如果已索引则跳过）
video.index_spoken_words(force=True)

# 创建字幕资源
caption = CaptionAsset(
    src="auto",
    font=FontStyling(name="Clear Sans", size=30),
    primary_color="&H00FFFFFF",
    back_color="&H00000000",
    border=BorderAndShadow(outline=1),
    position=Positioning(margin_v=30),
    animation=CaptionAnimation.box_highlight,
)

# 使用轨道 (Track) 和剪辑 (Clip) 构建编辑器时间线
editor_tl = EditorTimeline(conn)
track = Track()
track.add_clip(start=0, clip=Clip(asset=caption, duration=video.length))
editor_tl.add_track(track)
stream_url = editor_tl.generate_stream()
```

### CaptionAsset 参数

| 参数 | 类型 | 默认值 | 说明 |
|-----------|------|---------|-------------|
| `src` | `str` | `"auto"` | 字幕来源（`"auto"` 或 base64 ASS 字符串） |
| `font` | `FontStyling\|None` | `FontStyling()` | 字体样式（名称、大小、粗体、斜体等） |
| `primary_color` | `str` | `"&H00FFFFFF"` | 主文本颜色（ASS 格式） |
| `secondary_color` | `str` | `"&H000000FF"` | 次要文本颜色（ASS 格式） |
| `back_color` | `str` | `"&H00000000"` | 背景颜色（ASS 格式） |
| `border` | `BorderAndShadow\|None` | `BorderAndShadow()` | 边框和阴影样式 |
| `position` | `Positioning\|None` | `Positioning()` | 字幕对齐和边距 |
| `animation` | `CaptionAnimation\|None` | `None` | 动画效果（例如：`box_highlight`、`reveal`、`karaoke`） |

## 编译与流式播放

组装好时间线后，将其编译为可流式播放的 URL。流是即时生成的——无需等待渲染。

```python
stream_url = timeline.generate_stream()
print(f"Stream: {stream_url}")
```

有关更多流式选项（分段流、从搜索生成流、音频播放），请参阅 [streaming.md](streaming.md)。

## 完整工作流示例

### 带标题卡的高光集锦 (Highlight Reel)

```python
import videodb
from videodb import SearchType
from videodb.exceptions import InvalidRequestError
from videodb.timeline import Timeline
from videodb.asset import VideoAsset, TextAsset, TextStyle

conn = videodb.connect()
coll = conn.get_collection()
video = coll.get_video("your-video-id")

# 1. 搜索关键片段
video.index_spoken_words(force=True)
try:
    results = video.search("product announcement", search_type=SearchType.semantic)
    shots = results.get_shots()
except InvalidRequestError as exc:
    if "No results found" in str(exc):
        shots = []
    else:
        raise

# 2. 构建时间线
timeline = Timeline(conn)

# 标题卡
title = TextAsset(
    text="Product Launch Highlights",
    duration=4,
    style=TextStyle(fontsize=48, fontcolor="white", boxcolor="#1a1a2e", alpha=0.95),
)
timeline.add_overlay(0, title)

# 附加每个匹配的剪辑
for shot in shots:
    asset = VideoAsset(asset_id=shot.video_id, start=shot.start, end=shot.end)
    timeline.add_inline(asset)

# 3. 生成流
stream_url = timeline.generate_stream()
print(f"Highlight reel: {stream_url}")
```

### 带背景音乐的标志叠加

```python
import videodb
from videodb.timeline import Timeline
from videodb.asset import VideoAsset, AudioAsset, ImageAsset

conn = videodb.connect()
coll = conn.get_collection()

main_video = coll.get_video(main_video_id)
music = coll.get_audio(music_id)
logo = coll.get_image(logo_id)

timeline = Timeline(conn)

# 主视频轨道
timeline.add_inline(VideoAsset(asset_id=main_video.id))

# 背景音乐 — 设置 disable_other_tracks=False 以与视频音频混合
timeline.add_overlay(
    0,
    AudioAsset(asset_id=music.id, disable_other_tracks=False, fade_in_duration=3),
)

# 在前 10 秒于右上角显示标志
timeline.add_overlay(
    0,
    ImageAsset(asset_id=logo.id, duration=10, x=1140, y=20, width=120, height=60),
)

stream_url = timeline.generate_stream()
print(f"Final video: {stream_url}")
```

### 多视频多剪辑蒙太奇 (Montage)

```python
import videodb
from videodb.timeline import Timeline
from videodb.asset import VideoAsset, TextAsset, TextStyle

conn = videodb.connect()
coll = conn.get_collection()

clips = [
    {"video_id": "vid_001", "start": 5, "end": 15, "label": "Scene 1"},
    {"video_id": "vid_002", "start": 0, "end": 20, "label": "Scene 2"},
    {"video_id": "vid_003", "start": 30, "end": 45, "label": "Scene 3"},
]

timeline = Timeline(conn)
timeline_offset = 0.0

for clip in clips:
    # 在每个剪辑上叠加标签
    label = TextAsset(
        text=clip["label"],
        duration=2,
        style=TextStyle(fontsize=32, fontcolor="white", boxcolor="#333333"),
    )
    timeline.add_inline(
        VideoAsset(asset_id=clip["video_id"], start=clip["start"], end=clip["end"])
    )
    timeline.add_overlay(timeline_offset, label)
    timeline_offset += clip["end"] - clip["start"]

stream_url = timeline.generate_stream()
print(f"Montage: {stream_url}")
```

## 两种时间线 API

VideoDB 有两个独立的时间线系统。它们**不兼容**：

| | `videodb.timeline.Timeline` | `videodb.editor.Timeline`（编辑器 API） |
|---|---|---|
| **导入方式** | `from videodb.timeline import Timeline` | `from videodb.editor import Timeline as EditorTimeline` |
| **资源类型** | `VideoAsset`、`AudioAsset`、`ImageAsset`、`TextAsset` | `CaptionAsset`、`Clip`、`Track` |
| **方法** | `add_inline()`、`add_overlay()` | `add_track()` 配合 `Track` / `Clip` 使用 |
| **最佳用途** | 视频合成、叠加、多剪辑编辑 | 带动画的字幕 / 字幕样式设计 |

不要将一个 API 的资源混入另一个 API。`CaptionAsset` 仅适用于编辑器 API。`VideoAsset` / `AudioAsset` / `ImageAsset` / `TextAsset` 仅适用于 `videodb.timeline.Timeline`。

## 限制与约束

时间线编辑器专为**非破坏性线性合成**而设计。以下操作**不支持**：

### 不支持的操作

| 限制 | 详情 |
|---|---|
| **无过渡或特效** | 剪辑之间没有交叉淡入淡出、划像、溶解或过渡效果。所有切换均为硬切 (hard cut)。 |
| **无视频上叠加视频（画中画）** | `add_inline()` 仅接受 `VideoAsset`。不能将一个视频流叠加到另一个视频流之上。图像叠加可以模拟静态画中画效果，但不能播放实时视频。 |
| **无速度或播放控制** | 不支持慢动作、快进、倒放或时间重映射。`VideoAsset` 没有 `speed` 参数。 |
| **无裁剪、缩放或平移** | 不能裁剪视频帧区域、应用缩放效果或在画面中平移。`video.reframe()` 仅用于宽高比转换。 |
| **无视频滤镜或色彩分级** | 不支持亮度、对比度、饱和度、色调或色彩校正调整。 |
| **无动画文本** | `TextAsset` 在其整个持续时间内保持静态。无淡入/淡出、移动或动画。如需动画字幕，请使用编辑器 API 的 `CaptionAsset`。 |
| **无混合文本样式** | 单个 `TextAsset` 只能有一个 `TextStyle`。不能在单个文本块中混合粗体、斜体和颜色。 |
| **无空白或纯色剪辑** | 不能创建纯色帧、黑屏或独立标题卡。文本和图像叠加需要内联轨道上有一个 `VideoAsset` 作为基底。 |
| **无音频音量控制** | `AudioAsset` 没有 `volume` 参数。音频要么全音量播放，要么通过 `disable_other_tracks` 静音。无法以低音量混合。 |
| **无关键帧动画** | 无法随时间改变叠加的属性（例如将图像从位置 A 移动到位置 B）。 |

### 约束

| 约束 | 详情 |
|---|---|
| **音频淡入淡出最多 5 秒** | `fade_in_duration` 和 `fade_out_duration` 各最多 5 秒。 |
| **叠加位置基于绝对时间线** | 叠加使用相对于时间线起始位置的绝对时间戳。内联剪辑的重新排列不会带动叠加移动。 |
| **内联轨道仅限视频** | `add_inline()` 仅接受 `VideoAsset`。音频、图像和文本必须使用 `add_overlay()`。 |
| **叠加不与剪辑绑定** | 叠加被放置在固定的时间线时间戳上。不能将叠加附加到特定内联剪辑上并随其移动。 |

## 提示

* **非破坏性**：时间线不会修改源媒体。可以使用同一个资源创建多个时间线。
* **叠加层叠**：多个叠加可以在同一时间戳开始。音频叠加会混合在一起；图像/文本叠加按添加顺序分层。
* **内联轨道仅限 VideoAsset**：`add_inline()` 仅接受 `VideoAsset`。`AudioAsset`、`ImageAsset` 和 `TextAsset` 请使用 `add_overlay()`。
* **剪辑精度**：`VideoAsset` 和 `AudioAsset` 的 `start`/`end` 以秒为单位。
* **视频音频静音**：在叠加音乐或旁白时，在 `AudioAsset` 上设置 `disable_other_tracks=True` 以静音原始视频音频。
* **淡入淡出限制**：`AudioAsset` 的 `fade_in_duration` 和 `fade_out_duration` 最大为 5 秒。
* **生成媒体**：使用 `coll.generate_music()`、`coll.generate_sound_effect()`、`coll.generate_voice()`、`coll.generate_image()` 创建可直接用作时间线资源的媒体。
