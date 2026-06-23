---
name: transcribe-captions
description: 在 Remotion 中转录音频以生成字幕
metadata:
  tags: 字幕, 转录, whisper, 音频, 语音转文本
translated_from: transcribe-captions.md
translated_at: "2026-06-22"
---

# 转录音频

Remotion 提供了几个内置选项，用于转录音频以生成字幕：

- `@remotion/install-whisper-cpp` - 使用 Whisper.cpp 在服务器本地进行转录。快速且免费，但需要服务器基础设施。
  <https://remotion.dev/docs/install-whisper-cpp>

- `@remotion/whisper-web` - 在浏览器中使用 WebAssembly 进行转录。无需服务器且免费，但由于 WASM 开销而较慢。
  <https://remotion.dev/docs/whisper-web>

- `@remotion/openai-whisper` - 使用 OpenAI Whisper API 进行基于云的转录。快速且无需服务器，但需要付费。
  <https://remotion.dev/docs/openai-whisper/openai-whisper-api-to-captions>
