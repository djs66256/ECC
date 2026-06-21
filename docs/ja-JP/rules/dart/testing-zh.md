---
paths:
  - "**/*.dart"
  - "**/pubspec.yaml"
  - "**/analysis_options.yaml"
translated_from: testing.md
translated_at: 2026-06-21
---
# Dart/Flutter 测试

> 此文件使用 Dart 和 Flutter 专属内容扩展了 [common/testing.md](../common/testing.md)。

## 测试框架

- **flutter_test** / **dart:test** — 内置测试运行器
- **mockito**（配合 `@GenerateMocks`）或 **mocktail**（无需代码生成）进行 Mock
- **bloc_test** — BLoC/Cubit 单元测试
- **fake_async** — 单元测试中的时间控制
- **integration_test** — 端到端设备测试

## 测试类型

| 类型 | 工具 | 位置 | 编写时机 |
|------|------|----------|---------------|
| 单元测试 | `dart:test` | `test/unit/` | 所有领域逻辑、状态管理器、仓库 |
| Widget 测试 | `flutter_test` | `test/widget/` | 所有具有有意义行为的 Widget |
| Golden 测试 | `flutter_test` | `test/golden/` | 设计至关重要的 UI 组件 |
| 集成测试 | `integration_test` | `integration_test/` | 在真机/模拟器上的关键用户流程 |

## 单元测试：状态管理器

### 使用 `bloc_test` 测试 BLoC

```dart
group('CartBloc', () {
  late CartBloc bloc;
  late MockCartRepository repository;

  setUp(() {
    repository = MockCartRepository();
    bloc = CartBloc(repository);
  });

  tearDown(() => bloc.close());

  blocTest<CartBloc, CartState>(
    'CartItemAdded 时 emit 更新后的 items',
    build: () => bloc,
    act: (b) => b.add(CartItemAdded(testItem)),
    expect: () => [CartState(items: [testItem])],
  );

  blocTest<CartBloc, CartState>(
    'CartCleared 时 emit 空购物车',
    seed: () => CartState(items: [testItem]),
    build: () => bloc,
    act: (b) => b.add(CartCleared()),
    expect: () => [const CartState()],
  );
});
```

### 使用 `ProviderContainer` 测试 Riverpod

```dart
test('usersProvider 从仓库加载用户', () async {
  final container = ProviderContainer(
    overrides: [userRepositoryProvider.overrideWithValue(FakeUserRepository())],
  );
  addTearDown(container.dispose);

  final result = await container.read(usersProvider.future);
  expect(result, isNotEmpty);
});
```

## Widget 测试

```dart
testWidgets('CartPage 显示商品数量徽章', (tester) async {
  await tester.pumpWidget(
    ProviderScope(
      overrides: [
        cartNotifierProvider.overrideWith(() => FakeCartNotifier([testItem])),
      ],
      child: const MaterialApp(home: CartPage()),
    ),
  );

  await tester.pump();
  expect(find.text('1'), findsOneWidget);
  expect(find.byType(CartItemTile), findsOneWidget);
});

testWidgets('购物车为空时显示空状态', (tester) async {
  await tester.pumpWidget(
    ProviderScope(
      overrides: [cartNotifierProvider.overrideWith(() => FakeCartNotifier([]))],
      child: const MaterialApp(home: CartPage()),
    ),
  );

  await tester.pump();
  expect(find.text('Your cart is empty'), findsOneWidget);
});
```

## 优先使用 Fake 而非 Mock

对于复杂依赖关系，优先使用手写的 Fake：

```dart
class FakeUserRepository implements UserRepository {
  final _users = <String, User>{};
  Object? fetchError;

  @override
  Future<User?> getById(String id) async {
    if (fetchError != null) throw fetchError!;
    return _users[id];
  }

  @override
  Future<List<User>> getAll() async {
    if (fetchError != null) throw fetchError!;
    return _users.values.toList();
  }

  @override
  Stream<List<User>> watchAll() => Stream.value(_users.values.toList());

  @override
  Future<void> save(User user) async {
    _users[user.id] = user;
  }

  @override
  Future<void> delete(String id) async {
    _users.remove(id);
  }

  void addUser(User user) => _users[user.id] = user;
}
```

## 异步测试

```dart
// 使用 fake_async 控制定时器和 Future
test('300ms 后防抖触发', () {
  fakeAsync((async) {
    final debouncer = Debouncer(delay: const Duration(milliseconds: 300));
    var callCount = 0;
    debouncer.run(() => callCount++);
    expect(callCount, 0);
    async.elapse(const Duration(milliseconds: 200));
    expect(callCount, 0);
    async.elapse(const Duration(milliseconds: 200));
    expect(callCount, 1);
  });
});
```

## Golden 测试

```dart
testWidgets('UserCard Golden 测试', (tester) async {
  await tester.pumpWidget(
    MaterialApp(home: UserCard(user: testUser)),
  );

  await expectLater(
    find.byType(UserCard),
    matchesGoldenFile('goldens/user_card.png'),
  );
});
```

有意的视觉变更后，执行 `flutter test --update-goldens`。

## 测试命名

使用描述性强且聚焦于行为的名称：

```dart
test('用户不存在时返回 null', () { ... });
test('id 为空字符串时抛出 NotFoundException', () { ... });
testWidgets('表单无效时禁用提交按钮', (tester) async { ... });
```

## 测试目录结构

```
test/
├── unit/
│   ├── domain/
│   │   └── usecases/
│   └── data/
│       └── repositories/
├── widget/
│   └── presentation/
│       └── pages/
└── golden/
    └── widgets/

integration_test/
└── flows/
    ├── login_flow_test.dart
    └── checkout_flow_test.dart
```

## 覆盖率

- 业务逻辑（领域层 + 状态管理器）目标达到 80% 以上的行覆盖率
- 所有状态转换都需要测试：加载 → 成功、加载 → 错误、重试
- 执行 `flutter test --coverage`，并通过覆盖率报告工具查看 `lcov.info`
- 覆盖率低于阈值时在 CI 中阻断
