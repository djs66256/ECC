---
name: video-editing
description: 用于实拍素材剪辑、构建和增强的 AI 辅助视频编辑工作流。涵盖从原始拍摄素材，经 FFmpeg、Remotion、ElevenLabs、fal.ai，到用 Descript 或 CapCut 完成最终输出的完整管线。当用户希望编辑视频、裁剪素材、制作 vlog 或构建视频内容时使用。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# 视频编辑 (Video Editing)

针对真实素材的 AI 辅助剪辑，而非基于提示词的生成。快速编辑现有视频。

## 适用场景

* 用户想要编辑、裁剪或构建视频素材
* 将较长的录制内容转换为较短的视频作品
* 从原始素材构建 vlog、教程或演示视频
* 为现有视频添加叠加层、字幕、音乐或旁白
* 针对不同平台（YouTube、TikTok、Instagram）调整视频尺寸
* 用户提到"编辑视频"、"裁剪素材"、"制作 vlog"或"视频工作流"

## 核心理念

当停止让 AI 生成完整视频，转而利用它来压缩、构建和增强真实素材时，AI 视频编辑才能真正发挥作用。价值不在于生成，而在于压缩 (compression)。

## 处理管线 (Pipeline)

```
Screen Studio / 原始素材
  → Claude / Codex
  → FFmpeg
  → Remotion
  → ElevenLabs / fal.ai
  → Descript 或 CapCut
```

每个层级都有其特定职责。不要跳过层级，不要试图用单一工具完成所有工作。

## 第一层：采集 (Screen Studio / 原始素材)

收集源素材：

* **Screen Studio**：用于应用演示、编码会话和浏览器工作流程的精致屏幕录制
* **原始相机素材**：vlog 素材、采访、活动录制
* **通过 VideoDB 进行桌面录制**：带实时上下文的会话录制（参见 `videodb` 技能）

输出：准备进行整理的原始文件。

## 第二层：整理 (Claude / Codex)

使用 Claude Code 或 Codex 进行：

* **转录与标记**：生成转录文本，识别主题和关键点
* **结构规划**：确定保留内容、裁剪内容和播放顺序
* **识别无效片段**：找出停顿、离题和重复的镜头
* **生成编辑决策列表 (EDL)**：裁剪用的时间戳、需要保留的片段
* **搭建 FFmpeg 和 Remotion 代码框架**：生成命令和合成 (composition) 代码

```
提示词示例：
"这是 4 小时录制的转录文本。请找出最适合制作 24 分钟 vlog 的 8 个精彩片段。
为每个片段提供 FFmpeg 裁剪命令。"
```

此层级负责结构，而非最终的创意判断。

## 第三层：确定性裁剪 (FFmpeg)

FFmpeg 处理枯燥但关键的工作：分割、裁剪、合并、预处理。

### 按时间戳提取片段

```bash
ffmpeg -i raw.mp4 -ss 00:12:30 -to 00:15:45 -c copy segment_01.mp4
```

### 基于编辑决策列表的批量裁剪

```bash
#!/bin/bash
# cuts.txt: start,end,label
while IFS=, read -r start end label; do
  ffmpeg -i raw.mp4 -ss "$start" -to "$end" -c copy "segments/${label}.mp4"
done < cuts.txt
```

### 合并片段

```bash
# Create file list
for f in segments/*.mp4; do echo "file '$f'"; done > concat.txt
ffmpeg -f concat -safe 0 -i concat.txt -c copy assembled.mp4
```

### 创建代理文件以加速剪辑

```bash
ffmpeg -i raw.mp4 -vf "scale=960:-2" -c:v libx264 -preset ultrafast -crf 28 proxy.mp4
```

### 提取音频用于转录

```bash
ffmpeg -i raw.mp4 -vn -acodec pcm_s16le -ar 16000 audio.wav
```

### 标准化音频电平

```bash
ffmpeg -i segment.mp4 -af loudnorm=I=-16:TP=-1.5:LRA=11 -c:v copy normalized.mp4
```

## 第四层：可编程合成 (Remotion)

Remotion 将剪辑问题转化为可组合的代码。用于传统编辑器难以处理的场景：

### 使用 Remotion 的场景

* 叠加层：文字、图片、品牌标志、下方三分之一 (lower third)
* 数据可视化：图表、统计数据、动画数字
* 动态图形：转场、解说动画
* 可组合场景：可在多个视频间复用的模板
* 产品演示：带标注的截图、UI 高亮

### 基础 Remotion 合成

```tsx
import { AbsoluteFill, Sequence, Video, useCurrentFrame } from "remotion";

export const VlogComposition: React.FC = () => {
  const frame = useCurrentFrame();

  return (
    <AbsoluteFill>
      {/* 主视频 */}
      <Sequence from={0} durationInFrames={300}>
        <Video src="/segments/intro.mp4" />
      </Sequence>

      {/* 标题叠加层 */}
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

      {/* 下一个片段 */}
      <Sequence from={300} durationInFrames={450}>
        <Video src="/segments/demo.mp4" />
      </Sequence>
    </AbsoluteFill>
  );
};
```

### 渲染输出

```bash
npx remotion render src/index.ts VlogComposition output.mp4
```

详细模式与 API 参考请参阅 [Remotion 文档](https://www.remotion.dev/docs)。

## 第五层：生成式资产 (ElevenLabs / fal.ai)

只生成所需内容，不要生成完整视频。

### 使用 ElevenLabs 生成旁白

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

### 使用 fal.ai 生成音乐与音效

使用 `fal-ai-media` 技能进行：

* 背景音乐生成
* 音效（视频转音频的 ThinkSound 模型）
* 转场音效

### 使用 fal.ai 生成视觉内容

用于生成不存在的插播画面、缩略图或 B-roll 素材：

```
generate(app_id: "fal-ai/nano-banana-pro", input_data: {
  "prompt": "专业科技视频缩略图，深色背景，屏幕上显示代码",
  "image_size": "landscape_16_9"
})
```

### 使用 VideoDB 生成音频

如果已配置 VideoDB：

```python
voiceover = coll.generate_voice(text="Narration here", voice="alloy")
music = coll.generate_music(prompt="lo-fi background for coding vlog", duration=120)
sfx = coll.generate_sound_effect(prompt="subtle whoosh transition")
```

## 第六层：最终润色 (Descript / CapCut)

最后一层由人工完成。使用传统编辑器进行：

* **节奏调整**：调整感觉过快或过慢的剪辑
* **字幕**：自动生成后进行手动清理
* **调色**：基础校正和氛围调整
* **最终音频混音**：平衡语音、音乐和音效的电平
* **导出**：针对特定平台的格式和质量设置

创意品味在这里体现。AI 处理重复性工作，最终决定由你来做。

## 针对社交媒体的尺寸调整

不同平台需要不同的宽高比：

| 平台 | 宽高比 | 分辨率 |
|----------|-------------|------------|
| YouTube | 16:9 | 1920x1080 |
| TikTok / Reels | 9:16 | 1080x1920 |
| Instagram Feed | 1:1 | 1080x1080 |
| X / Twitter | 16:9 或 1:1 | 1280x720 或 720x720 |

### 使用 FFmpeg 调整尺寸

```bash
# 16:9 转 9:16（中心裁剪）
ffmpeg -i input.mp4 -vf "crop=ih*9/16:ih,scale=1080:1920" vertical.mp4

# 16:9 转 1:1（中心裁剪）
ffmpeg -i input.mp4 -vf "crop=ih:ih,scale=1080:1080" square.mp4
```

### 使用 VideoDB 调整尺寸

```python
from videodb import ReframeMode

# 智能重构图（AI 引导的主体跟踪）
reframed = video.reframe(start=0, end=60, target="vertical", mode=ReframeMode.smart)
```

## 场景检测与自动裁剪

### FFmpeg 场景检测

```bash
# 检测场景变化（阈值 0.3 = 中等灵敏度）
ffmpeg -i input.mp4 -vf "select='gt(scene,0.3)',showinfo" -vsync vfr -f null - 2>&1 | grep showinfo
```

### 静音检测用于自动裁剪

```bash
# 查找静音片段（用于裁剪空白时段）
ffmpeg -i input.mp4 -af silencedetect=noise=-30dB:d=2 -f null - 2>&1 | grep silence
```

### 精彩片段提取

使用 Claude 分析转录文本和场景时间戳：

```
"基于带有时间戳的转录文本和场景切换点，
请找出最适合社交媒体发布的 5 个 30 秒最具吸引力的片段。"
```

## 各工具的专长

| 工具 | 优势 | 劣势 |
|------|----------|----------|
| Claude / Codex | 整理、规划、代码生成 | 不是创意判断层 |
| FFmpeg | 确定性裁剪、批量处理、格式转换 | 无可视化剪辑界面 |
| Remotion | 可编程叠加层、可组合场景、可复用模板 | 非开发人员有学习曲线 |
| Screen Studio | 即时获得精致的屏幕录制 | 仅限屏幕录制 |
| ElevenLabs | 语音、旁白、音乐、音效 | 不是工作流的核心 |
| Descript / CapCut | 最终节奏调整、字幕、润色 | 手动操作，无法自动化 |

## 核心原则

1. **剪辑而非生成。** 此工作流用于裁剪真实素材，而非根据提示词从头创建。
2. **结构优先于风格。** 在触及视觉元素之前，先在第二层确定故事结构。
3. **FFmpeg 是骨架。** 枯燥但至关重要。长素材在此变得可管理。
4. **Remotion 用于可重复性。** 需要反复执行的操作应封装为 Remotion 组件。
5. **选择性生成。** 仅对不存在的资产使用 AI 生成，而非所有内容。
6. **品味在最后一层。** AI 清理重复性工作，最终的创意决定由你做出。

## 相关技能

* `fal-ai-media` — AI 图像、视频、音频生成
* `videodb` — 服务端视频处理、索引和流式传输
* `content-engine` — 面向平台的原生内容分发
