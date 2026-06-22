# Laravel API — 项目 CLAUDE.md

> 适用于 Laravel API（PostgreSQL、Redis、队列）的真实项目示例。
> 将此文件复制到项目根目录，并根据你的服务进行自定义。

## 项目概述

**技术栈 (Stack):** PHP 8.2+, Laravel 11.x, PostgreSQL, Redis, Horizon, PHPUnit/Pest, Docker Compose

**架构 (Architecture):** 模块化 Laravel 应用，采用控制器 (controllers) -> 服务层 (services) -> 动作类 (actions) 的结构，Eloquent ORM 用于数据访问，队列 (queues) 用于异步任务，Form Request 用于验证，API Resource 用于一致的 JSON 响应。

## 关键规则

### PHP 约定

- 所有 PHP 文件中使用 `declare(strict_types=1)`
- 各处使用类型化属性和返回类型
- 服务类和动作类优先使用 `final` 类
- 提交的代码中不得包含 `dd()` 或 `dump()`
- 通过 Laravel Pint (PSR-12) 进行格式化

### API 响应格式

所有 API 响应使用一致的封装格式：

```json
{
  "success": true,
  "data": {"...": "..."},
  "error": null,
  "meta": {"page": 1, "per_page": 25, "total": 120}
}
```

### 数据库

- 迁移文件 (Migrations) 提交到 git
- 使用 Eloquent 或查询构建器 (query builder)（除非参数化，否则不使用原生 SQL）
- 对 `where` 或 `orderBy` 中使用的任何列建立索引
- 避免在服务层中直接修改模型实例；优先通过仓库 (repositories) 或查询构建器执行 create/update

### 身份认证

- 通过 Sanctum 实现 API 认证
- 使用策略类 (Policies) 进行模型级别的授权
- 在控制器和服务层中强制实施认证

### 验证

- 使用 Form Request 进行验证
- 将输入转换为 DTO（数据传输对象）供业务逻辑使用
- 绝不信任请求载荷中的派生字段

### 错误处理

- 在服务层中抛出领域异常 (Domain Exceptions)
- 在 `bootstrap/app.php` 中通过 `withExceptions` 将异常映射为 HTTP 响应
- 绝不向客户端暴露内部错误

### 代码风格

- 代码和注释中不使用表情符号
- 每行最长 120 个字符
- 控制器保持轻量；业务逻辑放在服务层和动作类中

## 文件结构

```
app/
  Actions/
  Console/
  Events/
  Exceptions/
  Http/
    Controllers/
    Middleware/
    Requests/
    Resources/
  Jobs/
  Models/
  Policies/
  Providers/
  Services/
  Support/
config/
database/
  factories/
  migrations/
  seeders/
routes/
  api.php
  web.php
```

## 关键模式

### 服务层 (Service Layer)

```php
<?php

declare(strict_types=1);

final class CreateOrderAction
{
    public function __construct(private OrderRepository $orders) {}

    public function handle(CreateOrderData $data): Order
    {
        return $this->orders->create($data);
    }
}

final class OrderService
{
    public function __construct(private CreateOrderAction $createOrder) {}

    public function placeOrder(CreateOrderData $data): Order
    {
        return $this->createOrder->handle($data);
    }
}
```

### 控制器模式 (Controller Pattern)

```php
<?php

declare(strict_types=1);

final class OrdersController extends Controller
{
    public function __construct(private OrderService $service) {}

    public function store(StoreOrderRequest $request): JsonResponse
    {
        $order = $this->service->placeOrder($request->toDto());

        return response()->json([
            'success' => true,
            'data' => OrderResource::make($order),
            'error' => null,
            'meta' => null,
        ], 201);
    }
}
```

### 策略模式 (Policy Pattern)

```php
<?php

declare(strict_types=1);

use App\Models\Order;
use App\Models\User;

final class OrderPolicy
{
    public function view(User $user, Order $order): bool
    {
        return $order->user_id === $user->id;
    }
}
```

### Form Request + DTO

```php
<?php

declare(strict_types=1);

final class StoreOrderRequest extends FormRequest
{
    public function authorize(): bool
    {
        return (bool) $this->user();
    }

    public function rules(): array
    {
        return [
            'items' => ['required', 'array', 'min:1'],
            'items.*.sku' => ['required', 'string'],
            'items.*.quantity' => ['required', 'integer', 'min:1'],
        ];
    }

    public function toDto(): CreateOrderData
    {
        return new CreateOrderData(
            userId: (int) $this->user()->id,
            items: $this->validated('items'),
        );
    }
}
```

### API Resource

```php
<?php

declare(strict_types=1);

use Illuminate\Http\Request;
use Illuminate\Http\Resources\Json\JsonResource;

final class OrderResource extends JsonResource
{
    public function toArray(Request $request): array
    {
        return [
            'id' => $this->id,
            'status' => $this->status,
            'total' => $this->total,
            'created_at' => $this->created_at?->toIso8601String(),
        ];
    }
}
```

### 队列任务 (Queue Job)

```php
<?php

declare(strict_types=1);

use Illuminate\Bus\Queueable;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Bus\Dispatchable;
use Illuminate\Queue\InteractsWithQueue;
use Illuminate\Queue\SerializesModels;
use App\Repositories\OrderRepository;
use App\Services\OrderMailer;

final class SendOrderConfirmation implements ShouldQueue
{
    use Dispatchable, InteractsWithQueue, Queueable, SerializesModels;

    public function __construct(private int $orderId) {}

    public function handle(OrderRepository $orders, OrderMailer $mailer): void
    {
        $order = $orders->findOrFail($this->orderId);
        $mailer->sendOrderConfirmation($order);
    }
}
```

### 测试模式 (Pest)

```php
<?php

declare(strict_types=1);

use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use function Pest\Laravel\actingAs;
use function Pest\Laravel\assertDatabaseHas;
use function Pest\Laravel\postJson;

uses(RefreshDatabase::class);

test('user can place order', function () {
    $user = User::factory()->create();

    actingAs($user);

    $response = postJson('/api/orders', [
        'items' => [['sku' => 'sku-1', 'quantity' => 2]],
    ]);

    $response->assertCreated();
    assertDatabaseHas('orders', ['user_id' => $user->id]);
});
```

### 测试模式 (PHPUnit)

```php
<?php

declare(strict_types=1);

use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

final class OrdersControllerTest extends TestCase
{
    use RefreshDatabase;

    public function test_user_can_place_order(): void
    {
        $user = User::factory()->create();

        $response = $this->actingAs($user)->postJson('/api/orders', [
            'items' => [['sku' => 'sku-1', 'quantity' => 2]],
        ]);

        $response->assertCreated();
        $this->assertDatabaseHas('orders', ['user_id' => $user->id]);
    }
}
```
