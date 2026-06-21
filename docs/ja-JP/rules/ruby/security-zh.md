---
paths:
  - "**/*.rb"
  - "**/*.rake"
  - "**/Gemfile"
  - "**/Gemfile.lock"
  - "**/config/routes.rb"
  - "**/config/credentials*.yml.enc"
translated_from: security.md
translated_at: 2026-06-21
---

# Ruby 安全性

> 此文件以 [common/security.md](../common/security.md) 为基础，扩展了 Ruby 和 Rails 特定的内容。

## Rails 默认设置

- 对于更改状态的浏览器请求，确保启用 CSRF 保护。
- 在批量赋值（mass assignment）之前使用 strong parameters 或类型化的边界对象。
- 将机密信息存储在 Rails credentials、环境变量或密钥管理器中。不提交明文密钥、令牌、私有凭据或复制的 `.env` 值。

## SQL 与 Active Record

- 优先使用 Active Record 查询 API 和参数化 SQL。
- 不要将请求、Cookie、标头、作业或 Webhook 的值内插到 SQL 字符串中。
- 谨慎设置模型回调的作用域。与安全相关的副作用应显式声明，并通过测试覆盖。

## 身份验证与会话

- 对于简单的会话认证，使用 Rails 8 认证生成器。如果需要 OAuth、MFA、confirmable、lockable、多模型认证或现有的 Devise 约定，则使用 Devise。
- 在登录和权限更改后轮换会话。
- 使用过期时间、一次性令牌、速率限制和审计日志来保护帐户恢复流程。

## 依赖关系

- 在锁定文件发生更改时运行依赖检查：

```bash
bundle audit check --update
bundle exec brakeman --no-pager
```

- 对于新的 gem，检查维护者的活跃程度、原生扩展的风险、传递依赖关系，以及是否可以在 Rails 核心中实现相同的功能。

## Web 安全

- 默认情况下对模板输出进行转义。将 `html_safe`、`raw` 和自定义清理器视为安全相关的代码。
- 根据内容类型、扩展名、大小和存储位置验证文件上传。
- 将后台作业、Webhook、Action Cable 消息和 Turbo Stream 输入视为不受信任的边界。

## 参考

关于默认安全的审核模式，请参考技能：`security-review`。
