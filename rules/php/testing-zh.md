---
paths:
  - "**/*.php"
  - "**/phpunit.xml"
  - "**/phpunit.xml.dist"
  - "**/composer.json"
translated_from: testing.md
translated_at: 2026-06-22
---

# PHP 测试

> 本文在 [common/testing.md](../common/testing.md) 基础上补充 PHP 相关内容。

## 测试框架

使用 **PHPUnit** 作为默认测试框架。如果项目中配置了 **Pest**，优先在新测试中使用 Pest，避免混用框架。

## 覆盖率

```bash
vendor/bin/phpunit --coverage-text
# or
vendor/bin/pest --coverage
```

在 CI 中优先使用 **pcov** 或 **Xdebug**，并将覆盖率阈值配置在 CI 中，而非作为口头知识传递。

## 测试组织

- 将快速单元测试与框架/数据库集成测试分开。
- 使用工厂/构建器（factory/builder）创建测试夹具（fixture），而非手动编写大型数组。
- HTTP/控制器测试应专注于传输和验证；将业务规则移至服务层测试。

## Inertia

如果项目使用 Inertia.js，优先使用 `assertInertia` 配合 `AssertableInertia` 验证组件名称和属性，而非直接进行 JSON 断言。

## 参考

参见技能 `tdd-workflow` 了解仓库级别的 RED -> GREEN -> REFACTOR 循环。
参见技能 `laravel-tdd` 了解 Laravel 特定的测试模式（PHPUnit 和 Pest）。
