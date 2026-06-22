---
name: laravel-tdd
description: 面向 Laravel 的测试驱动开发，使用 PHPUnit 和 Pest，包含工厂、数据库测试、假对象和覆盖率目标。
translated_from: SKILL.md
translated_at: 2026-06-22
origin: ECC
---

# Laravel TDD 工作流

面向 Laravel 应用程序的测试驱动开发，覆盖率达到 80% 以上（单元测试 + 功能测试）。

## 何时使用

- Laravel 中的新功能或端点 (endpoint)
- 错误修复或重构 (refactoring)
- 测试 Eloquent 模型 (model)、策略 (policy)、任务 (job) 和通知 (notification)
- 如果项目尚未在 PHPUnit 中标准化，新测试优先选择 Pest

## 工作原理

### 红-绿-重构循环 (Red-Green-Refactor)

1) 编写一个失败的测试
2) 应用最小改动使其通过
3) 在保持测试通过的情况下进行重构

### 测试层 (Test Layers)

- **Unit（单元测试）**：纯 PHP 类、值对象 (value object)、服务 (service)
- **Feature（功能测试）**：HTTP 端点、认证、验证、策略
- **Integration（集成测试）**：数据库 + 队列 + 外部边界

根据覆盖范围选择测试层：

- 纯业务逻辑和服务使用**单元测试**。
- HTTP、认证、验证和响应格式使用**功能测试**。
- 验证数据库/队列/外部服务协同工作时使用**集成测试**。

### 数据库策略 (Database Strategy)

- 大多数功能/集成测试使用 `RefreshDatabase`（每次测试运行执行一次迁移，然后在支持时每个测试包装在一个事务 (transaction) 中；内存数据库可以在每个测试中重新迁移）
- 如果模式已迁移且只需要每个测试回滚 (rollback)，使用 `DatabaseTransactions`
- 如果每个测试都需要完整迁移/刷新且可以接受成本，使用 `DatabaseMigrations`

对于涉及数据库的测试，默认使用 `RefreshDatabase`：对于支持事务的数据库，它会通过静态标志 (static flag) 在每个测试运行中执行一次迁移，并将每个测试包装在一个事务中；对于 `:memory:` SQLite 或无事务连接，它会在每个测试之前迁移。如果模式已迁移且只需要每个测试回滚，使用 `DatabaseTransactions`。

### 测试框架选择 (Test Framework Selection)

- 可用时，新测试默认使用 **Pest**。
- 如果项目已在 PHPUnit 中标准化或需要 PHPUnit 特有工具，则仅使用 **PHPUnit**。

## 示例

### PHPUnit 示例

```php
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

final class ProjectControllerTest extends TestCase
{
    use RefreshDatabase;

    public function test_owner_can_create_project(): void
    {
        $user = User::factory()->create();

        $response = $this->actingAs($user)->postJson('/api/projects', [
            'name' => 'New Project',
        ]);

        $response->assertCreated();
        $this->assertDatabaseHas('projects', ['name' => 'New Project']);
    }
}
```

### 功能测试示例（HTTP 层）

```php
use App\Models\Project;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

final class ProjectIndexTest extends TestCase
{
    use RefreshDatabase;

    public function test_projects_index_returns_paginated_results(): void
    {
        $user = User::factory()->create();
        Project::factory()->count(3)->for($user)->create();

        $response = $this->actingAs($user)->getJson('/api/projects');

        $response->assertOk();
        $response->assertJsonStructure(['success', 'data', 'error', 'meta']);
    }
}
```

### Pest 示例

```php
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;

use function Pest\Laravel\actingAs;
use function Pest\Laravel\assertDatabaseHas;

uses(RefreshDatabase::class);

test('owner can create project', function () {
    $user = User::factory()->create();

    $response = actingAs($user)->postJson('/api/projects', [
        'name' => 'New Project',
    ]);

    $response->assertCreated();
    assertDatabaseHas('projects', ['name' => 'New Project']);
});
```

### 功能测试 Pest 示例（HTTP 层）

```php
use App\Models\Project;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;

use function Pest\Laravel\actingAs;

uses(RefreshDatabase::class);

test('projects index returns paginated results', function () {
    $user = User::factory()->create();
    Project::factory()->count(3)->for($user)->create();

    $response = actingAs($user)->getJson('/api/projects');

    $response->assertOk();
    $response->assertJsonStructure(['success', 'data', 'error', 'meta']);
});
```

### 工厂和状态 (Factories and States)

- 使用工厂 (factory) 生成测试数据
- 为目标状态定义状态 (state)（已归档、管理员、试用）

```php
$user = User::factory()->state(['role' => 'admin'])->create();
```

### 数据库测试 (Database Testing)

- 使用 `RefreshDatabase` 保持干净状态
- 保持测试隔离且确定性
- 优先使用 `assertDatabaseHas` 而非手动查询

### 持久化测试示例

```php
use App\Models\Project;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

final class ProjectRepositoryTest extends TestCase
{
    use RefreshDatabase;

    public function test_project_can_be_retrieved_by_slug(): void
    {
        $project = Project::factory()->create(['slug' => 'alpha']);

        $found = Project::query()->where('slug', 'alpha')->firstOrFail();

        $this->assertSame($project->id, $found->id);
    }
}
```

### 副作用假对象 (Fakes for Side Effects)

- 任务 (Job) 使用 `Bus::fake()`
- 队列任务使用 `Queue::fake()`
- 通知使用 `Mail::fake()` 和 `Notification::fake()`
- 领域事件 (Domain Event) 使用 `Event::fake()`

```php
use Illuminate\Support\Facades\Queue;

Queue::fake();

dispatch(new SendOrderConfirmation($order->id));

Queue::assertPushed(SendOrderConfirmation::class);
```

```php
use Illuminate\Support\Facades\Notification;

Notification::fake();

$user->notify(new InvoiceReady($invoice));

Notification::assertSentTo($user, InvoiceReady::class);
```

### 认证测试 (Auth Test) (Sanctum)

```php
use Laravel\Sanctum\Sanctum;

Sanctum::actingAs($user);

$response = $this->getJson('/api/projects');
$response->assertOk();
```

### HTTP 和外部服务 (HTTP and External Services)

- 使用 `Http::fake()` 隔离外部 API
- 使用 `Http::assertSent()` 验证出站负载 (payload)

### 覆盖率目标 (Coverage Targets)

- 单元 + 功能测试强制要求 80% 以上覆盖率
- 在 CI 中使用 `pcov` 或 `XDEBUG_MODE=coverage`

### 测试命令 (Test Commands)

- `php artisan test`
- `vendor/bin/phpunit`
- `vendor/bin/pest`

### 测试配置 (Test Configuration)

- 在 `phpunit.xml` 中设置 `DB_CONNECTION=sqlite` 和 `DB_DATABASE=:memory:` 以获得快速测试
- 为测试维护独立的环境变量配置，避免影响开发/生产数据

### 授权测试 (Authorization Tests)

```php
use Illuminate\Support\Facades\Gate;

$this->assertTrue(Gate::forUser($user)->allows('update', $project));
$this->assertFalse(Gate::forUser($otherUser)->allows('update', $project));
```

### Inertia 功能测试 (Inertia Feature Tests)

使用 Inertia.js 时，使用 Inertia 测试助手验证组件名称和属性 (prop)。

```php
use App\Models\User;
use Inertia\Testing\AssertableInertia;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

final class DashboardInertiaTest extends TestCase
{
    use RefreshDatabase;

    public function test_dashboard_inertia_props(): void
    {
        $user = User::factory()->create();

        $response = $this->actingAs($user)->get('/dashboard');

        $response->assertOk();
        $response->assertInertia(fn (AssertableInertia $page) => $page
            ->component('Dashboard')
            ->where('user.id', $user->id)
            ->has('projects')
        );
    }
}
```

为保持测试与 Inertia 响应兼容，优先使用 `assertInertia` 而非原始 JSON 断言 (assertion)。
