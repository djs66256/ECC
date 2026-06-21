---
paths:
  - "**/*.php"
  - "**/composer.json"
translated_from: coding-style.md
translated_at: 2026-06-21
---
# PHP 编码风格

> 该文件通过特定于 PHP 的内容扩展了 [common/coding-style.md](../common/coding-style.md)。

## 标准

- 遵循 **PSR-12** 的格式和命名规范。
- 应用程序代码应优先使用 `declare(strict_types=1);`。
- 在新代码允许的范围内，尽可能在各处使用标量类型提示 (scalar type hints)、返回类型 (return types) 和类型化属性 (typed properties)。

## 不可变性

- 跨越服务边界的数据应优先使用不可变的 DTO (Data Transfer Object) 和值对象 (Value Object)。
- 在可能的情况下，对请求/响应载荷使用 `readonly` 属性或不可变构造函数。
- 简单的映射使用数组；业务关键型结构应提升为显式类。

## 格式化

- 使用 **PHP-CS-Fixer** 或 **Laravel Pint** 进行格式化。
- 使用 **PHPStan** 或 **Psalm** 进行静态分析。
- 将 Composer 脚本 (Composer scripts) 纳入版本控制，确保本地和 CI 执行相同的命令。

## 导入

- 为所有被引用的类、接口和 trait 添加 `use` 语句。
- 除非项目明确偏好完全限定名 (fully qualified names)，否则避免依赖全局命名空间。

## 错误处理

- 对异常状态抛出异常；在新代码中避免将返回 `false`/`null` 作为隐藏的错误通道使用。
- 在框架/请求输入到达领域逻辑之前，将其转换为经过验证的 DTO。

## 参考

技能: 请参考 `backend-patterns` 以获取更广泛的服务/存储库分层指导。
