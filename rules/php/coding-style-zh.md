---
paths:
  - "**/*.php"
  - "**/composer.json"
translated_from: coding-style.md
translated_at: 2026-06-22
---
# PHP 编码风格

> 此文件使用 PHP 特定内容扩展了 [common/coding-style.md](../common/coding-style.md)。

## 标准

- 遵循 **PSR-12** 格式和命名约定。
- 在应用代码中优先使用 `declare(strict_types=1);`。
- 在新代码允许的地方，尽量使用标量类型提示、返回类型和类型化属性。

## 不可变性

- 对于跨服务边界的数据，优先使用不可变 DTO 和值对象。
- 在请求/响应载荷中尽可能使用 `readonly` 属性或不可变构造函数。
- 对简单映射保留使用数组；将业务关键结构提升为显式类。

## 格式

- 使用 **PHP-CS-Fixer** 或 **Laravel Pint** 进行格式化。
- 使用 **PHPStan** 或 **Psalm** 进行静态分析。
- 将 Composer 脚本纳入版本控制，确保本地和 CI 中运行相同的命令。

## 导入

- 为所有被引用的类、接口和 trait 添加 `use` 语句。
- 除非项目明确偏好完全限定名称，否则避免依赖全局命名空间。

## 错误处理

- 对异常状态抛出异常；避免在新代码中将返回 `false`/`null` 作为隐式错误通道。
- 在框架/请求输入到达领域逻辑之前，将其转换为经过验证的 DTO。

## 参考

参见 skill: `backend-patterns` 获取更广泛的服务/仓库分层指导。
