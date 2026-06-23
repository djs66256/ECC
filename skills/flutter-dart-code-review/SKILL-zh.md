---
name: flutter-dart-code-review
description: 与库无关的 Flutter/Dart 代码审查清单，涵盖 Widget 最佳实践、状态管理（State Management）模式（BLoC、Riverpod、Provider、GetX、MobX、Signals）、Dart 惯用语法（Dart Idioms）、性能（Performance）、无障碍（Accessibility）、安全（Security）和清洁架构（Clean Architecture）。
metadata:
  origin: ECC
translated_from: flutter-dart-code-review/SKILL.md
translated_at: 2026-06-22
---

# Flutter/Dart 代码审查最佳实践 (Flutter/Dart Code Review Best Practices)

一套全面、与库无关的 Flutter/Dart 应用审查清单。无论使用哪种状态管理（State Management）方案、路由（Routing）库或依赖注入（Dependency Injection, DI）框架，这些原则均适用。

---

## 1. 项目整体健康度 (General Project Health)

- [ ] 项目采用一致的文件夹结构（按功能划分或按层级划分）
- [ ] 关注点分离（Separation of Concerns）合理：UI、业务逻辑（Business Logic）、数据层
- [ ] Widget 中不含业务逻辑；Widget 纯属表现层
- [ ] `pubspec.yaml` 整洁——无未使用的依赖，版本已适当锁定
- [ ] `analysis_options.yaml` 包含严格的 lint 规则集并启用严格分析器设置
- [ ] 生产代码中没有 `print()` 语句——使用 `dart:developer` 的 `log()` 或日志包
- [ ] 生成的文件（`.g.dart`、`.freezed.dart`、`.gr.dart`）保持最新或已加入 `.gitignore`
- [ ] 平台相关代码已隔离在抽象层之后

---

## 2. Dart 语言常见陷阱 (Dart Language Pitfalls)

- [ ] **隐式 dynamic (Implicit dynamic)**：缺少类型注解导致 `dynamic`——启用 `strict-casts`、`strict-inference`、`strict-raw-types`
- [ ] **空安全误用 (Null safety misuse)**：过度使用 `!`（强制解包运算符），而未使用适当的空检查或 Dart 3 模式匹配（`if (value case var v?)`）
- [ ] **类型提升失败 (Type promotion failures)**：在可以使用局部变量提升的场景下使用了 `this.field`
- [ ] **捕获范围过宽 (Catching too broadly)**：`catch (e)` 未使用 `on` 子句；始终指定异常类型
- [ ] **捕获 Error (Catching `Error`)**：`Error` 子类型表示程序缺陷，不应被捕获
- [ ] **未使用的 async (Unused `async`)**：标记为 `async` 但从未 `await` 的函数——带来不必要的开销
- [ ] **过度使用 late (late overuse)**：在可以使用可空类型或构造函数初始化的场景使用 `late`，将错误推迟到运行时
- [ ] **循环中拼接字符串 (String concatenation in loops)**：使用 `StringBuffer` 代替 `+` 进行迭代字符串构建
- [ ] **const 上下文中的可变状态 (Mutable state in `const` contexts)**：`const` 构造函数的类中不应有可变字段
- [ ] **忽略 Future 返回值 (Ignoring `Future` return values)**：使用 `await` 或显式调用 `unawaited()` 表明意图
- [ ] **本可用 final 却用了 var (var where final works)**：局部变量优先使用 `final`，编译时常量使用 `const`
- [ ] **相对导入 (Relative imports)**：使用 `package:` 导入以保持一致性
- [ ] **暴露可变集合 (Mutable collections exposed)**：公开 API 应返回不可变视图（unmodifiable views），而非原始 `List`/`Map`
- [ ] **未使用 Dart 3 模式匹配 (Missing Dart 3 pattern matching)**：优先使用 switch 表达式和 `if-case`，而非冗长的 `is` 检查和手动类型转换
- [ ] **为多返回值创建一次性类 (Throwaway classes for multiple returns)**：使用 Dart 3 的记录类型 `(String, int)` 代替一次性 DTO（Data Transfer Object）
- [ ] **生产代码中的 `print()` 语句**：使用 `dart:developer` 的 `log()` 或项目的日志包；`print()` 没有日志级别且无法被过滤

---

## 3. Widget 最佳实践 (Widget Best Practices)

### Widget 拆分 (Widget decomposition)：
- [ ] 不存在单个 Widget 的 `build()` 方法超过约 80-100 行
- [ ] Widget 按封装边界以及变化方式（重建边界）进行拆分
- [ ] 返回 Widget 的私有 `_build*()` 辅助方法应提取为独立的 Widget 类（可启用元素复用、const 传播和框架优化）
- [ ] 在不需要可变局部状态时，优先使用 StatelessWidget（无状态组件）而非 StatefulWidget（有状态组件）
- [ ] 可复用的提取 Widget 放在独立文件中

### Const 使用 (Const usage)：
- [ ] 尽可能使用 `const` 构造函数——防止不必要地重建
- [ ] 对不变集合使用 `const` 字面量（`const []`、`const {}`）
- [ ] 当所有字段都是 final 时，构造函数声明为 `const`

### Key 使用 (Key usage)：
- [ ] 在列表/网格中使用 `ValueKey`——在重新排序时保持状态
- [ ] 谨慎使用 `GlobalKey`——仅在确实需要跨组件树访问状态时使用
- [ ] 避免在 `build()` 中使用 `UniqueKey`——它会强制每帧重建
- [ ] 当标识基于数据对象而非单一值时，使用 `ObjectKey`

### 主题与设计系统 (Theming & design system)：
- [ ] 颜色来自 `Theme.of(context).colorScheme`——不硬编码 `Colors.red` 或十六进制值
- [ ] 文本样式来自 `Theme.of(context).textTheme`——不使用含原始字体大小的内联 `TextStyle`
- [ ] 已验证暗色模式兼容性——不假设使用浅色背景
- [ ] 间距和尺寸使用一致的设计令牌（Design Tokens）或常量，而非魔法数字

### Build 方法复杂度 (Build method complexity)：
- [ ] `build()` 中不进行网络请求、文件 I/O 或重型计算
- [ ] `build()` 中不使用 `Future.then()` 或 `async` 操作
- [ ] `build()` 中不创建订阅（`.listen()`）
- [ ] `setState()` 仅限于尽可能小的子树

---

## 4. 状态管理（与库无关） (State Management, Library-Agnostic)

以下原则适用于所有 Flutter 状态管理方案（BLoC、Riverpod、Provider、GetX、MobX、Signals、ValueNotifier 等）。

### 架构 (Architecture)：
- [ ] 业务逻辑位于 Widget 层之外——放在状态管理组件中（BLoC、Notifier、Controller、Store、ViewModel 等）
- [ ] 状态管理器通过依赖注入（Dependency Injection）接收依赖，而非在内部构造
- [ ] 服务层或仓库层（Repository Layer）抽象数据源——Widget 和状态管理器不应直接调用 API 或数据库
- [ ] 状态管理器职责单一——不存在处理不相关事务的"上帝"管理器
- [ ] 跨组件依赖遵循对应方案的约定：
  - 在 **Riverpod** 中：provider 依赖其他 provider（通过 `ref.watch`）是预期行为——仅标记循环或过于纠缠的依赖链
  - 在 **BLoC** 中：bloc 不应直接依赖其他 bloc——优先使用共享仓库或表示层协调
  - 在其他方案中：遵循文档中关于组件间通信的约定

### 不变性与值相等（适用于不可变状态方案：BLoC、Riverpod、Redux）：
- [ ] 状态对象是不可变的（Immutable）——通过 `copyWith()` 或构造函数创建新实例，绝不原地修改
- [ ] 状态类正确实现 `==` 和 `hashCode`（所有字段参与比较）
- [ ] 整个项目使用一致的机制——手动覆写、`Equatable`、`freezed`、Dart 记录类型或其他
- [ ] 状态对象内部的集合不作为原始可变 `List`/`Map` 暴露

### 响应式变更纪律（适用于响应式可变方案：MobX、GetX、Signals）：
- [ ] 仅通过方案的响应式 API 修改状态（MobX 的 `@action`、Signals 的 `.value`、GetX 的 `.obs`）——直接字段赋值会绕过变更追踪
- [ ] 派生值（Derived values）使用方案的计算机制，而非重复存储
- [ ] 响应式订阅和释放器（Reactions and disposers）被正确清理（MobX 的 `ReactionDisposer`、Signals 的 effect 清理）

### 状态形态设计 (State shape design)：
- [ ] 互斥状态使用密封类型（Sealed Types）、联合变体或方案内置的异步状态类型（如 Riverpod 的 `AsyncValue`）——而非布尔标志位（`isLoading`、`isError`、`hasData`）
- [ ] 每个异步操作将加载中、成功和错误建模为不同的状态
- [ ] 所有状态变体在 UI 中都被穷尽处理——不允许静默忽略的情况
- [ ] 错误状态携带用于展示的错误信息；加载状态不携带陈旧数据
- [ ] 可空类型数据不用于表示加载状态——状态应当明确

```dart
// 错误示例——布尔标志位组合导致不可能的状态
class UserState {
  bool isLoading = false;
  bool hasError = false; // isLoading && hasError 这种状态可以被表示出来！
  User? user;
}

// 正确示例（不可变方案）——密封类型使不可能状态无法被表示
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

// 正确示例（响应式方案）——可观察枚举 + 数据，通过响应式 API 进行变更
// enum UserStatus { initial, loading, loaded, error }
// 使用方案的 observable/signal 分别包装状态和数据
```

### 重建优化 (Rebuild optimization)：
- [ ] 状态消费 Widget（Builder、Consumer、Observer、Obx、Watch 等）范围尽可能缩小
- [ ] 使用选择器（Selectors）仅在特定字段发生变化时重建——而非每次状态发射
- [ ] 使用 `const` Widget 阻止重建沿组件树传播
- [ ] 计算/派生状态响应式地计算，而非重复存储

### 订阅与释放 (Subscriptions & disposal)：
- [ ] 所有手动订阅（`.listen()`）在 `dispose()` / `close()` 中取消
- [ ] 不再需要 StreamController 时将其关闭
- [ ] Timer 在释放生命周期中取消
- [ ] 优先使用框架管理的生命周期而非手动订阅（声明式 Builder 优于 `.listen()`）
- [ ] 在异步回调中调用 `setState` 之前检查 `mounted`
- [ ] 在不检查 `context.mounted` 的情况下，`await` 之后不使用 `BuildContext`（Flutter 3.7+）——过期的上下文会导致崩溃
- [ ] 在不验证 Widget 是否仍然挂载的情况下，不在异步间隔后执行导航、弹窗或 Scaffold 消息
- [ ] `BuildContext` 绝不存储在单例、状态管理器或静态字段中

### 局部状态 vs 全局状态 (Local vs global state)：
- [ ] 临时 UI 状态（复选框、滑块、动画）使用局部状态（`setState`、`ValueNotifier`）
- [ ] 共享状态仅提升到必要的高度——不过度全局化
- [ ] 功能范围内状态在功能不再活跃时被正确释放

---

## 5. 性能 (Performance)

### 不必要重建 (Unnecessary rebuilds)：
- [ ] 不在根 Widget 层调用 `setState()`——将状态变更局部化
- [ ] 使用 `const` Widget 阻止重建传播
- [ ] 在独立重绘的复杂子树周围使用 `RepaintBoundary`
- [ ] 对独立于动画的子树使用 `AnimatedBuilder` 的 child 参数

### Build 中的耗时操作 (Expensive operations in build())：
- [ ] 不在 `build()` 中对大型集合进行排序、过滤或映射——在状态管理层计算
- [ ] 不在 `build()` 中编译正则表达式
- [ ] 精确使用 `MediaQuery.of(context)`（例如 `MediaQuery.sizeOf(context)`）

### 图片优化 (Image optimization)：
- [ ] 网络图片使用缓存（适用于项目的任何缓存方案）
- [ ] 针对目标设备使用合适的图片分辨率（不为缩略图加载 4K 图片）
- [ ] `Image.asset` 配合 `cacheWidth`/`cacheHeight` 以显示尺寸解码
- [ ] 为网络图片提供占位图和错误 Widget

### 懒加载 (Lazy loading)：
- [ ] 对于大型或动态列表，使用 `ListView.builder` / `GridView.builder` 而非 `ListView(children: [...])`（小型的静态列表可使用具体构造函数）
- [ ] 对大型数据集实现分页（Pagination）
- [ ] 在 Web 构建中对重量级库使用延迟加载（`deferred as`）

### 其他 (Other)：
- [ ] 避免在动画中使用 `Opacity` Widget——使用 `AnimatedOpacity` 或 `FadeTransition`
- [ ] 避免在动画中进行裁剪——预先裁剪图片
- [ ] 不在 Widget 上覆写 `operator ==` ——使用 `const` 构造函数替代
- [ ] 谨慎使用 intrinsic 尺寸计算 Widget（`IntrinsicHeight`、`IntrinsicWidth`）（会带来额外的布局计算）

---

## 6. 测试 (Testing)

### 测试类型与预期 (Test types and expectations)：
- [ ] **单元测试 (Unit tests)**：覆盖所有业务逻辑（状态管理器、仓库、工具函数）
- [ ] **Widget 测试 (Widget tests)**：覆盖单个 Widget 的行为、交互和视觉输出
- [ ] **集成测试 (Integration tests)**：覆盖端到端的关键用户流程
- [ ] **黄金测试 (Golden tests)**：对设计关键的 UI 组件进行像素级对比

### 覆盖率目标 (Coverage targets)：
- [ ] 业务逻辑的行覆盖率目标达到 80%+
- [ ] 所有状态转换都有对应的测试（加载中→成功、加载中→错误、重试等）
- [ ] 边界情况已测试：空状态、错误状态、加载状态、边界值

### 测试隔离 (Test isolation)：
- [ ] 外部依赖（API 客户端、数据库、服务）被模拟 (mocked) 或伪造 (faked)
- [ ] 每个测试文件只测试一个类/单元
- [ ] 测试验证行为，而非实现细节
- [ ] Stub 仅定义每个测试所需的行为（最小化 stub）
- [ ] 测试用例之间不存在共享的可变状态

### Widget 测试质量 (Widget test quality)：
- [ ] 正确使用 `pumpWidget` 和 `pump` 处理异步操作
- [ ] 适当使用 `find.byType`、`find.text`、`find.byKey`
- [ ] 不依赖时间的不可靠测试——使用 `pumpAndSettle` 或显式的 `pump(Duration)`
- [ ] 测试在 CI 中运行，失败会阻止合并

---

## 7. 无障碍 (Accessibility)

### 语义 Widget (Semantic widgets)：
- [ ] 在自动标签不足时，使用 `Semantics` Widget 提供屏幕阅读器标签
- [ ] 对纯装饰性元素使用 `ExcludeSemantics`
- [ ] 使用 `MergeSemantics` 将相关 Widget 合并为单个无障碍元素
- [ ] 图片已设置 `semanticLabel` 属性

### 屏幕阅读器支持 (Screen reader support)：
- [ ] 所有交互式元素可聚焦并具有有意义的描述
- [ ] 焦点顺序合理（遵循视觉阅读顺序）

### 视觉无障碍 (Visual accessibility)：
- [ ] 文本与背景的对比度 >= 4.5:1
- [ ] 可点击目标至少为 48x48 像素
- [ ] 颜色不是状态的唯一指示符（同时使用图标/文字）
- [ ] 文本随系统字号设置缩放

### 交互无障碍 (Interaction accessibility)：
- [ ] 不存在无操作的 `onPressed` 回调——每个按钮都执行操作或被禁用
- [ ] 错误字段提示修正建议
- [ ] 用户在输入数据时，上下文不会意外变化

---

## 8. 平台相关问题 (Platform-Specific Concerns)

### iOS/Android 差异 (iOS/Android differences)：
- [ ] 在适当的地方使用平台自适应 Widget
- [ ] 正确处理后返回导航（Android 返回按钮、iOS 滑动返回）
- [ ] 通过 `SafeArea` Widget 处理状态栏和安全区域
- [ ] 在 `AndroidManifest.xml` 和 `Info.plist` 中声明平台特定权限

### 响应式设计 (Responsive design)：
- [ ] 使用 `LayoutBuilder` 或 `MediaQuery` 实现响应式布局
- [ ] 断点定义一致（手机、平板、桌面）
- [ ] 文本在小屏幕上不溢出——使用 `Flexible`、`Expanded`、`FittedBox`
- [ ] 横屏模式已测试或已明确锁定
- [ ] Web 端专用：支持鼠标/键盘交互，存在悬停状态

---

## 9. 安全 (Security)

### 安全存储 (Secure storage)：
- [ ] 敏感数据（令牌、凭据）使用平台安全存储（iOS 上的 Keychain、Android 上的 EncryptedSharedPreferences）
- [ ] 绝不将机密以明文形式存储
- [ ] 对敏感操作考虑使用生物识别认证门控

### API 密钥处理 (API key handling)：
- [ ] API 密钥不硬编码在 Dart 源码中——使用 `--dart-define`、排除在 VCS 之外的 `.env` 文件或编译时配置
- [ ] 机密不提交到 git——检查 `.gitignore`
- [ ] 真正机密的密钥使用后端代理（客户端绝不应持有服务器机密）

### 输入验证 (Input validation)：
- [ ] 所有用户输入在发送到 API 之前都经过验证
- [ ] 表单验证使用正确的验证模式
- [ ] 不存在原始 SQL 或字符串插值拼接的用户输入
- [ ] 深层链接（Deep Link）URL 在导航前经过验证和清理

### 网络安全 (Network security)：
- [ ] 所有 API 调用强制使用 HTTPS
- [ ] 高安全级别应用考虑使用证书固定 (Certificate Pinning)
- [ ] 认证令牌正确刷新和过期
- [ ] 不记录或打印敏感数据

---

## 10. 包/依赖审查 (Package/Dependency Review)

### 评估 pub.dev 包 (Evaluating pub.dev packages)：
- [ ] 检查 **pub points 评分**（目标 130+/160）
- [ ] 检查 **点赞数** 和 **流行度** 作为社区信号
- [ ] 验证发布者在 pub.dev 上 **经过验证**
- [ ] 检查最后发布日期——长期未更新（>1年）的包有风险
- [ ] 查看未解决的问题和维护者响应时间
- [ ] 检查许可证与项目的兼容性
- [ ] 验证平台支持覆盖你的目标平台

### 版本约束 (Version constraints)：
- [ ] 使用脱字符语法 (`^1.2.3`) 声明依赖——允许兼容性更新
- [ ] 仅在绝对必要时锁定精确版本
- [ ] 定期运行 `flutter pub outdated` 追踪过时的依赖
- [ ] 生产环境的 `pubspec.yaml` 中不使用依赖覆盖（dependency overrides）——仅用于临时修复，并附带注释/问题链接
- [ ] 最小化传递依赖数量——每个依赖都是一个攻击面

### 单体仓库（Monorepo）专用（melos/workspace）：
- [ ] 内部包仅从公开 API 导入——不使用 `package:other/src/internal.dart`（破坏 Dart 包的封装性）
- [ ] 内部包依赖使用 workspace 解析，而非硬编码的 `path: ../../` 相对路径字符串
- [ ] 所有子包共享或继承根目录的 `analysis_options.yaml`

---

## 11. 导航与路由 (Navigation and Routing)

### 通用原则（适用于任何路由方案）：
- [ ] 一致地使用一种路由方式——不混合使用命令式 `Navigator.push` 和声明式路由
- [ ] 路由参数是类型化的——不使用 `Map<String, dynamic>` 或 `Object?` 类型转换
- [ ] 路由路径定义为常量、枚举或生成的代码——代码中不散落魔法字符串
- [ ] 认证守卫/重定向集中管理——不在各个页面中重复实现
- [ ] Android 和 iOS 都配置了深层链接（Deep Links）
- [ ] 深层链接 URL 在导航前经过验证和清理
- [ ] 导航状态可测试——可以在测试中验证路由变化
- [ ] 所有平台上的返回行为正确

---

## 12. 错误处理 (Error Handling)

### 框架错误处理 (Framework error handling)：
- [ ] 覆写 `FlutterError.onError` 以捕获框架错误（构建、布局、绘制）
- [ ] 设置 `PlatformDispatcher.instance.onError` 以处理 Flutter 未捕获的异步错误
- [ ] 自定义 `ErrorWidget.builder` 用于发布模式（显示用户友好界面而非红屏）
- [ ] 在 `runApp` 周围添加全局错误捕获封装（例如 `runZonedGuarded`、Sentry/Crashlytics 封装）

### 错误报告 (Error reporting)：
- [ ] 集成错误报告服务（Firebase Crashlytics、Sentry 或同类产品）
- [ ] 非致命错误附带堆栈跟踪进行报告
- [ ] 状态管理错误观察器连接到错误报告系统（例如 BlocObserver、ProviderObserver 或对应方案的等价实现）
- [ ] 可识别用户的信息（用户 ID）附加到错误报告以辅助调试

### 优雅降级 (Graceful degradation)：
- [ ] API 错误呈现用户友好的错误 UI，而非崩溃
- [ ] 对临时网络故障提供重试机制
- [ ] 优雅处理离线状态
- [ ] 状态管理中的错误状态携带用于展示的错误信息
- [ ] 原始异常（网络、解析）在到达 UI 之前被映射为用户友好的本地化消息——绝不向用户显示原始异常字符串

---

## 13. 国际化 (Internationalization, l10n)

### 配置 (Setup)：
- [ ] 配置本地化方案（Flutter 内置的 ARB/l10n、easy_localization 或同类产品）
- [ ] 在应用配置中声明支持的语言区域

### 内容 (Content)：
- [ ] 所有用户可见的字符串使用本地化系统——Widget 中不硬编码字符串
- [ ] 模板文件包含面向翻译人员的描述/上下文
- [ ] 对复数、性别、选择使用 ICU 消息语法 (ICU message syntax)
- [ ] 占位符已定义类型
- [ ] 不同语言区域之间没有缺少的键

### 代码审查 (Code review)：
- [ ] 整个项目一致地使用本地化访问器
- [ ] 日期、时间、数字和货币格式具有区域感知能力
- [ ] 如果目标语言包含阿拉伯语、希伯来语等，则支持文本方向（从右到左，RTL）
- [ ] 本地化文本不使用字符串拼接——使用带参数的消息

---

## 14. 依赖注入 (Dependency Injection)

### 原则（适用于任何依赖注入方式）：
- [ ] 类依赖于抽象（接口），而非层级边界上的具体实现
- [ ] 依赖通过构造器、依赖注入框架或 provider 图从外部提供——不在内部创建
- [ ] 注册区分生命周期：单例 vs 工厂 vs 延迟单例
- [ ] 环境特定绑定（开发/预发布/生产）使用配置，而非运行时的 `if` 检查
- [ ] 依赖注入图中不存在循环依赖
- [ ] 服务定位器调用（如果使用）不分散在业务逻辑各处

---

## 15. 静态分析 (Static Analysis)

### 配置 (Configuration)：
- [ ] `analysis_options.yaml` 存在并启用严格设置
- [ ] 严格分析器设置：`strict-casts: true`、`strict-inference: true`、`strict-raw-types: true`
- [ ] 包含全面的 lint 规则集（very_good_analysis、flutter_lints 或自定义严格规则）
- [ ] 单体仓库中的所有子包继承或共享根目录的分析设置

### 执行 (Enforcement)：
- [ ] 已提交代码中没有未解决的分析器警告
- [ ] lint 抑制（`// ignore:`）带有注释解释原因
- [ ] `flutter analyze` 在 CI 中运行，失败会阻止合并

### 无论使用何种 lint 包都需要验证的关键规则：
- [ ] `prefer_const_constructors`——提升 Widget 树性能
- [ ] `avoid_print`——使用正确的日志记录
- [ ] `unawaited_futures`——防止"发后不理"的异步错误
- [ ] `prefer_final_locals`——变量级别的不变性
- [ ] `always_declare_return_types`——显式约定
- [ ] `avoid_catches_without_on_clauses`——精确的错误处理
- [ ] `always_use_package_imports`——一致的导入风格

---

## 状态管理快速参考 (State Management Quick Reference)

下表将通用原则映射到流行的方案实现中。根据项目使用的方案来调整审查规则。

| 原则 | BLoC/Cubit | Riverpod | Provider | GetX | MobX | Signals | 内置方案 (Built-in) |
|-----------|-----------|----------|----------|------|------|---------|----------|
| 状态容器 (State container) | `Bloc`/`Cubit` | `Notifier`/`AsyncNotifier` | `ChangeNotifier` | `GetxController` | `Store` | `signal()` | `StatefulWidget` |
| UI 消费者 (UI consumer) | `BlocBuilder` | `ConsumerWidget` | `Consumer` | `Obx`/`GetBuilder` | `Observer` | `Watch` | `setState` |
| 选择器 (Selector) | `BlocSelector`/`buildWhen` | `ref.watch(p.select(...))` | `Selector` | 无 (N/A) | computed | `computed()` | 无 (N/A) |
| 副作用 (Side effects) | `BlocListener` | `ref.listen` | `Consumer` 回调 | `ever()`/`once()` | `reaction` | `effect()` | 回调 (callbacks) |
| 释放机制 (Disposal) | 通过 `BlocProvider` 自动 | `.autoDispose` | 通过 `Provider` 自动 | `onClose()` | `ReactionDisposer` | 手动清理 | `dispose()` |
| 测试方式 (Testing) | `blocTest()` | `ProviderContainer` | 直接测试 `ChangeNotifier` | 测试中使用 `Get.put` | 直接测试 Store | 直接测试 signal | Widget 测试 |

---

## 参考来源 (Sources)

- [Effective Dart: 风格 (Style)](https://dart.dev/effective-dart/style)
- [Effective Dart: 用法 (Usage)](https://dart.dev/effective-dart/usage)
- [Effective Dart: 设计 (Design)](https://dart.dev/effective-dart/design)
- [Flutter 性能最佳实践 (Flutter Performance Best Practices)](https://docs.flutter.dev/perf/best-practices)
- [Flutter 测试概览 (Flutter Testing Overview)](https://docs.flutter.dev/testing/overview)
- [Flutter 无障碍 (Flutter Accessibility)](https://docs.flutter.dev/ui/accessibility-and-internationalization/accessibility)
- [Flutter 国际化 (Flutter Internationalization)](https://docs.flutter.dev/ui/accessibility-and-internationalization/internationalization)
- [Flutter 导航与路由 (Flutter Navigation and Routing)](https://docs.flutter.dev/ui/navigation)
- [Flutter 错误处理 (Flutter Error Handling)](https://docs.flutter.dev/testing/errors)
- [Flutter 状态管理方案 (Flutter State Management Options)](https://docs.flutter.dev/data-and-backend/state-mgmt/options)
