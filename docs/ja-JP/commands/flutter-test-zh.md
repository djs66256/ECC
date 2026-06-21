---
description: 执行 Flutter/Dart 测试，报告失败结果，并增量修复测试问题。涵盖单元测试、Widget 测试、Golden 测试和集成测试。
translated_from: flutter-test.md
translated_at: 2026-06-21
---

# Flutter 测试

该命令用于执行 Flutter 测试套件并报告结果。如果发生失败，它会诊断问题并增量修复。

## 此命令的工作方式

1. **执行测试**: 运行 `flutter test`（或限定范围到修改过的文件）
2. **分析失败**: 按类型和原因识别失败的测试
3. **增量修复**: 尽可能一次修复一个失败
4. **验证**: 每次修复后重新运行
5. **报告**: 显示覆盖率摘要和剩余失败

## 使用时机

使用 `/flutter-test` 的场景：
- 实现功能后确认没有破坏任何内容
- 在 `/flutter-build` 执行后确认测试通过
- 确认新代码的测试覆盖率
- 特定测试文件失败时
- 提交 PR 之前

## 执行的命令

```bash
# 运行所有测试
flutter test 2>&1

# 带覆盖率运行
flutter test --coverage 2>&1

# 运行特定测试文件
flutter test test/unit/domain/usecases/get_user_test.dart 2>&1

# 运行匹配名称模式的测试
flutter test --name "CartBloc" 2>&1

# 运行集成测试（需要设备/模拟器）
flutter test integration_test/ 2>&1

# 在有意变更视觉内容时更新 Golden 文件
flutter test --update-goldens 2>&1
```

## 会话示例

````text
User: /flutter-test

Agent:
# Flutter 测试执行

## 测试执行

```
$ flutter test
00:05 +42 -2: Some tests failed.

FAILED: test/unit/data/user_repository_test.dart
  UserRepository getById
    returns null when user not found
    Expected: null
    Actual: User(id: 'test-id', name: 'Test User')

FAILED: test/widget/cart_page_test.dart
  CartPage
    shows empty state when cart is empty
    Expected: exactly one widget with text 'Your cart is empty'
    Found: no widget with text 'Your cart is empty'
```

## 修复 1: 仓库测试

File: test/unit/data/user_repository_test.dart
失败: `getById` 在查询缺失 ID 时应返回 null，却返回了用户对象

根本原因: 测试设置添加了 ID 为 'test-id' 的用户，但查询时使用了 'missing-id'。
修复: 更新测试以查询 'missing-id' — 设置是正确的，查询有误。

```
$ flutter test test/unit/data/user_repository_test.dart
1 test passed.
```

## 修复 2: Widget 测试

File: test/widget/cart_page_test.dart
失败: 找不到空状态的文本 Widget

根本原因: Widget 中的空状态消息已从 'Your cart is empty' 变更为 'Cart is empty'。
修复: 根据当前 Widget 的文案更新测试字符串。

```
$ flutter test test/widget/cart_page_test.dart
1 test passed.
```

## 最终运行

```
$ flutter test --coverage
All 44 tests passed.
Coverage: 84.2% (target: 80%)
```

## 摘要

| 指标 | 值 |
|-----------|-----|
| 总测试数 | 44 |
| 成功 | 44 |
| 失败 | 0 |
| 覆盖率 | 84.2% |

测试状态: PASS ✓
````

## 常见测试失败

| 失败类型 | 典型修复方法 |
|------|-------------|
| `Expected: <X> Actual: <Y>` | 更新断言或修复实现 |
| `Widget not found` | 修复查找器选择器，或在 Widget 重命名后更新测试 |
| `Golden file not found` | 运行 `flutter test --update-goldens` 生成 |
| `Golden mismatch` | 检查差异，如果变更是有意的则运行 `--update-goldens` |
| `MissingPluginException` | 在测试设置中模拟平台通道 |
| `LateInitializationError` | 在 `setUp()` 中初始化 `late` 字段 |
| `pumpAndSettle timed out` | 替换为显式的 `pump(Duration)` 调用 |

## 相关命令

- `/flutter-build` — 在运行测试前修复构建错误
- `/flutter-review` — 测试通过后审查代码
- `tdd-workflow` 技能（Skill） — 测试驱动开发工作流

## 相关资源

- 代理（Agent）: `agents/flutter-reviewer.md`
- 代理（Agent）: `agents/dart-build-resolver.md`
- 技能（Skill）: `skills/flutter-dart-code-review/`
- 规则（Rule）: `rules/dart/testing.md`
