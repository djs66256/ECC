---
paths:
  - "**/*.rb"
  - "**/*.rake"
  - "**/Gemfile"
  - "**/test/**/*.rb"
  - "**/spec/**/*.rb"
  - "**/config/routes.rb"
translated_from: testing.md
translated_at: 2026-06-22
---
# Ruby 测试

> 本文档以 Ruby 和 Rails 特定内容扩展了 [common/testing.md](../common/testing.md)。

## 框架

- 当 Rails 应用使用默认的 Rails 测试栈时，使用 **Minitest**。
- 当 RSpec 已在项目中建立，或团队有明确的针对它的生产约定时，使用 **RSpec**。
- 如果没有迁移的理由，不要在同一个功能区域内混用 Minitest 和 RSpec。

## 测试金字塔

- 将快速的领域行为放在模型、服务、查询、策略和任务测试中。
- 使用请求/控制器测试来处理 HTTP 契约、认证行为、重定向、状态码和响应结构。
- 仅对浏览器关键流程使用 Capybara 进行系统测试；保持测试集中且稳定。
- 后台任务：使用单元测试覆盖行为，使用集成测试覆盖队列/入队契约。

## 固件与工厂

- 当项目默认使用固件且数据关系图较小时，使用 Rails 固件。
- 当场景需要显式构造对象或复杂特征时，使用 `factory_bot`。
- 保持测试数据靠近被断言的行为；避免使用隐藏了设置成本的全局固件。

## 命令

优先使用项目本地的命令：

```bash
bin/rails test
bin/rails test test/models/user_test.rb
bundle exec rspec
bundle exec rspec spec/models/user_spec.rb
```

## 覆盖率

- 当覆盖率被强制执行时，使用 SimpleCov；将阈值保持在 CI 中，避免用低价值的测试来操纵分支覆盖率。
- 在修改生产代码之前，为 Bug 修复添加回归测试。

## 参考

查看技能：`tdd-workflow` 以了解仓库级别的 红 -> 绿 -> 重构（RED -> GREEN -> REFACTOR）循环。
