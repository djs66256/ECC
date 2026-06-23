# tinystruct 架构与配置 (tinystruct Architecture and Configuration)

## 何时使用 (When to Use)

当您需要一个轻量级、高性能的 Java 框架，且将 CLI 和 HTTP 视为一等公民时，请选择 **tinystruct**。它非常适合微服务、CLI 工具和数据处理类应用，占用空间小，并具备零依赖的 JSON 处理能力。

## 工作原理 (How It Works)

### 核心架构 (Core Architecture)

该框架基于一个单例 (singleton) `ActionRegistry` 运行，它将 URL 模式（或命令字符串）映射到 `Action` 对象。当请求到达时，系统解析路径并调用相应的方法句柄 (method handle)。

#### 关键抽象 (Key Abstractions)

| 类/接口 (Class/Interface) | 角色 (Role) |
|---|---|
| `AbstractApplication` | 所有 tinystruct 应用程序的基类。继承此类。 |
| `@Action` 注解 | 将方法映射到 URI 路径（Web）或命令名称（CLI）。这是唯一的路由原语 (routing primitive)。 |
| `ActionRegistry` | 单例 (Singleton)，通过正则表达式将 URL 模式映射到 `Action` 对象。切勿直接实例化。 |
| `Action` | 封装 `MethodHandle` + 正则模式 + 优先级 + `Mode`（模式），用于分发。 |
| `Context` | 每个请求的状态存储。通过 `getContext()` 访问。持有 CLI 参数和 HTTP 请求/响应。 |
| `Dispatcher` | CLI 入口点 (`bin/dispatcher`)。读取 `--import` 以加载应用程序。 |
| `HttpServer` | 内置 HTTP 服务器。使用 `bin/dispatcher start --import org.tinystruct.system.HttpServer` 启动。 |

### 包结构图 (Package Map)

```
org.tinystruct/
├── AbstractApplication.java      ← 继承此类
├── Application.java              ← 接口
├── ApplicationException.java     ← 受检异常 (checked exception)
├── ApplicationRuntimeException.java ← 非受检异常 (unchecked exception)
├── application/
│   ├── Action.java               ← 运行时动作包装器
│   ├── ActionRegistry.java       ← 单例路由注册表
│   └── Context.java              ← 请求上下文
├── system/
│   ├── annotation/Action.java    ← @Action 注解 + Mode 枚举
│   ├── Dispatcher.java           ← CLI 分发器
│   ├── HttpServer.java           ← 内置 HTTP 服务器
│   ├── EventDispatcher.java      ← 事件总线 (event bus)
│   └── Settings.java             ← 读取 application.properties
├── data/
│   ├── component/Builder.java    ← JSON 对象（替代 Gson/Jackson）
│   ├── component/Builders.java   ← JSON 数组
│   ├── component/AbstractData.java ← 用于数据库持久化的基础 POJO
│   ├── component/Condition.java  ← 流式 SQL 查询构建器 (fluent SQL query builder)
│   ├── component/FieldType.java  ← SQL 到 Java 的类型映射
│   ├── Mapping.java              ← 读取 .map.xml 元数据
│   ├── DatabaseOperator.java     ← 底层 JDBC 包装器
│   └── FileEntity.java           ← 文件上传表示
├── http/                         ← Request, Response, Constants
│   └── SSEPushManager.java       ← 服务器推送事件 (Server-Sent Events) 管理
└── net/                          ← URLRequest, HTTPHandler（出站 HTTP）
```

### 模板行为与分发流程 (Template Behavior and Dispatch Flow)

默认情况下，该框架假定需要视图模板 (view template)。如果 `templateRequired` 为 `true`，`toString()` 会在 `src/main/resources/themes/<ClassName>.view` 中查找 `.view` 文件。使用 `setVariable("name", value)` 向模板传递数据，模板中使用 `{%name%}` 进行插值 (interpolation)。

## 示例 (Examples)

### 最小化应用程序初始化 (Minimal Application Initialization)
```java
@Override
public void init() {
    this.setTemplateRequired(false); // Skip .view template lookup for data-only apps
    // Do NOT call setAction() here — use @Action annotation instead
}
```

### 动作定义与 CLI 调用 (Action Definition and CLI Invocation)
```java
@Action("hello")
public String hello() {
    return "Hello, tinystruct!";
}
```
**通过分发器执行 (Execution via Dispatcher):**
```bash
bin/dispatcher hello
bin/dispatcher greet/James
bin/dispatcher echo --words "Hello" --import com.example.HelloApp
```

### 配置访问 (Configuration Access)
配置文件位于 `src/main/resources/application.properties`：
```java
String port = this.getConfiguration("server.port");
```
