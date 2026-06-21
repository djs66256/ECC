---
description: 审查 Flutter/Dart 代码的惯用模式、Widget 最佳实践、状态管理、性能、可访问性和安全性。调用 flutter-reviewer 智能体。
translated_from: flutter-review.md
translated_at: 2026-06-21
---

# Flutter 代码审查

该命令调用 **flutter-reviewer** 智能体来审查 Flutter/Dart 代码变更。

## 该命令的功能

1. **收集上下文**：审查 `git diff --staged` 和 `git diff`
2. **检查项目**：检查 `pubspec.yaml`、`analysis_options.yaml`、状态管理方案
3. **安全预扫描**：检查硬编码密钥和关键安全问题
4. **全面审查**：应用完整的审查清单
5. **报告结果**：按严重程度分组输出问题，并附修复指南

## 前置条件

在运行 `/flutter-review` 之前，请确保：
1. **构建通过** — 先运行 `/flutter-build`；对有问题的代码进行审查是不完整的
2. **测试通过** — 运行 `/flutter-test` 确认没有回归
3. **无合并冲突** — 解决所有冲突，使 diff 仅反映有意的变更
4. **`flutter analyze` 干净** — 在审查前修复分析器警告

## 何时使用

在以下情况下使用 `/flutter-review`：
- 提交带有 Flutter/Dart 变更的 PR 之前（构建和测试通过后）
- 实现新功能后，及早发现问题
- 审查他人的 Flutter 代码时
- 审计 Widget、状态管理组件或服务类时
- 在生产版本发布之前

## 审查领域

| 领域 | 严重程度 |
|------|----------|
| 硬编码密钥、明文 HTTP | CRITICAL |
| 架构违规、状态管理反模式 | CRITICAL |
| Widget 重建问题、资源泄漏 | HIGH |
| 缺少 `dispose()`、await 后的 `BuildContext` | HIGH |
| Dart 空安全、缺少错误/加载状态 | HIGH |
| Const 传播、Widget 组合 | HIGH |
| 性能：`build()` 中的耗时操作 | HIGH |
| 可访问性、语义标签 | MEDIUM |
| 缺少状态转换测试 | HIGH |
| 硬编码字符串 (l10n) | MEDIUM |
| Pub 依赖卫生 | LOW |

## 示例会话

````text
User: /flutter-review

Agent:
# Flutter Code Review

## Context

Changed files:
- lib/features/auth/presentation/login_page.dart
- lib/features/auth/data/auth_repository_impl.dart

State management: Riverpod (detected from pubspec.yaml)
Architecture: feature-first

## Security Pre-scan

✓ No hardcoded secrets detected
✓ No cleartext HTTP calls

## Review Findings

[HIGH] BuildContext used after async gap without mounted check
File: lib/features/auth/presentation/login_page.dart:67
Issue: `context.go('/home')` called after `await auth.login(...)` with no `mounted` check.
Fix: Add `if (!context.mounted) return;` before any navigation after awaits (Flutter 3.7+).

[HIGH] AsyncValue error state not handled
File: lib/features/auth/presentation/login_page.dart:42
Issue: `ref.watch(authProvider)` switches on loading/data but has no `error` branch.
Fix: Add error case to the switch expression or `when()` call to show a user-facing error message.

[MEDIUM] Hardcoded string not localized
File: lib/features/auth/presentation/login_page.dart:89
Issue: `Text('Login')` — user-visible string not using localization system.
Fix: Use the project's l10n accessor: `Text(context.l10n.loginButton)`.

## Review Summary

| Severity | Count | Status |
|----------|-------|--------|
| CRITICAL | 0     | pass   |
| HIGH     | 2     | block  |
| MEDIUM   | 1     | info   |
| LOW      | 0     | note   |

Verdict: BLOCK — HIGH issues must be fixed before merge.
````

## 批准标准

- **批准**：没有 CRITICAL 或 HIGH 级别的问题
- **阻止**：任何 CRITICAL 或 HIGH 级别的问题必须在合并前修复

## 相关命令

- `/flutter-build` — 先修复构建错误
- `/flutter-test` — 审查前运行测试
- `/code-review` — 通用代码审查（不限语言）

## 相关资源

- 智能体：`agents/flutter-reviewer.md`
- Skill：`skills/flutter-dart-code-review/`
- 规则：`rules/dart/`
