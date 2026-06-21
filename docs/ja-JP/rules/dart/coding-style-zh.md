---
paths:
  - "**/*.dart"
  - "**/pubspec.yaml"
  - "**/analysis_options.yaml"
translated_from: coding-style.md
translated_at: 2026-06-21
---

# Dart/Flutter 编码风格

> 本文扩展自 [common/coding-style.md](../common/coding-style.md)，包含 Dart 和 Flutter 特有的内容。

## 格式

- 对所有 `.dart` 文件使用 **dart format** — 在 CI 中强制执行 (`dart format --set-exit-if-changed .`)
- 行长度: 80 字符 (dart format 默认值)
- 多行参数/参数列表使用尾逗号，以改善差异对比和格式

## 不可变性

- 局部变量优先使用 `final`，编译时常量优先使用 `const`
- 所有字段均为 `final` 时，使用 `const` 构造函数
- 从公共 API 返回不可变集合 (`List.unmodifiable`、`Map.unmodifiable`)
- 在不可变状态类中，使用 `copyWith()` 进行状态变更

```dart
// 不好的写法
var count = 0;
List<String> items = ['a', 'b'];

// 好的写法
final count = 0;
const items = ['a', 'b'];
```

## 命名规则

遵循 Dart 的约定:
- 变量、参数、命名构造函数使用 `camelCase`
- 类、枚举、typedef、扩展使用 `PascalCase`
- 文件名和库名使用 `snake_case`
- 顶层 `const` 声明的常量使用 `SCREAMING_SNAKE_CASE`
- 私有成员使用 `_` 前缀
- 扩展名应表示被扩展的类型: 使用 `StringExtensions`，而非 `MyHelpers`

## 空安全

- 避免使用 `!` (bang 运算符) — 优先使用 `?.`、`??`、`if (x != null)` 或 Dart 3 的模式匹配。`!` 仅在 null 表示程序错误且崩溃为适当行为时使用
- `late` 的使用仅限于首次使用前能保证初始化的场景（优先使用 nullable 或构造函数初始化）
- 对必须提供的构造函数参数使用 `required`

```dart
// 不好的写法 — 若 user 为 null，则在运行时崩溃
final name = user!.name;

// 好的写法 — 使用 null 安全运算符
final name = user?.name ?? 'Unknown';

// 好的写法 — Dart 3 模式匹配（穷尽性检查，编译器确保覆盖所有情况）
final name = switch (user) {
  User(:final name) => name,
  null => 'Unknown',
};

// 好的写法 — 通过提前返回进行 null 守卫
String getUserName(User? user) {
  if (user == null) return 'Unknown';
  return user.name; // 守卫之后，被提升为非 null
}
```

## sealed 类型与模式匹配 (Dart 3+)

使用 sealed 类对封闭的状态层次结构进行建模:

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

对 sealed 类型始终使用穷尽性的 `switch` — 不使用 default/通配符:

```dart
// 不好的写法
if (state is Loading) { ... }

// 好的写法
return switch (state) {
  Loading() => const CircularProgressIndicator(),
  Success(:final data) => DataWidget(data),
  Failure(:final error) => ErrorWidget(error.toString()),
};
```

## 错误处理

- 在 `on` 子句中指定异常类型 — 绝不使用裸的 `catch (e)`
- 绝不捕获 `Error` 子类型 — 它们表示程序中的 bug
- 对于可恢复的错误，使用 `Result` 风格的类型或 sealed 类
- 不要将异常用于控制流

```dart
// 不好的写法
try {
  await fetchUser();
} catch (e) {
  log(e.toString());
}

// 好的写法
try {
  await fetchUser();
} on NetworkException catch (e) {
  log('Network error: ${e.message}');
} on NotFoundException {
  handleNotFound();
}
```

## 异步 / Future

- 始终对 Future 使用 `await`，或者显式调用 `unawaited()` 以表明有意的 fire-and-forget
- 如果函数中没有 `await` 任何内容，则不要标记为 `async`
- 对于并发操作，使用 `Future.wait` / `Future.any`
- 在 `await` 之后使用 `BuildContext` 之前，检查 `context.mounted` (Flutter 3.7+)

```dart
// 不好的写法 — 忽略了 Future
fetchData(); // 未表明意图的 fire-and-forget

// 好的写法
unawaited(fetchData()); // 显式的 fire-and-forget
await fetchData();      // 或者正确地 await
```

## 导入

- 整体使用 `package:` 导入 — 跨功能或跨层级的代码不使用相对导入 (`../`)
- 顺序: `dart:` -> 外部 `package:` -> 内部 `package:` (同一包)
- 禁止未使用的导入 — `dart analyze` 通过 `unused_import` 强制执行

## 代码生成

- 生成的文件 (`.g.dart`、`.freezed.dart`、`.gr.dart`) 要么提交到版本控制，要么通过 gitignore 一致地排除 — 每个项目选择一种策略
- 不要手动编辑生成的文件
- 生成器注解 (`@JsonSerializable`、`@freezed`、`@riverpod` 等) 仅写在正式的源文件中
