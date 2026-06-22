---
name: fal-ai-media
description: 通过 fal.ai MCP 统一生成媒体内容 — 图像、视频和音频。涵盖 text-to-image（文生图，Nano Banana）、text/image-to-video（文/图生视频，Seedance、Kling、Veo 3）、text-to-speech（文生语音，CSM-1B）和 video-to-audio（视频转音频，ThinkSound）。当用户希望使用 AI 生成图像、视频或音频时使用。
metadata:
  origin: ECC
translated_from: fal-ai-media/SKILL.md
translated_at: 2026-06-22
---

# fal.ai 媒体生成

> **易过时的技能。** fal.ai 的模型 ID、定价、输入参数和 MCP 工具名称变化很快。
> 在承诺具体模型、参数、输出格式或成本之前，请先搜索或获取最新的模型元数据。

通过 fal.ai 模型（经由 MCP）生成图像、视频和音频。

## 何时激活

- 用户希望根据文本提示（prompt）生成图像
- 从文本或图像创建视频
- 生成语音、音乐或音效
- 任意媒体生成任务
- 用户说出"生成图像"、"创建视频"、"文生语音"、"制作缩略图"等类似指令

## MCP 要求

必须配置 fal.ai MCP 服务器。添加到 `~/.claude.json`：

```json
"fal-ai": {
  "command": "npx",
  "args": ["-y", "fal-ai-mcp-server"],
  "env": { "FAL_KEY": "YOUR_FAL_KEY_HERE" }
}
```

在 [fal.ai](https://fal.ai) 获取 API 密钥。

## MCP 工具

fal.ai MCP 提供以下工具：
- `search` — 按关键词搜索可用模型
- `find` — 获取模型详情和参数
- `generate` — 用指定参数运行模型
- `result` — 检查异步生成状态
- `status` — 检查任务状态
- `cancel` — 取消正在运行的任务
- `estimate_cost` — 估算生成成本
- `models` — 列出热门模型
- `upload` — 上传文件作为输入

---

## 图像生成

### Nano Banana 2（快速版）
适用于：快速迭代、草稿、文生图（text-to-image）、图像编辑。

```
generate(
  app_id: "fal-ai/nano-banana-2",
  input_data: {
    "prompt": "a futuristic cityscape at sunset, cyberpunk style",
    "image_size": "landscape_16_9",
    "num_images": 1,
    "seed": 42
  }
)
```

### Nano Banana Pro（高保真版）
适用于：生产级图像、写实风格、排版、详细提示。

```
generate(
  app_id: "fal-ai/nano-banana-pro",
  input_data: {
    "prompt": "professional product photo of wireless headphones on marble surface, studio lighting",
    "image_size": "square",
    "num_images": 1,
    "guidance_scale": 7.5
  }
)
```

### 通用图像参数

| 参数 | 类型 | 可选值 | 说明 |
|-------|------|---------|-------|
| `prompt` | string | 必填 | 描述你想要的内容 |
| `image_size` | string | `square`、`portrait_4_3`、`landscape_16_9`、`portrait_16_9`、`landscape_4_3` | 宽高比 |
| `num_images` | number | 1-4 | 生成数量 |
| `seed` | number | 任意整数 | 结果可复现性 |
| `guidance_scale` | number | 1-20 | 提示遵循程度（值越大越严格遵循） |

### 图像编辑
使用 Nano Banana 2 配合输入图像进行 inpainting（局部重绘）、outpainting（扩展绘制）或风格迁移：

```
# First upload the source image
upload(file_path: "/path/to/image.png")

# Then generate with image input
generate(
  app_id: "fal-ai/nano-banana-2",
  input_data: {
    "prompt": "same scene but in watercolor style",
    "image_url": "<uploaded_url>",
    "image_size": "landscape_16_9"
  }
)
```

---

## 视频生成

### Seedance 1.0 Pro（字节跳动）
适用于：文生视频（text-to-video）、图生视频（image-to-video），运动质量高。

```
generate(
  app_id: "fal-ai/seedance-1-0-pro",
  input_data: {
    "prompt": "a drone flyover of a mountain lake at golden hour, cinematic",
    "duration": "5s",
    "aspect_ratio": "16:9",
    "seed": 42
  }
)
```

### Kling Video v3 Pro
适用于：文/图生视频，支持原生音频生成。

```
generate(
  app_id: "fal-ai/kling-video/v3/pro",
  input_data: {
    "prompt": "ocean waves crashing on a rocky coast, dramatic clouds",
    "duration": "5s",
    "aspect_ratio": "16:9"
  }
)
```

### Veo 3（Google DeepMind）
适用于：带生成音效的视频，视觉质量高。

```
generate(
  app_id: "fal-ai/veo-3",
  input_data: {
    "prompt": "a bustling Tokyo street market at night, neon signs, crowd noise",
    "aspect_ratio": "16:9"
  }
)
```

### 图生视频（Image-to-Video）
从已有图像开始生成：

```
generate(
  app_id: "fal-ai/seedance-1-0-pro",
  input_data: {
    "prompt": "camera slowly zooms out, gentle wind moves the trees",
    "image_url": "<uploaded_image_url>",
    "duration": "5s"
  }
)
```

### 视频参数

| 参数 | 类型 | 可选值 | 说明 |
|-------|------|---------|-------|
| `prompt` | string | 必填 | 描述视频内容 |
| `duration` | string | `"5s"`、`"10s"` | 视频时长 |
| `aspect_ratio` | string | `"16:9"`、`"9:16"`、`"1:1"` | 画面比例 |
| `seed` | number | 任意整数 | 结果可复现性 |
| `image_url` | string | URL | 图生视频的源图像地址 |

---

## 音频生成

### CSM-1B（对话式语音）
文生语音（text-to-speech），自然流畅的对话质量。

```
generate(
  app_id: "fal-ai/csm-1b",
  input_data: {
    "text": "Hello, welcome to the demo. Let me show you how this works.",
    "speaker_id": 0
  }
)
```

### ThinkSound（视频转音频）
根据视频内容生成匹配的音频。

```
generate(
  app_id: "fal-ai/thinksound",
  input_data: {
    "video_url": "<video_url>",
    "prompt": "ambient forest sounds with birds chirping"
  }
)
```

### ElevenLabs（通过 API 使用，无 MCP）
需要专业语音合成时，直接使用 ElevenLabs：

```python
import os
import requests

resp = requests.post(
    "https://api.elevenlabs.io/v1/text-to-speech/<voice_id>",
    headers={
        "xi-api-key": os.environ["ELEVENLABS_API_KEY"],
        "Content-Type": "application/json"
    },
    json={
        "text": "Your text here",
        "model_id": "eleven_turbo_v2_5",
        "voice_settings": {"stability": 0.5, "similarity_boost": 0.75}
    }
)
with open("output.mp3", "wb") as f:
    f.write(resp.content)
```

### VideoDB 生成式音频
如果已配置 VideoDB，可使用其生成式音频：

```python
# Voice generation
audio = coll.generate_voice(text="Your narration here", voice="alloy")

# Music generation
music = coll.generate_music(prompt="upbeat electronic background music", duration=30)

# Sound effects
sfx = coll.generate_sound_effect(prompt="thunder crack followed by rain")
```

---

## 成本估算

生成前先检查预估成本：

```
estimate_cost(
  estimate_type: "unit_price",
  endpoints: {
    "fal-ai/nano-banana-pro": {
      "unit_quantity": 1
    }
  }
)
```

## 模型发现

按任务查找模型：

```
search(query: "text to video")
find(endpoint_ids: ["fal-ai/seedance-1-0-pro"])
models()
```

## 提示技巧

- 使用 `seed` 参数在迭代提示时可复现相同结果
- 先用低成本模型（Nano Banana 2）迭代提示（prompt），定稿后再切到 Pro 版
- 视频提示要描述性强但简洁——重点描绘运动和场景
- 图生视频（image-to-video）比纯文生视频（text-to-video）结果更可控
- 运行昂贵的视频生成前，先用 `estimate_cost` 检查成本

## 相关技能

- `videodb` — 视频处理、编辑和流式传输
- `video-editing` — AI 驱动的视频编辑工作流
- `content-engine` — 社交媒体内容创作
