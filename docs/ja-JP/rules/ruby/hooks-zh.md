---
paths:
  - "**/*.rb"
  - "**/*.rake"
  - "**/Gemfile"
  - "**/Gemfile.lock"
  - "**/config/routes.rb"
translated_from: hooks.md
translated_at: 2026-06-21
---

# Ruby 钩子

> 此文件通过特定于 Ruby 和 Rails 的内容扩展了 [common/hooks.md](../common/hooks.md)。

## PostToolUse 钩子

配置项目本地钩子，优先使用 binstub 和已检入 (check-in) 的工具：

- **RuboCop**：Ruby 编辑后执行 `bundle exec rubocop -A <file>` 或项目更安全的格式化命令。
- **Brakeman**：与安全相关的 Rails 变更后执行 `bundle exec brakeman --no-pager`。
- **测试**：对修改的文件执行最小范围的 `bin/rails test ...` 或 `bundle exec rspec ...` 命令。
- **Bundler audit**：如果 `Gemfile` 或 `Gemfile.lock` 发生变更且项目已安装 bundler-audit，则执行 `bundle exec bundle-audit check --update`。

## 警告

- 对提交到应用程序代码中的 `debugger`、`binding.irb`、`binding.pry`、`puts`、`pp`、`p` 调用发出警告。
- 当修改禁用 CSRF 保护、放宽批量赋值 (mass assignment) 或在未参数化的情况下添加原始 SQL 时发出警告。
- 当迁移在没有可逆路径或文档化的推出计划的情况下破坏性地修改数据时发出警告。

## CI 门控建议

```bash
bundle exec rubocop
bundle exec brakeman --no-pager
bin/rails test
bundle exec rspec
```

仅使用项目中存在的命令。未经维护者批准不得安装新的钩子依赖。
