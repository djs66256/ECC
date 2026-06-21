---
inclusion: fileMatch
fileMatchPattern: "*.rb"
description: Ruby 特定模式与 Rails 最佳实践。
translated_from: ruby-patterns.md
translated_at: 2026-06-21
---

# Ruby 模式

> 此文件使用 Ruby 和 Rails 特定内容扩展了通用模式。

## 标准

- 新 Rails 项目以 **Ruby 3.3+** 为目标版本
- 当项目使用该约定时，为新文件添加 `# frozen_string_literal: true`
- 优先使用清晰的 Ruby 代码，而非花哨的元编程

## 格式化和代码检查

```bash
bundle exec rubocop
bundle exec rubocop -A
```

## Rails 优先

- 从纯 Rails MVC 和 Active Record 约定开始
- 当模型/控制器承载多个职责时，引入服务对象 (service objects)、查询对象 (query objects)、表单对象 (form objects)
- 保持控制器专注于传输层：认证 (auth)、参数、响应形状

## 持久化

- 多主机生产环境 Rails 应用优先使用 PostgreSQL
- 将原始 SQL 保留在查询对象或模型作用域中；对每个动态值进行参数化

## 后台任务

- 对于吞吐量适中的全新 Rails 8 应用，使用 **Solid Queue**
- 对于成熟的可观测性、高吞吐量或已有 Redis 基础设施的场景，使用 **Sidekiq**

## 前端

- 对于服务端渲染的 Rails 应用，优先使用 **Hotwire** (Turbo, Stimulus, Importmap, Propshaft)
- 当交互复杂度足以证明额外客户端层面的价值时，使用 React/Vue/Inertia

## 认证

- 对于简单的会话认证，使用 Rails 8 认证生成器
- 当需求包括 OAuth、MFA、可确认/可锁定流程时，使用 Devise

## 安全

- 对改变状态的浏览器请求保持 CSRF 保护启用
- 在批量赋值前使用强参数 (strong parameters) 或类型化边界对象
- 将密钥存储在 Rails 凭据或环境变量中 — 切勿提交明文密钥
- 优先使用 Active Record 查询 API 和参数化 SQL — 切勿将用户输入直接插入 SQL

```bash
bundle exec bundle-audit check --update
bundle exec brakeman --no-progress
```

## 测试

- 当应用遵循默认 Rails 测试栈时，使用 **Minitest**
- 当项目中已使用时，使用 **RSpec**
- 将快速的领域行为放在模型/服务/查询测试中
- 仅在浏览器关键流程中使用带 Capybara 的系统测试

```bash
bin/rails test
bundle exec rspec
```

## 参考

- 关于服务边界和适配器模式，请参考 skill: `backend-patterns`。
- 关于默认安全的审查模式，请参考 skill: `security-review`。
