---
name: tinystruct-patterns
description: 使用 tinystruct 框架开发应用程序模块或微服务时使用。涵盖路由、上下文管理、基于 Builder 的 JSON 处理、CLI/HTTP 双模式等模式。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# tinystruct 开发模式

**tinystruct** Java 框架用于构建模块的架构与实现模式。这是一个 CLI 和 HTTP 被同等对待的轻量级系统。

## 使用时机

- 扩展 `AbstractApplication` 创建新的 `Application` 模块时。
- 使用 `@Action` 定义路由和命令行操作（Action）时。
- 通过 `Context` 处理每个请求的状态时。
- 使用原生 `Builder` 组件进行 JSON 序列化时。
- 在 `application.properties` 中配置数据库连接或系统设置时。
- 通过 `ApplicationManager.init()` 生成或重新生成标准 `bin/dispatcher` 入口点时。
- 调试路由冲突（Action）或 CLI 参数解析时。

## 工作原理

tinystruct 框架将使用 `@Action` 注解的方法视为在终端和 Web 环境中均可路由的端点。应用程序通过扩展 `AbstractApplication` 创建，从而获得 `init()` 等核心生命周期钩子以及对请求 `Context`（上下文）的访问权限。

路由由 `ActionRegistry` 处理，它会自动将路径段映射到方法参数并注入依赖。对于纯数据服务，应使用原生 `Builder` 组件进行 JSON 序列化，以保持零依赖的轻量占用。框架还包含 `ApplicationManager` 工具，通过生成 `bin/dispatcher` 脚本来引导项目的运行环境。

## 示例

### 基本应用（MyService）
```java
public class MyService extends AbstractApplication {
    @Override
    public void init() {
        this.setTemplateRequired(false); // 对数据/API 应用禁用 .view 引用
    }

    @Override public String version() { return "1.0.0"; }

    @Action("greet")
    public String greet() {
        return "Hello from tinystruct!";
    }
}
```

### 带参数的路由（getUser）
```java
// Web: /api/user/123 或 CLI: "bin/dispatcher api/user/123"
@Action("api/user/(\\d+)")
public String getUser(int userId) {
    return "User ID: " + userId;
}
```

### HTTP 模式分支（login）
```java
@Action(value = "login", mode = Mode.HTTP_POST)
public boolean doLogin() {
    // 登录处理
    return true;
}
```

### 原生 JSON 数据处理（getData）
```java
@Action("api/data")
public Builder getData() throws ApplicationException {
    Builder builder = new Builder();
    builder.put("status", "success");
    Builder nested = new Builder();
    nested.put("id", 1);
    nested.put("name", "James");
    builder.put("data", nested);
    return builder;
}
```

## 配置

配置在 `src/main/resources/application.properties` 中管理。

## 测试模式

使用 JUnit 5，通过验证操作（Action）已在 `ActionRegistry` 中注册来测试操作。

## 危险信号与反模式

| 症状 | 正确模式 |
|---|---|
| 导入 `com.google.gson` 或 `com.fasterxml.jackson` | 使用 `org.tinystruct.data.component.Builder`。 |
| `.view` 文件出现 `FileNotFoundException` | 纯 API 应用在 `init()` 中调用 `setTemplateRequired(false)`。 |
| 在 `private` 方法上使用 `@Action` 注解 | 操作必须为 `public` 才能被框架注册。 |
| 在应用内硬编码 `main(String[] args)` | 使用 `bin/dispatcher` 作为所有模块的入口点。 |
| 手动注册 `ActionRegistry` | 优先使用 `@Action` 注解实现自动发现。 |

## 技术参考

详细指南位于 `references/` 目录：

- [架构与配置](references/architecture.md) — 抽象、包映射、属性
- [路由与@Action](references/routing.md) — 注解详情、模式、参数
- [数据处理](references/data-handling.md) — 使用原生 `Builder` 处理 JSON
- [系统与使用方法](references/system-usage.md) — Context、会话、事件、CLI 使用方法
- [测试模式](references/testing.md) — JUnit 5 集成与 ActionRegistry 测试
