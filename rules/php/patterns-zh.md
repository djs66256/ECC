---
paths:
  - "**/*.php"
  - "**/composer.json"
translated_from: patterns.md
translated_at: "2026-06-22"
---
# PHP 模式 (PHP Patterns)

> 本文件在[common/patterns.md](../common/patterns.md)的基础上补充 PHP 专属内容。

## 瘦控制器、显式服务 (Thin Controllers, Explicit Services)

- 让控制器专注于传输层：认证、验证、序列化、状态码。
- 将业务规则移入应用/领域服务中，使其无需 HTTP 引导即可轻松测试。

## DTO 与值对象 (DTOs and Value Objects)

- 用 DTO 替代结构复杂的关联数组，用于请求、命令和外部 API 载荷。
- 对货币、标识符、日期范围及其他有约束的概念使用值对象。

## 依赖注入 (Dependency Injection)

- 依赖接口或窄服务契约，而非框架全局变量。
- 通过构造函数传入协作者，使服务无需服务定位器查找即可测试。

## 边界 (Boundaries)

- 当模型层的工作超出持久化范畴时，将 ORM 模型与领域决策分离开来。
- 将第三方 SDK 封装在小型适配器之后，使代码库的其余部分依赖你的契约而非它们的契约。

## 参考 (Reference)

- 端点约定和响应结构指南请参见 skill：`api-design`。
- Laravel 专属架构指南请参见 skill：`laravel-patterns`。
