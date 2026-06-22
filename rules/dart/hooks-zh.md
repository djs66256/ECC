---
paths:
  - "**/*.dart"
  - "**/pubspec.yaml"
  - "**/analysis_options.yaml"
translated_from: hooks.md
translated_at: 2026-06-22
---

# Dart/Flutter 钩子

> 此文件在 [common/hooks.md](../common/hooks.md) 的基础上补充了 Dart 和 Flutter 专属内容。

## PostToolUse 钩子

在 `~/.claude/settings.json` 中配置：

- **dart format**：编辑后自动格式化 `.dart` 文件
- **dart analyze**：编辑 Dart 文件后运行静态分析并显示警告
- **flutter test**：在重大变更后可选运行受影响的测试

## 推荐钩子配置

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": { "tool_name": "Edit", "file_paths": ["**/*.dart"] },
        "hooks": [
          { "type": "command", "command": "dart format $CLAUDE_FILE_PATHS" }
        ]
      }
    ]
  }
}
```

## 预提交检查

在提交 Dart/Flutter 变更前运行：

```bash
dart format --set-exit-if-changed .
dart analyze --fatal-infos
flutter test
```

## 实用单行命令

```bash
# 格式化所有 Dart 文件
dart format .

# 分析并报告问题
dart analyze

# 运行所有测试并生成覆盖率报告
flutter test --coverage

# 重新生成代码生成文件
dart run build_runner build --delete-conflicting-outputs

# 检查过期的依赖包
flutter pub outdated

# 在约束范围内升级依赖包
flutter pub upgrade
```
