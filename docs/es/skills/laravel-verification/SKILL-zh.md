---
name: laravel-verification
description: "Laravel 项目验证循环：环境检查、代码检查、静态分析、带覆盖率的测试、安全扫描和部署准备。"
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# Laravel 验证循环 (Bucle de Verificación Laravel)

在 PR 之前、重大变更之后以及部署之前执行。

## 何时使用 (Cuando Usar)

- 在打开 Laravel 项目的拉取请求之前
- 在重大重构或依赖项更新之后
- 预部署验证（针对预演或生产环境）
- 运行完整的代码检查 -> 测试 -> 安全 -> 部署准备流水线

## 工作原理 (Cómo Funciona)

- 从环境检查到部署准备依次执行各个阶段，使每一层都建立在前一层之上。
- 环境和 Composer 检查是所有后续操作的前提条件；如果失败则立即停止。
- 代码检查/静态分析必须在运行完整测试和覆盖率之前保持干净。
- 安全审查和迁移在测试之后进行，以便在数据或发布步骤之前验证行为。
- 构建/部署准备以及队列/调度器检查是最后的过滤器；任何失败都会阻止发布。

## 阶段 1：环境检查 (Fase 1: Verificaciones de Entorno)

```bash
php -v
composer --version
php artisan --version
```

- 检查 `.env` 是否存在且包含所需的密钥
- 确认生产环境 `APP_DEBUG=false`
- 确认 `APP_ENV` 与目标部署环境匹配（`production`， `staging`）

如果在本地使用 Laravel Sail：

```bash
./vendor/bin/sail php -v
./vendor/bin/sail artisan --version
```

## 阶段 1.5：Composer 和自动加载 (Fase 1.5: Composer y Autoload)

```bash
composer validate
composer dump-autoload -o
```

## 阶段 2：代码检查和静态分析 (Fase 2: Linting y Análisis Estático)

```bash
vendor/bin/pint --test
vendor/bin/phpstan analyse
```

如果项目使用 Psalm 而非 PHPStan：

```bash
vendor/bin/psalm
```

## 阶段 3：测试和覆盖率 (Fase 3: Pruebas y Cobertura)

```bash
php artisan test
```

覆盖率（CI）：

```bash
XDEBUG_MODE=coverage php artisan test --coverage
```

CI 流水线示例（格式化 -> 静态分析 -> 测试）：

```bash
vendor/bin/pint --test
vendor/bin/phpstan analyse
XDEBUG_MODE=coverage php artisan test --coverage
```

## 阶段 4：安全和依赖项检查 (Fase 4: Seguridad y Verificación de Dependencias)

```bash
composer audit
```

## 阶段 5：数据库和迁移 (Fase 5: Base de Datos y Migraciones)

```bash
php artisan migrate --pretend
php artisan migrate:status
```

- 仔细审查破坏性迁移
- 确保迁移文件名遵循 `Y_m_d_His_*` 格式（例如 `2025_03_14_154210_create_orders_table.php`）并清晰描述变更内容
- 确保能够回滚
- 检查 `down()` 方法，避免在没有明确备份的情况下造成不可逆的数据丢失

## 阶段 6：构建和部署准备 (Fase 6: Preparación de Build y Despliegue)

```bash
php artisan optimize:clear
php artisan config:cache
php artisan route:cache
php artisan view:cache
```

- 确保缓存预热在生产配置下成功
- 检查队列工作者和调度器已配置
- 确认目标环境中 `storage/` 和 `bootstrap/cache/` 可写

## 阶段 7：队列和调度器检查 (Fase 7: Verificaciones de Cola y Scheduler)

```bash
php artisan schedule:list
php artisan queue:failed
```

如果使用 Horizon：

```bash
php artisan horizon:status
```

如果 `queue:monitor` 可用，使用它来检查积压的未处理任务：

```bash
php artisan queue:monitor default --max=100
```

主动验证（仅限预演环境）：将一个 no-op 任务分派到专用队列，并运行单个工作者处理它（确保配置了非 `sync` 的队列连接）。

```bash
php artisan tinker --execute="dispatch((new App\\Jobs\\QueueHealthcheck())->onQueue('healthcheck'))"
php artisan queue:work --once --queue=healthcheck
```

验证任务产生了预期的副作用（日志条目、健康检查表中的记录或指标）。

仅在生产以外的环境中执行此操作，在这些环境中处理测试任务是安全的。

## 示例 (Ejemplos)

最小流程：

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
