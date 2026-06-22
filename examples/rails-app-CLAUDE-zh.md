# Rails 应用：项目 CLAUDE.md

> 适用于 Rails 8 单体式 Web 应用的真实示例，集成了 Hotwire、ViewComponent 和 Solid 栈。
> 将此文件复制到你的项目根目录，并根据你的服务进行定制。

## 项目概述

**技术栈：** Ruby 3.3+、Rails 8.x、PostgreSQL 16、SolidQueue、SolidCache、SolidCable、Hotwire (Turbo + Stimulus)、ViewComponent、Tailwind CSS、RSpec、FactoryBot、Capybara、Kamal

**架构：** 全栈 Rails 单体应用。采用服务端渲染加 Hotwire（而非 SPA）实现交互性。基于数据库的 Solid 栈替代 Redis 实现后台任务、缓存和 WebSocket。ViewComponent 用于可测试的视图逻辑。Service Object（服务对象）用于业务操作。通过 Kamal 部署到自行管理的 Linux 主机。

## 关键规则

### Ruby 约定

- 每个 Ruby 文件顶部添加 `# frozen_string_literal: true`
- 优先使用现代哈希语法（`key:`），而非火箭语法（`:key =>`），除非键不是符号（Symbol）
- 默认使用双引号；仅在字符串包含双引号时使用单引号
- 两个空格缩进，不使用制表符
- 使用 `bin/` 包装器（`bin/rails`、`bin/rspec`、`bin/rubocop`）而非直接使用 `bundle exec`
- RuboCop 具有权威性；要么修复代码，要么在 PR 中更新配置并说明原因
- 已提交的代码中不得包含 `puts`、`pp`、`debugger` 或 `binding.pry`；使用 `Rails.logger.<level>` 进行日志记录

### 数据库

- 默认使用预加载（Eager Loading）关联以防止 N+1 查询
- 避免使用 `default_scope`；使用调用方主动引入的具名作用域（Named Scope）
- 根据需要使用 `.includes`、`.preload` 或 `.eager_load` 来避免 N+1 查询
- 对于列表中显示计数的任何 `has_many` 关联，使用计数器缓存（Counter Cache）
- 回调（Callback）仅用于数据规范化（如 `before_validation :normalize_email`）；任何带副作用的内容应放在 Service Object 中
- 迁移默认应可逆；任何单向迁移需明确记录说明

```ruby
# 错误：N+1 查询
posts = Post.published
posts.each { |post| post.author.name }  # 每篇文章一次查询

# 正确：单次查询加预加载
posts = Post.published.includes(:author)
posts.each { |post| post.author.name }
```

### 身份认证与授权

- 身份认证（Authentication）通过 Rails 8 自带的认证系统（`bin/rails generate authentication`）或 Devise（用于更复杂的场景）
- 全栈页面使用基于会话（Session）的认证，内嵌的 API 端点使用基于令牌（Token）的认证
- 授权（Authorization）通过 Pundit 实现；每个控制器动作都有 `authorize` 调用，或带有记录原因的显式 `skip_authorization`
- 始终使用强参数（Strong Parameters）；绝不使用 `params.permit!`
- 默认启用 CSRF 保护；仅在每次操作且有明确理由时禁用它

### 后台任务

- SolidQueue 是 Rails 8 的默认选择；Sidekiq 在高吞吐量场景下仍可使用
- 向任务传递 ID，而非记录对象；这可以避免记录在入队和执行之间被删除时产生 `ActiveJob::DeserializationError`
- `perform` 方法必须是幂等的（Idempotent）；应假定它们会运行多次
- 使用 `retry_on` 和 `discard_on` 显式声明重试行为
- 任务按动作命名（如 `SendInvoiceJob`、`ExportAccountingJob`），而非按名词命名
- 对于涉及外部系统的任务，将本地幂等性检查与 API 级别的幂等性令牌（Idempotency Token）配对，并在高并发场景下考虑行级锁定（`with_lock`）

### 视图与 Hotwire

- 在考虑使用 JavaScript 框架之前，优先使用 Hotwire（Turbo + Stimulus）
- ViewComponent 用于任何包含条件判断、接受多个参数或在三个以上位置出现的视图逻辑
- ERB 部分模板（Partial）用于简单展示；视图中不含业务逻辑
- Tailwind 实用工具类（Utility Classes）用于样式；除非工具类无法表达设计意图，否则避免使用自定义 CSS
- Turbo Frames 用于部分页面更新；Turbo Streams 用于服务端驱动的多更新响应

### 实时通信与 ActionCable

- SolidCable 是 Rails 8 默认的发布/订阅（pub/sub）后端；无需 Redis
- 在 `ApplicationCable::Connection#connect` 中验证连接；绝不信任客户端的自我标识
- 在每个频道的 `subscribed` 方法中先授权订阅，再调用 `stream_from`
- 对于视图更新，优先使用 Turbo Stream 广播（`broadcasts_to`、`broadcast_replace_later_to`）而非手写频道
- 将 ActionCable 广播视为公开内容；绝不包含订阅者不应看到的敏感数据

### 部署设置

生产环境通过 Kamal 部署：

- `config/deploy.yml` 是服务器、注册表和环境配置的权威来源
- `.kamal/secrets` 引用主机环境中的密钥；文件被提交，但密钥本身不被提交
- 生产主机是支持 Docker 的机器（通常是 Linux），可从部署机器通过 SSH 访问
- 迁移作为部署生命周期的一部分运行；无需手动迁移步骤

### 错误处理

- Service Object 在成功和失败时均返回 Result 对象；不在服务边界之间抛出异常
- 在服务内部捕获预期错误，并将其记录在结果对象上
- 自定义领域错误放在专用位置（`app/errors/` 或 `lib/errors/`，按配置自动加载）；每种失败模式对应一个错误类
- 绝不向客户端暴露内部错误详情；面向用户的错误来自显式消息，而非异常字符串
- 在控制器中谨慎使用 `rescue_from`；让 Rails 默认的错误处理机制正常工作

### 代码风格

- 代码和注释中不得包含 emoji
- 每行最大长度 120 个字符（RuboCop 默认值）
- 类使用 PascalCase，方法和变量使用 snake_case，常量使用 UPPER_SNAKE_CASE
- 控制器保持在 80 行以内；模型保持在 200 行以内；超出此范围需要进行提取
- Service Object 放在 `app/services/` 下，按领域命名空间组织（如 `Invoices::Create`，而非 `InvoiceCreator`）

## 文件结构

```
app/
  models/                # ActiveRecord 模型。持久化和靠近数据的领域逻辑。
  controllers/           # HTTP 请求处理。仅做精简编排。
  views/                 # ERB 模板。不含业务逻辑。
  components/            # ViewComponent 类。需要测试的视图逻辑。
  services/              # 按领域命名空间组织的 Service Object。
  forms/                 # 表单对象（Form Object），用于多模型表单。
  queries/               # 查询对象（Query Object），用于可复用、可组合的 ActiveRecord 查询。
  jobs/                  # 后台任务。SolidQueue 或 Sidekiq。
  mailers/               # ActionMailer 类。
  channels/              # ActionCable 频道。实时 WebSocket 连接。
  policies/              # Pundit 授权策略，每个资源一个。
  errors/                # 自定义领域错误类。
config/
  routes.rb
  database.yml
  credentials/
    production.yml.enc   # 加密的生产环境凭据。
  deploy.yml             # Kamal 部署配置。
db/
  migrate/               # 迁移文件，已提交且可逆。
  seeds.rb
spec/
  models/
  services/
  components/
  system/                # Capybara 系统测试。
  factories/             # FactoryBot 定义。
  support/               # 共享的测试辅助方法。
```

## 关键模式

### Service Object 模式

```ruby
# app/services/invoices/create.rb
module Invoices
  class Create
    Result = Data.define(:success?, :invoice, :errors)

    def self.call(...) = new(...).call

    def initialize(params:, user:)
      @params = params
      @user = user
    end

    def call
      invoice = build_invoice

      ApplicationRecord.transaction do
        invoice.save!
      end

      begin
        send_notifications(invoice)
      rescue StandardError => e
        Rails.logger.error("Notification dispatch failed for invoice #{invoice.id}: #{e.message}")
      end

      Result.new(success?: true, invoice: invoice, errors: nil)
    rescue ActiveRecord::RecordInvalid => e
      Result.new(success?: false, invoice: e.record, errors: e.record.errors)
    end

    private

    attr_reader :params, :user

    def build_invoice
      invoice = user.invoices.new(params.except(:line_items))
      invoice.line_items.build(params[:line_items])
      invoice.total = invoice.line_items.sum(&:amount)
      invoice
    end

    def send_notifications(invoice)
      InvoiceMailer.created(invoice).deliver_later
      ExportAccountingJob.perform_later(invoice.id)
    end
  end
end
```

### 精简控制器模式

```ruby
# app/controllers/invoices_controller.rb
class InvoicesController < ApplicationController
  before_action :require_authentication  # Rails 8 生成器默认；使用 Devise 时改为 authenticate_user!

  def create
    authorize Invoice

    result = Invoices::Create.call(params: invoice_params, user: current_user)

    if result.success?
      redirect_to result.invoice, notice: "Invoice created"
    else
      @invoice = result.invoice
      render :new, status: :unprocessable_entity
    end
  end

  private

  def invoice_params
    params.require(:invoice).permit(:customer_id, line_items: %i[description amount])
  end
end
```

### 查询对象模式

```ruby
# app/queries/invoices/overdue.rb
module Invoices
  class Overdue
    def self.call(...) = new(...).call

    def initialize(scope: Invoice.all, as_of: Time.current)
      @scope = scope
      @as_of = as_of
    end

    def call
      scope
        .where(status: :sent)
        .where(due_date: ..as_of)
        .where.not(id: paid_invoice_ids)
        .includes(:customer, :line_items)
    end

    private

    attr_reader :scope, :as_of

    def paid_invoice_ids
      Payment.where(created_at: ..as_of).pluck(:invoice_id)
    end
  end
end
```

### 后台任务模式

```ruby
# app/jobs/export_accounting_job.rb
class ExportAccountingJob < ApplicationJob
  queue_as :exports

  retry_on AccountingApi::TransientError, wait: :polynomially_longer, attempts: 5
  discard_on AccountingApi::PermanentError

  def perform(invoice_id)
    invoice = Invoice.find(invoice_id)
    return if invoice.exported_at.present?  # 本地幂等性检查

    idempotency_key = "invoice-export-#{invoice.id}"
    AccountingApi.export(invoice, idempotency_key: idempotency_key)
    invoice.update!(exported_at: Time.current)
  end
end
```

### 测试模式 (RSpec)

```ruby
# spec/services/invoices/create_spec.rb
require "rails_helper"

RSpec.describe Invoices::Create do
  let(:user) { create(:user) }
  let(:customer) { create(:customer, user: user) }
  let(:params) do
    {
      customer_id: customer.id,
      line_items: [{ description: "Consulting", amount: 100_000 }]  # 以分为单位，即 $1,000.00
    }
  end

  describe ".call" do
    it "creates an invoice with the expected total" do
      result = described_class.call(params: params, user: user)

      expect(result).to be_success
      expect(result.invoice).to be_persisted
      expect(result.invoice.total).to eq(100_000)
    end

    it "enqueues a notification email" do
      expect {
        described_class.call(params: params, user: user)
      }.to have_enqueued_mail(InvoiceMailer, :created)
    end

    it "returns errors when validation fails" do
      result = described_class.call(params: params.merge(customer_id: nil), user: user)

      expect(result).not_to be_success
      expect(result.errors[:customer]).to include("must exist")
    end
  end
end
```

## 环境变量

```bash
# Rails
RAILS_ENV=production
RAILS_MASTER_KEY=                  # 解密 config/credentials/production.yml.enc
SECRET_KEY_BASE=                   # 自动生成；绝不提交

# 数据库
DATABASE_URL=postgres://user:pass@host:5432/myapp_production

# SolidQueue、SolidCache、SolidCable
# 它们默认使用主数据库；在更高负载下可配置单独的数据库：
QUEUE_DATABASE_URL=postgres://user:pass@host:5432/myapp_queue
CACHE_DATABASE_URL=postgres://user:pass@host:5432/myapp_cache

# Kamal 部署
KAMAL_REGISTRY_PASSWORD=
KAMAL_DEPLOY_USER=

# 应用密钥（也可存储在 Rails 加密凭据中）
STRIPE_API_KEY=
SENTRY_DSN=
```

对于大多数密钥，应优先使用 Rails 加密凭据（`bin/rails credentials:edit -e production`）而非环境变量。环境变量适用于因主机而异的基础设施配置；加密凭据适用于随代码库一起传输的应用密钥。

## 测试策略

```bash
# 运行完整测试套件
bin/rspec

# 运行单个文件或目录
bin/rspec spec/services/invoices/
bin/rspec spec/services/invoices/create_spec.rb

# 仅运行上次失败的测试
bin/rspec --only-failures

# 使用可复现的随机顺序运行（默认）
bin/rspec --seed 12345

# 运行系统测试
bin/rspec spec/system/

# 覆盖率报告（SimpleCov）
COVERAGE=true bin/rspec
```

覆盖率目标为 90% 行覆盖率作为下限，而非目标。覆盖率为 85% 的精准测试优于覆盖率为 100% 的全面测试。系统测试默认使用 Capybara 的 rack_test 驱动，仅在需要 JavaScript 时切换到无头 Chrome。

## ECC 工作流

```bash
# 规划
/plan "Add invoice PDF export with line item subtotals"

# 测试先行开发
/tdd                    # 基于 RSpec 的 TDD 工作流

# 审查
/code-review            # 通用质量检查
/security-scan          # Brakeman + 依赖审计

# 验证
/verify                 # 一次完成代码检查、类型检查、测试、安全扫描
```

## Git 工作流

- 从 `main` 分支创建，命名为 `<type>/<short-description>`（例如 `feat/invoice-pdf-export`、`fix/n-plus-one-on-dashboard`）
- 采用常规提交风格（Conventional Commits）：`feat:` 新功能、`fix:` 错误修复、`refactor:` 代码重构
- 对 `main` 的变更需要 Pull Request；按团队策略进行审查，且 CI 必须为绿色才能合并
- 合并时进行 squash；合并后的提交消息必须连贯且规范
- 绝不强制推送到 `main`；强制推送功能分支没有问题
- CI 在每个 PR 上运行 RuboCop、Brakeman、RSpec 和 bundle audit（依赖审计）
