---
name: laravel-tdd
description: 使用 PHPUnit 和 Pest 对 Laravel 进行测试驱动开发（Test-Driven Development, TDD），包括 factories、数据库测试、fakes 和覆盖率目标。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# Laravel TDD 工作流程

使用 PHPUnit 和 Pest 对 Laravel 应用进行测试驱动开发（Test-Driven Development, TDD），覆盖率达 80% 以上（单元测试 + 特性测试）。

## 何时使用

- 在 Laravel 中开发新功能或端点（endpoint）
- 修复 Bug 或重构
- 测试 Eloquent 模型、policies、jobs 和 notifications
- 优先使用 Pest 编写新测试，除非项目已统一采用 PHPUnit 标准

## 工作原理

### 红-绿-重构循环（Red-Green-Refactor）

1) 编写一个失败的测试
2) 实现最小代码使其通过
3) 在保持测试通过的前提下进行重构

### 测试分层（Test Layers）

- **Unit（单元测试）**：纯 PHP 类、值对象（Value Object）、服务（Service）
- **Feature（特性测试）**：HTTP 端点、认证、验证、policies
- **Integration（集成测试）**：数据库 + 队列 + 外部边界

根据测试范围选择层级：

- 对纯业务逻辑和服务使用 **Unit（单元测试）**。
- 对 HTTP、认证、验证和响应格式使用 **Feature（特性测试）**。
- 当需要一起验证数据库/队列/外部服务时使用 **Integration（集成测试）**。

### 数据库策略（Database Strategy）

- `RefreshDatabase`：用于大多数特性/集成测试（在测试运行开始时执行一次迁移，之后在支持事务的数据库中将每个测试包裹在事务中；内存数据库可能需要在每个测试前重新迁移）
- `DatabaseTransactions`：当模式已迁移完成且只需按测试回滚时使用
- `DatabaseMigrations`：当每个测试都需要完整迁移/fresh 且可以接受相应成本时使用

将 `RefreshDatabase` 作为接触数据库的测试的默认选择：对于支持事务的数据库，它在一次测试运行中只执行一次迁移（通过静态标志），然后每个测试包裹在事务中；对于 SQLite `:memory:` 或不支持事务的连接，在每个测试前重新迁移。当模式已迁移完成且只需按测试回滚时使用 `DatabaseTransactions`。

### 测试框架选择（Testing Framework Choice）

- 默认使用 **Pest** 编写新测试（如果可用）。
- 仅在项目已标准化使用 PHPUnit 或需要特定 PHPUnit 工具时才使用 **PHPUnit**。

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

### 特性测试示例（HTTP 层）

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

### Pest 特性测试示例（HTTP 层）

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

### Factories 与状态（States）

- 使用 factories 生成测试数据
- 定义状态（state）来处理边界情况（已归档、管理员、试用期）

```php
$user = User::factory()->state(['role' => 'admin'])->create();
```

### 数据库测试

- 使用 `RefreshDatabase` 保持状态干净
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

### Fakes 用于副作用测试

- `Bus::fake()` 用于 jobs
- `Queue::fake()` 用于队列任务
- `Mail::fake()` 和 `Notification::fake()` 用于通知
- `Event::fake()` 用于领域事件（Domain Event）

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

### 认证测试（Sanctum）

```php
use Laravel\Sanctum\Sanctum;

Sanctum::actingAs($user);

$response = $this->getJson('/api/projects');
$response->assertOk();
```

### HTTP 与外部服务

- 使用 `Http::fake()` 隔离外部 API
- 使用 `Http::assertSent()` 验证出站请求的 payload

### 覆盖率目标

- 单元测试 + 特性测试覆盖率达 80% 以上
- 在 CI 中使用 `pcov` 或 `XDEBUG_MODE=coverage`

### 测试命令

- `php artisan test`
- `vendor/bin/phpunit`
- `vendor/bin/pest`

### 测试配置

- 使用 `phpunit.xml` 设置 `DB_CONNECTION=sqlite` 和 `DB_DATABASE=:memory:` 以获得快速测试
- 保持独立的测试环境，避免接触开发/生产数据

### 授权测试

```php
use Illuminate\Support\Facades\Gate;

$this->assertTrue(Gate::forUser($user)->allows('update', $project));
$this->assertFalse(Gate::forUser($otherUser)->allows('update', $project));
```

### Inertia 特性测试

使用 Inertia.js 时，通过 Inertia 测试助手（helper）验证组件名称和 props。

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

优先使用 `assertInertia` 而非原始 JSON 断言，以保持测试与 Inertia 响应一致。
