---
paths:
  - "**/*.dart"
  - "**/pubspec.yaml"
  - "**/AndroidManifest.xml"
  - "**/Info.plist"
translated_from: security.md
translated_at: 2026-06-21
---
# Dart/Flutter 安全性

> 此文件使用 Dart、Flutter 以及移动端特定内容扩展了 [common/security.md](../common/security.md)。

## 密钥管理

- 不要将 API 密钥、令牌、认证信息硬编码到 Dart 源代码中
- 编译时配置使用 `--dart-define` 或 `--dart-define-from-file`（这些值并非真正的密钥 — 服务端密钥请使用后端代理）
- 使用 `flutter_dotenv` 或等效方案，并将 `.env` 文件添加到 `.gitignore`
- 运行时密钥应存储在平台的安全存储中：`flutter_secure_storage`（iOS 使用 Keychain，Android 使用 EncryptedSharedPreferences）

```dart
// 错误做法
const apiKey = 'sk-abc123...';

// 正确做法 — 编译时配置（可配置的值，而非密钥）
const apiKey = String.fromEnvironment('API_KEY');

// 正确做法 — 从安全存储获取运行时密钥
final token = await secureStorage.read(key: 'auth_token');
```

## 网络安全

- 强制使用 HTTPS — 生产环境中禁止 `http://` 调用
- 配置 Android 的 `network_security_config.xml` 以阻止明文流量
- 设置 `Info.plist` 中的 `NSAppTransportSecurity` 以禁止任意加载
- 为所有 HTTP 客户端设置请求超时 — 不要使用默认值
- 对安全敏感的端点考虑使用证书锁定（Certificate Pinning）

```dart
// 配置了超时和 HTTPS 强制的 Dio
final dio = Dio(BaseOptions(
  baseUrl: 'https://api.example.com',
  connectTimeout: const Duration(seconds: 10),
  receiveTimeout: const Duration(seconds: 30),
));
```

## 输入验证

- 在将用户输入发送到 API 或存储之前，对所有用户输入进行验证和清理
- 不要将未清理的输入传递给 SQL 查询 — 使用参数化查询（sqflite、drift）
- 在导航前对深度链接 URL 进行清理 — 验证 scheme、host 和 path 参数
- 在导航前使用 `Uri.tryParse` 进行验证

```dart
// 错误做法 — SQL 注入
await db.rawQuery("SELECT * FROM users WHERE email = '$userInput'");

// 正确做法 — 参数化查询
await db.query('users', where: 'email = ?', whereArgs: [userInput]);

// 错误做法 — 未经验证的深度链接
final uri = Uri.parse(incomingLink);
context.go(uri.path); // 可能导致导航到任意路由

// 正确做法 — 验证后的深度链接
final uri = Uri.tryParse(incomingLink);
if (uri != null && uri.host == 'myapp.com' && _allowedPaths.contains(uri.path)) {
  context.go(uri.path);
}
```

## 数据保护

- 令牌、PII 和认证信息仅存储在 `flutter_secure_storage` 中
- 不要将敏感数据以明文形式写入 `SharedPreferences` 或本地文件
- 登出时清除认证状态：包括令牌、缓存的用户数据和 Cookie
- 对敏感操作使用生物识别认证（`local_auth`）
- 不要将敏感数据记录到日志中 — 禁止使用 `print(token)` 或 `debugPrint(password)`

## Android 特有

- 仅在 `AndroidManifest.xml` 中声明必要的权限
- Android 组件（`Activity`、`Service`、`BroadcastReceiver`）仅在必要时导出。不需要时添加 `android:exported="false"`
- 检查 Intent 过滤器 — 具有隐式 Intent 过滤器的已导出组件可被任何应用访问
- 在显示敏感数据的界面上使用 `FLAG_SECURE`（防止截屏）

```xml
<!-- AndroidManifest.xml — 限制导出的组件 -->
<activity android:name=".MainActivity" android:exported="true">
    <!-- 只有启动 Activity 需要 exported=true -->
</activity>
<activity android:name=".SensitiveActivity" android:exported="false" />
```

## iOS 特有

- 仅在 `Info.plist` 中声明必要的使用说明（如 `NSCameraUsageDescription`）
- 将密钥存储在 Keychain 中 — `flutter_secure_storage` 在 iOS 上使用 Keychain
- 使用 App Transport Security (ATS) — 禁止任意加载
- 为敏感文件启用数据保护授权（Data Protection Entitlement）

## WebView 安全性

- 使用 `webview_flutter` v4+（`WebViewController` / `WebViewWidget`）— 已移除旧的 `WebView` 组件
- 除非明确需要，否则禁用 JavaScript（`JavaScriptMode.disabled`）
- 在加载 URL 之前进行验证 — 不要通过深度链接加载任意 URL
- 除非绝对必要且经过严格沙箱隔离，否则不要向 JavaScript 暴露 Dart 回调
- 使用 `NavigationDelegate.onNavigationRequest` 拦截并验证导航请求

```dart
// webview_flutter v4+ API（WebViewController + WebViewWidget）
final controller = WebViewController()
  ..setJavaScriptMode(JavaScriptMode.disabled) // 除非需要，否则禁用
  ..setNavigationDelegate(
    NavigationDelegate(
      onNavigationRequest: (request) {
        final uri = Uri.tryParse(request.url);
        if (uri == null || uri.host != 'trusted.example.com') {
          return NavigationDecision.prevent;
        }
        return NavigationDecision.navigate;
      },
    ),
  );

// 在组件树中:
WebViewWidget(controller: controller)
```

## 混淆与构建安全

- 在发布构建中启用混淆：`flutter build apk --obfuscate --split-debug-info=./debug-info/`
- `--split-debug-info` 的输出应从版本控制中排除（仅用于崩溃符号化）
- 确保 ProGuard/R8 规则不会意外暴露序列化类
- 在发布前运行 `flutter analyze` 并处理所有警告
