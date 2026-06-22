---
name: laravel-patterns
description: 面向生产级应用的 Laravel 架构模式、路由/控制器、Eloquent ORM、服务层、队列、事件、缓存和 API 资源。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-22
---

# Laravel 开发设计模式 (Laravel Geliştirme Desenleri)

面向可扩展、可维护应用程序的生产级 Laravel 架构设计模式 (Laravel Architecture Patterns)。

## 何时使用 (Ne Zaman Kullanılır)

- 创建 Laravel Web 应用程序或 API
- 组织 Controller（控制器）、Service（服务）和领域逻辑 (Domain Logic)
- 使用 Eloquent 模型 (Eloquent Model) 和关联关系 (Relationship)
- 使用 Resource（资源）和分页 (Pagination) 设计 API
- 添加队列 (Queue)、事件 (Event)、缓存 (Caching) 和后台任务

## 工作原理 (Nasıl Çalışır)

- 围绕清晰的边界组织应用程序（Controller（控制器）-> Service（服务）/Action（动作）-> Model（模型））。
- 使用显式绑定 (Explicit Binding) 和作用域绑定 (Scoped Binding) 保持路由 (Routing) 可预测；同时仍然应用授权 (Authorization) 进行访问控制。
- 优先使用类型化模型 (Typed Model)、类型转换 (Cast) 和作用域 (Scope) 以保持领域逻辑 (Domain Logic) 的一致性。
- 将 IO 密集型任务放在队列 (Queue) 中，并对昂贵的读取操作进行缓存 (Cache)。
- 将配置 (Config) 集中在 `config/*` 中，并保持环境 (Environment) 清晰明确。

## 示例 (Örnekler)

### 项目结构 (Proje Yapısı)

采用传统的 Laravel 目录布局，具有清晰的层边界（HTTP、Service（服务）/Action（动作）、Model（模型））。

### 推荐布局 (Önerilen Düzen)

```
app/
├── Actions/            # 单一用途的用例
├── Console/
├── Events/
├── Exceptions/
├── Http/
│   ├── Controllers/
│   ├── Middleware/
│   ├── Requests/       # 表单请求验证
│   └── Resources/      # API 资源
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

### Controllers（控制器）-> Services（服务）-> Actions（动作）

保持 Controller（控制器）精简。将编排逻辑 (Orchestration) 放在 Service（服务）中，将单一职责逻辑放在 Action（动作）中。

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

### 路由 (Routing) 和控制器 (Controllers)

为清晰起见，优先使用路由-模型绑定 (Route-Model Binding) 和资源控制器 (Resource Controller)。

```php
use Illuminate\Support\Facades\Route;

Route::middleware('auth:sanctum')->group(function () {
    Route::apiResource('projects', ProjectController::class);
});
```

### 路由模型绑定 - 作用域绑定 (Route Model Binding - Scoped)

使用作用域绑定 (Scoped Binding) 防止跨租户访问。

```php
Route::scopeBindings()->group(function () {
    Route::get('/accounts/{account}/projects/{project}', [ProjectController::class, 'show']);
});
```

### 嵌套路由 (Nested Route) 和绑定名称 (Binding Name)

- 保持前缀 (Prefix) 和路径 (Path) 一致，避免双重嵌套（例如 `conversation` vs `conversations`）。
- 使用与绑定模型 (Bound Model) 匹配的单一参数名称（例如在 `Conversation` 中使用 `{conversation}`）。
- 嵌套时，优先使用作用域绑定 (Scoped Binding) 来强制父子关系。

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

如果希望将参数解析为不同的模型类 (Model Class)，请定义显式绑定 (Explicit Binding)。对于自定义绑定逻辑，使用 `Route::bind()` 或在模型中实现 `resolveRouteBinding()`。

```php
use App\Models\AiConversation;
use Illuminate\Support\Facades\Route;

Route::model('conversation', AiConversation::class);
```

### 服务容器绑定 (Service Container Binding)

为清晰的依赖连接，在服务提供者 (Service Provider) 中将接口 (Interface) 绑定到实现 (Implementation)。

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

### Eloquent 模型设计模式 (Eloquent Model Patterns)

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

### 自定义类型转换 (Custom Cast) 和值对象 (Value Object)

为强类型化使用枚举 (Enum) 或值对象 (Value Object)。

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

### 使用预加载 (Eager Loading) 防止 N+1 问题

```php
$orders = Order::query()
    ->with(['customer', 'items.product'])
    ->latest()
    ->paginate(25);
```

### 面向复杂过滤器的查询对象 (Query Object)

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

### 全局作用域 (Global Scope) 和软删除 (Soft Delete)

使用全局作用域 (Global Scope) 进行默认过滤，使用 `SoftDeletes` 处理可恢复记录。
除非需要分层行为，否则对同一过滤器使用全局作用域或命名作用域 (Named Scope) 之一，不要同时使用两者。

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

### 面向可复用过滤器的查询作用域 (Query Scope)

```php
use Illuminate\Database\Eloquent\Builder;

final class Project extends Model
{
    public function scopeOwnedBy(Builder $query, int $userId): Builder
    {
        return $query->where('owner_id', $userId);
    }
}

// 在 Service、Repository 等内部使用
$projects = Project::ownedBy($user->id)->get();
```

### 面向多步骤更新的事务 (Transaction)

```php
use Illuminate\Support\Facades\DB;

DB::transaction(function (): void {
    $order->update(['status' => 'paid']);
    $order->items()->update(['paid_at' => now()]);
});
```

### 数据库迁移 (Migration)

### 命名规范 (İsimlendirme Kuralı)

- 文件名使用时间戳：`YYYY_MM_DD_HHMMSS_create_users_table.php`
- Migration（迁移）使用匿名类（无命名类）；文件名传达其用途
- 表名默认使用 `snake_case` 且为复数形式

### 迁移示例 (Örnek Migration)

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

### 表单请求 (Form Request) 和验证 (Validation)

将验证逻辑保留在表单请求 (Form Request) 中，并将输入转换为 DTO。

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

### API 资源 (API Resource)

使用 Resource（资源）和分页 (Pagination) 保持 API 响应的一致性。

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

### 事件 (Event)、任务 (Job) 和队列 (Queue)

- 为副作用发布领域事件 (Domain Event)（如邮件、分析）
- 对慢速任务使用队列任务 (Queued Job)（如报告、导出、Webhook）
- 优先使用具有重试 (Retry) 和回退 (Backoff) 机制的幂等处理器 (Idempotent Handler)

### 缓存 (Caching)

- 对读取密集型的端点 (Endpoint) 和昂贵查询进行缓存
- 在模型事件 (Model Event)（created/updated/deleted）中使缓存失效
- 为便于失效，在缓存相关数据时使用标签 (Tag)

### 配置 (Configuration) 和环境 (Environment)

- 将敏感信息放在 `.env` 中，将配置放在 `config/*.php` 中
- 使用环境特定的配置覆盖，并在生产环境中使用 `config:cache`
