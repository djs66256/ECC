---
name: dart-flutter-patterns
description: 覆盖生产级 Dart 和 Flutter 模式，包括 null 安全性、不可变状态、异步组成、Widget 架构、主流状态管理框架（BLoC、Riverpod、Provider）、GoRouter 导航、Dio 网络层、Freezed 代码生成以及整洁架构。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# Dart/Flutter 模式

## 使用时机

在以下情况下使用此技能：
- 开始新的 Flutter 功能，需要状态管理、导航或数据访问的习惯用法模式
- 审阅或编写 Dart 代码，需要 null 安全性、密封类型、异步组成方面的指导
- 搭建新的 Flutter 项目，需要在 BLoC、Riverpod 或 Provider 之间做出选择
- 实现安全的 HTTP 客户端、WebView 集成、本地存储
- 编写 Flutter Widget、Cubit 或 Riverpod Provider 的测试
- 使用带有认证守卫的 GoRouter 进行路由配置

## 工作原理

此技能提供按关注点组织的、可直接复制粘贴的 Dart/Flutter 代码模式：
1. **Null 安全性** — 避免 `!`，优先使用 `?.`/`??`/模式匹配
2. **不可变状态** — 密封类型、`freezed`、`copyWith`
3. **异步组成** — 并行 `Future.wait`、`await` 后的安全 `BuildContext`
4. **Widget 架构** — 提取为类（而非方法）、`const` 传播、限定作用域重建
5. **状态管理** — BLoC/Cubit 事件、Riverpod Notifier 和派生 Provider
6. **导航** — 通过 `refreshListenable` 实现响应式认证守卫的 GoRouter
7. **网络层** — 带拦截器的 Dio、带一次性重试守卫的令牌刷新
8. **错误处理** — 全局捕获、`ErrorWidget.builder`、Crashlytics 接入
9. **测试** — 单元测试（BLoC test）、Widget 测试（ProviderScope 覆写）、Mock 之上的 Fake

## 示例

```dart
// 密封状态 — 防止非法状态
sealed class AsyncState<T> {}
final class Loading<T> extends AsyncState<T> {}
final class Success<T> extends AsyncState<T> { final T data; const Success(this.data); }
final class Failure<T> extends AsyncState<T> { final Object error; const Failure(this.error); }

// 带响应式认证重定向的 GoRouter
final router = GoRouter(
  refreshListenable: GoRouterRefreshStream(authCubit.stream),
  redirect: (context, state) {
    final authed = context.read<AuthCubit>().state is AuthAuthenticated;
    if (!authed && !state.matchedLocation.startsWith('/login')) return '/login';
    return null;
  },
  routes: [...],
);
```

有关详细信息，请参阅文档。
