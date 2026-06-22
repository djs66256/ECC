---
paths:
  - "**/*.rb"
  - "**/*.rake"
  - "**/Gemfile"
  - "**/app/**/*.erb"
  - "**/config/routes.rb"
translated_from: patterns.md
translated_at: 2026-06-22
---

# Ruby 模式 (Ruby Patterns)

> 本文是对 [通用模式 (common/patterns.md)](../common/patterns.md) 的扩展，补充了 Ruby 和 Rails 专有内容。

## Rails 优先原则

- 中小型功能优先使用纯 Rails MVC 和 Active Record 惯例。
- 当模型/控制器边界承担了多种职责时，引入服务对象 (Service Object)、查询对象 (Query Object)、表单对象 (Form Object)、装饰器 (Decorator) 或展示器 (Presenter)。
- 提取出的对象以其所执行业务操作命名，而非使用通用的 `Manager` 或 `Processor` 等层级名称。

## 持久化

- 多主机生产环境的 Rails 应用优先使用 PostgreSQL，除非现有平台有明确理由选用 MySQL 或 SQLite。
- Rails 8 基于 SQLite 的默认方案适用于单主机或中等规模部署，但并不自动适合共享多服务系统。
- 原始 SQL 应放在查询对象或模型作用域 (Model Scope) 之后，并对每个动态值进行参数化。

## 后台任务与运行时服务

- 对于吞吐量适中、部署需求简单的新建 Rails 8 应用，使用 **Solid Queue**。
- 当应用需要成熟的观测能力、高吞吐量、已有 Redis 基础设施，或 Pro/Enterprise 版本功能时，使用 **Sidekiq**。
- 当 **Solid Cache** 和 **Solid Cable** 的部署模式与应用匹配时使用它们；当需要跨服务共享行为、高扇出或高级数据结构时，使用 Redis。

## 前端

- 对于服务端渲染的 Rails 应用，优先使用 **Hotwire** 搭配 Turbo、Stimulus、Importmap 和 Propshaft。
- 当交互复杂度、现有产品架构或团队所有权证明需要更多客户端表层时，使用 React、Vue、Inertia.js 或独立的 SPA。
- 视图组件 (View Component)、局部模板 (Partial) 和展示器 (Presenter) 应专注于渲染决策；持久化和权限控制不应出现在模板中。

## 认证

- 对于简单的会话认证和密码重置需求，使用 Rails 8 认证生成器。
- 当需求包括 OAuth、MFA、可确认/可锁定流程、多模型认证或已有大量 Devise 使用时，使用 Devise 或其他成熟的认证系统。

## 参考

参见 skill: `backend-patterns`，了解服务边界和适配器模式。
