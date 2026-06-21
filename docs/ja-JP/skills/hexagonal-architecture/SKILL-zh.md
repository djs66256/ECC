---
name: hexagonal-architecture
description: 六边形架构（端口与适配器模式）、关注点分离以及外部依赖管理。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# 六边形架构（Hexagonal Architecture）

六边形架构（端口与适配器模式，Ports and Adapters）使业务逻辑独立于框架、传输层和持久化细节。核心应用依赖于抽象的端口（Ports），而适配器（Adapters）在边缘实现这些端口。

## 何时使用（When to Use）

- 构建注重长期可维护性和可测试性的新功能时。
- 重构分层或框架密集型代码，其中领域逻辑与 I/O 关注点混杂在一起时。
- 为同一用例支持多种接口（HTTP、CLI、队列工作者、定时任务）时。
- 替换基础设施（数据库、外部 API、消息总线）而无需重写业务规则时。

当需求涉及边界划分、领域中心设计、重构紧耦合服务，或将应用逻辑与特定库解耦时，请使用本技能。

## 核心概念（Core Concepts）

- **领域模型（Domain model）**：业务规则和实体/值对象。不引入框架导入。
- **用例（Use cases，应用层）**：编排领域行为和工作流步骤。
- **入站端口（Inbound ports）**：描述应用能做什么的契约（命令/查询/用例接口）。
- **出站端口（Outbound ports）**：应用所需的依赖契约（仓库、网关、事件发布器、时钟、UUID 等）。
- **适配器（Adapters）**：端口的基础设施和交付实现（HTTP 控制器、数据库仓库、队列消费者、SDK 封装）。
- **组合根（Composition root）**：将具体适配器绑定到用例的单一组装位置。

出站端口接口通常位于应用层（只有当抽象真正属于领域级别时才放在领域层），而基础设施适配器则实现它们。

依赖方向始终向内：

- 适配器 -> 应用/领域
- 应用 -> 端口接口（入站/出站契约）
- 领域 -> 仅领域级别的抽象（无框架或基础设施依赖）
- 领域 -> 不依赖任何外部内容

## 工作原理（How It Works）

### 第 1 步：建模用例边界（Model a use case boundary）

定义一个具有清晰输入和输出 DTO 的用例。将传输细节（Express `req`、GraphQL `context`、任务载荷封装）保持在此边界之外。

### 第 2 步：先定义出站端口（Define outbound ports first）

将每个副作用识别为一个端口：

- 持久化（`UserRepositoryPort`）
- 外部调用（`BillingGatewayPort`）
- 横切关注点（`LoggerPort`、`ClockPort`）

端口应建模能力，而非技术。

### 第 3 步：通过纯编排实现用例（Implement the use case with pure orchestration）

用例类/函数通过构造函数/参数接收端口。它验证应用级别的不变条件，协调领域规则，并返回纯数据结构。

### 第 4 步：在边缘构建适配器（Build adapters at the edge）

- 入站适配器将协议输入转换为用例输入。
- 出站适配器将应用契约映射到具体的 API/ORM/查询构建器。
- 映射逻辑保留在适配器中，而非用例内部。

### 第 5 步：在组合根中组装所有组件（Wire everything in a composition root）

实例化适配器，然后注入到用例中。保持此组装集中管理，以避免隐藏的服务定位器行为。

### 第 6 步：按边界进行测试（Test per boundary）

- 使用假端口对用例进行单元测试。
- 使用真实基础设施依赖对适配器进行集成测试。
- 通过入站适配器对面向用户的流程进行端到端测试。

## 架构图（Architecture Diagram）

```mermaid
flowchart LR
  Client["Client (HTTP/CLI/Worker)"] --> InboundAdapter["Inbound Adapter"]
  InboundAdapter -->|"calls"| UseCase["UseCase (Application Layer)"]
  UseCase -->|"uses"| OutboundPort["OutboundPort (Interface)"]
  OutboundAdapter["Outbound Adapter"] -->|"implements"| OutboundPort
  OutboundAdapter --> ExternalSystem["DB/API/Queue"]
  UseCase --> DomainModel["DomainModel"]
```

## 建议的模块布局（Suggested Module Layout）

采用功能优先（feature-first）的组织方式，并带有显式边界：

```text
src/
  features/
    orders/
      domain/
        Order.ts
        OrderPolicy.ts
      application/
        ports/
          inbound/
            CreateOrder.ts
          outbound/
            OrderRepositoryPort.ts
            PaymentGatewayPort.ts
        use-cases/
          CreateOrderUseCase.ts
      adapters/
        inbound/
          http/
            createOrderRoute.ts
        outbound/
          postgres/
            PostgresOrderRepository.ts
          stripe/
            StripePaymentGateway.ts
      composition/
        ordersContainer.ts
```

## TypeScript 示例（TypeScript Example）

### 端口定义（Port definitions）

```typescript
export interface OrderRepositoryPort {
  save(order: Order): Promise<void>;
  findById(orderId: string): Promise<Order | null>;
}

export interface PaymentGatewayPort {
  authorize(input: { orderId: string; amountCents: number }): Promise<{ authorizationId: string }>;
}
```

### 用例（Use case）

```typescript
type CreateOrderInput = {
  orderId: string;
  amountCents: number;
};

type CreateOrderOutput = {
  orderId: string;
  authorizationId: string;
};

export class CreateOrderUseCase {
  constructor(
    private readonly orderRepository: OrderRepositoryPort,
    private readonly paymentGateway: PaymentGatewayPort
  ) {}

  async execute(input: CreateOrderInput): Promise<CreateOrderOutput> {
    const order = Order.create({ id: input.orderId, amountCents: input.amountCents });

    const auth = await this.paymentGateway.authorize({
      orderId: order.id,
      amountCents: order.amountCents,
    });

    // markAuthorized returns a new Order instance; it does not mutate in place.
    const authorizedOrder = order.markAuthorized(auth.authorizationId);
    await this.orderRepository.save(authorizedOrder);

    return {
      orderId: order.id,
      authorizationId: auth.authorizationId,
    };
  }
}
```

### 出站适配器（Outbound adapter）

```typescript
export class PostgresOrderRepository implements OrderRepositoryPort {
  constructor(private readonly db: SqlClient) {}

  async save(order: Order): Promise<void> {
    await this.db.query(
      "insert into orders (id, amount_cents, status, authorization_id) values ($1, $2, $3, $4)",
      [order.id, order.amountCents, order.status, order.authorizationId]
    );
  }

  async findById(orderId: string): Promise<Order | null> {
    const row = await this.db.oneOrNone("select * from orders where id = $1", [orderId]);
    return row ? Order.rehydrate(row) : null;
  }
}
```

### 组合根（Composition root）

```typescript
export const buildCreateOrderUseCase = (deps: { db: SqlClient; stripe: StripeClient }) => {
  const orderRepository = new PostgresOrderRepository(deps.db);
  const paymentGateway = new StripePaymentGateway(deps.stripe);

  return new CreateOrderUseCase(orderRepository, paymentGateway);
};
```

## 多语言映射（Multi-Language Mapping）

在跨生态系统中使用相同的边界规则；仅语法和组装方式有所不同。

- **TypeScript/JavaScript**
  - 端口：`application/ports/*` 中的接口/类型。
  - 用例：使用构造函数/参数注入的类/函数。
  - 适配器：`adapters/inbound/*`、`adapters/outbound/*`。
  - 组合：显式的工厂/容器模块（无隐藏全局变量）。
- **Java**
  - 包：`domain`、`application.port.in`、`application.port.out`、`application.usecase`、`adapter.in`、`adapter.out`。
  - 端口：`application.port.*` 中的接口。
  - 用例：普通类（Spring `@Service` 是可选的，非必需）。
  - 组合：Spring 配置或手动组装类；将组装逻辑保留在领域/用例类之外。
- **Kotlin**
  - 模块/包与 Java 的分割方式一致（`domain`、`application.port`、`application.usecase`、`adapter`）。
  - 端口：Kotlin 接口。
  - 用例：使用构造函数注入的类（Koin/Dagger/Spring/手动）。
  - 组合：模块定义或专用的组合函数；避免服务定位器模式。
- **Go**
  - 包：`internal/<feature>/domain`、`application`、`ports`、`adapters/inbound`、`adapters/outbound`。
  - 端口：由消费应用包拥有的小接口。
  - 用例：包含接口字段和显式 `New...` 构造函数的结构体。
  - 组合：在 `cmd/<app>/main.go` 中组装（或专用组装包），保持构造函数显式化。

## 应避免的反模式（Anti-Patterns to Avoid）

- 领域实体导入 ORM 模型、Web 框架类型或 SDK 客户端。
- 用例直接从 `req`、`res` 或队列元数据中读取。
- 在未经过领域/应用层映射的情况下，直接从用例返回数据库行。
- 让适配器之间直接相互调用，而非通过用例端口进行流转。
- 将依赖组装分散到多个文件中，并使用隐藏的全局单例。

## 迁移手册（Migration Playbook）

1. 选择一个频繁变更且带来痛点的垂直切片（单个端点/任务）。
2. 提取一个带有显式输入/输出类型的用例边界。
3. 围绕现有基础设施调用引入出站端口。
4. 将编排逻辑从控制器/服务迁移到用例中。
5. 保留旧的适配器，但使其委托给新的用例。
6. 围绕新边界添加测试（单元测试 + 适配器集成测试）。
7. 逐个切片重复执行；避免全面重写。

### 重构现有系统（Refactoring Existing Systems）

- **绞杀者模式（Strangler approach）**：保持当前端点，一次将一条路由的用例通过新的端口/适配器处理。
- **不做大爆炸式重写（No big-bang rewrites）**：按功能切片迁移，并通过表征测试（characterization tests）保持行为一致。
- **先加外观层（Facade first）**：在替换内部实现之前，先将遗留服务包裹在出站端口之后。
- **固定组合根（Composition freeze）**：尽早集中化组装逻辑，使新的依赖不会泄漏到领域/用例层。
- **切片选择规则（Slice selection rule）**：优先处理变更频繁、影响范围小的流程。
- **回滚路径（Rollback path）**：为每个已迁移的切片保留可逆开关或路由切换，直到生产环境行为得到验证。

## 测试指南（Testing Guidance，保持六边形边界一致）

- **领域测试（Domain tests）**：将实体/值对象作为纯业务规则进行测试（无需模拟，无需框架设置）。
- **用例单元测试（Use-case unit tests）**：使用出站端口的假实现/桩件测试编排逻辑；断言业务结果和端口交互。
- **出站适配器契约测试（Outbound adapter contract tests）**：在端口级别定义共享契约套件，并对每个适配器实现运行测试。
- **入站适配器测试（Inbound adapter tests）**：验证协议映射（HTTP/CLI/队列载荷到用例输入，以及输出/错误回映射到协议）。
- **适配器集成测试（Adapter integration tests）**：针对真实基础设施（数据库/API/队列）测试序列化、模式/查询行为、重试和超时。
- **端到端测试（End-to-end tests）**：覆盖关键用户旅程，从入站适配器到用例再到出站适配器。
- **重构安全性（Refactor safety）**：在提取前添加表征测试；保留它们直到新边界行为稳定且等价。

## 最佳实践检查清单（Best Practices Checklist）

- 领域层和用例层仅导入内部类型和端口。
- 每个外部依赖都由一个出站端口表示。
- 验证发生在边界处（入站适配器 + 用例不变条件）。
- 使用不可变转换（返回新值/实体，而非修改共享状态）。
- 在边界间进行错误转换（基础设施错误 -> 应用/领域错误）。
- 组合根显式且易于审计。
- 用例可以使用简单的内存假实现来测试端口。
- 重构从一个带有行为保持测试的垂直切片开始。
- 语言/框架特定逻辑保留在适配器中，绝不进入领域规则。
