---
paths:
  - "**/*.php"
  - "**/composer.lock"
  - "**/composer.json"
translated_from: security.md
translated_at: 2026-06-22
---

# PHP 安全

> 此文件使用 PHP 专属内容扩展了 [common/security.md](../common/security.md)。

## 输入与输出

- 在框架边界处验证请求输入（`FormRequest`、Symfony Validator 或显式 DTO 验证）。
- 默认在模板中转义输出；将原始 HTML 渲染视为必须论证的例外情况。
- 未经验证绝不信任查询参数、Cookie、请求头或上传文件元数据。

## 数据库安全

- 对所有动态查询使用预处理语句（`PDO`、Doctrine、Eloquent 查询构建器）。
- 避免在控制器/视图中拼接 SQL 字符串。
- 谨慎限定 ORM 批量赋值范围，白名单可写字段。

## 密钥与依赖

- 从环境变量或密钥管理器加载密钥，绝不从已提交的配置文件中加载。
- 在 CI 中运行 `composer audit`，并在添加依赖前审查新包维护者的可信度。
- 慎重锁定主版本号，并快速移除已废弃的包。

## 认证与会话安全

- 使用 `password_hash()` / `password_verify()` 存储密码。
- 在认证和权限变更后重新生成会话标识符。
- 对改变状态的 Web 请求强制执行 CSRF 保护。

## 参考

关于 Laravel 特定的安全指南，请参阅技能：`laravel-security`。
