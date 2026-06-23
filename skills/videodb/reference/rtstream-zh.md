# RTStream 指南

## 概述

RTStream 支持实时接入直播视频流（RTSP/RTMP）和桌面捕获会话 (Capture Session)。连接后，您可以录制、索引、搜索和导出来自直播源的内容。

有关代码层面的详细信息（SDK 方法、参数、示例），请参见 [rtstream-reference.md](rtstream-reference.md)。

## 使用场景

- **安全与监控 (Security & Monitoring)**：连接 RTSP 摄像头、检测事件、触发告警
- **直播广播 (Live Broadcasts)**：接入 RTMP 流、实时索引、支持即时搜索
- **会议录制 (Meeting Recording)**：捕获桌面屏幕和音频、实时转录、导出录制内容
- **事件处理 (Event Processing)**：监控实时馈送、运行 AI 分析、对检测到的内容做出响应

## 快速开始

1. **连接到直播流**（RTSP/RTMP URL）或从捕获会话 (Capture Session) 获取 RTStream

2. **开始接入 (Ingestion)** 以录制直播内容

3. **启动 AI 流水线 (Pipeline)** 进行实时索引（音频、视觉、转录）

4. **通过 WebSocket 监控事件**，获取实时 AI 结果和告警

5. **停止接入 (Ingestion)**

6. **导出为视频**，用于永久存储和进一步处理

7. **搜索录制内容**，找到特定时刻

## RTStream 源

### 来自 RTSP/RTMP 流

直接连接直播视频源：

```python
rtstream = coll.connect_rtstream(
    url="rtmp://your-stream-server/live/stream-key",
    name="My Live Stream",
)
```

### 来自捕获会话

从桌面捕获（麦克风、屏幕、系统音频）获取 RTStream：

```python
session = conn.get_capture_session(session_id)

mics = session.get_rtstream("mic")
displays = session.get_rtstream("screen")
system_audios = session.get_rtstream("system_audio")
```

有关捕获会话的工作流，请参见 [capture.md](capture.md)。

---

## 脚本

| 脚本 | 描述 |
|------|------|
| `scripts/ws_listener.py` | 用于实时 AI 结果的 WebSocket 事件监听器 |
