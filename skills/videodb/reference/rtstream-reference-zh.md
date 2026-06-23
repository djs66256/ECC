# RTStream 参考 (RTStream Reference)

RTStream 操作的代码级详细信息。工作流指南请参见 [rtstream.md](rtstream.md)。
使用指南和工作流选择请从 [../SKILL.md](../SKILL.md) 开始。

基于 [docs.videodb.io](https://docs.videodb.io/pages/ingest/live-streams/realtime-apis.md)。

---

## 集合 RTStream 方法 (Collection RTStream Methods)

`Collection` 上用于管理 RTStream 的方法：

| 方法 | 返回类型 | 描述 |
|--------|---------|-------------|
| `coll.connect_rtstream(url, name, ...)` | `RTStream` | 从 RTSP/RTMP URL 创建新的 RTStream |
| `coll.get_rtstream(id)` | `RTStream` | 按 ID 获取现有的 RTStream |
| `coll.list_rtstreams(limit, offset, status, name, ordering)` | `List[RTStream]` | 列出集合中的所有 RTStream |
| `coll.search(query, namespace="rtstream")` | `RTStreamSearchResult` | 搜索所有 RTStream |

### 连接 RTStream (Connect RTStream)

```python
import videodb

conn = videodb.connect()
coll = conn.get_collection()

rtstream = coll.connect_rtstream(
    url="rtmp://your-stream-server/live/stream-key",
    name="My Live Stream",
    media_types=["video"],  # or ["audio", "video"]
    sample_rate=30,         # optional
    store=True,             # enable recording storage for export
    enable_transcript=True, # optional
    ws_connection_id=ws_id, # optional, for real-time events
)
```

### 获取现有 RTStream (Get Existing RTStream)

```python
rtstream = coll.get_rtstream("rts-xxx")
```

### 列出 RTStream (List RTStreams)

```python
rtstreams = coll.list_rtstreams(
    limit=10,
    offset=0,
    status="connected",  # optional filter
    name="meeting",      # optional filter
    ordering="-created_at",
)

for rts in rtstreams:
    print(f"{rts.id}: {rts.name} - {rts.status}")
```

### 从采集会话获取 (From Capture Session)

采集会话 (capture session) 激活后，获取 RTStream 对象：

```python
session = conn.get_capture_session(session_id)

mics = session.get_rtstream("mic")
displays = session.get_rtstream("screen")
system_audios = session.get_rtstream("system_audio")
```

或者使用来自 `capture_session.active` WebSocket 事件的 `rtstreams` 数据：

```python
for rts in rtstreams:
    rtstream = coll.get_rtstream(rts["rtstream_id"])
```

---

## RTStream 方法 (RTStream Methods)

| 方法 | 返回类型 | 描述 |
|--------|---------|-------------|
| `rtstream.start()` | `None` | 开始采集 (ingestion) |
| `rtstream.stop()` | `None` | 停止采集 |
| `rtstream.generate_stream(start, end)` | `str` | 流式播放录制的片段（Unix 时间戳） |
| `rtstream.export(name=None)` | `RTStreamExportResult` | 导出为永久视频 |
| `rtstream.index_visuals(prompt, ...)` | `RTStreamSceneIndex` | 通过 AI 分析创建视觉索引 (visual index) |
| `rtstream.index_audio(prompt, ...)` | `RTStreamSceneIndex` | 通过 LLM 摘要创建音频索引 (audio index) |
| `rtstream.list_scene_indexes()` | `List[RTStreamSceneIndex]` | 列出流上的所有场景索引 |
| `rtstream.get_scene_index(index_id)` | `RTStreamSceneIndex` | 获取特定场景索引 |
| `rtstream.search(query, ...)` | `RTStreamSearchResult` | 搜索已索引的内容 |
| `rtstream.start_transcript(ws_connection_id, engine)` | `dict` | 开始实时转录 (live transcription) |
| `rtstream.get_transcript(page, page_size, start, end, since)` | `dict` | 获取转录分页数据 |
| `rtstream.stop_transcript(engine)` | `dict` | 停止转录 |

---

## 启动与停止 (Starting and Stopping)

```python
# Begin ingestion
rtstream.start()

# ... stream is being recorded ...

# Stop ingestion
rtstream.stop()
```

---

## 生成流 (Generating Streams)

使用 Unix 时间戳（而非秒偏移量）从录制内容生成播放流：

```python
import time

start_ts = time.time()
rtstream.start()

# Let it record for a while...
time.sleep(60)

end_ts = time.time()
rtstream.stop()

# Generate a stream URL for the recorded segment
stream_url = rtstream.generate_stream(start=start_ts, end=end_ts)
print(f"Recorded stream: {stream_url}")
```

---

## 导出为视频 (Exporting to Video)

将录制的流导出为集合中的永久视频：

```python
export_result = rtstream.export(name="Meeting Recording 2024-01-15")

print(f"Video ID: {export_result.video_id}")
print(f"Stream URL: {export_result.stream_url}")
print(f"Player URL: {export_result.player_url}")
print(f"Duration: {export_result.duration}s")
```

### RTStreamExportResult 属性 (RTStreamExportResult Properties)

| 属性 | 类型 | 描述 |
|----------|------|-------------|
| `video_id` | `str` | 导出视频的 ID |
| `stream_url` | `str` | HLS 流 URL |
| `player_url` | `str` | Web 播放器 URL |
| `name` | `str` | 视频名称 |
| `duration` | `float` | 时长（秒） |

---

## AI 流水线 (AI Pipelines)

AI 流水线处理实时流并通过 WebSocket 发送结果。

### RTStream AI 流水线方法 (RTStream AI Pipeline Methods)

| 方法 | 返回类型 | 描述 |
|--------|---------|-------------|
| `rtstream.index_audio(prompt, batch_config, ...)` | `RTStreamSceneIndex` | 开始使用 LLM 摘要进行音频索引 |
| `rtstream.index_visuals(prompt, batch_config, ...)` | `RTStreamSceneIndex` | 开始对屏幕内容进行视觉索引 |

### 音频索引 (Audio Indexing)

按时间间隔生成音频内容的 LLM 摘要：

```python
audio_index = rtstream.index_audio(
    prompt="Summarize what is being discussed",
    batch_config={"type": "word", "value": 50},
    model_name=None,       # optional
    name="meeting_audio",  # optional
    ws_connection_id=ws_id,
)
```

**音频 batch_config 选项 (Audio batch_config options):**

| 类型 | 值 | 描述 |
|------|-------|-------------|
| `"word"` | 数量 | 每 N 个词分段 |
| `"sentence"` | 数量 | 每 N 个句子分段 |
| `"time"` | 秒 | 每 N 秒分段 |

示例：
```python
{"type": "word", "value": 50}      # every 50 words
{"type": "sentence", "value": 5}   # every 5 sentences
{"type": "time", "value": 30}      # every 30 seconds
```

结果会通过 `audio_index` WebSocket 通道到达。

### 视觉索引 (Visual Indexing)

生成视觉内容的 AI 描述：

```python
scene_index = rtstream.index_visuals(
    prompt="Describe what is happening on screen",
    batch_config={"type": "time", "value": 2, "frame_count": 5},
    model_name="basic",
    name="screen_monitor",  # optional
    ws_connection_id=ws_id,
)
```

**参数 (Parameters):**

| 参数 | 类型 | 描述 |
|-----------|------|-------------|
| `prompt` | `str` | AI 模型的指令（支持结构化 JSON 输出） |
| `batch_config` | `dict` | 控制帧采样（见下文） |
| `model_name` | `str` | 模型层级：`"mini"`、`"basic"`、`"pro"`、`"ultra"` |
| `name` | `str` | 索引名称（可选） |
| `ws_connection_id` | `str` | 用于接收结果的 WebSocket 连接 ID |

**视觉 batch_config (Visual batch_config):**

| 键 | 类型 | 描述 |
|-----|------|-------------|
| `type` | `str` | 视觉索引仅支持 `"time"` |
| `value` | `int` | 窗口大小，单位为秒 |
| `frame_count` | `int` | 每个窗口提取的帧数 |

示例：`{"type": "time", "value": 2, "frame_count": 5}` 每 2 秒采样 5 帧并将其发送给模型。

**结构化 JSON 输出 (Structured JSON output):**

使用要求 JSON 格式的 prompt 来获取结构化响应：

```python
scene_index = rtstream.index_visuals(
    prompt="""Analyze the screen and return a JSON object with:
{
  "app_name": "name of the active application",
  "activity": "what the user is doing",
  "ui_elements": ["list of visible UI elements"],
  "contains_text": true/false,
  "dominant_colors": ["list of main colors"]
}
Return only valid JSON.""",
    batch_config={"type": "time", "value": 3, "frame_count": 3},
    model_name="pro",
    ws_connection_id=ws_id,
)
```

结果会通过 `scene_index` WebSocket 通道到达。

---

## Batch Config 汇总 (Batch Config Summary)

| 索引类型 | `type` 选项 | `value` | 额外键 |
|---------------|----------------|---------|------------|
| **音频 (Audio)** | `"word"`、`"sentence"`、`"time"` | 词数/句子数/秒数 | - |
| **视觉 (Visual)** | 仅 `"time"` | 秒数 | `frame_count` |

示例：
```python
# Audio: every 50 words
{"type": "word", "value": 50}

# Audio: every 30 seconds
{"type": "time", "value": 30}

# Visual: 5 frames every 2 seconds
{"type": "time", "value": 2, "frame_count": 5}
```

---

## 转录 (Transcription)

通过 WebSocket 实现实时转录：

```python
# Start live transcription
rtstream.start_transcript(
    ws_connection_id=ws_id,
    engine=None,  # optional, defaults to "assemblyai"
)

# Get transcript pages (with optional filters)
transcript = rtstream.get_transcript(
    page=1,
    page_size=100,
    start=None,   # optional: start timestamp filter
    end=None,     # optional: end timestamp filter
    since=None,   # optional: for polling, get transcripts after this timestamp
    engine=None,
)

# Stop transcription
rtstream.stop_transcript(engine=None)
```

转录结果会通过 `transcript` WebSocket 通道到达。

---

## RTStreamSceneIndex

调用 `index_audio()` 或 `index_visuals()` 时，该方法返回一个 `RTStreamSceneIndex` 对象。该对象表示正在运行的索引，并提供管理场景和告警的方法。

```python
# index_visuals returns an RTStreamSceneIndex
scene_index = rtstream.index_visuals(
    prompt="Describe what is on screen",
    ws_connection_id=ws_id,
)

# index_audio also returns an RTStreamSceneIndex
audio_index = rtstream.index_audio(
    prompt="Summarize the discussion",
    ws_connection_id=ws_id,
)
```

### RTStreamSceneIndex 属性 (RTStreamSceneIndex Properties)

| 属性 | 类型 | 描述 |
|----------|------|-------------|
| `rtstream_index_id` | `str` | 索引的唯一 ID |
| `rtstream_id` | `str` | 父 RTStream 的 ID |
| `extraction_type` | `str` | 提取类型（`time` 或 `transcript`） |
| `extraction_config` | `dict` | 提取配置 |
| `prompt` | `str` | 用于分析的提示词 |
| `name` | `str` | 索引名称 |
| `status` | `str` | 状态（`connected`、`stopped`） |

### RTStreamSceneIndex 方法 (RTStreamSceneIndex Methods)

| 方法 | 返回类型 | 描述 |
|--------|---------|-------------|
| `index.get_scenes(start, end, page, page_size)` | `dict` | 获取已索引的场景 |
| `index.start()` | `None` | 启动/恢复索引 |
| `index.stop()` | `None` | 停止索引 |
| `index.create_alert(event_id, callback_url, ws_connection_id)` | `str` | 创建用于事件检测的告警 |
| `index.list_alerts()` | `list` | 列出该索引上的所有告警 |
| `index.enable_alert(alert_id)` | `None` | 启用告警 |
| `index.disable_alert(alert_id)` | `None` | 禁用告警 |

### 获取场景 (Getting Scenes)

从索引中轮询已索引的场景：

```python
result = scene_index.get_scenes(
    start=None,      # optional: start timestamp
    end=None,        # optional: end timestamp
    page=1,
    page_size=100,
)

for scene in result["scenes"]:
    print(f"[{scene['start']}-{scene['end']}] {scene['text']}")

if result["next_page"]:
    # fetch next page
    pass
```

### 管理场景索引 (Managing Scene Indexes)

```python
# List all indexes on the stream
indexes = rtstream.list_scene_indexes()

# Get a specific index by ID
scene_index = rtstream.get_scene_index(index_id)

# Stop an index
scene_index.stop()

# Restart an index
scene_index.start()
```

---

## 事件 (Events)

事件是可复用的检测规则。创建一次后，可通过告警 (alert) 附加到任意索引。

### 连接事件方法 (Connection Event Methods)

| 方法 | 返回类型 | 描述 |
|--------|---------|-------------|
| `conn.create_event(event_prompt, label)` | `str` (event_id) | 创建检测事件 |
| `conn.list_events()` | `list` | 列出所有事件 |

### 创建事件 (Creating an Event)

```python
event_id = conn.create_event(
    event_prompt="User opened Slack application",
    label="slack_opened",
)
```

### 列出事件 (Listing Events)

```python
events = conn.list_events()
for event in events:
    print(f"{event['event_id']}: {event['label']}")
```

---

## 告警 (Alerts)

告警将事件连接到索引，用于实时通知。当 AI 检测到与事件描述匹配的内容时，会发送告警。

### 创建告警 (Creating an Alert)

```python
# Get the RTStreamSceneIndex from index_visuals
scene_index = rtstream.index_visuals(
    prompt="Describe what application is open on screen",
    ws_connection_id=ws_id,
)

# Create an alert on the index
alert_id = scene_index.create_alert(
    event_id=event_id,
    callback_url="https://your-backend.com/alerts",  # for webhook delivery
    ws_connection_id=ws_id,  # for WebSocket delivery (optional)
)
```

**注意：** `callback_url` 是必填项。如果仅使用 WebSocket 投递，请传入空字符串 `""`。

### 管理告警 (Managing Alerts)

```python
# List all alerts on an index
alerts = scene_index.list_alerts()

# Enable/disable alerts
scene_index.disable_alert(alert_id)
scene_index.enable_alert(alert_id)
```

### 告警投递 (Alert Delivery)

| 方式 | 延迟 | 使用场景 |
|--------|---------|----------|
| WebSocket | 实时 | 仪表盘、实时 UI |
| Webhook | < 1 秒 | 服务器到服务器、自动化 |

### WebSocket 告警事件 (WebSocket Alert Event)

```json
{
  "channel": "alert",
  "rtstream_id": "rts-xxx",
  "data": {
    "event_label": "slack_opened",
    "timestamp": 1710000012340,
    "text": "User opened Slack application"
  }
}
```

### Webhook 负载 (Webhook Payload)

```json
{
  "event_id": "event-xxx",
  "label": "slack_opened",
  "confidence": 0.95,
  "explanation": "User opened the Slack application",
  "timestamp": "2024-01-15T10:30:45Z",
  "start_time": 1234.5,
  "end_time": 1238.0,
  "stream_url": "https://stream.videodb.io/v3/...",
  "player_url": "https://console.videodb.io/player?url=..."
}
```

---

## WebSocket 集成 (WebSocket Integration)

所有实时的 AI 结果均通过 WebSocket 投递。将 `ws_connection_id` 传递给：
- `rtstream.start_transcript()`
- `rtstream.index_audio()`
- `rtstream.index_visuals()`
- `scene_index.create_alert()`

### WebSocket 通道 (WebSocket Channels)

| 通道 | 来源 | 内容 |
|---------|--------|---------|
| `transcript` | `start_transcript()` | 实时语音转文字 |
| `scene_index` | `index_visuals()` | 视觉分析结果 |
| `audio_index` | `index_audio()` | 音频分析结果 |
| `alert` | `create_alert()` | 告警通知 |

有关 WebSocket 事件结构和 ws_listener 用法，请参见 [capture-reference.md](capture-reference.md)。

---

## 完整工作流 (Complete Workflow)

```python
import time
import videodb
from videodb.exceptions import InvalidRequestError

conn = videodb.connect()
coll = conn.get_collection()

# 1. Connect and start recording
rtstream = coll.connect_rtstream(
    url="rtmp://your-stream-server/live/stream-key",
    name="Weekly Standup",
    store=True,
)
rtstream.start()

# 2. Record for the duration of the meeting
start_ts = time.time()
time.sleep(1800)  # 30 minutes
end_ts = time.time()
rtstream.stop()

# Generate an immediate playback URL for the captured window
stream_url = rtstream.generate_stream(start=start_ts, end=end_ts)
print(f"Recorded stream: {stream_url}")

# 3. Export to a permanent video
export_result = rtstream.export(name="Weekly Standup Recording")
print(f"Exported video: {export_result.video_id}")

# 4. Index the exported video for search
video = coll.get_video(export_result.video_id)
video.index_spoken_words(force=True)

# 5. Search for action items
try:
    results = video.search("action items and next steps")
    stream_url = results.compile()
    print(f"Action items clip: {stream_url}")
except InvalidRequestError as exc:
    if "No results found" in str(exc):
        print("No action items were detected in the recording.")
    else:
        raise
```
