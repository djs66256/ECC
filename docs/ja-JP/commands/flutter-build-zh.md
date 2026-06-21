---
description: 增量修复 Dart 分析器错误和 Flutter 构建故障。调用 dart-build-resolver 代理进行最小限度的外科手术式修复。
translated_from: flutter-build.md
translated_at: 2026-06-21
---

# Flutter 构建与修复

此命令调用 **dart-build-resolver** 代理，以最小修改增量修复 Dart/Flutter 构建错误。

## 此命令的工作方式

1. **运行诊断**：执行 `flutter analyze`、`flutter pub get`
2. **分析错误**：按文件分组，按严重程度排序
3. **增量修复**：一次修复一个错误
4. **验证每次修复**：每次更改后重新运行分析
5. **报告摘要**：显示已修复的和剩余的内容

## 使用时机

使用 `/flutter-build` 的场景：
- `flutter analyze` 报告错误时
- 任何平台上的 `flutter build` 失败时
- `dart pub get` / `flutter pub get` 因版本冲突失败时
- `build_runner` 代码生成失败时
- 拉取了破坏构建的变更后

## 执行的诊断命令

```bash
# 分析
flutter analyze 2>&1

# 依赖项
flutter pub get 2>&1

# 代码生成（如果项目使用 build_runner）
dart run build_runner build --delete-conflicting-outputs 2>&1

# 平台构建
flutter build apk 2>&1
flutter build web 2>&1
```

## 常见修复的错误

| 错误 | 典型修复 |
|--------|------------|
| `A value of type 'X?' can't be assigned to 'X'` | 添加 `?? default` 或 null 守卫 |
| `The name 'X' isn't defined` | 添加 import 或修正拼写错误 |
| `Non-nullable instance field must be initialized` | 添加初始化器或 `late` |
| `Version solving failed` | 调整 pubspec.yaml 中的版本约束 |
| `Missing concrete implementation of 'X'` | 实现缺失的接口方法 |
| `build_runner: Part of X expected` | 删除旧的 `.g.dart` 并重新构建 |

## 修复策略

1. **先处理分析错误** — 代码必须无错误
2. **再处理警告分类** — 修复可能导致运行时错误的警告
3. **第三处理 pub 冲突** — 修正依赖项解析
4. **一次修复一个** — 验证每次更改
5. **最小修改** — 仅修复，不重构

## 停止条件

代理在以下情况停止并报告：
- 同一错误在 3 次尝试后仍然存在
- 修复引入了更多错误
- 需要架构变更
- 包升级冲突需要用户决策

## 相关命令

- `/flutter-test` — 构建成功后运行测试
- `/flutter-review` — 审查代码质量
- `verification-loop` 技能 — 完整的验证循环

## 相关

- 代理：`agents/dart-build-resolver.md`
- 技能：`skills/flutter-dart-code-review/`
