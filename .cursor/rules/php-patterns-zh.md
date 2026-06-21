---
description: "扩展公共规则的 PHP 模式"
globs: ["**/*.php", "**/composer.json"]
alwaysApply: false
translated_from: php-patterns.md
translated_at: 2026-06-21
---
# PHP 模式 (PHP Patterns)

> 本文使用 PHP 专属内容扩展公共模式规则。

## 薄控制器、显式服务 (Thin Controllers, Explicit Services)

- 保持控制器专注于传输层：认证、验证、序列化、状态码。
- 将业务规则迁移到应用/领域服务中，这些服务无需 HTTP 引导即可轻松测试。

## DTO 与值对象 (DTOs and Value Objects)

- 用 DTO 替代大量使用关联数组来处理请求、命令和外部 API 载荷的做法。
- 对金额、标识符和约束概念使用值对象。

## 依赖注入 (Dependency Injection)

- 依赖接口或狭义的服务契约，而非框架全局变量。
- 通过构造函数传入协作者，使服务无需服务定位器查找即可进行测试。
