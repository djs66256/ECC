---
name: laravel-verification
description: Laravel 项目的验证循环：环境检查、代码检查（linting）、静态分析（static analysis）、带覆盖率的测试、安全扫描（security scans）和部署就绪检查（deployment readiness）
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-22
---

# Laravel 验证循环 (Laravel Verification Loop)

在 PR (Pull Request) 之前、重大更改之后以及部署 (deployment) 之前运行。

## 何时使用 (When to Use)

- 为 Laravel 项目打开拉取请求 (pull request) 之前
- 大型重构 (refactoring) 或依赖升级之后
- 在预发布环境 (staging) 或生产环境 (production) 的部署 (deployment) 前进行验证
- 运行完整的代码检查 (lint) -> 测试 (test) -> 安全 (security) -> 部署准备 (deployment readiness) 流水线 (pipeline)

## 工作原理 (How It Works)

- 按顺序从环境检查到部署准备运行各个阶段，每个阶段都建立在前一个阶段的基础上。
- 环境 (Environment) 和 Composer 检查涵盖所有内容；如果失败则立即停止。
- 在运行完整测试和覆盖率之前，代码检查 (linting) 和静态分析 (static analysis) 必须通过。
- 安全 (Security) 和迁移 (migration) 检查在测试之后进行，这样您可以在数据或部署步骤之前验证行为。
- 构建/部署准备以及队列/调度器检查是最后的关卡；任何失败都会阻止发布。

## 阶段 1：环境检查 (Environment Checks)

```bash
php -v
composer --version
php artisan --version
```

- 验证 `.env` 文件存在且包含必需的密钥
- 对于生产环境，确认 `APP_DEBUG=false`
- 确认 `APP_ENV` 与目标部署环境匹配（`production`、`staging`）

如果您在本地使用 Laravel Sail：

```bash
./vendor/bin/sail php -v
./vendor/bin/sail artisan --version
```

## 阶段 1.5：Composer 和自动加载 (Composer and Autoload)

```bash
composer validate
composer dump-autoload -o
```

## 阶段 2：代码检查和静态分析 (Linting and Static Analysis)

```bash
vendor/bin/pint --test
vendor/bin/phpstan analyse
```

如果您的项目使用 Psalm 而非 PHPStan：

```bash
vendor/bin/psalm
```

## 阶段 3：测试和覆盖率 (Tests and Coverage)

```bash
php artisan test
```

覆盖率（CI）：

```bash
XDEBUG_MODE=coverage php artisan test --coverage
```

CI 示例（格式化 -> 静态分析 -> 测试）：

```bash
vendor/bin/pint --test
vendor/bin/phpstan analyse
XDEBUG_MODE=coverage php artisan test --coverage
```

## 阶段 4：安全和依赖检查 (Security and Dependency Checks)

```bash
composer audit
```

## 阶段 5：数据库和迁移 (Database and Migrations)

```bash
php artisan migrate --pretend
php artisan migrate:status
```

- 仔细检查破坏性的迁移 (destructive migration)
- 确保迁移文件名遵循 `Y_m_d_His_*` 格式（例如 `2025_03_14_154210_create_orders_table.php`）并能清晰地说明变更内容
- 确保回滚 (rollback) 是可行的
- 验证 `down()` 方法，避免在没有明确备份的情况下造成不可逆的数据丢失

## 阶段 6：构建和部署准备 (Build and Deployment Readiness)

```bash
php artisan optimize:clear
php artisan config:cache
php artisan route:cache
php artisan view:cache
```

- 确保缓存预热 (cache warmup) 在生产环境配置中成功
- 验证队列工作者 (queue worker) 和调度器 (scheduler) 已正确配置
- 确认目标环境中 `storage/` 和 `bootstrap/cache/` 目录是可写的

## 阶段 7：队列和调度器检查 (Queue and Scheduler Checks)

```bash
php artisan schedule:list
php artisan queue:failed
```

如果使用 Horizon：

```bash
php artisan horizon:status
```

如果 `queue:monitor` 可用，可使用它来检查未处理的堆积任务：

```bash
php artisan queue:monitor default --max=100
```

主动验证（仅限预发布环境 staging）：向专用队列分发一个无操作任务 (no-op job)，并运行单个工作者 (worker) 来处理（确保已配置非 `sync` 队列连接）。

```bash
php artisan tinker --execute="dispatch((new App\\Jobs\\QueueHealthcheck())->onQueue('healthcheck'))"
php artisan queue:work --once --queue=healthcheck
```

验证任务是否产生了预期的副作用（日志条目、健康检查表行或指标）。

仅在非生产环境中运行此操作，因为在这些环境中处理测试任务是安全的。

## 示例 (Examples)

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

CI 风格流水线 (Pipeline)：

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
