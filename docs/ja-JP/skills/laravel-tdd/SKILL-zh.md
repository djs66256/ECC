---
name: laravel-tdd
description: Laravel 中的 TDD：PHPUnit 与 Pest、工厂（Factory）、数据库测试、模拟（Fake）、覆盖率目标
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# Laravel TDD 工作流

使用 PHPUnit 和 Pest 对 Laravel 应用程序进行测试驱动开发。80%+ 覆盖率（单元测试 + 功能测试）。

## 使用时机

- Laravel 的新功能或端点
- 错误修复或重构
- Eloquent 模型、策略（Policy）、任务（Job）、通知（Notification）的测试
- 除非项目已标准化使用 PHPUnit，否则新测试优先使用 Pest

## 工作原理

### RED-GREEN-REFACTOR 循环

1) 编写测试使其失败（Red）
2) 实现最小改动使其通过（Green）
3) 在保持测试通过的前提下进行重构（Refactor）

### 测试层次

- **单元测试（Unit）**：纯 PHP 类、值对象、服务
- **功能测试（Feature）**：HTTP 端点、认证、验证、策略
- **集成测试（Integration）**：数据库 + 队列 + 外部边界

根据范围选择测试层次：

- **单元测试**用于纯业务逻辑和服务。
- **功能测试**用于 HTTP、认证、验证、响应结构。
- **集成测试**用于同时验证数据库/队列/外部服务。

### 数据库策略

- `RefreshDatabase` 用于大多数功能/集成测试（每次测试运行执行一次迁移，然后将每个测试包装在事务中；内存数据库可能需要在每次测试后重新迁移）
- `DatabaseTransactions` 用于 schema 已迁移完毕、仅需每次测试后回滚时
- `DatabaseMigrations` 用于每次测试都需要完整的 migrate/fresh，或可以承受其开销时

对于涉及数据库的测试，默认使用 `RefreshDatabase`：对于支持事务的数据库，使用迁移步骤标记在每次测试运行时执行一次，然后将每个测试包装在事务中；对于 `:memory:` SQLite 或非事务性连接，在每个测试前执行迁移。当 schema 已迁移完毕、仅需每次测试后回滚时，使用 `DatabaseTransactions`。

### 测试框架选择

- **新测试默认使用 Pest**。
- **PHPUnit** 仅在项目已标准化使用 PHPUnit，或需要使用 PHPUnit 特有工具时使用。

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

### 工厂与状态

- 使用工厂（Factory）创建测试数据
- 为边界情况（已归档、管理员、试用）定义状态

```php
$user = User::factory()->state(['role' => 'admin'])->create();
```

### 数据库测试

- 使用 `RefreshDatabase` 保持干净状态
- 隔离测试，确保确定性
- 优先使用 `assertDatabaseHas` 而非手动查询

### 持久性测试示例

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

### 副作用的模拟（Fake）

- `Bus::fake()` 用于任务（Job）
- `Queue::fake()` 用于队列作业
- `Mail::fake()` 和 `Notification::fake()` 用于通知
- `Event::fake()` 用于领域事件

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
- 使用 `Http::assertSent()` 断言发送的请求负载

### 覆盖率目标

- 单元测试 + 功能测试达到 80%+ 覆盖率
- CI 中使用 `pcov` 或 `XDEBUG_MODE=coverage`

### 测试命令

- `php artisan test`
- `vendor/bin/phpunit`
- `vendor/bin/pest`

### 测试配置

- 使用 `phpunit.xml` 配置 `DB_CONNECTION=sqlite` 和 `DB_DATABASE=:memory:` 实现快速测试
- 保持测试环境独立，避免测试接触开发/生产数据

### 授权测试

```php
use Illuminate\Support\Facades\Gate;

$this->assertTrue(Gate::forUser($user)->allows('update', $project));
$this->assertFalse(Gate::forUser($otherUser)->allows('update', $project));
```

### Inertia 功能测试

使用 Inertia.js 时，通过 Inertia 测试助手断言组件名称和属性（Props）。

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

优先使用 `assertInertia` 而非原始 JSON 断言，使测试与 Inertia 响应保持一致。
