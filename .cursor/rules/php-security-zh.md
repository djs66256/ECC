---
description: "PHP 安全规则（扩展通用规则）"
globs: ["**/*.php", "**/composer.lock", "**/composer.json"]
alwaysApply: false
translated_from: php-security.md
translated_at: 2026-06-21
---
# PHP 安全

> 本文档使用 PHP 专属内容扩展通用安全规则。

## 数据库安全

- 对所有动态查询使用预处理语句（`PDO`、Doctrine、Eloquent 查询构建器）。
- 谨慎限定 ORM 的批量赋值范围，并对可写字段进行白名单管理。

## 密钥与依赖管理

- 从环境变量或密钥管理器中加载密钥，切勿从已提交的配置文件中读取。
- 在 CI 中运行 `composer audit`，并在添加依赖前审查软件包的可信度。

## 认证与会话安全

- 使用 `password_hash()` / `password_verify()` 进行密码存储。
- 在认证和权限变更后重新生成会话标识符。
- 对改变状态的 Web 请求强制执行 CSRF 防护。
