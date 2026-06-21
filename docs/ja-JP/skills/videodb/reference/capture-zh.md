# 捕获指南 (Capture Guide)

## 概述

VideoDB Capture 支持具备 AI 处理功能的实时屏幕和音频录制。桌面捕获目前仅支持 **macOS**。

有关代码级别的详细信息（SDK 方法、事件结构、AI 管道），请参阅 [capture-reference.md](capture-reference.md)。

## 快速开始

1. **启动 WebSocket 监听器**：`python scripts/ws_listener.py --clear &`
2. **执行捕获代码**（参见下面的完整捕获工作流）
3. **事件写入位置**：`/tmp/videodb_events.jsonl`

***

## 完整捕获工作流

无需 Webhook 或轮询 LiveEvent。WebSocket 会传递包括会话生命周期事件在内的所有事件。

> **重要注意事项：** `CaptureClient` 必须在整个捕获过程中持续运行。它负责执行本地录制器二进制文件，并将屏幕/音频数据流式传输到 VideoDB。创建 `CaptureClient` 的 Python 进程一旦终止，录制器二进制文件就会结束，捕获将静默停止。务必将捕获代码作为**长期运行的后台进程**执行（例如 `nohup python capture_script.py &`），并使用信号处理机制（`asyncio.Event` + `SIGINT`/`SIGTERM`）确保其在被显式停止前一直存活。

1. 在后台启动 **WebSocket 监听器**。使用 `--clear` 标志清除旧事件。等待 WebSocket ID 文件创建完成。

2. **读取 WebSocket ID**。此 ID 用于捕获会话和 AI 管道。

3. **创建捕获会话**。为桌面客户端生成客户端令牌 (client token)。

4. 使用令牌**初始化 CaptureClient**。请求麦克风和屏幕捕获权限。

5. **列出并选择频道**（麦克风、显示器、系统音频）。对要持久化为视频的频道设置 `store = True`。

6. 在所选频道上**启动会话**。

7. **等待会话变为活跃状态** — 持续读取事件直到看到 `capture_session.active`。此事件包含 `rtstreams` 数组。将会话信息（会话 ID、RTStream ID）保存到文件中（例如 `/tmp/videodb_capture_info.json`），以便其他脚本读取。

8. **保持进程运行**。使用 `asyncio.Event` 配合 `SIGINT`/`SIGTERM` 信号处理器阻塞进程，直到被显式停止。写入 PID 文件（例如 `/tmp/videodb_capture_pid`），以便之后通过 `kill $(cat /tmp/videodb_capture_pid)` 停止进程。每次运行时覆盖 PID 文件，确保重新执行时始终持有正确的 PID。

9. **启动 AI 管道**（在另一个命令/脚本中），为每个 RTStream 创建音频索引和视觉索引。从保存的会话信息文件中读取 RTStream ID。

10. **编写自定义事件处理逻辑**（在另一个命令/脚本中），根据用例读取实时事件。例如：
    * 当 `visual_index` 提到 "Slack" 时记录 Slack 活动
    * 当 `audio_index` 事件到达时总结讨论内容
    * 当特定关键词出现在 `transcript` 中时触发警报
    * 根据屏幕描述追踪应用使用情况

11. **停止捕获** — 完成后，向捕获进程发送 SIGTERM。信号处理器应调用 `client.stop_capture()` 和 `client.shutdown()`。

12. **等待导出** — 持续读取事件直到看到 `capture_session.exported`。此事件包含 `exported_video_id`、`stream_url` 和 `player_url`。停止捕获后，这可能需要几秒钟。

13. **停止 WebSocket 监听器** — 收到导出事件后，通过 `kill $(cat /tmp/videodb_ws_pid)` 干净地终止它。

***

## 关闭顺序

为确保所有事件都被捕获，正确的关闭顺序至关重要：

1. **停止捕获会话** — `client.stop_capture()` 然后 `client.shutdown()`
2. **等待导出事件** — 在 `/tmp/videodb_events.jsonl` 中轮询 `capture_session.exported`
3. **停止 WebSocket 监听器** — `kill $(cat /tmp/videodb_ws_pid)`

**不要**在收到导出事件之前停止 WebSocket 监听器，否则将无法收到最终的视频 URL。

***

## 脚本

| 脚本 | 说明 |
|--------|-------------|
| `scripts/ws_listener.py` | WebSocket 事件监听器（转储到 JSONL） |

### ws_listener.py 的使用方法

```bash
# 在后台启动监听器（追加到现有事件）
python scripts/ws_listener.py &

# 使用 clear 模式启动监听器（新会话，清除旧事件）
python scripts/ws_listener.py --clear &

# 自定义输出目录
python scripts/ws_listener.py --clear /path/to/events &

# 停止监听器
kill $(cat /tmp/videodb_ws_pid)
```

**选项：**

* `--clear`：启动前清除事件文件。在开始新的捕获会话时使用。

**输出文件：**

* `videodb_events.jsonl` - 所有 WebSocket 事件
* `videodb_ws_id` - WebSocket 连接 ID（用于 `ws_connection_id` 参数）
* `videodb_ws_pid` - 进程 ID（用于停止监听器）

**功能：**

* 连接断开时通过指数退避 (exponential backoff) 自动重连
* SIGINT/SIGTERM 下的优雅关闭 (graceful shutdown)
* 用于进程管理的 PID 文件
* 连接状态日志记录
