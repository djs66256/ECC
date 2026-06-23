---
name: laravel-patterns
description: 面向生产环境的 Laravel 架构模式，涵盖路由/控制器、Eloquent ORM、服务层、队列、事件、缓存和 API 资源。
translated_from: "community"
translated_at: "2026-06-22"
metadata:
  origin: ECC
---

# Laravel 开发模式

面向可扩展、可维护应用的生产级 Laravel 架构模式。

## 适用场景

- 构建 Laravel Web 应用或 API
- 组织控制器、服务和领域逻辑
- 使用 Eloquent（ORM）模型和关联
- 使用 API Resources（API 资源）和 pagination（分页）设计 API
- 添加队列、事件、缓存和后台任务

## 工作原理

- 围绕清晰的分层边界组织应用（控制器 -> 服务/动作 -> 模型）。
- 使用显式绑定和 scoped bindings（作用域绑定）保持路由可预测；同时强制授权进行访问控制。
- 优先使用类型化模型、casts（类型转换）和 scopes（作用域）保持领域逻辑一致。
- 将 IO 密集型工作放入队列，对开销大的查询进行缓存。
- 将配置集中在 `config/*` 中，保持环境配置明确。

## 示例

### 项目结构

使用常规 Laravel 布局，具有清晰的分层边界（HTTP、服务/动作、模型）。

### 推荐布局

```
app/
├── Actions/            # 单一用途用例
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

保持控制器精简。将编排逻辑放在服务中，将单一用途逻辑放在动作中。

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

### 路由和控制器

优先使用 route-model binding（路由模型绑定）和 resource controllers（资源控制器）以保证清晰性。

```php
use Illuminate\Support\Facades\Route;

Route::middleware('auth:sanctum')->group(function () {
    Route::apiResource('projects', ProjectController::class);
});
```

### Route Model Binding（路由模型绑定，Scoped 作用域绑定）

使用 scoped bindings（作用域绑定）防止跨租户访问。

```php
Route::scopeBindings()->group(function () {
    Route::get('/accounts/{account}/projects/{project}', [ProjectController::class, 'show']);
});
```

### 嵌套路由和绑定名称

- 保持前缀和路径一致以避免双重嵌套（例如 `conversation` 与 `conversations`）。
- 使用与绑定模型匹配的单一参数名（例如，`Conversation` 模型使用 `{conversation}`）。
- 嵌套时优先使用 scoped bindings（作用域绑定）以强制执行父子关系。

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

如果希望参数解析为不同的模型类，请定义显式绑定。对于自定义绑定逻辑，使用 `Route::bind()` 或在模型上实现 `resolveRouteBinding()`。

```php
use App\Models\AiConversation;
use Illuminate\Support\Facades\Route;

Route::model('conversation', AiConversation::class);
```

### Service Container（服务容器）绑定

在服务提供者中将接口绑定到实现，以实现清晰的依赖注入。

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

### Eloquent 模型模式

### 模型配置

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

### 自定义类型转换和值对象

使用枚举或值对象实现严格类型。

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

### Eager Loading（预加载）避免 N+1 查询

```php
$orders = Order::query()
    ->with(['customer', 'items.product'])
    ->latest()
    ->paginate(25);
```

### Query Objects（查询对象）处理复杂过滤器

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

### Global Scopes（全局作用域）和 Soft Deletes（软删除）

使用全局作用域进行默认过滤，使用 `SoftDeletes` 处理可恢复记录。
对同一过滤器使用全局作用域或命名作用域之一，而非两者同时使用，除非你有意实现分层行为。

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

### 查询作用域实现可复用过滤器

```php
use Illuminate\Database\Eloquent\Builder;

final class Project extends Model
{
    public function scopeOwnedBy(Builder $query, int $userId): Builder
    {
        return $query->where('owner_id', $userId);
    }
}

// 在服务、仓库等处使用
$projects = Project::ownedBy($user->id)->get();
```

### 事务处理多步骤更新

```php
use Illuminate\Support\Facades\DB;

DB::transaction(function (): void {
    $order->update(['status' => 'paid']);
    $order->items()->update(['paid_at' => now()]);
});
```

### 迁移

### 命名约定

- 文件名使用时间戳：`YYYY_MM_DD_HHMMSS_create_users_table.php`
- 迁移使用匿名类（无命名类）；文件名传达意图
- 表名默认使用 `snake_case` 且为复数形式

### 迁移示例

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

### Form Requests（表单请求）和验证

将验证逻辑放在 Form Requests（表单请求）中，并将输入转换为 DTOs（数据传输对象）。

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

### API Resources（API 资源）

使用 API Resources（API 资源）和 pagination（分页）保持 API 响应一致。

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

### Events（事件）、Jobs（任务）和 Queues（队列）

- 发送领域事件处理副作用（邮件、分析）
- 使用队列任务处理慢操作（报表、导出、Webhook）
- 优先使用具有重试和退避策略的幂等处理器

### 缓存

- 缓存读密集型端点和开销大的查询
- 在模型事件（创建/更新/删除）上使缓存失效
- 缓存相关数据时使用标签以便于失效

### 配置和环境

- 将密钥放在 `.env` 中，配置放在 `config/*.php` 中
- 使用按环境配置覆盖，生产环境中运行 `config:cache`
