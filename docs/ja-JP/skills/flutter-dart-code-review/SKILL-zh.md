---
name: flutter-dart-code-review
description: 覆盖 Widget 最佳实践、状态管理模式（BLoC、Riverpod、Provider、GetX、MobX、Signals）、Dart 惯用法、性能、无障碍、安全性和整洁架构的库无关 Flutter/Dart 代码审查清单。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# Flutter/Dart 代码审查最佳实践

用于审查 Flutter/Dart 应用程序的全面且库无关的清单。无论使用何种状态管理解决方案、路由库或 DI 框架，这些原则均适用。

---

## 1. 项目整体健康状况

- [ ] 项目遵循一致的文件夹结构（按功能优先或按层优先）
- [ ] 适当的关注点分离：UI、业务逻辑、数据层
- [ ] Widget 中不包含业务逻辑；Widget 应纯用于展示
- [ ] `pubspec.yaml` 已整理 — 无未使用的依赖项，版本已适当锁定
- [ ] `analysis_options.yaml` 包含严格的 lint 规则集和严格的分析器设置
- [ ] 生产代码中没有 `print()` 语句 — 使用 `dart:developer` 的 `log()` 或日志记录包
- [ ] 生成的文件（`.g.dart`、`.freezed.dart`、`.gr.dart`）保持最新或包含在 `.gitignore` 中
- [ ] 平台特定代码已隔离在抽象层之后

---

## 2. Dart 语言陷阱

- [ ] **隐式 dynamic**：缺少类型注解导致 `dynamic` — 启用 `strict-casts`、`strict-inference`、`strict-raw-types`
- [ ] **Null 安全误用**：过度使用 `!`（bang 运算符）而非适当的 null 检查或 Dart 3 的模式匹配（`if (value case var v?)`）
- [ ] **类型提升失败**：在局部变量提升可用的地方使用 `this.field`
- [ ] **捕获过于宽泛的异常**：无 `on` 子句的 `catch (e)`；始终指定异常类型
- [ ] **捕获 `Error`**：`Error` 的子类型表示缺陷，不应被捕获
- [ ] **未使用的 `async`**：标记为 `async` 但未使用 `await` 的函数 — 产生不必要的开销
- [ ] **过度使用 `late`**：在 nullable 类型或构造函数初始化更安全的地方使用 `late`；将错误推迟到运行时
- [ ] **循环中的字符串拼接**：重复构建字符串时应使用 `StringBuffer` 而非 `+`
- [ ] **`const` 上下文中的可变状态**：`const` 构造函数类的字段不应是可变的
- [ ] **忽略 `Future` 返回值**：应使用 `await` 或显式调用 `unawaited()` 以表明意图
- [ ] **本可用 `final` 的地方使用 `var`**：局部变量优先使用 `final`，编译时常量优先使用 `const`
- [ ] **相对导入**：为保持一致性，应使用 `package:` 导入
- [ ] **公开可变集合**：公开 API 应返回不可变视图而非原始 `List`/`Map`
- [ ] **缺乏 Dart 3 模式匹配**：优先使用 switch 表达式和 `if-case`，而非冗长的 `is` 检查和手动转型
- [ ] **为多个返回值创建一次性类**：应使用 Dart 3 的记录类型 `(String, int)`，而非一次性使用的 DTO
- [ ] **生产代码中的 `print()`**：使用 `dart:developer` 的 `log()` 或项目的日志记录包；`print()` 没有日志级别，无法进行过滤

---

## 3. Widget 最佳实践

### Widget 分解：
- [ ] 没有单个 Widget 的 `build()` 方法超过约 80-100 行
- [ ] Widget 根据封装和变化方式（重建边界）进行划分
- [ ] 返回 Widget 的私有 `_build*()` 辅助方法已提取为独立的 Widget 类（以支持元素复用、const 传播和框架优化）
- [ ] 在不需要可变局部状态时，优先使用 StatelessWidget
- [ ] 提取出的 Widget 如果可复用，应放在独立的文件中

### Const 的使用：
- [ ] 尽可能使用 `const` 构造函数 — 防止不必要的重建
- [ ] 对不会变化的集合使用 `const` 字面量（`const []`、`const {}`）
- [ ] 所有字段均为 final 时，构造函数声明为 `const`

### Key 的使用：
- [ ] 在列表/网格中使用 `ValueKey` 以在排序时保持状态
- [ ] 谨慎使用 `GlobalKey` — 仅在确实需要跨树访问状态时使用
- [ ] 不要在 `build()` 内使用 `UniqueKey` — 会导致每帧都强制重建
- [ ] 当基于数据对象标识而非单一值时，使用 `ObjectKey`

### 主题与设计系统：
- [ ] 颜色从 `Theme.of(context).colorScheme` 获取 — 不硬编码 `Colors.red` 或十六进制值
- [ ] 文本样式从 `Theme.of(context).textTheme` 获取 — 不使用内联 `TextStyle` 指定原始字号
- [ ] 确认暗黑模式兼容性 — 不假设亮色背景
- [ ] 间距和大小使用一致的设计标记或常量，而非魔法数字

### build 方法的复杂性：
- [ ] `build()` 内不包含网络调用、文件 I/O 或重型计算
- [ ] `build()` 内不包含 `Future.then()` 或 `async` 操作
- [ ] `build()` 内不创建订阅（`.listen()`）
- [ ] `setState()` 的范围限制在尽可能小的子树内

---

## 4. 状态管理（库无关）

以下原则适用于所有 Flutter 状态管理解决方案（BLoC、Riverpod、Provider、GetX、MobX、Signals、ValueNotifier 等）。

### 架构：
- [ ] 业务逻辑位于 Widget 层之外 — 在状态管理组件（BLoC、Notifier、Controller、Store、ViewModel 等）中
- [ ] 状态管理器通过依赖注入接收依赖项，而非在内部自行构建
- [ ] 服务或存储库层抽象了数据源 — Widget 和状态管理器不应直接调用 API 或数据库
- [ ] 状态管理器具有单一职责 — 不存在处理无关关注点的"上帝"管理器
- [ ] 组件间的依赖关系遵循解决方案的约定：
  - **Riverpod**：Provider 通过 `ref.watch` 依赖其他 Provider 是预期行为 — 仅标记循环或过度缠绕的链
  - **BLoC**：BLoC 不应直接依赖其他 BLoC — 优先使用共享存储库或表示层协调
  - 其他解决方案：遵循组件间通信的文档化约定

### 不可变性与值相等性（适用于不可变状态解决方案：BLoC、Riverpod、Redux）：
- [ ] 状态对象是不可变的 — 使用 `copyWith()` 或构造函数创建新实例，而非原地修改
- [ ] 状态类正确实现了 `==` 和 `hashCode`（所有字段均参与比较）
- [ ] 整个项目使用一致的机制 — 手动覆写、`Equatable`、`freezed`、Dart 记录类型或其他方式
- [ ] 状态对象中的集合未作为原始可变 `List`/`Map` 公开

### 响应式纪律（适用于响应式可变解决方案：MobX、GetX、Signals）：
- [ ] 状态仅通过解决方案的响应式 API（MobX 中的 `@action`、signal 中的 `.value`、GetX 中的 `.obs`）进行变更 — 直接字段赋值会绕过变更追踪
- [ ] 派生值使用解决方案的计算机制，而非冗余存储
- [ ] 响应和销毁器已正确清理（MobX 中的 `ReactionDisposer`、Signals 中的 effect 清理）

### 状态形状设计：
- [ ] 互斥状态使用 sealed 类型、联合变体或解决方案内置的异步状态类型（如 Riverpod 的 `AsyncValue`）— 不使用布尔标志（`isLoading`、`isError`、`hasData`）
- [ ] 所有异步操作将加载、成功和错误建模为不同的状态
- [ ] 所有状态变体在 UI 中被穷尽处理 — 不存在静默忽略的情况
- [ ] 错误状态包含用于显示的错误信息；加载状态不携带旧数据
- [ ] 可变数据不用作加载指示器 — 状态应显式表达

```dart
// 错误示例 — 布尔标志混乱导致不可能的状态组合
class UserState {
  bool isLoading = false;
  bool hasError = false; // isLoading && hasError 可能同时为真！
  User? user;
}

// 良好示例（不可变方式）— sealed 类型使不可能的状态无法表达
sealed class UserState {}
class UserInitial extends UserState {}
class UserLoading extends UserState {}
class UserLoaded extends UserState {
  final User user;
  const UserLoaded(this.user);
}
class UserError extends UserState {
  final String message;
  const UserError(this.message);
}

// 良好示例（响应式方式）— observable 的 enum + 数据，通过响应式 API 进行变更
// enum UserStatus { initial, loading, loaded, error }
// 使用解决方案的 observable/signal 分别包裹 status 和 data
```

### 重建优化：
- [ ] 状态消费者 Widget（Builder、Consumer、Observer、Obx、Watch 等）的范围尽可能狭窄
- [ ] 使用选择器仅在特定字段变化时重建 — 不在每次状态发射时重建
- [ ] 使用 `const` Widget 阻止重建沿树传播
- [ ] 计算/派生状态被响应式地计算，而非冗余存储

### 订阅与销毁：
- [ ] 所有手动订阅（`.listen()`）在 `dispose()` / `close()` 中取消
- [ ] 流控制器在不再需要时关闭
- [ ] 定时器在销毁生命周期中取消
- [ ] 框架管理的生命周期优先于手动订阅（声明式构建器优于 `.listen()`）
- [ ] 在异步回调中调用 `setState` 前检查 `mounted`
- [ ] `await` 后使用 `BuildContext` 前检查 `context.mounted`（Flutter 3.7+）— 过期的上下文会导致崩溃
- [ ] 在异步间隙后未确认 Widget 仍挂载时，不要使用导航、对话框或 scaffold 消息
- [ ] 不要将 `BuildContext` 存储在单例、状态管理器或静态字段中

### 局部状态与全局状态：
- [ ] 临时 UI 状态（复选框、滑块、动画）使用局部状态（`setState`、`ValueNotifier`）
- [ ] 共享状态仅提升到必要程度 — 不过度全局化
- [ ] 功能范围的状态在功能不再活跃时被正确销毁

---

## 5. 性能

### 不必要的重建：
- [ ] `setState()` 不在根 Widget 级别调用 — 将状态更改局部化
- [ ] 使用 `const` Widget 阻止重建传播
- [ ] 在独立重绘的复杂子树周围使用 `RepaintBoundary`
- [ ] 对独立于动画的子树使用 `AnimatedBuilder` 的 child 参数

### build() 中的高开销操作：
- [ ] `build()` 内不进行大型集合的排序、过滤或映射 — 在状态管理层计算
- [ ] `build()` 内不编译正则表达式
- [ ] 使用 `MediaQuery.of(context)` 时尽量具体（例如 `MediaQuery.sizeOf(context)`）

### 图片优化：
- [ ] 网络图片使用缓存（适合项目的缓存方案）
- [ ] 使用适合目标设备的图片分辨率（不要在缩略图中加载 4K 图片）
- [ ] 使用 `Image.asset` 配合 `cacheWidth`/`cacheHeight` 按显示尺寸解码
- [ ] 网络图片提供了占位符和错误 Widget

### 延迟加载：
- [ ] 大型或动态列表使用 `ListView.builder` / `GridView.builder` 而非 `ListView(children: [...])`（小型静态列表可使用具体构造函数）
- [ ] 大数据集实现了分页
- [ ] Web 构建中为重型库使用延迟加载（`deferred as`）

### 其他：
- [ ] 动画中避免使用 `Opacity` Widget — 使用 `AnimatedOpacity` 或 `FadeTransition`
- [ ] 动画中避免裁切 — 预先裁切图片
- [ ] 不在 Widget 中覆写 `operator ==` — 改用 `const` 构造函数
- [ ] 谨慎使用内置尺寸测量 Widget（`IntrinsicHeight`、`IntrinsicWidth`）（会产生额外的布局 pass）

---

## 6. 测试

### 测试类型与期望：
- [ ] **单元测试**：覆盖所有业务逻辑（状态管理器、存储库、工具函数）
- [ ] **Widget 测试**：覆盖单个 Widget 的行为、交互和视觉输出
- [ ] **集成测试**：端到端覆盖关键用户流程
- [ ] **黄金测试**：对设计关键的 UI 组件进行像素级对比

### 覆盖率目标：
- [ ] 业务逻辑行覆盖率目标达到 80% 以上
- [ ] 所有状态转换均有对应的测试（加载→成功、加载→错误、重试等）
- [ ] 边界情况测试：空状态、错误状态、加载状态、边界值

### 测试隔离：
- [ ] 外部依赖（API 客户端、数据库、服务）已被模拟或伪造
- [ ] 每个测试文件精确测试一个类/单元
- [ ] 测试验证行为而非实现细节
- [ ] 桩（Stub）仅定义每个测试所需的行为（最小化桩代码）
- [ ] 测试用例之间没有共享的可变状态

### Widget 测试质量：
- [ ] `pumpWidget` 和 `pump` 针对异步操作正确使用
- [ ] 正确使用 `find.byType`、`find.text`、`find.byKey`
- [ ] 没有依赖时序的不稳定测试 — 使用 `pumpAndSettle` 或显式的 `pump(Duration)`
- [ ] 测试在 CI 中运行，失败会阻止合并

---

## 7. 无障碍性

### 语义 Widget：
- [ ] 在自动标签不足的地方使用 `Semantics` Widget 提供屏幕阅读器标签
- [ ] 对纯装饰性元素使用 `ExcludeSemantics`
- [ ] 使用 `MergeSemantics` 将相关 Widget 合并为单个可访问元素
- [ ] 图片设置了 `semanticLabel` 属性

### 屏幕阅读器支持：
- [ ] 所有交互式元素均可聚焦并具有有意义的描述
- [ ] 焦点顺序符合逻辑（遵循视觉阅读顺序）

### 视觉无障碍：
- [ ] 文本与背景的对比度比率达到 4.5:1 以上
- [ ] 可点击目标至少为 48x48 像素
- [ ] 颜色不是唯一的状态指示器（与图标/文本共同使用）
- [ ] 文本可随系统字体大小设置缩放

### 交互无障碍：
- [ ] 没有无操作的 `onPressed` 回调 — 所有按钮要么执行操作，要么被禁用
- [ ] 错误字段会提供修正建议
- [ ] 用户在输入数据时上下文不会意外变化

---

## 8. 平台特定注意事项

### iOS/Android 差异：
- [ ] 在适当位置使用平台自适应 Widget
- [ ] 后退导航已正确处理（Android 的返回按钮、iOS 的滑动返回）
- [ ] 使用 `SafeArea` Widget 处理状态栏和安全区域
- [ ] 平台特定权限已在 `AndroidManifest.xml` 和 `Info.plist` 中声明

### 响应式设计：
- [ ] 响应式布局使用 `LayoutBuilder` 或 `MediaQuery`
- [ ] 断点已一致定义（手机、平板、桌面）
- [ ] 文本在小屏幕上不会溢出 — 使用 `Flexible`、`Expanded`、`FittedBox`
- [ ] 横屏模式已测试或显式锁定
- [ ] Web 特定：支持鼠标/键盘交互，存在悬停状态

---

## 9. 安全性

### 安全存储：
- [ ] 敏感数据（令牌、凭据）使用平台安全存储（iOS 的 Keychain、Android 的 EncryptedSharedPreferences）
- [ ] 不将机密信息存储在明文存储中
- [ ] 对敏感操作考虑使用生物识别门控

### API 密钥处理：
- [ ] API 密钥未硬编码在 Dart 源代码中 — 使用 `--dart-define`、从 VCS 中排除的 `.env` 文件或编译时配置
- [ ] 机密信息未提交到 git — 检查 `.gitignore`
- [ ] 对真正机密的密钥使用后端代理（客户端不应持有服务器机密）

### 输入验证：
- [ ] 所有用户输入在发送到 API 之前经过验证
- [ ] 表单验证使用适当的验证模式
- [ ] 不存在用户输入的原始 SQL 或字符串插值
- [ ] 深度链接 URL 在导航前经过验证和清理

### 网络安全：
- [ ] 所有 API 调用强制使用 HTTPS
- [ ] 高安全应用考虑证书固定（Certificate Pinning）
- [ ] 认证令牌正确刷新和过期
- [ ] 敏感数据不记录到日志或输出中

---

## 10. 包/依赖项审查

### pub.dev 包评估：
- [ ] 查看 **pub 分数**（目标 130+/160）
- [ ] 查看 **点赞数**和**人气度**作为社区信号
- [ ] 确认 pub.dev 上的发布者已**认证**
- [ ] 查看最后发布日期 — 过旧的包（1 年以上）存在风险
- [ ] 查看未解决的问题和维护者的响应时间
- [ ] 确认许可证与项目兼容
- [ ] 确认平台支持覆盖了目标平台

### 版本约束：
- [ ] 依赖项使用脱字符语法（`^1.2.3`）— 允许兼容性更新
- [ ] 仅在绝对必要时锁定精确版本
- [ ] 定期运行 `flutter pub outdated` 以跟踪过期的依赖项
- [ ] 生产环境的 `pubspec.yaml` 中不使用依赖项覆盖 — 仅允许带有注释/问题链接的临时修复
- [ ] 最小化传递依赖的数量 — 每个依赖都是攻击面

### 单体仓库特定（melos/workspace）：
- [ ] 内部包仅从公开 API 导入 — 不使用 `package:other/src/internal.dart`（破坏了 Dart 包的封装性）
- [ ] 内部包的依赖项使用工作区解析，而非硬编码的 `path: ../../` 相对路径字符串
- [ ] 所有子包共享或继承根目录的 `analysis_options.yaml`

---

## 11. 导航与路由

### 通用原则（适用于任意路由解决方案）：
- [ ] 一致地使用一种路由方法 — 不混用声明式路由器和命令式 `Navigator.push`
- [ ] 路由参数是类型化的 — 不存在 `Map<String, dynamic>` 或 `Object?` 转型
- [ ] 路由路径定义为常量、枚举或通过代码生成 — 不存在散落在代码各处的魔法字符串
- [ ] 认证守卫/重定向集中管理 — 不在各个页面中重复
- [ ] 深度链接在 Android 和 iOS 上均已配置
- [ ] 导航前深度链接 URL 经过验证和清理
- [ ] 导航状态可测试 — 路由变化可在测试中验证
- [ ] 所有平台上的返回行为正确

---

## 12. 错误处理

### 框架错误处理：
- [ ] `FlutterError.onError` 已被覆写以捕获框架错误（构建、布局、绘制）
- [ ] `PlatformDispatcher.instance.onError` 已为 Flutter 未捕获的异步错误进行设置
- [ ] `ErrorWidget.builder` 已为发布模式自定义（使用用户友好的界面替代红屏）
- [ ] `runApp` 周围有全局错误捕获包装器（如 `runZonedGuarded`、Sentry/Crashlytics 包装器）

### 错误报告：
- [ ] 已集成错误报告服务（Firebase Crashlytics、Sentry 或同等产品）
- [ ] 非致命错误连同堆栈跟踪一起上报
- [ ] 错误报告连接了状态管理错误观察器（如 BlocObserver、ProviderObserver 或解决方案的等效组件）
- [ ] 用于调试的用户可识别信息（用户 ID）已附加到错误报告中

### 优雅降级：
- [ ] API 错误呈现为用户友好的错误 UI，而非崩溃
- [ ] 对临时网络故障有重试机制
- [ ] 离线状态被优雅处理
- [ ] 状态管理的错误状态包含用于显示的错误信息
- [ ] 原始异常（网络、解析）在到达 UI 之前映射为用户友好的本地化消息 — 不向用户显示原始异常字符串

---

## 13. 国际化（l10n）

### 设置：
- [ ] 已配置本地化解决方案（Flutter 内置的 ARB/l10n、easy_localization 或同等产品）
- [ ] 支持的区域设置已在应用配置中声明

### 内容：
- [ ] 所有面向用户的字符串使用本地化系统 — Widget 内无硬编码字符串
- [ ] 模板文件包含面向翻译人员的说明/上下文
- [ ] 对复数、性别、选择使用 ICU 消息语法
- [ ] 占位符已按类型定义
- [ ] 各区域设置之间没有缺失的键

### 代码审查：
- [ ] 本地化访问器在整个项目中一致使用
- [ ] 日期、时间、数字、货币格式已适配地区
- [ ] 如果目标语言包括阿拉伯语、希伯来语等，支持文本方向（RTL）
- [ ] 本地化文本中不存在字符串拼接 — 使用参数化消息

---

## 14. 依赖注入

### 原则（适用于任意 DI 方法）：
- [ ] 类在层边界依赖于抽象（接口）而非具体实现
- [ ] 依赖关系通过构造函数、DI 框架或 Provider 图从外部提供 — 不在内部创建
- [ ] 注册区分生命周期：单例 vs 工厂 vs 延迟单例
- [ ] 环境特定绑定（dev/staging/prod）使用配置而非运行时的 `if` 检查
- [ ] DI 图中不存在循环依赖
- [ ] 服务定位器调用（如果使用）不散布在整个业务逻辑中

---

## 15. 静态分析

### 配置：
- [ ] `analysis_options.yaml` 存在并启用了严格设置
- [ ] 严格的分析器设置：`strict-casts: true`、`strict-inference: true`、`strict-raw-types: true`
- [ ] 包含全面的 lint 规则集（very_good_analysis、flutter_lints 或自定义严格规则）
- [ ] 单体仓库中的所有子包继承或共享根目录的分析选项

### 执行：
- [ ] 已提交的代码中没有分析器未解决的警告
- [ ] lint 抑制（`// ignore:`）已通过解释原因的注释进行合理性说明
- [ ] `flutter analyze` 在 CI 中运行，失败会阻止合并

### 无论使用何种 lint 包都应检查的关键规则：
- [ ] `prefer_const_constructors` — Widget 树性能
- [ ] `avoid_print` — 使用适当的日志记录
- [ ] `unawaited_futures` — 防止"发射后不管"的异步缺陷
- [ ] `prefer_final_locals` — 变量级别的不可变性
- [ ] `always_declare_return_types` — 显式约定
- [ ] `avoid_catches_without_on_clauses` — 特定错误处理
- [ ] `always_use_package_imports` — 一致的导入风格

---

## 状态管理快速参考

下表将通用原则映射到各流行解决方案的实现。请根据项目使用的解决方案调整审查规则。

| 原则 | BLoC/Cubit | Riverpod | Provider | GetX | MobX | Signals | 内置方案 |
|-----------|-----------|----------|----------|------|------|---------|----------|
| 状态容器 | `Bloc`/`Cubit` | `Notifier`/`AsyncNotifier` | `ChangeNotifier` | `GetxController` | `Store` | `signal()` | `StatefulWidget` |
| UI 消费者 | `BlocBuilder` | `ConsumerWidget` | `Consumer` | `Obx`/`GetBuilder` | `Observer` | `Watch` | `setState` |
| 选择器 | `BlocSelector`/`buildWhen` | `ref.watch(p.select(...))` | `Selector` | N/A | computed | `computed()` | N/A |
| 副作用 | `BlocListener` | `ref.listen` | `Consumer` 回调 | `ever()`/`once()` | `reaction` | `effect()` | 回调 |
| 销毁 | `BlocProvider` 自动 | `.autoDispose` | `Provider` 自动 | `onClose()` | `ReactionDisposer` | 手动 | `dispose()` |
| 测试 | `blocTest()` | `ProviderContainer` | 直接 `ChangeNotifier` | 测试中 `Get.put` | 直接操作 Store | 直接操作 signal | Widget 测试 |

---

## 来源

- [Effective Dart: Style](https://dart.dev/effective-dart/style)
- [Effective Dart: Usage](https://dart.dev/effective-dart/usage)
- [Effective Dart: Design](https://dart.dev/effective-dart/design)
- [Flutter Performance Best Practices](https://docs.flutter.dev/perf/best-practices)
- [Flutter Testing Overview](https://docs.flutter.dev/testing/overview)
- [Flutter Accessibility](https://docs.flutter.dev/ui/accessibility-and-internationalization/accessibility)
- [Flutter Internationalization](https://docs.flutter.dev/ui/accessibility-and-internationalization/internationalization)
- [Flutter Navigation and Routing](https://docs.flutter.dev/ui/navigation)
- [Flutter Error Handling](https://docs.flutter.dev/testing/errors)
- [Flutter State Management Options](https://docs.flutter.dev/data-and-backend/state-mgmt/options)
