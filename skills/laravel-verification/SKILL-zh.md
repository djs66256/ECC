---
name: laravel-verification
description: "Laravel 项目的验证循环：环境检查、代码检查、静态分析、带覆盖率的测试、安全扫描和部署就绪检查。"
translated_from: "community"
translated_at: "2026-06-22"
metadata:
  origin: ECC
---

# Laravel Verification Loop（Laravel 验证循环）

在 PR 提交前、重大变更后以及预部署时运行。

## When to Use（何时使用）

- 在为 Laravel（PHP Web 框架）项目提交拉取请求之前
- 在重大重构或依赖升级之后
- 为预发布或生产环境进行预部署验证
- 运行完整的代码检查 -> 测试 -> 安全 -> 部署就绪流水线

## How It Works（工作原理）

- 按顺序依次执行各个阶段，从环境检查到部署就绪，每一层都建立在前一层的基础上。
- 环境检查和 Composer（PHP 依赖管理工具）检查是前置条件；如果失败则立即停止。
- 在运行完整测试和覆盖率检查之前，代码检查/静态分析应先通过。
- 安全检查和迁移审查在测试之后进行，以便在数据或发布步骤之前先验证行为。
- 构建/部署就绪以及队列/调度器检查是最终关卡；任何失败都会阻止发布。

## Phase 1: Environment Checks（环境检查）

```bash
php -v
composer --version
php artisan --version
```

- 验证 `.env` 文件存在且包含必需的键
- 确认生产环境的 `APP_DEBUG=false`
- 确认 `APP_ENV` 与目标部署环境（`production`、`staging`）匹配

如果在本地使用 Laravel Sail（Laravel 本地开发环境）：

```bash
./vendor/bin/sail php -v
./vendor/bin/sail artisan --version
```

## Phase 1.5: Composer and Autoload（Composer 和自动加载）

```bash
composer validate
composer dump-autoload -o
```

## Phase 2: Linting and Static Analysis（代码检查和静态分析）

```bash
vendor/bin/pint --test
vendor/bin/phpstan analyse
```

如果你的项目使用 Psalm（静态分析工具）代替 PHPStan（静态分析工具）：

```bash
vendor/bin/psalm
```

## Phase 3: Tests and Coverage（测试和覆盖率）

```bash
php artisan test
```

覆盖率（CI（持续集成））：

```bash
XDEBUG_MODE=coverage php artisan test --coverage
```

CI 示例（格式检查 -> 静态分析 -> 测试）：

```bash
vendor/bin/pint --test
vendor/bin/phpstan analyse
XDEBUG_MODE=coverage php artisan test --coverage
```

## Phase 4: Security and Dependency Checks（安全和依赖检查）

```bash
composer audit
```

## Phase 5: Database and Migrations（数据库和迁移）

```bash
php artisan migrate --pretend
php artisan migrate:status
```

- 仔细审查破坏性迁移
- 确保迁移文件名遵循 `Y_m_d_His_*` 格式（例如 `2025_03_14_154210_create_orders_table.php`），并清晰描述变更内容
- 确保可以回滚
- 验证 `down()` 方法，避免在未明确备份的情况下造成不可逆的数据丢失

## Phase 6: Build and Deployment Readiness（构建和部署就绪）

```bash
php artisan optimize:clear
php artisan config:cache
php artisan route:cache
php artisan view:cache
```

- 确保缓存预热在生产配置下成功
- 验证队列工作进程和调度器已配置
- 确认目标环境中的 `storage/` 和 `bootstrap/cache/` 目录可写

## Phase 7: Queue and Scheduler Checks（队列和调度器检查）

```bash
php artisan schedule:list
php artisan queue:failed
```

如果使用 Horizon（Laravel 队列监控工具）：

```bash
php artisan horizon:status
```

如果 `queue:monitor` 可用，使用它检查积压任务而不处理作业：

```bash
php artisan queue:monitor default --max=100
```

主动验证（仅限预发布环境）：向专用队列分派一个无操作作业，并运行单个工作进程处理它（确保配置了非 `sync` 队列连接）。

```bash
php artisan tinker --execute="dispatch((new App\\Jobs\\QueueHealthcheck())->onQueue('healthcheck'))"
php artisan queue:work --once --queue=healthcheck
```

验证作业产生了预期的副作用（日志条目、健康检查表记录或指标）。

仅在非生产环境中运行此操作，以确保处理测试作业是安全的。

## Examples（示例）

最小化流程：

```bash
php -v
composer --version
php artisan --version
composer validate
vendor/bin/pint --test
vendor/bin/phpstan analyse
php artisan test
composer audit
php artisan migrate --pretend
php artisan config:cache
php artisan queue:failed
```

CI 风格流水线：

```bash
composer validate
composer dump-autoload -o
vendor/bin/pint --test
vendor/bin/phpstan analyse
XDEBUG_MODE=coverage php artisan test --coverage
composer audit
php artisan migrate --pretend
php artisan optimize:clear
php artisan config:cache
php artisan route:cache
php artisan view:cache
php artisan schedule:list
```
