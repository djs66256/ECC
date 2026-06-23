# tinystruct 系统与使用参考

## 何时使用

使用这些模式来处理请求状态、管理 Web 会话、实现服务器推送事件 (Server-Sent Events, SSE)、处理文件上传，或执行出站 HTTP 请求。

## 工作原理

### Context（上下文）与 CLI（命令行）参数
`Context`（上下文）是存储请求特定状态的主要数据容器。通过 `--key value` 形式传入的 CLI（命令行）标志会被存储在 `Context` 中，键名为 `"--key"`。

### 会话管理 (Session Management)
可插拔架构。默认实现为 `MemorySessionRepository`。可通过 `application.properties` 配置 Redis：
```properties
default.session.repository=org.tinystruct.http.RedisSessionRepository
redis.host=127.0.0.1
redis.port=6379
```

### 服务器推送事件 (Server-Sent Events, SSE)
内置对实时推送的支持。当 `HttpServer` 检测到 `Accept: text/event-stream` 请求头时，会自动处理 SSE（服务器推送事件）的生命周期。连接通过会话 ID 在 `SSEPushManager` 中进行追踪。

### 出站网络请求 (Outbound Networking)
使用 `URLRequest` 和 `HTTPHandler` 向外部服务发起 HTTP 请求。

## 示例

### Context（上下文）与 CLI（命令行）参数
```java
@Action("echo")
public String echo() {
    // CLI: bin/dispatcher echo --words "Hello World"
    Object words = getContext().getAttribute("--words");
    if (words != null) return words.toString();
    return "No words provided";
}
```

### 会话管理 (Session Management)
```java
@Action(value = "login", mode = Mode.HTTP_POST)
public String login(Request<?, ?> request) {
    request.getSession().setAttribute("userId", "42");
    return "Logged in";
}
```

### 服务器推送事件 (Server-Sent Events, SSE)
```java
@Action("sse/connect")
public String connect() {
    return "{\"type\":\"connect\",\"message\":\"Connected\"}";
}

// In another method or event handler:
String sessionId = getContext().getId();
SSEPushManager.getInstance().push(sessionId, new Builder().put("msg", "hello"));
```

### 文件上传 (File Uploads)
```java
import org.tinystruct.data.FileEntity;

@Action(value = "upload", mode = Mode.HTTP_POST)
public String upload(Request<?, ?> request) throws ApplicationException {
    List<FileEntity> files = request.getAttachments();
    if (files != null) {
        for (FileEntity file : files) {
            // file.getFilename(), file.getContent()
        }
    }
    return "Uploaded";
}
```

### 出站 HTTP 请求 (Outbound HTTP)
```java
import org.tinystruct.net.URLRequest;
import org.tinystruct.net.handlers.HTTPHandler;

URLRequest request = new URLRequest(new URL("https://api.example.com"));
request.setMethod("POST").setBody("{\"data\":\"val\"}");

HTTPHandler handler = new HTTPHandler();
var response = handler.handleRequest(request);
if (response.getStatusCode() == 200) {
    String body = response.getBody();
}
```

### 事件系统 (Event System)
在 `init()` 中注册处理器以执行异步任务。
```java
EventDispatcher.getInstance().registerHandler(MyEvent.class, event -> {
    CompletableFuture.runAsync(() -> doHeavyWork(event.getPayload()));
});
```
