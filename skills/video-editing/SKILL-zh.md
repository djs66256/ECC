---
name: video-editing
description: 用于剪辑、组织和增强真实拍摄素材的 AI 辅助视频编辑工作流。涵盖从原始素材到 FFmpeg、Remotion、ElevenLabs、fal.ai 以及最终在 Descript 或 CapCut 中精修的完整流程。当用户想要编辑视频、剪辑素材、创建 vlog 或制作视频内容时使用。
metadata:
  origin: ECC
  translated_from: en
  translated_at: 2026-06-22
---

# 视频编辑 (Video Editing)

针对真实拍摄素材的 AI 辅助剪辑。不是根据提示生成内容。快速剪辑现有视频。

## 何时激活 (When to Activate)

- 用户想要编辑、剪辑或组织视频素材
- 将长录制内容转换为短视频
- 从原始素材构建 vlog、教程或演示视频
- 为现有视频添加叠加层、字幕、音乐或旁白
- 为不同平台（YouTube、TikTok、Instagram）重新调整视频尺寸
- 用户提到"编辑视频"、"剪辑素材"、"制作 vlog"或"视频工作流"

## 核心理念 (Core Thesis)

AI 视频编辑的价值在于，当你不再要求它创建完整的视频，而是用它来压缩、组织和增强真实素材时。其价值不在于生成，而在于压缩。

## 管线 (The Pipeline)

```
Screen Studio / raw footage
  → Claude / Codex
  → FFmpeg
  → Remotion
  → ElevenLabs / fal.ai
  → Descript or CapCut
```

每一层都有特定的职责。不要跳过任何层。不要试图让一个工具完成所有工作。

## 第一层：拍摄 (Capture) — Screen Studio / 原始素材 (Raw Footage)

收集源素材：
- **Screen Studio**：精致的屏幕录制，适用于应用演示、编码过程、浏览器工作流
- **Raw camera footage**：vlog 素材、访谈、活动录制
- **Desktop capture via VideoDB**：带实时上下文的会话录制（参见 `videodb` 技能）

输出：准备好进行整理的原始文件。

## 第二层：组织 (Organization) — Claude / Codex

使用 Claude Code 或 Codex 来：
- **转录和标注 (Transcribe and label)**：生成转录稿，识别主题和话题
- **规划结构 (Plan structure)**：决定保留什么、剪掉什么、以何种顺序呈现
- **识别无效片段 (Identify dead sections)**：发现停顿、离题、重复拍摄
- **生成剪辑决策表 (Generate edit decision list)**：剪辑时间戳、保留的片段
- **搭建 FFmpeg 和 Remotion 代码 (Scaffold FFmpeg and Remotion code)**：生成命令和合成组件

```
Example prompt:
"Here's the transcript of a 4-hour recording. Identify the 8 strongest segments
for a 24-minute vlog. Give me FFmpeg cut commands for each segment."
```

这一层关乎结构，而非最终的创意品味。

## 第三层：确定性剪辑 (Deterministic Cuts) — FFmpeg

FFmpeg 处理枯燥但关键的工作：分割、修剪、拼接和预处理。

### 按时间戳提取片段 (Extract segment by timestamp)

```bash
ffmpeg -i raw.mp4 -ss 00:12:30 -to 00:15:45 -c copy segment_01.mp4
```

### 根据剪辑决策表批量剪辑 (Batch cut from edit decision list)

```bash
#!/bin/bash
# cuts.txt: start,end,label
while IFS=, read -r start end label; do
  ffmpeg -i raw.mp4 -ss "$start" -to "$end" -c copy "segments/${label}.mp4"
done < cuts.txt
```

### 拼接片段 (Concatenate segments)

```bash
# Create file list
for f in segments/*.mp4; do echo "file '$f'"; done > concat.txt
ffmpeg -f concat -safe 0 -i concat.txt -c copy assembled.mp4
```

### 创建代理文件以加快剪辑速度 (Create proxy for faster editing)

```bash
ffmpeg -i raw.mp4 -vf "scale=960:-2" -c:v libx264 -preset ultrafast -crf 28 proxy.mp4
```

### 提取音频用于转录 (Extract audio for transcription)

```bash
ffmpeg -i raw.mp4 -vn -acodec pcm_s16le -ar 16000 audio.wav
```

### 标准化音频电平 (Normalize audio levels)

```bash
ffmpeg -i segment.mp4 -af loudnorm=I=-16:TP=-1.5:LRA=11 -c:v copy normalized.mp4
```

## 第四层：可编程合成 (Programmable Composition) — Remotion

Remotion 将剪辑问题转化为可组合的代码。用于处理传统编辑器让人头疼的事情：

### 何时使用 Remotion (When to use Remotion)

- 叠加层 (Overlays)：文字、图片、品牌标识、下三分之一标题
- 数据可视化 (Data visualizations)：图表、统计数字、动画数字
- 动态图形 (Motion graphics)：转场、解说动画
- 可组合场景 (Composable scenes)：跨视频的可复用模板
- 产品演示 (Product demos)：带标注的截图、界面高亮

### 基本的 Remotion 合成 (Basic Remotion composition)

```tsx
import { AbsoluteFill, Sequence, Video, useCurrentFrame } from "remotion";

export const VlogComposition: React.FC = () => {
  const frame = useCurrentFrame();

  return (
    <AbsoluteFill>
      {/* Main footage */}
      <Sequence from={0} durationInFrames={300}>
        <Video src="/segments/intro.mp4" />
      </Sequence>

      {/* Title overlay */}
      <Sequence from={30} durationInFrames={90}>
        <AbsoluteFill style={{
          justifyContent: "center",
          alignItems: "center",
        }}>
          <h1 style={{
            fontSize: 72,
            color: "white",
            textShadow: "2px 2px 8px rgba(0,0,0,0.8)",
          }}>
            The AI Editing Stack
          </h1>
        </AbsoluteFill>
      </Sequence>

      {/* Next segment */}
      <Sequence from={300} durationInFrames={450}>
        <Video src="/segments/demo.mp4" />
      </Sequence>
    </AbsoluteFill>
  );
};
```

### 渲染输出 (Render output)

```bash
npx remotion render src/index.ts VlogComposition output.mp4
```

详细模式和 API 参考请查阅 [Remotion 文档](https://www.remotion.dev/docs)。

## 第五层：生成式素材 (Generated Assets) — ElevenLabs / fal.ai

只生成你需要的部分。不要生成完整的视频。

### 使用 ElevenLabs 生成旁白 (Voiceover with ElevenLabs)

```python
import os
import requests

resp = requests.post(
    f"https://api.elevenlabs.io/v1/text-to-speech/{voice_id}",
    headers={
        "xi-api-key": os.environ["ELEVENLABS_API_KEY"],
        "Content-Type": "application/json"
    },
    json={
        "text": "Your narration text here",
        "model_id": "eleven_turbo_v2_5",
        "voice_settings": {"stability": 0.5, "similarity_boost": 0.75}
    }
)
with open("voiceover.mp3", "wb") as f:
    f.write(resp.content)
```

### 使用 fal.ai 生成音乐和音效 (Music and SFX with fal.ai)

使用 `fal-ai-media` 技能来：
- 生成背景音乐
- 生成音效 (ThinkSound 模型的视频到音频转换)
- 生成转场音效

### 使用 fal.ai 生成视觉素材 (Generated visuals with fal.ai)

用于生成不存在的插入镜头、缩略图或 B-roll 素材：
```
generate(app_id: "fal-ai/nano-banana-pro", input_data: {
  "prompt": "professional thumbnail for tech vlog, dark background, code on screen",
  "image_size": "landscape_16_9"
})
```

### VideoDB 生成式音频 (VideoDB generative audio)

如果已配置 VideoDB：
```python
voiceover = coll.generate_voice(text="Narration here", voice="alloy")
music = coll.generate_music(prompt="lo-fi background for coding vlog", duration=120)
sfx = coll.generate_sound_effect(prompt="subtle whoosh transition")
```

## 第六层：最终精修 (Final Polish) — Descript / CapCut

最后一层由人工完成。使用传统编辑器来处理：
- **节奏 (Pacing)**：调整感觉太快或太慢的剪辑点
- **字幕 (Captions)**：自动生成后手动校对
- **调色 (Color grading)**：基础校色和氛围调整
- **最终混音 (Final audio mix)**：平衡旁白、音乐和音效的电平
- **导出 (Export)**：平台特定的格式和质量设置

这是品味发挥作用的地方。AI 清除重复性的工作。你来做出最终决定。

## 社交媒体适配 (Social Media Reframing)

不同平台需要不同的宽高比：

| 平台 | 宽高比 (Aspect Ratio) | 分辨率 (Resolution) |
|----------|-------------|------------|
| YouTube | 16:9 | 1920x1080 |
| TikTok / Reels | 9:16 | 1080x1920 |
| Instagram Feed | 1:1 | 1080x1080 |
| X / Twitter | 16:9 or 1:1 | 1280x720 or 720x720 |

### 使用 FFmpeg 调整尺寸 (Reframe with FFmpeg)

```bash
# 16:9 to 9:16 (center crop)
ffmpeg -i input.mp4 -vf "crop=ih*9/16:ih,scale=1080:1920" vertical.mp4

# 16:9 to 1:1 (center crop)
ffmpeg -i input.mp4 -vf "crop=ih:ih,scale=1080:1080" square.mp4
```

### 使用 VideoDB 调整尺寸 (Reframe with VideoDB)

```python
from videodb import ReframeMode

# Smart reframe (AI-guided subject tracking)
reframed = video.reframe(start=0, end=60, target="vertical", mode=ReframeMode.smart)
```

## 场景检测与自动剪辑 (Scene Detection and Auto-Cut)

### FFmpeg 场景检测 (FFmpeg scene detection)

```bash
# Detect scene changes (threshold 0.3 = moderate sensitivity)
ffmpeg -i input.mp4 -vf "select='gt(scene,0.3)',showinfo" -vsync vfr -f null - 2>&1 | grep showinfo
```

### 静音检测自动剪辑 (Silence detection for auto-cut)

```bash
# Find silent segments (useful for cutting dead air)
ffmpeg -i input.mp4 -af silencedetect=noise=-30dB:d=2 -f null - 2>&1 | grep silence
```

### 精彩片段提取 (Highlight extraction)

使用 Claude 分析转录稿和场景时间戳：
```
"Given this transcript with timestamps and these scene change points,
identify the 5 most engaging 30-second clips for social media."
```

## 各工具的最佳用途 (What Each Tool Does Best)

| 工具 (Tool) | 优势 (Strength) | 劣势 (Weakness) |
|------|----------|----------|
| Claude / Codex | 组织、规划、代码生成 | 不适合创意品味层面 |
| FFmpeg | 确定性剪辑、批量处理、格式转换 | 无可视化剪辑界面 |
| Remotion | 可编程叠加层、可组合场景、可复用模板 | 非开发者学习曲线较陡 |
| Screen Studio | 即得的高质量屏幕录制 | 仅限屏幕捕捉 |
| ElevenLabs | 语音、旁白、音乐、音效 | 不是工作流的核心 |
| Descript / CapCut | 最终节奏调整、字幕、精修 | 手工操作，不易自动化 |

## 关键原则 (Key Principles)

1. **剪辑，而非生成 (Edit, don't generate.)** 此工作流用于剪辑真实素材，而非从提示中创建内容。
2. **先结构后风格 (Structure before style.)** 在触及任何视觉元素之前，先在第二层把故事结构理清。
3. **FFmpeg 是支柱 (FFmpeg is the backbone.)** 枯燥但至关重要。让长素材变得可管理。
4. **Remotion 用于可重复性 (Remotion for repeatability.)** 如果一件事要做超过一次，就把它做成 Remotion 组件。
5. **选择性生成 (Generate selectively.)** 只对不存在的素材使用 AI 生成，而非凡事都生成。
6. **品味是最后一层 (Taste is the last layer.)** AI 清除重复性工作。你来做最终的创意决策。

## 相关技能 (Related Skills)

- `fal-ai-media` — AI 图像、视频和音频生成
- `videodb` — 服务端视频处理、索引和流式传输
- `content-engine` — 平台原生内容分发
