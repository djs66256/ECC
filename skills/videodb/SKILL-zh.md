---
name: videodb
description: 观看 (See)、理解 (Understand)、作用于 (Act) 视频和音频。观看——从本地文件、URL、RTSP/直播源或桌面录制中接入；返回实时上下文和可播放的流链接。理解——提取帧、构建视觉/语义/时间索引，并搜索带有时间戳和自动剪辑的时刻。作用——转码和标准化（编解码器、帧率、分辨率、宽高比），执行时间线编辑（字幕、文字/图像叠加、品牌标识、音频叠加、配音、翻译），生成媒体资产（图像、音频、视频），并为直播流或桌面捕获的事件创建实时警报。
metadata:
  origin: ECC
  translated_from: en
  translated_at: 2026-06-22
allowed-tools: Read Grep Glob Bash(python:*)
argument-hint: "[task description]"
---

# VideoDB 技能

**针对视频、直播流和桌面会话的感知 (Perception)、记忆 (Memory) 与动作 (Actions)。**

## 何时使用

### 桌面感知 (Desktop Perception)
- 启动/停止**桌面会话 (Desktop Session)**，捕获**屏幕、麦克风和系统音频**
- 流式传输**实时上下文 (Live Context)** 并存储**情景会话记忆 (Episodic Session Memory)**
- 对屏幕上的语音内容和屏幕事件运行**实时警报/触发器 (Real-time Alerts/Triggers)**
- 生成**会话摘要 (Session Summaries)**、可搜索时间线以及**可播放的证据链接 (Playable Evidence Links)**

### 视频接入与流 (Video Ingest + Stream)
- 接入**文件或URL**并返回**可播放的网络流链接 (Playable Web Stream Link)**
- 转码/标准化：**编解码器 (Codec)、比特率 (Bitrate)、帧率 (FPS)、分辨率 (Resolution)、宽高比 (Aspect Ratio)**

### 索引与搜索 (Index + Search)（时间戳 + 证据）
- 构建**视觉 (Visual)**、**语音 (Spoken)** 和**关键词 (Keyword)** 索引
- 搜索并返回带有**时间戳 (Timestamp)** 和**可播放证据 (Playable Evidence)** 的精确时刻
- 从搜索结果自动创建**剪辑 (Clip)**

### 时间线编辑与生成 (Timeline Editing + Generation)
- 字幕：**生成 (Generate)**、**翻译 (Translate)**、**烧录 (Burn-in)**
- 叠加：**文字/图像/品牌标识 (Text/Image/Branding)**、动态字幕
- 音频：**背景音乐 (Background Music)**、**画外音 (Voiceover)**、**配音 (Dubbing)**
- 通过**时间线操作 (Timeline Operations)** 进行程序化合成和导出

### 直播流 (Live Streams - RTSP) + 监控
- 连接**RTSP/直播源**
- 运行**实时视觉和语音理解 (Real-time Visual and Spoken Understanding)** 并为监控工作流触发**事件/警报 (Events/Alerts)**

## 工作原理

### 常见输入 (Common Inputs)
- 本地**文件路径 (File Path)**、公开**URL**或**RTSP URL**
- 桌面捕获请求：**启动/停止/总结会话 (Start/Stop/Summarize Session)**
- 期望的操作：获取理解上下文、转码规范、索引规范、搜索查询、剪辑范围、时间线编辑、告警规则

### 常见输出 (Common Outputs)
- **流URL (Stream URL)**
- 带有**时间戳**和**证据链接 (Evidence Links)** 的搜索结果
- 生成的资产：字幕、音频、图像、剪辑
- 用于直播流的**事件/告警负载 (Event/Alert Payloads)**
- 桌面**会话摘要**和记忆条目

### 运行 Python 代码

在运行任何 VideoDB 代码之前，请切换到项目目录并加载环境变量：

```python
from dotenv import load_dotenv
load_dotenv(".env")

import videodb
conn = videodb.connect()
```

它会从以下位置读取 `VIDEO_DB_API_KEY`：
1. 环境变量（如果已导出）
2. 当前目录的项目 `.env` 文件

如果密钥缺失，`videodb.connect()` 会自动抛出 `AuthenticationError`。

当简短的命令行可行时，请勿编写脚本文件。

当编写内联 Python（`python -c "..."`）时，始终使用格式正确的代码——使用分号分隔语句并保持可读性。如果代码超过约3条语句，请改用 heredoc：

```bash
python << 'EOF'
from dotenv import load_dotenv
load_dotenv(".env")

import videodb
conn = videodb.connect()
coll = conn.get_collection()
print(f"Videos: {len(coll.get_videos())}")
EOF
```

### 设置

当用户要求"设置 videodb"或类似操作时：

### 1. 安装 SDK

```bash
pip install "videodb[capture]" python-dotenv
```

如果 `videodb[capture]` 在 Linux 上安装失败，请不包含 capture 附加组件进行安装：

```bash
pip install videodb python-dotenv
```

### 2. 配置 API 密钥

用户必须使用**以下任一方法**设置 `VIDEO_DB_API_KEY`：

- **在终端中导出**（在启动 Claude 之前）：`export VIDEO_DB_API_KEY=your-key`
- **项目 `.env` 文件**：在项目的 `.env` 文件中保存 `VIDEO_DB_API_KEY=your-key`

在 [console.videodb.io](https://console.videodb.io) 获取免费 API 密钥（50次免费上传，无需信用卡）。

**请勿**自行读取、写入或处理 API 密钥。始终让用户进行设置。

### 快速参考

### 上传媒体

```python
# URL
video = coll.upload(url="https://example.com/video.mp4")

# YouTube
video = coll.upload(url="https://www.youtube.com/watch?v=VIDEO_ID")

# Local file
video = coll.upload(file_path="/path/to/video.mp4")
```

### 转录与字幕

```python
# force=True skips the error if the video is already indexed
video.index_spoken_words(force=True)
text = video.get_transcript_text()
stream_url = video.add_subtitle()
```

### 视频内搜索

```python
from videodb.exceptions import InvalidRequestError

video.index_spoken_words(force=True)

# search() raises InvalidRequestError when no results are found.
# Always wrap in try/except and treat "No results found" as empty.
try:
    results = video.search("product demo")
    shots = results.get_shots()
    stream_url = results.compile()
except InvalidRequestError as e:
    if "No results found" in str(e):
        shots = []
    else:
        raise
```

### 场景搜索

```python
import re
from videodb import SearchType, IndexType, SceneExtractionType
from videodb.exceptions import InvalidRequestError

# index_scenes() has no force parameter — it raises an error if a scene
# index already exists. Extract the existing index ID from the error.
try:
    scene_index_id = video.index_scenes(
        extraction_type=SceneExtractionType.shot_based,
        prompt="Describe the visual content in this scene.",
    )
except Exception as e:
    match = re.search(r"id\s+([a-f0-9]+)", str(e))
    if match:
        scene_index_id = match.group(1)
    else:
        raise

# Use score_threshold to filter low-relevance noise (recommended: 0.3+)
try:
    results = video.search(
        query="person writing on a whiteboard",
        search_type=SearchType.semantic,
        index_type=IndexType.scene,
        scene_index_id=scene_index_id,
        score_threshold=0.3,
    )
    shots = results.get_shots()
    stream_url = results.compile()
except InvalidRequestError as e:
    if "No results found" in str(e):
        shots = []
    else:
        raise
```

### 时间线编辑

**重要：** 在构建时间线之前始终验证时间戳：
- `start` 必须 >= 0（负值会被静默接受但会产生损坏的输出）
- `start` 必须 < `end`
- `end` 必须 <= `video.length`

```python
from videodb.timeline import Timeline
from videodb.asset import VideoAsset, TextAsset, TextStyle

timeline = Timeline(conn)
timeline.add_inline(VideoAsset(asset_id=video.id, start=10, end=30))
timeline.add_overlay(0, TextAsset(text="The End", duration=3, style=TextStyle(fontsize=36)))
stream_url = timeline.generate_stream()
```

### 转码视频（分辨率/质量更改）

```python
from videodb import TranscodeMode, VideoConfig, AudioConfig

# Change resolution, quality, or aspect ratio server-side
job_id = conn.transcode(
    source="https://example.com/video.mp4",
    callback_url="https://example.com/webhook",
    mode=TranscodeMode.economy,
    video_config=VideoConfig(resolution=720, quality=23, aspect_ratio="16:9"),
    audio_config=AudioConfig(mute=False),
)
```

### 重新调整宽高比（用于社交平台）

**警告：** `reframe()` 是一个慢速的服务器端操作。对于长视频，可能需要几分钟并可能超时。最佳实践：
- 尽可能使用 `start`/`end` 限制在短片段内
- 对于全长度视频，使用 `callback_url` 进行异步处理
- 先在 `Timeline` 上裁剪视频，然后对较短的结果进行重新调整

```python
from videodb import ReframeMode

# Always prefer reframing a short segment:
reframed = video.reframe(start=0, end=60, target="vertical", mode=ReframeMode.smart)

# Async reframe for full-length videos (returns None, result via webhook):
video.reframe(target="vertical", callback_url="https://example.com/webhook")

# Presets: "vertical" (9:16), "square" (1:1), "landscape" (16:9)
reframed = video.reframe(start=0, end=60, target="square")

# Custom dimensions
reframed = video.reframe(start=0, end=60, target={"width": 1280, "height": 720})
```

### 生成式媒体

```python
image = coll.generate_image(
    prompt="a sunset over mountains",
    aspect_ratio="16:9",
)
```

## 错误处理

```python
from videodb.exceptions import AuthenticationError, InvalidRequestError

try:
    conn = videodb.connect()
except AuthenticationError:
    print("Check your VIDEO_DB_API_KEY")

try:
    video = coll.upload(url="https://example.com/video.mp4")
except InvalidRequestError as e:
    print(f"Upload failed: {e}")
```

### 常见陷阱

| 场景 | 错误信息 | 解决方案 |
|----------|--------------|----------|
| 对已索引的视频再次索引 | `Spoken word index for video already exists` | 使用 `video.index_spoken_words(force=True)` 在已索引时跳过 |
| 场景索引已存在 | `Scene index with id XXXX already exists` | 使用 `re.search(r"id\s+([a-f0-9]+)", str(e))` 从错误中提取现有的 `scene_index_id` |
| 搜索无匹配结果 | `InvalidRequestError: No results found` | 捕获异常并视为空结果（`shots = []`） |
| Reframe 超时 | 长时间视频上无限阻塞 | 使用 `start`/`end` 限制片段，或传入 `callback_url` 进行异步处理 |
| Timeline 上出现负时间戳 | 静默产生损坏的流 | 在创建 `VideoAsset` 之前始终验证 `start >= 0` |
| `generate_video()` / `create_collection()` 失败 | `Operation not allowed` 或 `maximum limit` | 受计划限制的功能——告知用户有关计划限制的信息 |

## 示例

### 标准提示
- "启动桌面捕获，当密码字段出现时发出警报。"
- "录制我的会话，并在结束时生成可操作的摘要。"
- "接入此文件并返回一个可播放的流链接。"
- "索引此文件夹，找到所有包含人物的场景，返回时间戳。"
- "生成字幕，将其烧录进去，并添加轻柔的背景音乐。"
- "连接此 RTSP URL，当有人进入区域时发出警报。"

### 屏幕录制（桌面捕获）

使用 `ws_listener.py` 在录制会话期间捕获 WebSocket 事件。桌面捕获仅支持 **macOS**。

#### 快速开始

1. **选择状态目录**：`STATE_DIR="${VIDEODB_EVENTS_DIR:-$HOME/.local/state/videodb}"`
2. **启动监听器**：`VIDEODB_EVENTS_DIR="$STATE_DIR" python scripts/ws_listener.py --clear "$STATE_DIR" &`
3. **获取 WebSocket ID**：`cat "$STATE_DIR/videodb_ws_id"`
4. **运行捕获代码**（参见 reference/capture.md 了解完整工作流程）
5. **事件写入至**：`$STATE_DIR/videodb_events.jsonl`

每次开始新的捕获运行时使用 `--clear`，以防止过时的转录和视觉事件泄漏到新会话中。

#### 查询事件

```python
import json
import os
import time
from pathlib import Path

events_dir = Path(os.environ.get("VIDEODB_EVENTS_DIR", Path.home() / ".local" / "state" / "videodb"))
events_file = events_dir / "videodb_events.jsonl"
events = []

if events_file.exists():
    with events_file.open(encoding="utf-8") as handle:
        for line in handle:
            try:
                events.append(json.loads(line))
            except json.JSONDecodeError:
                continue

transcripts = [e["data"]["text"] for e in events if e.get("channel") == "transcript"]
cutoff = time.time() - 300
recent_visual = [
    e for e in events
    if e.get("channel") == "visual_index" and e["unix_ts"] > cutoff
]
```

## 附加文档

参考文档位于此 SKILL.md 文件同级的 `reference/` 目录中。如有需要，可使用 Glob 工具进行定位。

- [reference/api-reference.md](reference/api-reference.md) - 完整的 VideoDB Python SDK API 参考
- [reference/search.md](reference/search.md) - 视频搜索深度指南（语音搜索和基于场景的搜索）
- [reference/editor.md](reference/editor.md) - 时间线编辑、资源与合成
- [reference/streaming.md](reference/streaming.md) - HLS 流式传输和即时播放
- [reference/generative.md](reference/generative.md) - AI 驱动的媒体生成（图像、视频、音频）
- [reference/rtstream.md](reference/rtstream.md) - 直播流接入工作流程（RTSP/RTMP）
- [reference/rtstream-reference.md](reference/rtstream-reference.md) - RTStream SDK 方法和 AI 管道
- [reference/capture.md](reference/capture.md) - 桌面捕获工作流程
- [reference/capture-reference.md](reference/capture-reference.md) - 捕获 SDK 和 WebSocket 事件
- [reference/use-cases.md](reference/use-cases.md) - 常见视频处理模式与示例

**当 VideoDB 支持该操作时，请勿使用 ffmpeg、moviepy 或本地编码工具**。以下所有操作均由 VideoDB 在服务器端处理——裁剪、组合剪辑、叠加音频或音乐、添加字幕、文字/图像叠加、转码、分辨率更改、宽高比转换、按平台要求调整大小、转录和媒体生成。仅对于 reference/editor.md 中"局限性 (Limitations)"下列出的操作（转场、速度变化、裁剪/缩放、调色、音量混合）才回退到本地工具。

### 何时使用什么

| 问题 | VideoDB 解决方案 |
|---------|-----------------|
| 平台拒绝视频的宽高比或分辨率 | 使用 `VideoConfig` 的 `video.reframe()` 或 `conn.transcode()` |
| 需要为 Twitter/Instagram/TikTok 调整视频大小 | `video.reframe(target="vertical")` 或 `target="square"` |
| 需要更改分辨率（例如 1080p → 720p） | 使用 `VideoConfig(resolution=720)` 的 `conn.transcode()` |
| 需要在视频上叠加音频/音乐 | `Timeline` 上的 `AudioAsset` |
| 需要添加字幕 | `video.add_subtitle()` 或 `CaptionAsset` |
| 需要组合/裁剪剪辑 | `Timeline` 上的 `VideoAsset` |
| 需要生成画外音、音乐或音效 | `coll.generate_voice()`、`generate_music()`、`generate_sound_effect()` |

## 来源

此技能的参考资料已本地化存放在 `skills/videodb/reference/` 下。
请使用上述本地副本，而不是在运行时跟随外部仓库链接。
