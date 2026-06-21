---
name: videodb
description: 视频和音频的显示、理解与操作。显示：从本地文件、URL、RTSP/实时流或实时桌面录制获取内容，返回实时上下文和可播放的流链接。理解：提取帧，构建视觉/语义/时间索引，通过时间戳和自动剪辑搜索关键时刻。操作：执行转码与标准化（编解码器、帧率、分辨率、宽高比）、时间轴编辑（字幕、文本/图像叠加、品牌标识、音频叠加、配音、翻译）、媒体资产生成（图像、音频、视频），以及针对实时流或桌面捕获事件的实时告警。
origin: ECC
allowed-tools: Read Grep Glob Bash(python:*)
argument-hint: "[task description]"
translated_from: SKILL.md
translated_at: 2026-06-21
---

# VideoDB 技能

**视频、实时流、桌面会话的感知 + 记忆 + 操作。**

## 使用场景

### 桌面感知

* 开始/停止**桌面会话**，捕获**屏幕、麦克风和系统音频**
* 流式传输**实时上下文**，保存**分段会话记忆**
* 针对所说的内容和屏幕上发生的事情执行**实时告警/触发器**
* 生成**会话摘要**、可搜索的时间轴和**可播放的证据链接**

### 视频摄取 + 流式传输

* 摄取**文件或 URL**，返回**可播放的 Web 流链接**
* 转码/标准化：**编解码器、比特率、帧率、分辨率、宽高比**

### 索引 + 搜索（时间戳 + 证据）

* 构建**视觉**、**语音**和**关键词**索引
* 通过**时间戳**和**可播放的证据**搜索并返回精确的时刻
* 从搜索结果中自动创建**剪辑**

### 时间轴编辑 + 生成

* 字幕：**生成**、**翻译**、**烧录**
* 叠加：**文本/图片/品牌标志**、动态字幕
* 音频：**背景音乐**、**旁白**、**配音**
* 通过**时间轴操作**进行程序化合成和导出

### 实时流（RTSP）+ 监控

* 连接到**RTSP/实时流**
* 执行**实时视觉和语音理解**，为监控工作流触发**事件/告警**

## 工作原理

### 常见输入

* 本地**文件路径**、公开**URL**或**RTSP URL**
* 桌面捕获请求：**开始 / 停止 / 会话摘要生成**
* 目标操作：获取理解上下文、转码规格、索引规格、搜索查询、剪辑范围、时间轴编辑、告警规则

### 常见输出

* **流 URL**
* 带**时间戳**和**证据链接**的搜索结果
* 生成的资产：字幕、音频、图像、剪辑
* 针对实时流的**事件/告警负载**
* 桌面**会话摘要**和记忆条目

### Python 代码执行

在执行 VideoDB 代码之前，先切换到项目目录并加载环境变量：

```python
from dotenv import load_dotenv
load_dotenv(".env")

import videodb
conn = videodb.connect()
```

这将从以下位置读取 `VIDEO_DB_API_KEY`：

1. 环境变量（如果已导出）
2. 项目当前目录下的 `.env` 文件

如果缺少密钥，`videodb.connect()` 会自动抛出 `AuthenticationError`。

如果简短的內联命令足够，则不要编写脚本文件。

编写内联 Python (`python -c "..."`) 时，始终使用格式正确的代码——用分号分隔语句，保持可读性。如果语句大约超过 3 条，请使用 heredoc：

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

当用户要求"设置 videodb"等时：

### 1. 安装 SDK

```bash
pip install "videodb[capture]" python-dotenv
```

如果在 Linux 上 `videodb[capture]` 安装失败，则在不带捕获扩展的情况下安装：

```bash
pip install videodb python-dotenv
```

### 2. 配置 API 密钥

用户需要**通过以下任一方式**设置 `VIDEO_DB_API_KEY`：

* **在终端中导出**（在启动 Claude 之前）：`export VIDEO_DB_API_KEY=your-key`
* **项目中的 `.env` 文件**：将 `VIDEO_DB_API_KEY=your-key` 保存在项目的 `.env` 文件中

免费获取 API 密钥请访问 [console.videodb.io](https://console.videodb.io)（无需信用卡，50 次免费上传）。

**不要**自行读取、写入或处理 API 密钥。始终让用户自行设置。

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

### 转录 + 字幕

```python
# force=True 可在视频已索引时跳过错误
video.index_spoken_words(force=True)
text = video.get_transcript_text()
stream_url = video.add_subtitle()
```

### 视频内搜索

```python
from videodb.exceptions import InvalidRequestError

video.index_spoken_words(force=True)

# search() 在未找到结果时抛出 InvalidRequestError。
# 始终使用 try/except 包裹，并将 "No results found" 视为空结果。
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

# index_scenes() 没有 force 参数——如果场景索引已存在则会抛出错误。
# 从错误中提取已有的索引 ID。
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

# 使用 score_threshold 过滤低相关性噪声（建议：0.3 以上）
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

### 时间轴编辑

**重要提示：** 在构建时间轴之前，务必先验证时间戳：

* `start` 必须 >= 0（负值虽然会被静默接受，但会产生损坏的输出）
* `start` 必须小于 `end`
* `end` 必须小于等于 `video.length`

```python
from videodb.timeline import Timeline
from videodb.asset import VideoAsset, TextAsset, TextStyle

timeline = Timeline(conn)
timeline.add_inline(VideoAsset(asset_id=video.id, start=10, end=30))
timeline.add_overlay(0, TextAsset(text="The End", duration=3, style=TextStyle(fontsize=36)))
stream_url = timeline.generate_stream()
```

### 视频转码（更改分辨率/质量）

```python
from videodb import TranscodeMode, VideoConfig, AudioConfig

# 在服务端更改分辨率、质量或宽高比
job_id = conn.transcode(
    source="https://example.com/video.mp4",
    callback_url="https://example.com/webhook",
    mode=TranscodeMode.economy,
    video_config=VideoConfig(resolution=720, quality=23, aspect_ratio="16:9"),
    audio_config=AudioConfig(mute=False),
)
```

### 调整宽高比（适用于社交平台）

**警告：** `reframe()` 是一个较慢的服务端操作。长视频可能需要几分钟，有可能超时。最佳实践：

* 尽可能使用 `start`/`end` 限制为短片段
* 对于全长视频，使用 `callback_url` 进行异步处理
* 首先使用 `Timeline` 裁剪视频，然后调整短结果的宽高比

```python
from videodb import ReframeMode

# 始终优先调整短片段：
reframed = video.reframe(start=0, end=60, target="vertical", mode=ReframeMode.smart)

# 全长视频的异步裁切（返回 None，结果通过 webhook 返回）：
video.reframe(target="vertical", callback_url="https://example.com/webhook")

# 预设："vertical" (9:16)、"square" (1:1)、"landscape" (16:9)
reframed = video.reframe(start=0, end=60, target="square")

# 自定义尺寸
reframed = video.reframe(start=0, end=60, target={"width": 1280, "height": 720})
```

### 生成媒体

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

### 常见问题

| 场景 | 错误消息 | 解决方案 |
|----------|--------------|----------|
| 对已索引的视频进行索引 | `Spoken word index for video already exists` | 使用 `video.index_spoken_words(force=True)` 跳过已索引状态 |
| 场景索引已存在 | `Scene index with id XXXX already exists` | 使用 `re.search(r"id\s+([a-f0-9]+)", str(e))` 从错误中提取已有的 `scene_index_id` |
| 无搜索结果 | `InvalidRequestError: No results found` | 捕获异常并当作空结果处理 (`shots = []`) |
| 宽高比调整超时 | 长视频无限阻塞 | 使用 `start`/`end` 限制片段，或传入 `callback_url` 进行异步处理 |
| 时间轴上的负时间戳 | 静默生成损坏的流 | 在创建 `VideoAsset` 之前始终验证 `start >= 0` |
| `generate_video()` / `create_collection()` 失败 | `Operation not allowed` 或 `maximum limit` | 套餐限制功能——通知用户套餐限制 |

## 示例

### 标准提示词

* "开始桌面捕获，并在密码字段出现时发出告警。"
* "录制会话并在结束时生成可操作的摘要。"
* "摄取此文件并返回可播放的流链接。"
* "索引此文件夹，找到所有包含人物的场景，并返回时间戳。"
* "生成并烧录字幕，添加轻柔的背景音乐。"
* "连接到此 RTSP URL，并在有人进入区域时发出告警。"

### 屏幕录制（桌面捕获）

使用 `ws_listener.py` 在录制会话期间捕获 WebSocket 事件。桌面捕获仅支持 **macOS**。

#### 快速开始

1. **选择状态目录**：`STATE_DIR="${VIDEODB_EVENTS_DIR:-$HOME/.local/state/videodb}"`
2. **启动监听器**：`VIDEODB_EVENTS_DIR="$STATE_DIR" python scripts/ws_listener.py --clear "$STATE_DIR" &`
3. **获取 WebSocket ID**：`cat "$STATE_DIR/videodb_ws_id"`
4. **执行捕获代码**（完整工作流请参考 reference/capture.md）
5. **事件写入位置**：`$STATE_DIR/videodb_events.jsonl`

在开始新的捕获运行时始终使用 `--clear`，以防止旧的转录和视觉事件泄漏到新会话中。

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

参考文档位于此 SKILL.md 文件同级目录下的 `reference/` 目录中。根据需要可使用 Glob 工具查找。

* [reference/api-reference.md](reference/api-reference.md) - 完整 VideoDB Python SDK API 参考
* [reference/search.md](reference/search.md) - 视频搜索详细指南（语音和场景搜索）
* [reference/editor.md](reference/editor.md) - 时间轴编辑、资产和合成
* [reference/streaming.md](reference/streaming.md) - HLS 流式传输和即时播放
* [reference/generative.md](reference/generative.md) - AI 驱动的媒体生成（图像、视频、音频）
* [reference/rtstream.md](reference/rtstream.md) - 实时流摄取工作流（RTSP/RTMP）
* [reference/rtstream-reference.md](reference/rtstream-reference.md) - RTStream SDK 方法和 AI 流水线
* [reference/capture.md](reference/capture.md) - 桌面捕获工作流
* [reference/capture-reference.md](reference/capture-reference.md) - Capture SDK 和 WebSocket 事件
* [reference/use-cases.md](reference/use-cases.md) - 常见视频处理模式和示例

**如果 VideoDB 支持某项操作，则不要使用 ffmpeg、moviepy 或本地编码工具。** 以下所有操作均由 VideoDB 在服务端处理——裁剪、合并剪辑、叠加音频或音乐、添加字幕、文本/图像叠加、转码、分辨率更改、宽高比转换、按平台要求调整大小、转录、媒体生成。仅在 reference/editor.md 的"限制"部分列出的操作（转场、变速、裁剪/缩放、调色、音量混音）时才回退到本地工具。

### 应该使用什么

| 问题 | VideoDB 解决方案 |
|---------|-----------------|
| 平台拒绝视频的宽高比或分辨率 | 使用 `VideoConfig` 的 `video.reframe()` 或 `conn.transcode()` |
| 需要为 Twitter/Instagram/TikTok 调整视频大小 | `video.reframe(target="vertical")` 或 `target="square"` |
| 需要更改分辨率（例如：1080p → 720p） | 使用 `VideoConfig(resolution=720)` 的 `conn.transcode()` |
| 需要在视频上叠加音频/音乐 | 在 `Timeline` 中使用 `AudioAsset` |
| 需要添加字幕 | `video.add_subtitle()` 或 `CaptionAsset` |
| 需要合并/裁剪剪辑 | 在 `Timeline` 中使用 `VideoAsset` |
| 需要生成旁白、音乐或音效 | `coll.generate_voice()`、`generate_music()`、`generate_sound_effect()` |

## 来源

此技能的参考资料位于 `skills/videodb/reference/` 目录下，为本地提供。
请使用以上本地副本，而不要在运行时访问外部仓库链接。

**维护者：** [VideoDB](https://www.videodb.io/)
