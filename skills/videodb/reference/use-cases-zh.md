# 使用场景 (Use Cases)

常见的 workflow 以及 VideoDB 所支持的功能。有关代码细节，请参阅 [api-reference.md](api-reference.md)、[capture.md](capture.md)、[editor.md](editor.md) 和 [search.md](search.md)。

---

## 视频搜索与精彩片段 (Video Search & Highlights)

### 创建精彩集锦 (Create Highlight Reels)
上传长视频（会议演讲、讲座、会议录制），按主题（"产品发布"、"问答环节"、"演示"）搜索关键时刻，并自动将匹配的片段编译成可分享的精彩集锦。

### 构建可搜索的视频库 (Build Searchable Video Libraries)
批量上传视频到集合中，为其建立语音搜索索引，然后跨整个库进行查询。即时在数百小时的内容中查找特定主题。

### 提取特定片段 (Extract Specific Clips)
搜索与查询匹配的时刻（"预算讨论"、"行动项"），并将每个匹配的片段提取为独立的剪辑，附带其自身的流 URL (stream URL)。

---

## 视频增强 (Video Enhancement)

### 添加专业润色 (Add Professional Polish)
对原始素材进行增强处理，包括：
- 从语音自动生成字幕
- 在特定时间戳处设置自定义缩略图
- 叠加背景音乐
- 使用生成的图像制作片头/片尾序列

### AI 增强内容 (AI-Enhanced Content)
将现有视频与生成式 AI 相结合：
- 从转录文本生成文字摘要
- 创建与视频时长匹配的背景音乐
- 生成标题卡片和叠加图像
- 将所有元素混合成精致的最终输出

---

## 实时采集 - 桌面/会议 (Real-Time Capture - Desktop/Meeting)

### 屏幕 + 音频录制与 AI
同时采集屏幕、麦克风和系统音频。实时获取：
- **实时转录 (Live transcription)** - 语音即时转为文字
- **音频摘要 (Audio summaries)** - AI 定期生成的讨论摘要
- **视觉索引 (Visual indexing)** - AI 对屏幕活动的描述

### 会议采集与摘要生成 (Meeting Capture with Summarization)
录制会议并实时转录所有参与者的发言。实时获取包含关键讨论点、决策和行动项的定期摘要。

### 屏幕活动追踪 (Screen Activity Tracking)
通过 AI 生成的描述追踪屏幕上发生的事情：
- "用户正在 Google Sheets 中浏览电子表格"
- "用户切换到带有 Python 文件的代码编辑器"
- "视频通话中，屏幕共享已开启"

### 会话后处理 (Post-Session Processing)
采集结束后，录制内容被导出为永久视频。随后：
- 生成可搜索的转录文本
- 在录制内容中搜索特定主题
- 提取重要时刻的片段
- 通过流 URL (stream URL) 或播放器链接分享

---

## 直播智能分析 - RTSP/RTMP (Live Stream Intelligence - RTSP/RTMP)

### 连接外部流 (Connect External Streams)
从 RTSP/RTMP 源（安防摄像头、编码器、广播流）摄取直播视频。实时处理和索引内容。

### 实时事件检测 (Real-Time Event Detection)
定义要在直播流中检测的事件：
- "人员进入限制区域"
- "交叉路口交通违章"
- "货架上可见的产品"

事件发生时通过 WebSocket 或 webhook 接收告警。

### 直播流搜索 (Live Stream Search)
在录制的直播流内容中进行搜索。从连续数小时的素材中查找特定时刻并生成片段。

---

## 内容审核与安全 (Content Moderation & Safety)

### 自动化内容审查 (Automated Content Review)
使用 AI 对视频场景进行索引并搜索问题内容。标记包含暴力、不当内容或违反政策的视频。

### 脏话检测 (Profanity Detection)
检测并定位音频中的脏话。可选择在检测到的时间戳上叠加哔声。

---

## 平台集成 (Platform Integration)

### 社交媒体格式转换 (Social Media Formatting)
为不同平台重新调整视频比例：
- 竖屏 (9:16) 适用于 TikTok、Reels、Shorts
- 方形 (1:1) 适用于 Instagram 信息流
- 横屏 (16:9) 适用于 YouTube

### 转码分发 (Transcode for Delivery)
针对不同的分发目标更改分辨率、比特率或质量。输出针对网页、移动端或广播优化的流。

### 生成可分享链接 (Generate Shareable Links)
每次操作都会生成可播放的流 URL。嵌入网页播放器、直接分享或与现有平台集成。

---

## 工作流摘要 (Workflow Summary)

| 目标 | VideoDB 方案 |
|------|------------------|
| 在视频中查找时刻 | 索引语音/场景 → 搜索 → 编译片段 |
| 创建精彩集锦 | 搜索多个主题 → 构建时间线 → 生成流 |
| 添加字幕 | 索引语音 → 添加字幕叠加层 |
| 录制屏幕 + AI | 开始采集 → 运行 AI 流水线 → 导出视频 |
| 监控直播流 | 连接 RTSP → 索引场景 → 创建告警 |
| 社交媒体格式转换 | 重新调整至目标宽高比 |
| 合并片段 | 使用多个素材构建时间线 → 生成流 |
