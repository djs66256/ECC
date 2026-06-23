---
name: tinystruct-patterns
description: 使用 tinystruct Java 框架进行开发的专家指南。当处理 tinystruct 代码库或任何基于 tinystruct 构建的项目时使用——包括创建 Application 类、@Action 映射路由、单元测试、ActionRegistry、HTTP/CLI 双模式处理、内置 HTTP 服务器、事件系统、JSON（使用 Builder/Builders）、基于 AbstractData 的数据库持久化、POJO 生成、服务器推送事件 (SSE)、文件上传和出站 HTTP 网络请求。
metadata:
  origin: ECC
translated_from: SKILL.md
translated_at: "2026-06-22"
---

# tinystruct 开发模式

使用 **tinystruct** Java 框架构建模块的架构和实现模式——这是一个轻量级、高性能的框架，将 CLI 和 HTTP 视为平等的公民，无需 `main()` 方法且配置极简。

## 核心原则

**CLI 和 HTTP 是平等的公民。** 理想情况下，每个使用 `@Action` 注解的方法都应无需修改即可从终端和网络浏览器两种方式运行。这种"双模式"能力是 tinystruct 的核心设计理念。

## 何时激活

### 使用场景

- 通过扩展 `AbstractApplication` 创建新的 `Application` 模块。
- 使用 `@Action` 定义路由和命令行操作。
- 通过 `Context` 处理每个请求的状态。
- 使用原生 `Builder` 和 `Builders` 组件进行 JSON 序列化。
- 通过 `AbstractData` POJO 进行数据库持久化操作。
- 使用 `generate` 命令从数据库表生成 POJO。
- 实现服务器推送事件 (Server-Sent Events, SSE) 实现实时推送。
- 通过 multipart 数据（multipart data）处理文件上传。
- 使用 `URLRequest` 和 `HTTPHandler` 发起出站 HTTP 请求。
- 在 `application.properties` 中配置数据库连接或系统设置。
- 调试路由冲突（Actions）或 CLI 参数解析。

## 工作原理

tinystruct 框架将任何使用 `@Action` 注解的方法视为终端和网络环境均可路由的端点。应用程序通过扩展 `AbstractApplication` 创建，该类提供了如 `init()` 等核心生命周期钩子（lifecycle hooks）以及对请求 `Context` 的访问。

路由由 `ActionRegistry` 处理，它自动将路径段映射到方法参数并注入依赖。对于纯数据服务，应使用原生 `Builder` 和 `Builders` 组件进行 JSON 序列化，以保持零依赖（zero-dependency）的代码足迹。数据库层使用 `AbstractData` POJO 配合 XML 映射文件进行增删改查 (CRUD) 操作，无需外部 ORM 库。

## 示例

### 基础应用 (MyService)
```java
public class MyService extends AbstractApplication {
    @Override
    public void init() {
        this.setTemplateRequired(false); // Disable .view lookup for data/API apps
    }

    @Override public String version() { return "1.0.0"; }

    @Action("greet")
    public String greet() {
        return "Hello from tinystruct!";
    }

    // Path parameter: GET /?q=greet/James  OR  bin/dispatcher greet/James
    @Action("greet")
    public String greet(String name) {
        return "Hello, " + name + "!";
    }
}
```

### HTTP 模式消歧 (login)
```java
@Action(value = "login", mode = Mode.HTTP_POST)
public String doLogin(Request<?, ?> request) throws ApplicationException {
    request.getSession().setAttribute("userId", "42");
    return "Logged in";
}
```

### 原生 JSON 数据处理 (Builder + Builders)
```java
import org.tinystruct.data.component.Builder;
import org.tinystruct.data.component.Builders;

@Action("api/data")
public String getData() throws ApplicationException {
    Builders dataList = new Builders();
    Builder item = new Builder();
    item.put("id", 1);
    item.put("name", "James");
    dataList.add(item);

    Builder response = new Builder();
    response.put("status", "success");
    response.put("data", dataList);
    return response.toString(); // {"status":"success","data":[{"id":1,"name":"James"}]}
}
```

### SSE（服务器推送事件）
```java
import org.tinystruct.http.SSEPushManager;

@Action("sse/connect")
public String connect() {
    return "{\"type\":\"connect\",\"message\":\"Connected to SSE\"}";
}

// Push to a specific client
String sessionId = getContext().getId();
Builder msg = new Builder();
msg.put("text", "Hello, user!");
SSEPushManager.getInstance().push(sessionId, msg);

// Broadcast to all
// Broadcast to all
SSEPushManager.getInstance().broadcast(msg);
```

### 文件上传
```java
import org.tinystruct.data.FileEntity;

@Action(value = "upload", mode = Mode.HTTP_POST)
public String upload(Request<?, ?> request) throws ApplicationException {
    List<FileEntity> files = request.getAttachments();
    if (files != null) {
        for (FileEntity file : files) {
            System.out.println("Uploaded: " + file.getFilename());
        }
    }
    return "Upload OK";
}
```

## MCP 服务器与工具集成

tinystruct 从 SDK 版本 **`1.7.26`** 开始原生支持模型上下文协议 (Model Context Protocol, MCP)。
MCP API（例如 `org.tinystruct.mcp.MCPTool`、`org.tinystruct.mcp.MCPServer`、`org.tinystruct.mcp.MCPException`）直接包含在核心依赖中：
```xml
<dependency>
    <groupId>org.tinystruct</groupId>
    <artifactId>tinystruct</artifactId>
    <version>1.7.26</version>
</dependency>
```

> **安全警告（提示注入）：**
> 工具返回值会直接回馈到 AI 模型的上下文窗口中。你 **必须** 在将调用方提供的参数包含到工具返回字符串之前对其进行验证和清理。未能清理输入可能导致攻击者注入对抗性指令（提示注入, Prompt Injection），从而覆盖模型的行为。始终验证长度、字符集和空值。

**创建 MCP 工具 (MCP Tool)：**
1. 扩展 `org.tinystruct.mcp.MCPTool`。
2. 使用 `@Action` 注解操作，并使用 `@Argument` 在 `arguments` 数组中声明参数。
3. 通过匹配 `@Argument` 中键值（keys）的显式方法参数来接收参数。（不要使用 `getContext().getAttribute(...)` 获取工具参数。）

```java
import org.tinystruct.mcp.MCPTool;
import org.tinystruct.mcp.MCPException;
import org.tinystruct.system.annotation.Action;
import org.tinystruct.system.annotation.Argument;

public class MyCustomTool extends MCPTool {
    public MyCustomTool() {
        super("custom", "A custom tool for demonstrating MCP");
    }

    @Action(
        value = "custom/hello",
        description = "Say hello to someone",
        arguments = {
            @Argument(key = "name", description = "The name to greet", type = "string", optional = false)
        }
    )
    public String hello(String name) throws MCPException {
        // SECURITY: Validate/sanitize tool inputs before returning to the model
        // to prevent prompt injection vulnerabilities.
        if (name == null || name.length() > 50 || !name.matches("^[a-zA-Z0-9 ]+$")) {
            throw new MCPException("Invalid name provided");
        }
        return "Hello, " + name + "!";
    }
}
```

**部署 MCP 服务器 (MCP Server)：**
1. 扩展 `org.tinystruct.mcp.MCPServer`。
2. 重写 `init()` 并使用 `this.registerTool()` 注册你的工具。框架会自动扫描并映射 `@Action` 方法。

```java
import org.tinystruct.mcp.MCPServer;

public class MyMCPServer extends MCPServer {
    @Override
    public void init() {
        super.init();
        this.registerTool(new MyCustomTool());
    }

    @Override
    public String version() {
        return "1.0.0";
    }
}
```

通过调度器 (dispatcher) 运行服务器：
```bash
bin/dispatcher start --import org.tinystruct.system.HttpServer --import com.example.MyMCPServer
```

## 配置

设置项在 `src/main/resources/application.properties` 中管理。

```properties
# Database
driver=org.h2.Driver
database.url=jdbc:h2:~/mydb
database.user=sa
database.password=

# Server
default.home.page=hello
server.port=8080

# Locale
default.language=en_US

# Session (Redis for clustered environments)
# default.session.repository=org.tinystruct.http.RedisSessionRepository
# redis.host=127.0.0.1
# redis.port=6379
```

在应用中访问配置值：
```java
String port = this.getConfiguration("server.port");
```

## 警示标志与反模式

| 症状 | 正确模式 |
|---|---|
| 导入 `com.google.gson` 或 `com.fasterxml.jackson` | 使用 `org.tinystruct.data.component.Builder` / `Builders`。 |
| 使用 `List<Builder>` 表示 JSON 数组 | 使用 `Builders` 以避免泛型类型擦除问题。 |
| `ApplicationRuntimeException: template not found` | 在纯 API 应用的 `init()` 中调用 `setTemplateRequired(false)`。 |
| 将 `private` 方法用 `@Action` 注解 | Action 方法必须为 `public` 才能被框架注册。 |
| 在应用中硬编码 `main(String[] args)` | 所有模块使用 `bin/dispatcher` 作为入口点。 |
| 手动注册 `ActionRegistry` | 优先使用 `@Action` 注解进行自动发现。 |
| 运行时找不到 Action | 确保类通过 `--import` 导入或在 `application.properties` 中列出。 |
| CLI 参数不可见 | 使用 `--key value` 传递；通过 `getContext().getAttribute("--key")` 访问。 |
| 两个方法相同路径，错误的方法被触发 | 设置显式的 `mode`（例如 `HTTP_GET` vs `HTTP_POST`）以消除歧义。 |

## 最佳实践

1. **粒度化应用**：将逻辑拆分为更小、更聚焦的应用，而不是一个庞大的类。
2. **在 `init()` 中设置**：利用 `init()` 进行设置（配置、数据库），而非使用构造函数。不要调用 `setAction()`——使用 `@Action` 注解。
3. **模式感知 (Mode Awareness)**：在 `@Action` 中使用 `Mode` 参数，将敏感操作限制为仅 `CLI` 或特定的 HTTP 方法。
4. **上下文优于参数**：对于可选的 CLI 标志，使用 `getContext().getAttribute("--flag")`，而不是向方法签名添加参数。
5. **异步事件**：对于由事件触发的重型任务，在事件处理器内部使用 `CompletableFuture.runAsync()`。

## 技术参考

详细指南请参阅 `references/` 目录：

- [架构与配置](references/architecture.md) — 抽象层、包映射、属性配置
- [路由与 @Action](references/routing.md) — 注解详情、模式、参数
- [数据处理](references/data-handling.md) — Builder、Builders、JSON 序列化与解析
- [数据库持久化](references/database.md) — AbstractData POJO、增删改查 (CRUD)、XML 映射、POJO 生成
- [系统与用法](references/system-usage.md) — 上下文 (Context)、会话 (Sessions)、SSE、文件上传、事件、网络
- [测试模式](references/testing.md) — JUnit 5 单元测试和 HTTP 集成测试

## 参考源文件（内部）

- `src/main/java/org/tinystruct/AbstractApplication.java` — 核心基类，包含生命周期钩子
- `src/main/java/org/tinystruct/system/annotation/Action.java` — 注解与模式
- `src/main/java/org/tinystruct/application/ActionRegistry.java` — 路由引擎
- `src/main/java/org/tinystruct/data/component/Builder.java` — JSON 对象序列化器
- `src/main/java/org/tinystruct/data/component/Builders.java` — JSON 数组序列化器
- `src/main/java/org/tinystruct/data/component/AbstractData.java` — 基础 POJO 类，包含增删改查 (CRUD) 操作
- `src/main/java/org/tinystruct/data/Mapping.java` — 映射 XML 解析器
- `src/main/java/org/tinystruct/data/tools/MySQLGenerator.java` — POJO 生成器参考
- `src/main/java/org/tinystruct/data/component/FieldType.java` — SQL 到 Java 类型映射
- `src/main/java/org/tinystruct/data/component/Condition.java` — 流畅 SQL 查询构建器
- `src/main/java/org/tinystruct/http/SSEPushManager.java` — SSE 连接管理
- `src/test/java/org/tinystruct/application/ActionRegistryTest.java` — 注册表测试示例
- `src/test/java/org/tinystruct/system/HttpServerHttpModeTest.java` — HTTP 集成测试模式
