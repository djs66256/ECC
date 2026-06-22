---
paths:
  - "**/*.dart"
  - "**/pubspec.yaml"
  - "**/analysis_options.yaml"
translated_from: testing.md
translated_at: 2026-06-22
---

# Dart/Flutter 测试

> 本文继承 [common/testing.md](../common/testing.md) 并补充 Dart 和 Flutter 特有的内容。

## 测试框架

- **flutter_test** / **dart:test** — 内置测试运行器
- **mockito**（配合 `@GenerateMocks`）或 **mocktail**（无需代码生成）用于模拟
- **bloc_test** 用于 BLoC/Cubit 单元测试
- **fake_async** 用于控制单元测试中的时间
- **integration_test** 用于端到端设备测试

## 测试类型

| 类型 | 工具 | 位置 | 何时编写 |
|------|------|----------|---------------|
| 单元测试 | `dart:test` | `test/unit/` | 所有领域逻辑、状态管理器、仓库 |
| Widget 测试 | `flutter_test` | `test/widget/` | 所有具有有意义行为的小部件 |
| 黄金测试 | `flutter_test` | `test/golden/` | 设计关键的 UI 组件 |
| 集成测试 | `integration_test` | `integration_test/` | 真实设备/模拟器上的关键用户流程 |

## 单元测试：状态管理器

### 使用 BLoC 与 `bloc_test`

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
    'emits updated items when CartItemAdded',
    build: () => bloc,
    act: (b) => b.add(CartItemAdded(testItem)),
    expect: () => [CartState(items: [testItem])],
  );

  blocTest<CartBloc, CartState>(
    'emits empty cart when CartCleared',
    seed: () => CartState(items: [testItem]),
    build: () => bloc,
    act: (b) => b.add(CartCleared()),
    expect: () => [const CartState()],
  );
});
```

### 使用 Riverpod 与 `ProviderContainer`

```dart
test('usersProvider loads users from repository', () async {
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
testWidgets('CartPage shows item count badge', (tester) async {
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

testWidgets('shows empty state when cart is empty', (tester) async {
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

## 优先使用 Fakes 而非 Mocks

对于复杂依赖，优先使用手写的 Fakes：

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
test('debounce triggers after 300ms', () {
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

## 黄金测试

```dart
testWidgets('UserCard golden test', (tester) async {
  await tester.pumpWidget(
    MaterialApp(home: UserCard(user: testUser)),
  );

  await expectLater(
    find.byType(UserCard),
    matchesGoldenFile('goldens/user_card.png'),
  );
});
```

当有意修改视觉效果时，运行 `flutter test --update-goldens` 以更新黄金文件。

## 测试命名

使用描述性、以行为为中心的命名：

```dart
test('returns null when user does not exist', () { ... });
test('throws NotFoundException when id is empty string', () { ... });
testWidgets('disables submit button while form is invalid', (tester) async { ... });
```

## 测试组织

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

- 业务逻辑（领域层 + 状态管理器）的行覆盖率目标 80% 以上
- 所有状态转换必须包含测试：加载 → 成功、加载 → 错误、重试
- 运行 `flutter test --coverage` 并使用覆盖率报告工具检查 `lcov.info`
- 覆盖率低于阈值应阻止 CI 通过
