---
description: "PHP 测试规则，扩展通用测试规则"
globs: ["**/*.php", "**/phpunit.xml", "**/phpunit.xml.dist", "**/composer.json"]
alwaysApply: false
translated_from: php-testing.md
translated_at: "2026-06-21"
---

# PHP 测试

> 此文件扩展了通用测试规则，补充 PHP 相关的内容。

## 测试框架

使用 **PHPUnit** 作为默认测试框架。如果项目已在使用 **Pest**，也可以接受。

## 测试覆盖率

```bash
vendor/bin/phpunit --coverage-text
# or
vendor/bin/pest --coverage
```

## 测试组织

- 将快速单元测试与框架/数据库集成测试分开。
- 使用工厂/构建器（factory/builder）生成测试夹具，而不是大型手写数组。
- 保持 HTTP/控制器测试专注于传输和验证；将业务逻辑移至服务层测试中。
