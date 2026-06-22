---
paths:
  - "**/*.dart"
  - "**/pubspec.yaml"
  - "**/analysis_options.yaml"
translated_from: coding-style.md
translated_at: 2026-06-22
---
# Dart/Flutter 编码风格 (Dart/Flutter Coding Style)

> 本文档在 [common/coding-style.md](../common/coding-style.md) 的基础上增加了 Dart 和 Flutter 特定的内容。

## 格式化 (Formatting)

- **dart format** 用于所有 `.dart` 文件 — 在 CI 中强制执行（`dart format --set-exit-if-changed .`）
- 行长度：80 个字符（dart format 默认值）
- 多行参数/参数列表末尾使用尾随逗号，以改进 diff 和格式化效果

## 不可变性 (Immutability)

- 优先使用 `final` 声明局部变量，使用 `const` 声明编译时常量
- 当所有字段均为 `final` 时，尽可能使用 `const` 构造函数
- 从公共 API 返回不可修改的集合（`List.unmodifiable`、`Map.unmodifiable`）
- 在不可变状态类中使用 `copyWith()` 进行状态变更

```dart
// BAD
var count = 0;
List<String> items = ['a', 'b'];

// GOOD
final count = 0;
const items = ['a', 'b'];
```

## 命名 (Naming)

遵循 Dart 命名规范：
- 变量、参数和命名构造函数使用 `camelCase`
- 类、枚举、类型定义和扩展使用 `PascalCase`
- 文件名和库名使用 `snake_case`
- 顶层使用 `const` 声明的常量使用 `SCREAMING_SNAKE_CASE`
- 私有成员前缀使用 `_`
- 扩展名描述其所扩展的类型：`StringExtensions`，而非 `MyHelpers`

## 空安全 (Null Safety)

- 避免使用 `!`（强制解包运算符）— 优先使用 `?.`、`??`、`if (x != null)` 或 Dart 3 模式匹配；仅在 null 值属于编程错误且崩溃是正确行为时使用 `!`
- 避免使用 `late`，除非在首次使用前能保证初始化（优先使用可空类型或构造函数初始化）
- 对必须始终提供的构造函数参数使用 `required`

```dart
// BAD — 如果 user 为 null，运行时崩溃
final name = user!.name;

// GOOD — 空安全运算符
final name = user?.name ?? 'Unknown';

// GOOD — Dart 3 模式匹配（穷尽检查，编译器验证）
final name = switch (user) {
  User(:final name) => name,
  null => 'Unknown',
};

// GOOD — 提前返回的空值守卫
String getUserName(User? user) {
  if (user == null) return 'Unknown';
  return user.name; // 守卫后提升为非空
}
```

## 密封类型与模式匹配（Dart 3+）(Sealed Types and Pattern Matching (Dart 3+))

使用密封类对封闭的状态层级进行建模：

```dart
sealed class AsyncState<T> {
  const AsyncState();
}

final class Loading<T> extends AsyncState<T> {
  const Loading();
}

final class Success<T> extends AsyncState<T> {
  const Success(this.data);
  final T data;
}

final class Failure<T> extends AsyncState<T> {
  const Failure(this.error);
  final Object error;
}
```

始终对密封类型使用穷尽式 `switch` — 不要使用 default/wildcard：

```dart
// BAD
if (state is Loading) { ... }

// GOOD
return switch (state) {
  Loading() => const CircularProgressIndicator(),
  Success(:final data) => DataWidget(data),
  Failure(:final error) => ErrorWidget(error.toString()),
};
```

## 错误处理 (Error Handling)

- 在 `on` 子句中指定异常类型 — 绝不使用裸 `catch (e)`
- 绝不捕获 `Error` 子类型 — 它们表示编程错误
- 对可恢复错误使用 `Result` 风格类型或密封类
- 避免使用异常来控制流程

```dart
// BAD
try {
  await fetchUser();
} catch (e) {
  log(e.toString());
}

// GOOD
try {
  await fetchUser();
} on NetworkException catch (e) {
  log('Network error: ${e.message}');
} on NotFoundException {
  handleNotFound();
}
```

## 异步 / Future (Async / Futures)

- 始终 `await` Future，或显式调用 `unawaited()` 以表明有意"即发即忘"
- 如果函数从未 `await` 任何内容，绝不将其标记为 `async`
- 对并发操作使用 `Future.wait` / `Future.any`
- 在任意 `await` 之后使用 `BuildContext` 前检查 `context.mounted`（Flutter 3.7+）

```dart
// BAD — 忽略 Future
fetchData(); // 即发即忘但未标记意图

// GOOD
unawaited(fetchData()); // 显式即发即忘
await fetchData();      // 或正确 await
```

## 导入 (Imports)

- 全程使用 `package:` 导入 — 跨功能或跨层代码绝不使用相对导入（`../`）
- 排序顺序：`dart:` → 外部 `package:` → 内部 `package:`（同一包）
- 无未使用的导入 — `dart analyze` 通过 `unused_import` 强制执行

## 代码生成 (Code Generation)

- 生成的文件（`.g.dart`、`.freezed.dart`、`.gr.dart`）必须统一提交或统一加入 gitignore — 每个项目选择一种策略
- 绝不手动编辑生成的文件
- 仅在规范源文件上保留生成器注解（`@JsonSerializable`、`@freezed`、`@riverpod` 等）
