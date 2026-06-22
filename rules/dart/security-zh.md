---
paths:
  - "**/*.dart"
  - "**/pubspec.yaml"
  - "**/AndroidManifest.xml"
  - "**/Info.plist"
translated_from: security.md
translated_at: 2026-06-22
---
# Dart/Flutter 安全指南

> 本文档在 [common/security.md](../common/security.md) 基础上，增加了 Dart、Flutter 和移动端特定的安全内容。

## 密钥管理 (Secrets Management)

- 切勿在 Dart 源代码中硬编码 API 密钥、令牌或凭据
- 使用 `--dart-define` 或 `--dart-define-from-file` 进行编译时配置（这些值并非真正机密——服务端密钥应通过后端代理处理）
- 使用 `flutter_dotenv` 或同类工具，并将 `.env` 文件列入 `.gitignore`
- 将运行时密钥存储在平台安全存储中：`flutter_secure_storage`（iOS 使用 Keychain，Android 使用 EncryptedSharedPreferences）

```dart
// 错误做法
const apiKey = 'sk-abc123...';

// 正确做法——编译时配置（非秘密，仅可配置）
const apiKey = String.fromEnvironment('API_KEY');

// 正确做法——来自安全存储的运行时密钥
final token = await secureStorage.read(key: 'auth_token');
```

## 网络安全 (Network Security)

- 强制使用 HTTPS——生产环境中禁止 `http://` 调用
- 配置 Android 的 `network_security_config.xml` 以阻止明文流量
- 在 `Info.plist` 中设置 `NSAppTransportSecurity` 以禁止任意网络请求
- 为所有 HTTP 客户端设置请求超时——切勿保留默认值
- 对高安全端点考虑证书绑定 (certificate pinning)

```dart
// 使用 Dio 并设置超时和 HTTPS 强制
final dio = Dio(BaseOptions(
  baseUrl: 'https://api.example.com',
  connectTimeout: const Duration(seconds: 10),
  receiveTimeout: const Duration(seconds: 30),
));
```

## 输入验证 (Input Validation)

- 在发送到 API 或存储之前，验证并清理所有用户输入
- 切勿将未清理的输入传递给 SQL 查询——使用参数化查询（sqflite、drift）
- 在导航前对深层链接 URL 进行清理——验证 scheme、host 和路径参数
- 使用 `Uri.tryParse` 并在导航前进行验证

```dart
// 错误做法——SQL 注入
await db.rawQuery("SELECT * FROM users WHERE email = '$userInput'");

// 正确做法——参数化
await db.query('users', where: 'email = ?', whereArgs: [userInput]);

// 错误做法——未验证的深层链接
final uri = Uri.parse(incomingLink);
context.go(uri.path); // 可能导航到任意路由

// 正确做法——已验证的深层链接
final uri = Uri.tryParse(incomingLink);
if (uri != null && uri.host == 'myapp.com' && _allowedPaths.contains(uri.path)) {
  context.go(uri.path);
}
```

## 数据保护 (Data Protection)

- 仅将令牌、个人身份信息 (PII) 和凭据存储在 `flutter_secure_storage` 中
- 切勿将敏感数据以明文形式写入 `SharedPreferences` 或本地文件
- 在登出时清除认证状态：令牌、缓存的用户数据、Cookie
- 对敏感操作使用生物识别认证 (`local_auth`)
- 避免记录敏感数据——不要使用 `print(token)` 或 `debugPrint(password)`

## Android 特定事项 (Android-Specific)

- 仅在 `AndroidManifest.xml` 中声明必需的权限
- 仅在必要时导出 Android 组件（`Activity`、`Service`、`BroadcastReceiver`）；若无需导出，添加 `android:exported="false"`
- 检查 intent 过滤器——带有隐式 intent 过滤器的导出组件可被任意应用访问
- 对显示敏感数据的屏幕使用 `FLAG_SECURE`（阻止截图）

```xml
<!-- AndroidManifest.xml — 限制导出组件 -->
<activity android:name=".MainActivity" android:exported="true">
    <!-- 只有启动器 activity 需要 exported=true -->
</activity>
<activity android:name=".SensitiveActivity" android:exported="false" />
```

## iOS 特定事项 (iOS-Specific)

- 仅在 `Info.plist` 中声明必需的使用描述（`NSCameraUsageDescription` 等）
- 将密钥存储在 Keychain 中——`flutter_secure_storage` 在 iOS 上使用 Keychain
- 使用 App Transport Security (ATS)——禁止任意网络请求
- 为敏感文件启用数据保护授权

## WebView 安全 (WebView Security)

- 使用 `webview_flutter` v4+（`WebViewController` / `WebViewWidget`）——旧的 `WebView` 部件已被移除
- 除非明确需要，否则禁用 JavaScript（`JavaScriptMode.disabled`）
- 在加载前验证 URL——切勿从深层链接加载任意 URL
- 除非绝对需要且经过仔细沙箱隔离，切勿向 JavaScript 暴露 Dart 回调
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

// 在部件树中：
WebViewWidget(controller: controller)
```

## 混淆与构建安全 (Obfuscation and Build Security)

- 在发布构建中启用混淆：`flutter build apk --obfuscate --split-debug-info=./debug-info/`
- 将 `--split-debug-info` 输出排除在版本控制之外（仅用于崩溃符号化）
- 确保 ProGuard/R8 规则不会意外暴露序列化类
- 在发布前运行 `flutter analyze` 并处理所有警告
