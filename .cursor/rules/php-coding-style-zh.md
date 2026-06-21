---
description: "PHP 编码风格，扩展通用规则"
globs: ["**/*.php", "**/composer.json"]
alwaysApply: false
translated_from: php-coding-style.md
translated_at: 2026-06-21
---
# PHP 编码风格

> 本文扩展通用编码风格规则，补充 PHP 专属内容。

## 标准规范

- 遵循 **PSR-12**（PHP 编码风格推荐标准）格式化与命名约定。
- 在应用代码中优先使用 `declare(strict_types=1);`。
- 在新代码允许的地方，广泛使用标量类型提示、返回类型和类型化属性。

## 不可变性

- 对于跨服务边界传递的数据，优先使用不可变的 DTO（Data Transfer Object，数据传输对象）和值对象。
- 在请求/响应载荷中尽可能使用 `readonly` 属性或不可变构造函数。
- 对于简单映射保持使用数组；将关键业务结构提升为显式类。

## 格式化

- 使用 **PHP-CS-Fixer** 或 **Laravel Pint** 进行代码格式化。
- 使用 **PHPStan** 或 **Psalm** 进行静态分析。
