---
paths:
  - "**/*.php"
  - "**/phpunit.xml"
  - "**/phpunit.xml.dist"
  - "**/composer.json"
translated_from: testing.md
translated_at: 2026-06-21
---
# PHP 测试

> 此文件使用 PHP 特定内容对 [common/testing.md](../common/testing.md) 进行了扩展。

## 框架

使用 **PHPUnit** 作为默认测试框架。如果项目已配置 **Pest**，则新测试优先使用 Pest，避免混合使用框架。

## 覆盖率

```bash
vendor/bin/phpunit --coverage-text
# 或者
vendor/bin/pest --coverage
```

在 CI 中优先使用 **pcov** 或 **Xdebug**，覆盖率阈值应在 CI 中管理，而非依赖隐性知识。

## 测试结构

- 将快速单元测试与框架/数据库集成测试分开。
- 使用工厂/构建器模式而非大型手写数组作为 fixture。
- HTTP/控制器测试专注于传输和验证；业务逻辑移至服务层测试。

## Inertia

如果项目使用 Inertia.js，优先使用带 `AssertableInertia` 的 `assertInertia` 验证组件名称和属性，而非原始 JSON 断言。

## 参考

技能：请通过 `tdd-workflow` 技能参阅仓库范围内的 RED -> GREEN -> REFACTOR 循环。
技能：请通过 `laravel-tdd` 技能参阅 Laravel 特定的测试模式（PHPUnit 和 Pest）。
