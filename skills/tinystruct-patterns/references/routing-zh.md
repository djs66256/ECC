# tinystruct @Action 路由参考 (Routing Reference)

## 何时使用 (When to Use)

在应用程序中使用 `@Action` 注解来为 CLI 命令和 HTTP 端点定义路由。当你需要将逻辑映射到特定路径、处理参数化请求或限制执行到特定 HTTP 方法，同时在不同环境中保持一致的命令结构时，都可以使用它。

## 工作原理 (How It Works)

`ActionRegistry` 解析 `@Action` 注解以构建路由表（routing table）。对于参数化方法，框架会自动将 Java 参数类型映射到对应的正则表达式段（regex segments）。

### 正则生成规则 (Regex Generation Rules)
- `getUser(int id)` → 模式：`^/?user/(-?\d+)$`
- `search(String query)` → 模式：`^/?search/([^/]+)$`

支持的参数类型：`String`、`int/Integer`、`long/Long`、`float/Float`、`double/Double`、`boolean/Boolean`、`char/Character`、`short/Short`、`byte/Byte`、`Date`（解析为 `yyyy-MM-dd HH:mm:ss`）。

### 模式值 (Mode Values)

| 模式 (Mode) | 触发条件 (When it triggers) |
|---|---|
| `DEFAULT` | 同时适用于 CLI 和 HTTP（GET、POST 等） |
| `CLI` | 仅 CLI 调度器 |
| `HTTP_GET` | 仅 HTTP GET |
| `HTTP_POST` | 仅 HTTP POST |
| `HTTP_PUT` | 仅 HTTP PUT |
| `HTTP_DELETE` | 仅 HTTP DELETE |
| `HTTP_PATCH` | 仅 HTTP PATCH |

> **注意：** 你可以使用 `Action.Mode.fromName(String methodName)` 将 HTTP 方法名映射到 `Mode`。未知值或空值返回 `Mode.DEFAULT`。

## 示例 (Examples)

### 基本动作声明 (Basic Action Declaration)
```java
@Action(
    value = "path/subpath",          // required: URI segment or CLI command
    description = "What it does",    // shown in --help output
    mode = Mode.DEFAULT,             // default: Mode.DEFAULT
    example = "bin/dispatcher path/subpath/42"
)
public String myAction(int id) { ... }
```

### 参数化路径 (Parameterized Paths)
```java
@Action("user/{id}")
public String getUser(int id) { ... }
// → CLI: bin/dispatcher user/42
// → HTTP: /?q=user/42
```

### 依赖注入 (Dependency Injection)
如果 `Request` 和/或 `Response` 作为参数出现，`ActionRegistry` 会自动从 `Context` 中注入它们：

```java
@Action(value = "upload", mode = Mode.HTTP_POST)
public String upload(Request<?, ?> req, Response<?, ?> res) throws ApplicationException {
    // Access raw request/response if needed
    return "ok";
}
```

### 路径匹配优先级 (Path Matching Priority)
如果两个方法共享相同的路径，框架会使用 `ActionRegistry` 中的第一个匹配项。使用显式的 `Mode` 值来消除歧义（例如，为表单的 GET 请求和提交的 POST 请求分别设置不同的模式）。
