---
paths:
  - "**/*.rb"
  - "**/*.rake"
  - "**/Gemfile"
  - "**/Gemfile.lock"
  - "**/config/routes.rb"
  - "**/config/credentials*.yml.enc"
translated_from: security.md
translated_at: 2026-06-22
---
# Ruby 安全

> 本文件基于 [common/security.md](../common/security.md) 扩展，补充了 Ruby 与 Rails 相关的内容。

## Rails 默认配置

- 对涉及状态变更的浏览器请求保持 CSRF 防护启用状态。
- 在批量赋值前使用强参数（Strong Parameters）或类型化边界对象（Typed Boundary Objects）。
- 将机密信息存储在 Rails 凭据（credentials）、环境变量或密钥管理服务中。切勿提交明文密钥、令牌、私有凭据或复制的 `.env` 值。

## SQL 与 Active Record

- 优先使用 Active Record 查询 API 和参数化 SQL。
- 切勿将请求、Cookie、请求头、后台任务或 Webhook 的值直接拼接到 SQL 字符串中。
- 谨慎限定模型回调的作用范围；涉及安全敏感性的副作用应显式声明并附带测试覆盖。

## 身份验证与会话

- 简单的会话认证使用 Rails 8 认证生成器（Authentication Generator），当需要 OAuth、MFA、可确认（confirmable）、可锁定（lockable）、多模型认证或已有 Devise 惯用约定时，使用 Devise。
- 在登录和权限变更后轮换会话。
- 通过过期时间、一次性令牌、速率限制和审计日志来保护账户恢复流程。

## 依赖管理

- 在锁定文件发生变化时运行依赖检查：

```bash
bundle exec bundle-audit check --update
bundle exec brakeman --no-progress
```

- 审查新 Gem 的维护者活跃度、原生扩展风险、传递依赖关系，以及相同功能是否能通过 Rails 核心实现。

## Web 安全

- 默认对模板输出进行转义。将 `html_safe`、`raw` 和自定义清理器视为安全敏感代码。
- 按内容类型、扩展名、大小和存储目标对文件上传进行验证。
- 将后台任务、Webhook、Action Cable 消息和 Turbo Stream 输入视为不可信边界。

## 参考

有关默认安全的审查模式，请参见技能：`security-review`。
