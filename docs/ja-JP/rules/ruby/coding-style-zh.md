---
paths:
  - "**/*.rb"
  - "**/*.rake"
  - "**/Gemfile"
  - "**/*.gemspec"
  - "**/config.ru"
translated_from: coding-style.md
translated_at: 2026-06-21
---
# Ruby 编码风格

> 此文件通过 Ruby 和 Rails 特有的内容扩展了 [common/coding-style.md](../common/coding-style.md)。

## 标准

- 除非项目已经固定了旧的受支持运行时，否则新的 Rails 开发应以 **Ruby 3.3+** 为目标。
- 仅在测量了生产环境的启动时间、内存以及请求/作业吞吐量之后，才启用 **YJIT**。
- 如果项目使用该约定，则在新 Ruby 文件中添加 `# frozen_string_literal: true`。
- 优先使用清晰的 Ruby 而非巧妙的元编程。大量使用 DSL 的代码应保持狭窄范围，并隔离在经过测试的边界之后。

## 格式与代码检查

- 使用项目已检入的 RuboCop 配置。对于 Rails 8+ 应用，从 `rubocop-rails-omakase` 开始，仅在代码库存在实际约定时才进行自定义。
- 将格式化程序/代码检查工具的指令放在 binstub 或脚本后面，以保持 CI 和本地执行一致：

```bash
bundle exec rubocop
bundle exec rubocop -A
```

- 除非异常情况范围狭窄、有文档记录，且难以在代码中清晰表达，否则不要内联禁用 cop。

## Rails 风格

- 在添加自定义结构之前，遵循 Rails 的命名约定和目录规范。
- 控制器关注传输层：认证、授权、参数处理和响应结构。
- 可复用的领域逻辑应根据实际复杂度放在模型、concerns、服务对象、查询对象或表单对象中，而不是作为默认惯例。
- 优先使用 `bin/rails`、`bin/rake` 和已检入的 binstub，而非全局安装的命令。

## 错误处理

- 捕获特定的异常。避免使用宽泛的 `rescue StandardError` 块，除非重新抛出或为运维人员保留了足够的上下文。
- 对于生产事件，使用 `ActiveSupport::Notifications` 或应用的日志记录器。不要在已提交的应用代码中遗留 `puts`、`pp`、`debugger`。

## 参考

关于服务/仓库分层指南，请参考技能：`backend-patterns`。
