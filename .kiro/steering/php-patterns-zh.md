---
inclusion: fileMatch
fileMatchPattern: "*.php"
description: PHP 特定模式、Laravel 以及现代 PHP 最佳实践
translated_from: php-patterns.md
translated_at: 2026-06-21
---

# PHP 模式

> 本文档通过 PHP 特定内容扩展通用模式。

## 标准

- 遵循 **PSR-12** 格式化与命名约定
- 在应用代码中优先使用 `declare(strict_types=1);`
- 在任何地方使用标量类型提示、返回类型和类型化属性

## 不可变性

- 对于跨服务边界的数据，优先使用不可变 DTO（数据传输对象）和值对象
- 对请求/响应负载使用 `readonly` 属性或不可变构造函数

## 薄控制器、显式服务

- 保持控制器专注于传输层：认证、验证、序列化、状态码
- 将业务规则迁移到应用/领域服务中，使其可脱离 HTTP 引导进行测试

## 依赖注入

- 依赖接口或狭义服务契约，而非框架全局对象
- 通过构造函数传递协作者，使服务无需服务定位器查找即可测试

## DTO 与值对象

- 使用 DTO（数据传输对象）替代结构复杂的关联数组，用于请求、命令和 API 负载
- 对货币、标识符、日期范围和受约束的概念使用值对象

## 安全

- 在框架边界验证请求输入（`FormRequest`、Symfony Validator）
- 对所有动态查询使用预处理语句（PDO、Eloquent 查询构造器）
- 从环境变量加载机密信息，绝不从已提交的配置文件中读取
- 使用 `password_hash()` / `password_verify()` 处理密码存储
- 对有状态变更的 Web 请求强制实施 CSRF 保护
- 在 CI 中运行 `composer audit`

## 格式化与分析

```bash
# PHP-CS-Fixer 或 Laravel Pint 用于格式化
# PHPStan 或 Psalm 用于静态分析
vendor/bin/phpstan analyse
```

## 测试

- 默认使用 **PHPUnit**；如果项目中配置了 **Pest**，则优先使用 Pest
- 将快速单元测试与框架/数据库集成测试分离
- 使用工厂/构建器生成测试夹具，而非大型手写数组

```bash
vendor/bin/phpunit --coverage-text
```

## 参考

有关 Laravel 特定的指导，请参阅技能：`laravel-patterns`、`laravel-security`、`laravel-tdd`。
有关端点约定和响应格式指导，请参阅技能：`api-design`。
