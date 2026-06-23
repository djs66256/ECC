# 捕获指南 (Capture Guide)

## 概述 (Overview)

VideoDB Capture（VideoDB 捕获）支持带 AI 处理的实时屏幕和音频录制。桌面捕获目前仅支持 **macOS**。

有关代码层面的详细信息（SDK 方法、事件结构、AI 管道 (AI pipelines)），请参阅 [capture-reference.md](capture-reference.md)。

## 快速开始 (Quick Start)

1. **启动 WebSocket 监听器 (WebSocket listener)**：`python scripts/ws_listener.py --clear &`
2. **运行捕获代码**（参见下面的完整捕获工作流）
3. **事件写入**：`/tmp/videodb_events.jsonl`

---

## 完整捕获工作流 (Complete Capture Workflow)

无需 webhooks 或轮询 (polling)。WebSocket 会交付所有事件，包括会话生命周期 (session lifecycle)。

> **关键：** `CaptureClient` 必须在捕获的整个持续时间内保持运行。它运行着本地录制器二进制程序，负责将屏幕/音频数据流式传输到 VideoDB。如果创建 `CaptureClient` 的 Python 进程退出，录制器二进制程序将被终止，捕获将无声地停止。请始终将捕获代码作为**长期运行的后台进程**运行（例如 `nohup python capture_script.py &`），并使用信号处理 (`asyncio.Event` + `SIGINT`/`SIGTERM`) 使其保持存活，直到您明确停止它。

1. **在后台启动 WebSocket 监听器**，使用 `--clear` 标志清除旧事件。等待它创建 WebSocket ID 文件。

2. **读取 WebSocket ID**。此 ID 是捕获会话和 AI 管道所必需的。

3. **创建捕获会话 (capture session)**，并为桌面客户端生成客户端令牌 (client token)。

4. **使用令牌初始化 CaptureClient**。请求麦克风 (microphone) 和屏幕捕获 (screen capture) 权限。

5. **列出并选择频道 (channels)**（麦克风、显示器、系统音频）。在要持久化为视频的频道上设置 `store = True`。

6. **使用所选频道启动会话**。

7. **等待会话激活**，通过读取事件直到看到 `capture_session.active`。此事件包含 `rtstreams` 数组。将会话信息（会话 ID、RTStream ID）保存到文件（例如 `/tmp/videodb_capture_info.json`），以便其他脚本可以读取。

8. **保持进程存活。** 使用带有 `SIGINT`/`SIGTERM` 信号处理器的 `asyncio.Event` 来阻塞直到明确停止。写入 PID 文件（例如 `/tmp/videodb_capture_pid`），以便稍后可以使用 `kill $(cat /tmp/videodb_capture_pid)` 停止该进程。每次运行都应覆写 PID 文件，以确保重新运行时始终具有正确的 PID。

9. **启动 AI 管道**（在单独的命令/脚本中）在每个 RTStream 上用于音频索引 (audio indexing) 和视觉索引 (visual indexing)。从保存的会话信息文件中读取 RTStream ID。

10. **编写自定义事件处理逻辑**（在单独的命令/脚本中），根据您的用例读取实时事件。示例：
    - 当 `visual_index` 提到 "Slack" 时记录 Slack 活动
    - 当 `audio_index` 事件到达时总结讨论内容
    - 当 `transcript` 中出现特定关键词时触发告警
    - 从屏幕描述中跟踪应用程序使用情况

11. **完成后停止捕获**——向捕获进程发送 SIGTERM。该进程应在信号处理器中调用 `client.stop_capture()` 和 `client.shutdown()`。

12. **等待导出**，通过读取事件直到看到 `capture_session.exported`。此事件包含 `exported_video_id`、`stream_url` 和 `player_url`。停止捕获后可能需要几秒钟。

13. **在收到导出事件后停止 WebSocket 监听器**。使用 `kill $(cat /tmp/videodb_ws_pid)` 干净地终止它。

---

## 关闭顺序 (Shutdown Sequence)

正确的关闭顺序对于确保捕获所有事件非常重要：

1. **停止捕获会话** — `client.stop_capture()` 然后 `client.shutdown()`
2. **等待导出事件** — 轮询 `/tmp/videodb_events.jsonl` 以获取 `capture_session.exported`
3. **停止 WebSocket 监听器** — `kill $(cat /tmp/videodb_ws_pid)`

不要在收到导出事件之前终止 WebSocket 监听器，否则您将丢失最终的视频 URL。

---

## 脚本 (Scripts)

| 脚本 | 描述 |
|--------|-------------|
| `scripts/ws_listener.py` | WebSocket 事件监听器（转储为 JSONL 格式） |

### ws_listener.py 使用方法

```bash
# Start listener in background (append to existing events)
python scripts/ws_listener.py &

# Start listener with clear (new session, clears old events)
python scripts/ws_listener.py --clear &

# Custom output directory
python scripts/ws_listener.py --clear /path/to/events &

# Stop the listener
kill $(cat /tmp/videodb_ws_pid)
```

**选项 (Options)：**
- `--clear`：在启动前清除事件文件。在开始新的捕获会话时使用。

**输出文件 (Output files)：**
- `videodb_events.jsonl` - 所有 WebSocket 事件
- `videodb_ws_id` - WebSocket 连接 ID（用于 `ws_connection_id` 参数）
- `videodb_ws_pid` - 进程 ID（用于停止监听器）

**功能特性 (Features)：**
- 连接断开时自动重连，采用指数退避 (exponential backoff)
- 在 SIGINT/SIGTERM 信号下优雅关闭
- PID 文件便于进程管理
- 连接状态日志记录
