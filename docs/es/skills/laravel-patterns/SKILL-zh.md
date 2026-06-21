---
name: laravel-patterns
description: Laravel 架构模式、路由/控制器、Eloquent ORM、服务层、队列、事件、缓存和 API Resources，适用于生产级应用。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# Laravel 开发模式 (Laravel Development Patterns)

面向可扩展、可维护应用的生产级 Laravel 架构模式。

## 何时使用 (When to Use)

- 使用 Laravel 构建 Web 应用或 API
- 组织控制器、服务和领域逻辑
- 处理 Eloquent 模型与关联
- 使用 Resources 和分页设计 API
- 添加队列、事件、缓存和后台任务

## 工作原理 (How It Works)

- 以清晰的边界组织应用（控制器 -> 服务/actions -> 模型）
- 使用显式绑定和作用域绑定保持路由可预测；应用授权机制控制访问
- 优先使用类型化模型、类型转换和查询作用域以保持领域逻辑一致
- 将 IO 密集型工作放在队列中，并缓存高开销的读取操作
- 将配置集中到 `config/*`，并保持环境配置明确

## 示例 (Examples)

### 项目结构 (Project Structure)

使用传统的 Laravel 布局，具有清晰的层边界（HTTP、服务/actions、模型）。

### 推荐布局 (Recommended Layout)

```
app/
├── Actions/            # 单一职责的用例
├── Console/
├── Events/
├── Exceptions/
├── Http/
│   ├── Controllers/
│   ├── Middleware/
│   ├── Requests/       # 使用 Form Request 进行验证
│   └── Resources/      # API resources
├── Jobs/
├── Models/
├── Policies/
├── Providers/
├── Services/           # 协调领域服务
└── Support/
config/
database/
├── factories/
├── migrations/
└── seeders/
resources/
├── views/
└── lang/
routes/
├── api.php
├── web.php
└── console.php
```

### 控制器 -> 服务 -> Actions

保持控制器精简。将编排逻辑放入服务，单一职责逻辑放入 actions。

```php
final class CreateOrderAction
{
    public function __construct(private OrderRepository $orders) {}

    public function handle(CreateOrderData $data): Order
    {
        return $this->orders->create($data);
    }
}

final class OrdersController extends Controller
{
    public function __construct(private CreateOrderAction $createOrder) {}

    public function store(StoreOrderRequest $request): JsonResponse
    {
        $order = $this->createOrder->handle($request->toDto());

        return response()->json([
            'success' => true,
            'data' => OrderResource::make($order),
            'error' => null,
            'meta' => null,
        ], 201);
    }
}
```

### 路由与控制器 (Routing and Controllers)

优先使用路由模型绑定 (route-model binding) 和资源控制器以提高清晰度。

```php
use Illuminate\Support\Facades\Route;

Route::middleware('auth:sanctum')->group(function () {
    Route::apiResource('projects', ProjectController::class);
});
```

### 带作用域的路由模型绑定 (Route Model Binding with Scope)

使用作用域绑定防止跨租户访问。

```php
Route::scopeBindings()->group(function () {
    Route::get('/accounts/{account}/projects/{project}', [ProjectController::class, 'show']);
});
```

### 嵌套路由与绑定名称 (Nested Routes and Binding Names)

- 保持前缀和路由一致，避免双重嵌套（例如 `conversation` vs `conversations`）
- 使用与模型匹配的单一参数名称（例如 `{conversation}` 对应 `Conversation`）
- 嵌套时优先使用作用域绑定以应用父子关系

```php
use App\Http\Controllers\Api\ConversationController;
use App\Http\Controllers\Api\MessageController;
use Illuminate\Support\Facades\Route;

Route::middleware('auth:sanctum')->prefix('conversations')->group(function () {
    Route::post('/', [ConversationController::class, 'store'])->name('conversations.store');

    Route::scopeBindings()->group(function () {
        Route::get('/{conversation}', [ConversationController::class, 'show'])
            ->name('conversations.show');

        Route::post('/{conversation}/messages', [MessageController::class, 'store'])
            ->name('conversation-messages.store');

        Route::get('/{conversation}/messages/{message}', [MessageController::class, 'show'])
            ->name('conversation-messages.show');
    });
});
```

如果你希望某个参数解析为不同的模型类，可以定义一个显式绑定。对于自定义绑定逻辑，使用 `Route::bind()` 或在模型上实现 `resolveRouteBinding()`。

```php
use App\Models\AiConversation;
use Illuminate\Support\Facades\Route;

Route::model('conversation', AiConversation::class);
```

### 服务容器绑定 (Service Container Bindings)

在 service provider 中将接口绑定到实现，以实现清晰的依赖注入。

```php
use App\Repositories\EloquentOrderRepository;
use App\Repositories\OrderRepository;
use Illuminate\Support\ServiceProvider;

final class AppServiceProvider extends ServiceProvider
{
    public function register(): void
    {
        $this->app->bind(OrderRepository::class, EloquentOrderRepository::class);
    }
}
```

### Eloquent 模型模式 (Eloquent Model Patterns)

### 模型配置 (Model Configuration)

```php
final class Project extends Model
{
    use HasFactory;

    protected $fillable = ['name', 'owner_id', 'status'];

    protected $casts = [
        'status' => ProjectStatus::class,
        'archived_at' => 'datetime',
    ];

    public function owner(): BelongsTo
    {
        return $this->belongsTo(User::class, 'owner_id');
    }

    public function scopeActive(Builder $query): Builder
    {
        return $query->whereNull('archived_at');
    }
}
```

### 自定义类型转换与值对象 (Custom Casts and Value Objects)

使用枚举或值对象实现严格类型约束。

```php
use Illuminate\Database\Eloquent\Casts\Attribute;

protected $casts = [
    'status' => ProjectStatus::class,
];
```

```php
protected function budgetCents(): Attribute
{
    return Attribute::make(
        get: fn (int $value) => Money::fromCents($value),
        set: fn (Money $money) => $money->toCents(),
    );
}
```

### 预加载避免 N+1 查询 (Eager Loading to Avoid N+1)

```php
$orders = Order::query()
    ->with(['customer', 'items.product'])
    ->latest()
    ->paginate(25);
```

### 复杂过滤的查询对象 (Query Objects for Complex Filters)

```php
final class ProjectQuery
{
    public function __construct(private Builder $query) {}

    public function ownedBy(int $userId): self
    {
        $query = clone $this->query;

        return new self($query->where('owner_id', $userId));
    }

    public function active(): self
    {
        $query = clone $this->query;

        return new self($query->whereNull('archived_at'));
    }

    public function builder(): Builder
    {
        return $this->query;
    }
}
```

### 全局作用域与软删除 (Global Scopes and Soft Deletes)

使用全局作用域实现默认过滤，使用 `SoftDeletes` 实现可恢复记录。
对于同一个过滤条件，要么使用全局作用域 (global scope)，要么使用命名作用域 (named scope)，不要两者都用，除非需要分层行为。

```php
use Illuminate\Database\Eloquent\SoftDeletes;
use Illuminate\Database\Eloquent\Builder;

final class Project extends Model
{
    use SoftDeletes;

    protected static function booted(): void
    {
        static::addGlobalScope('active', function (Builder $builder): void {
            $builder->whereNull('archived_at');
        });
    }
}
```

### 可复用过滤的查询作用域 (Query Scopes for Reusable Filters)

```php
use Illuminate\Database\Eloquent\Builder;

final class Project extends Model
{
    public function scopeOwnedBy(Builder $query, int $userId): Builder
    {
        return $query->where('owner_id', $userId);
    }
}

// 在服务、仓库等中使用
$projects = Project::ownedBy($user->id)->get();
```

### 多步骤更新的事务 (Transactions for Multi-Step Updates)

```php
use Illuminate\Support\Facades\DB;

DB::transaction(function (): void {
    $order->update(['status' => 'paid']);
    $order->items()->update(['paid_at' => now()]);
});
```

### 迁移 (Migrations)

### 命名约定 (Naming Convention)

- 文件名使用时间戳：`YYYY_MM_DD_HHMMSS_create_users_table.php`
- 迁移使用匿名类（不使用命名类）；文件名传达意图
- 表名使用 `snake_case`，默认使用复数形式

### 迁移示例 (Migration Example)

```php
use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('orders', function (Blueprint $table): void {
            $table->id();
            $table->foreignId('customer_id')->constrained()->cascadeOnDelete();
            $table->string('status', 32)->index();
            $table->unsignedInteger('total_cents');
            $table->timestamps();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('orders');
    }
};
```

### Form Request 与验证 (Form Requests and Validation)

将验证逻辑放在 Form Request 中，并将输入转换为 DTO。

```php
use App\Models\Order;

final class StoreOrderRequest extends FormRequest
{
    public function authorize(): bool
    {
        return $this->user()?->can('create', Order::class) ?? false;
    }

    public function rules(): array
    {
        return [
            'customer_id' => ['required', 'integer', 'exists:customers,id'],
            'items' => ['required', 'array', 'min:1'],
            'items.*.sku' => ['required', 'string'],
            'items.*.quantity' => ['required', 'integer', 'min:1'],
        ];
    }

    public function toDto(): CreateOrderData
    {
        return new CreateOrderData(
            customerId: (int) $this->validated('customer_id'),
            items: $this->validated('items'),
        );
    }
}
```

### API Resources

使用 resources 和分页保持 API 响应一致性。

```php
$projects = Project::query()->active()->paginate(25);

return response()->json([
    'success' => true,
    'data' => ProjectResource::collection($projects->items()),
    'error' => null,
    'meta' => [
        'page' => $projects->currentPage(),
        'per_page' => $projects->perPage(),
        'total' => $projects->total(),
    ],
]);
```

### 事件、任务与队列 (Events, Jobs and Queues)

- 发出领域事件处理副作用（邮件、分析）
- 使用队列任务处理耗时操作（报表、导出、webhooks）
- 优先使用带重试和退避策略的幂等处理器

### 缓存 (Cache)

- 缓存高读取量的端点和查询
- 在模型事件（created/updated/deleted）中使缓存失效
- 在缓存关联数据时使用标签以便于失效管理

### 配置与环境 (Configuration and Environments)

- 将密钥保存在 `.env` 中，配置放在 `config/*.php`
- 使用环境配置覆盖，并在生产环境中运行 `config:cache`
