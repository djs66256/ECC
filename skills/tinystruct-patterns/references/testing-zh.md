# tinystruct 测试模式

## 何时使用

在为使用 **JUnit 5** 的应用程序编写单元测试时使用这些模式。这些模式对于验证 Action（动作）逻辑、路由注册和 HTTP 模式行为至关重要。

## 工作原理

### 单元测试应用程序
ActionRegistry 是一个 Singleton（单例）。要测试应用程序：
1. 实例化应用程序。
2. 提供一个 `Settings` 对象（触发 `init()` 和注解处理）。
3. 使用 `app.invoke(path, args)` 直接测试逻辑。

### HTTP 集成测试
对于涉及内置 HTTP 服务器的测试：
1. 在后台线程中启动 `HttpServer`。
2. 使用 `ApplicationManager.call("start", context, Action.Mode.CLI)` 启动。
3. 使用 `Socket`（套接字）等待端口开放。
4. 使用 `URLRequest` 和 `HTTPHandler` 执行实际的请求。

## 示例

### 单元测试
```java
import org.junit.jupiter.api.*;
import org.tinystruct.system.Settings;

class MyAppTest {
    private MyApp app;

    @BeforeEach
    void setUp() {
        app = new MyApp();
        app.setConfiguration(new Settings());
        app.init(); // triggers @Action annotation processing and registers all actions
    }

    @Test
    void testHello() throws Exception {
        Object result = app.invoke("hello");
        Assertions.assertEquals("Hello!", result);
    }

    @Test
    void testGreet() throws Exception {
        Object result = app.invoke("greet", new Object[]{"James"});
        Assertions.assertEquals("Hello, James!", result);
    }
}
```

### ActionRegistry 匹配测试
```java
@Test
void testRouting() {
    ActionRegistry registry = ActionRegistry.getInstance();
    Action action = registry.getAction("greet/James");
    Assertions.assertNotNull(action);
}
```

### HTTP 集成模式
参考：`src/test/java/org/tinystruct/system/HttpServerHttpModeTest.java`

```java
// Pattern:
// 1. Start server in thread
// 2. Poll for port availability
// 3. Send HTTP request via HTTPHandler
// 4. Assert response body/status
```
