# 生成式媒体指南 (Generative Media Guide)

VideoDB 提供由 AI 驱动的图像、视频、音乐、音效、语音和文本内容生成功能。所有生成方法都在 **Collection** (集合) 对象上。

## 前置条件 (Prerequisites)

在调用任何生成方法之前，你需要先建立一个连接 (connection) 和一个集合引用 (collection reference)：

```python
import videodb

conn = videodb.connect()
coll = conn.get_collection()
```

## 图像生成 (Image Generation)

通过文本提示 (prompt) 生成图像：

```python
image = coll.generate_image(
    prompt="a futuristic cityscape at sunset with flying cars",
    aspect_ratio="16:9",
)

# Access the generated image
print(image.id)
print(image.generate_url())  # returns a signed download URL
```

### generate_image 参数 (Parameters)

| 参数 | 类型 | 默认值 | 描述 |
|-----------|------|---------|-------------|
| `prompt` | `str` | 必填 | 要生成图像的文本描述 |
| `aspect_ratio` | `str` | `"1:1"` | 宽高比：`"1:1"`、`"9:16"`、`"16:9"`、`"4:3"` 或 `"3:4"` |
| `callback_url` | `str\|None` | `None` | 接收异步回调的 URL |

返回一个 `Image` 对象，包含 `.id`、`.name` 和 `.collection_id` 属性。对于生成的图像，`.url` 属性可能为 `None` — 请始终使用 `image.generate_url()` 获取可靠的签名下载 URL。

> **注意：** 与 `Video` 对象（使用 `.generate_stream()`）不同，`Image` 对象使用 `.generate_url()` 来获取图像 URL。`.url` 属性仅对部分图像类型（如缩略图）有值。

## 视频生成 (Video Generation)

通过文本提示生成短视频片段：

```python
video = coll.generate_video(
    prompt="a timelapse of a flower blooming in a garden",
    duration=5,
)

stream_url = video.generate_stream()
video.play()
```

### generate_video 参数 (Parameters)

| 参数 | 类型 | 默认值 | 描述 |
|-----------|------|---------|-------------|
| `prompt` | `str` | 必填 | 要生成视频的文本描述 |
| `duration` | `int` | `5` | 时长（秒），必须是整数值，范围为 5-8 |
| `callback_url` | `str\|None` | `None` | 接收异步回调的 URL |

返回一个 `Video` 对象。生成的视频会自动添加到集合中，可以像任何已上传的视频一样用于时间线 (timeline)、搜索和合成 (compilation)。

## 音频生成 (Audio Generation)

VideoDB 为不同的音频类型提供了三种独立的方法。

### 音乐 (Music)

根据文本描述生成背景音乐：

```python
music = coll.generate_music(
    prompt="upbeat electronic music with a driving beat, suitable for a tech demo",
    duration=30,
)

print(music.id)
```

| 参数 | 类型 | 默认值 | 描述 |
|-----------|------|---------|-------------|
| `prompt` | `str` | 必填 | 音乐的文本描述 |
| `duration` | `int` | `5` | 时长（秒） |
| `callback_url` | `str\|None` | `None` | 接收异步回调的 URL |

### 音效 (Sound Effects)

生成特定的音效：

```python
sfx = coll.generate_sound_effect(
    prompt="thunderstorm with heavy rain and distant thunder",
    duration=10,
)
```

| 参数 | 类型 | 默认值 | 描述 |
|-----------|------|---------|-------------|
| `prompt` | `str` | 必填 | 音效的文本描述 |
| `duration` | `int` | `2` | 时长（秒） |
| `config` | `dict` | `{}` | 额外配置 |
| `callback_url` | `str\|None` | `None` | 接收异步回调的 URL |

### 语音 / 文本转语音 (Voice / Text-to-Speech)

将文本转换为语音：

```python
voice = coll.generate_voice(
    text="Welcome to our product demo. Today we'll walk through the key features.",
    voice_name="Default",
)
```

| 参数 | 类型 | 默认值 | 描述 |
|-----------|------|---------|-------------|
| `text` | `str` | 必填 | 要转换为语音的文本 |
| `voice_name` | `str` | `"Default"` | 使用的语音 |
| `config` | `dict` | `{}` | 额外配置 |
| `callback_url` | `str\|None` | `None` | 接收异步回调的 URL |

以上三种音频方法均返回一个 `Audio` 对象，包含 `.id`、`.name`、`.length` 和 `.collection_id`。

## 文本生成 / LLM 集成 (Text Generation / LLM Integration)

使用 `coll.generate_text()` 运行 LLM 分析。这是一个**集合级别 (Collection-level)** 的方法——将任何上下文（转写文本、描述）直接传入 prompt 字符串中。

```python
# Get transcript from a video first
transcript_text = video.get_transcript_text()

# Generate analysis using collection LLM
result = coll.generate_text(
    prompt=f"Summarize the key points discussed in this video:\n{transcript_text}",
    model_name="pro",
)

print(result["output"])
```

### generate_text 参数 (Parameters)

| 参数 | 类型 | 默认值 | 描述 |
|-----------|------|---------|-------------|
| `prompt` | `str` | 必填 | 包含上下文的 LLM 提示 |
| `model_name` | `str` | `"basic"` | 模型级别：`"basic"`、`"pro"` 或 `"ultra"` |
| `response_type` | `str` | `"text"` | 响应格式：`"text"` 或 `"json"` |

返回一个包含 `output` 键的字典 (`dict`)。当 `response_type="text"` 时，`output` 为字符串 (`str`)。当 `response_type="json"` 时，`output` 为字典 (`dict`)。

```python
result = coll.generate_text(prompt="Summarize this", model_name="pro")
print(result["output"])  # access the actual text/dict
```

### 使用 LLM 分析场景 (Analyze Scenes with LLM)

将场景提取 (scene extraction) 与文本生成相结合：

```python
from videodb import SceneExtractionType

# First index scenes
scenes = video.index_scenes(
    extraction_type=SceneExtractionType.time_based,
    extraction_config={"time": 10},
    prompt="Describe the visual content in this scene.",
)

# Get transcript for spoken context
transcript_text = video.get_transcript_text()
scene_descriptions = []
for scene in scenes:
    if isinstance(scene, dict):
        description = scene.get("description") or scene.get("summary")
    else:
        description = getattr(scene, "description", None) or getattr(scene, "summary", None)
    scene_descriptions.append(description or str(scene))

scenes_text = "\n".join(scene_descriptions)

# Analyze with collection LLM
result = coll.generate_text(
    prompt=(
        f"Given this video transcript:\n{transcript_text}\n\n"
        f"And these visual scene descriptions:\n{scenes_text}\n\n"
        "Based on the spoken and visual content, describe the main topics covered."
    ),
    model_name="pro",
)
print(result["output"])
```

## 配音与翻译 (Dubbing and Translation)

### 为视频配音 (Dub a Video)

使用集合方法将视频配音成另一种语言：

```python
dubbed_video = coll.dub_video(
    video_id=video.id,
    language_code="es",  # Spanish
)

dubbed_video.play()
```

### dub_video 参数 (Parameters)

| 参数 | 类型 | 默认值 | 描述 |
|-----------|------|---------|-------------|
| `video_id` | `str` | 必填 | 要配音的视频 ID |
| `language_code` | `str` | 必填 | 目标语言代码（例如 `"es"`、`"fr"`、`"de"`） |
| `callback_url` | `str\|None` | `None` | 接收异步回调的 URL |

返回一个包含配音内容的 `Video` 对象。

### 翻译转写文本 (Translate Transcript)

在不配音的情况下翻译视频的转写文本 (transcript)：

```python
translated = video.translate_transcript(
    language="Spanish",
    additional_notes="Use formal tone",
)

for entry in translated:
    print(entry)
```

**支持的语言 (Supported languages)** 包括：`en`、`es`、`fr`、`de`、`it`、`pt`、`ja`、`ko`、`zh`、`hi`、`ar` 等。

## 完整工作流示例 (Complete Workflow Examples)

### 为视频生成旁白 (Generate Narration for a Video)

```python
import videodb

conn = videodb.connect()
coll = conn.get_collection()
video = coll.get_video("your-video-id")

# Get transcript
transcript_text = video.get_transcript_text()

# Generate narration script using collection LLM
result = coll.generate_text(
    prompt=(
        f"Write a professional narration script for this video content:\n"
        f"{transcript_text[:2000]}"
    ),
    model_name="pro",
)
script = result["output"]

# Convert script to speech
narration = coll.generate_voice(text=script)
print(f"Narration audio: {narration.id}")
```

### 通过提示生成缩略图 (Generate Thumbnail from Prompt)

```python
thumbnail = coll.generate_image(
    prompt="professional video thumbnail showing data analytics dashboard, modern design",
    aspect_ratio="16:9",
)
print(f"Thumbnail URL: {thumbnail.generate_url()}")
```

### 为视频添加生成的音乐 (Add Generated Music to Video)

```python
import videodb
from videodb.timeline import Timeline
from videodb.asset import VideoAsset, AudioAsset

conn = videodb.connect()
coll = conn.get_collection()
video = coll.get_video("your-video-id")

# Generate background music
music = coll.generate_music(
    prompt="calm ambient background music for a tutorial video",
    duration=60,
)

# Build timeline with video + music overlay
timeline = Timeline(conn)
timeline.add_inline(VideoAsset(asset_id=video.id))
timeline.add_overlay(0, AudioAsset(asset_id=music.id, disable_other_tracks=False))

stream_url = timeline.generate_stream()
print(f"Video with music: {stream_url}")
```

### 结构化 JSON 输出 (Structured JSON Output)

```python
transcript_text = video.get_transcript_text()

result = coll.generate_text(
    prompt=(
        f"Given this transcript:\n{transcript_text}\n\n"
        "Return a JSON object with keys: summary, topics (array), action_items (array)."
    ),
    model_name="pro",
    response_type="json",
)

# result["output"] is a dict when response_type="json"
print(result["output"]["summary"])
print(result["output"]["topics"])
```

## 提示与技巧 (Tips)

- **生成的内容是持久的 (Generated media is persistent)**：所有生成的内容都存储在你的集合中，可以重复使用。
- **三种音频方法 (Three audio methods)**：使用 `generate_music()` 生成背景音乐、`generate_sound_effect()` 生成音效、`generate_voice()` 进行文本转语音。没有统一的 `generate_audio()` 方法。
- **文本生成是集合级别的 (Text generation is collection-level)**：`coll.generate_text()` 不会自动访问视频内容。需要通过 `video.get_transcript_text()` 获取转写文本，并将其传入 prompt 中。
- **模型级别 (Model tiers)**：`"basic"` 速度最快，`"pro"` 较均衡，`"ultra"` 质量最高。大多数分析任务建议使用 `"pro"`。
- **组合多种生成类型 (Combine generation types)**：生成图像用于叠加层、音乐用于背景、语音用于旁白，然后使用时间线 (timeline) 进行合成（参见 [editor.md](editor.md)）。
- **提示词质量至关重要 (Prompt quality matters)**：描述性、具体的提示词在所有生成类型中都能产生更好的结果。
- **图像的宽高比 (Aspect ratios for images)**：可从 `"1:1"`、`"9:16"`、`"16:9"`、`"4:3"` 或 `"3:4"` 中选择。
