---
paths:
  - "**/*.rb"
  - "**/*.rake"
  - "**/Gemfile"
  - "**/Gemfile.lock"
  - "**/config/routes.rb"
translated_from: hooks.md
translated_at: 2026-06-22
---
# Ruby 钩子 (Ruby Hooks)

> 本文档在 [common/hooks.md](../common/hooks.md) 的基础上扩展了 Ruby 和 Rails 专有的内容。

## PostToolUse 钩子 (PostToolUse Hooks)

配置项目本地钩子，优先使用 binstub 和已检入的工具链：

- **RuboCop**：在 Ruby 编辑后运行 `bundle exec rubocop -A <file>` 或项目更安全的格式化命令。
- **Brakeman**：在安全敏感的 Rails 变更后运行 `bundle exec brakeman --no-progress`。
- **测试**：针对变更的文件运行最精确匹配的 `bin/rails test ...` 或 `bundle exec rspec ...` 命令。
- **Bundler 审计 (Bundler audit)**：当 `Gemfile` 或 `Gemfile.lock` 发生变更且项目已安装 bundler-audit 时，运行 `bundle exec bundle-audit check --update`。

## 警告 (Warnings)

- 警告：在应用代码中提交了 `debugger`、`binding.irb`、`binding.pry`、`puts`、`pp` 或 `p` 调用。
- 警告：编辑禁用了 CSRF 保护、扩大了批量赋值范围，或添加了未参数化的原始 SQL。
- 警告：迁移以破坏性方式更改数据，且没有可逆路径或文档化的发布计划。

## CI 门禁建议 (CI Gate Suggestions)

```bash
bundle exec rubocop
bundle exec brakeman --no-progress
bin/rails test
bundle exec rspec
```

仅使用项目中已有的命令；未经维护者批准，不要安装新的钩子依赖。
