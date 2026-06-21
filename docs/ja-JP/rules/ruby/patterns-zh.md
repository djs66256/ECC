---
paths:
  - "**/*.rb"
  - "**/*.rake"
  - "**/Gemfile"
  - "**/app/**/*.erb"
  - "**/config/routes.rb"
translated_from: patterns.md
translated_at: 2026-06-21
---

# Ruby 模式

> 此文件以 Ruby 和 Rails 特有内容扩展自 [common/patterns.md](../common/patterns.md)。

## 首选 Rails Way

- 对于小型和中型功能，从纯 Rails MVC 和 Active Record 约定开始。
- 当模型/控制器的边界承担多项职责时，引入服务对象、查询对象、表单对象、装饰器或展示器。
- 为提取的对象命名时，使用其所执行的业务操作名称，而非 `Manager` 或 `Processor` 等通用层名称。

## 持久化

- 在多主机生产 Rails 应用中，除非现有平台有明确理由使用 MySQL 或 SQLite，否则优先选择 PostgreSQL。
- Rails 8 基于 SQLite 的默认配置适用于单主机或小型部署，但不会自动适配共享的多服务系统。
- 将原始 SQL 放置在查询对象或模型作用域（scope）之后，并对所有动态值进行参数化。

## 后台任务与运行时服务

- 对于绿地项目（Greenfield）Rails 8 应用，当需要适中的吞吐量和简单的部署时，使用 **Solid Queue**。
- 当需要成熟的观测能力、高吞吐量、现有 Redis 基础设施，或 Pro/Enterprise 功能时，使用 **Sidekiq**。
- 当部署模型与应用匹配时，使用 **Solid Cache** 和 **Solid Cable**。在共享的跨服务行为、高扇出（fan-out）或高级数据结构至关重要时，使用 Redis。

## 前端

- 对于服务器渲染的 Rails 应用，优先选择使用 Turbo、Stimulus、Importmap、Propshaft 的 **Hotwire**。
- 当交互复杂度、现有产品架构或团队所有权证明需要额外的客户端界面时，使用 React、Vue、Inertia.js 或独立的 SPA。
- 让视图组件、局部模板（partial）和展示器专注于渲染决策。不要在模板中包含持久化和授权逻辑。

## 认证

- 对于简单的会话认证和密码重置需求，使用 Rails 8 认证生成器。
- 当需求包含 OAuth、MFA、可确认/可锁定（confirmable/lockable）流程、多模型认证，或已有大量 Devise 足迹时，使用 Devise 或其他成熟的认证系统。

## 参考

关于服务边界与适配器模式，请参阅技能：`backend-patterns`。
