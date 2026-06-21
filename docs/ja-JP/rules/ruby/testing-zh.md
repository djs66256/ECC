---
paths:
  - "**/*.rb"
  - "**/*.rake"
  - "**/Gemfile"
  - "**/test/**/*.rb"
  - "**/spec/**/*.rb"
  - "**/config/routes.rb"
translated_from: testing.md
translated_at: 2026-06-21
---

# Ruby 测试

> 此文件使用 Ruby 和 Rails 特定的内容扩展了 [common/testing.md](../common/testing.md)。

## 框架

- 如果 Rails 应用遵循默认的 Rails 测试栈，则使用 **Minitest**。
- 如果项目中已确立使用，或者团队有关于此的明确生产规范，则使用 **RSpec**。
- 在没有迁移理由的情况下，不要在同一功能区域内混用 Minitest 和 RSpec。

## 测试金字塔

- 将快速的领域逻辑放在模型、服务、查询、策略和任务的测试中。
- 对 HTTP 契约、认证行为、重定向、状态码和响应格式使用请求/控制器测试。
- 仅对依赖浏览器的关键流程使用基于 Capybara 的系统测试。保持聚焦和稳定。
- 后台任务通过行为的单元测试以及队列/入队契约的集成测试来覆盖。

## 夹具和工厂 (Fixtures and Factories)

- 如果 Rails 夹具是项目的默认选择且数据图较小，则使用它们。
- 如果场景需要显式的对象构建或复杂的 trait，则使用 `factory_bot`。
- 测试数据应放在被断言的行为附近。避免使用隐藏设置成本的全局夹具。

## 命令

优先使用项目本地命令：

```bash
bin/rails test
bin/rails test test/models/user_test.rb
bundle exec rspec
bundle exec rspec spec/models/user_spec.rb
```

## 覆盖率

- 如果强制要求覆盖率，则使用 SimpleCov。阈值设置在 CI 中，不要用低价值测试来虚增分支覆盖率。
- 在修复 Bug 时，先添加回归测试，再修改生产代码。

## 参考

关于仓库范围的 RED -> GREEN -> REFACTOR 循环，请参考技能：`tdd-workflow`。
