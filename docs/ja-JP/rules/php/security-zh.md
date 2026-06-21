---
paths:
  - "**/*.php"
  - "**/composer.lock"
  - "**/composer.json"
translated_from: security.md
translated_at: 2026-06-21
---

# PHP 安全性

> 此文件使用 PHP 特定内容扩展了 [common/security.md](../common/security.md)。

## 输入与输出

- 在框架边界验证请求输入（`FormRequest`、Symfony Validator 或显式 DTO 验证）。
- 默认在模板中转义输出；将原始 HTML 渲染视为需要明确理由的例外情况。
- 未经验证，不要信任查询参数、Cookie、标头或上传文件的元数据。

## 数据库安全

- 对所有动态查询使用预处理语句（`PDO`、Doctrine、Eloquent 查询构建器）。
- 避免在控制器/视图中使用字符串拼接构建 SQL。
- 谨慎限定 ORM 的批量赋值范围，将可写字段加入白名单。

## 机密信息与依赖项

- 从环境变量或密钥管理器加载机密信息，不要从已提交的配置文件中读取。
- 在 CI 中运行 `composer audit`，添加依赖前检查新包维护者的可信度。
- 有意锁定主版本，及时移除已弃用的包。

## 认证与会话安全

- 密码存储使用 `password_hash()` / `password_verify()`。
- 在认证和权限更改后重新生成会话标识符。
- 对涉及状态变更的 Web 请求强制实施 CSRF 保护。

## 参考

技能：使用 `laravel-security` 查看 Laravel 特定的安全指南。
