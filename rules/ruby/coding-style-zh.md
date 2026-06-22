---
paths:
  - "**/*.rb"
  - "**/*.rake"
  - "**/Gemfile"
  - "**/*.gemspec"
  - "**/config.ru"
translated_from: coding-style.md
translated_at: 2026-06-22
---
# Ruby 编码风格 (Ruby Coding Style)

> 本文件以 Ruby 和 Rails 特定的内容扩展了 [common/coding-style.md](../common/coding-style.md)（通用编码风格）。

## 标准 (Standards)

- 新 Rails 项目目标 **Ruby 3.3+**，除非项目已固定使用较旧的支持运行时。
- 仅在生产环境中测量启动时间、内存以及请求/任务吞吐量后，再启用 **YJIT**。
- 当项目使用 `# frozen_string_literal: true` 约定时，在新的 Ruby 文件中添加该注释。
- 优先使用清晰的 Ruby 代码而非巧妙的元编程；将 DSL 密集的代码隔离在狭窄且经过测试的边界之后。

## 格式化和代码检查 (Formatting And Linting)

- 使用项目已检入版本控制的 RuboCop 配置。对于 Rails 8+ 应用，从 `rubocop-rails-omakase` 开始，仅在代码库确有实际约定的地方进行自定义。
- 将格式化器/代码检查器命令放在 binstub 或脚本之后，以确保 CI 和本地运行一致：

```bash
bundle exec rubocop
bundle exec rubocop -A
```

- 除非例外情况非常狭窄、有文档记录且难以用代码干净地表达，否则不要内联静默检查规则。

## Rails 风格 (Rails Style)

- 在添加自定义结构之前，先遵循 Rails 命名和目录约定。
- 保持控制器专注于传输层：身份验证、授权、参数处理、响应形状。
- 将可复用的领域行为放入模型（models）、关注点（concerns）、服务对象（service objects）、查询对象（query objects）或表单对象（form objects）中，具体取决于实际复杂度，而非作为默认仪式。
- 优先使用 `bin/rails`、`bin/rake` 和已检入版本控制的 binstub，而非全局安装的命令。

## 错误处理 (Error Handling)

- 捕获特定的异常。避免宽泛的 `rescue StandardError` 块，除非它们重新抛出或为运维人员保留足够的上下文信息。
- 使用 `ActiveSupport::Notifications` 或应用的日志记录器记录操作事件；不要在提交的应用代码中保留 `puts`、`pp` 或 `debugger`。

## 参考 (Reference)

有关更广泛的服务/仓库分层指导，请参阅 `backend-patterns` 技能。
