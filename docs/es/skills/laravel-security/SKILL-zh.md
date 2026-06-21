---
name: laravel-security
description: Laravel 安全最佳实践：涵盖认证/授权、验证、CSRF、批量赋值、文件上传、密钥、速率限制和安全部署。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# Laravel 安全最佳实践 (Buenas Prácticas de Seguridad en Laravel)

全面的 Laravel 应用安全指南，防范常见漏洞。

## 何时使用 (Cuando Activar)

- 添加认证或授权
- 处理用户输入和文件上传
- 构建新的 API 端点
- 管理密钥和环境配置
- 强化生产环境部署

## 工作原理 (Cómo Funciona)

- 中间件提供基础保护（通过 `VerifyCsrfToken` 实现 CSRF 防护，通过 `SecurityHeaders` 实现安全头）
- Guards 和 Policies 执行访问控制（`auth:sanctum`、`$this->authorize`、policy 中间件）
- Form Requests 在数据到达服务层之前验证和格式化输入（`UploadInvoiceRequest`）
- 速率限制（`RateLimiter::for('login')`）与认证控制相结合，提供滥用保护
- 数据安全来自加密转换（encrypted casts）、批量赋值防护和签名路由（`URL::temporarySignedRoute` + `signed` 中间件）

## 核心安全配置 (Configuración Principal de Seguridad)

- 生产环境设置 `APP_DEBUG=false`
- `APP_KEY` 必须设置，泄露时应立即轮换
- 设置 `SESSION_SECURE_COOKIE=true` 和 `SESSION_SAME_SITE=lax`（敏感应用使用 `strict`）
- 配置信任代理以正确检测 HTTPS

## 会话与 Cookie 强化 (Reforzamiento de Sesión y Cookies)

- 设置 `SESSION_HTTP_ONLY=true` 以防止 JavaScript 访问
- 高风险流程使用 `SESSION_SAME_SITE=strict`
- 登录时和权限变更时重新生成会话

## 认证与令牌 (Autenticación y Tokens)

- 使用 Laravel Sanctum 或 Passport 进行 API 认证
- 对于敏感数据，优先使用短生命周期的令牌并配合刷新流程
- 登出时和账户泄露时吊销令牌

路由保护示例：

```php
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Route;

Route::middleware('auth:sanctum')->get('/me', function (Request $request) {
    return $request->user();
});
```

## 密码安全 (Seguridad de Contraseñas)

- 使用 `Hash::make()` 对密码进行哈希处理，绝不存储明文
- 使用 Laravel 的 password broker 处理密码重置流程

```php
use Illuminate\Support\Facades\Hash;
use Illuminate\Validation\Rules\Password;

$validated = $request->validate([
    'password' => ['required', 'string', Password::min(12)->letters()->mixedCase()->numbers()->symbols()],
]);

$user->update(['password' => Hash::make($validated['password'])]);
```

## 授权：Policies 与 Gates (Autorización: Policies y Gates)

- 使用 policies 进行模型级别的授权
- 在控制器和服务中应用授权

```php
$this->authorize('update', $project);
```

使用 policy 中间件进行路由级别的授权：

```php
use Illuminate\Support\Facades\Route;

Route::put('/projects/{project}', [ProjectController::class, 'update'])
    ->middleware(['auth:sanctum', 'can:update,project']);
```

## 数据验证与清理 (Validación y Sanitización de Datos)

- 始终使用 Form Requests 验证输入
- 使用严格的验证规则和类型检查
- 绝不信任请求中的派生字段

## 批量赋值防护 (Protección contra Asignación Masiva)

- 使用 `$fillable` 或 `$guarded`，避免使用 `Model::unguard()`
- 优先使用 DTO 或显式属性映射

## SQL 注入防护 (Prevención de Inyección SQL)

- 使用 Eloquent 或带参数绑定的查询构造器
- 除非绝对必要，避免使用原生 SQL

```php
DB::select('select * from users where email = ?', [$email]);
```

## XSS 防护 (Prevención de XSS)

- Blade 默认对输出进行转义（`{{ }}`）
- 仅对可信且已清理的 HTML 使用 `{!! !!}`
- 使用专门的库清理富文本内容

## CSRF 防护 (Protección CSRF)

- 保持 `VerifyCsrfToken` 中间件启用
- 在表单中包含 `@csrf`，在 SPA 请求中发送 XSRF 令牌

对于使用 Sanctum 的 SPA 认证，确保 stateful 请求已正确配置：

```php
// config/sanctum.php
'stateful' => explode(',', env('SANCTUM_STATEFUL_DOMAINS', 'localhost')),
```

## 文件上传安全 (Seguridad en Subida de Archivos)

- 验证文件大小、MIME 类型和扩展名
- 尽可能将上传文件存储在公共目录之外
- 必要时扫描文件中的恶意软件

```php
final class UploadInvoiceRequest extends FormRequest
{
    public function authorize(): bool
    {
        return (bool) $this->user()?->can('upload-invoice');
    }

    public function rules(): array
    {
        return [
            'invoice' => ['required', 'file', 'mimes:pdf', 'max:5120'],
        ];
    }
}
```

```php
$path = $request->file('invoice')->store(
    'invoices',
    config('filesystems.private_disk', 'local') // 设置为非公共磁盘
);
```

## 速率限制 (Limitación de Velocidad)

- 在认证和写入端点上应用 `throttle` 中间件
- 对登录、密码重置和 OTP 使用更严格的限制

```php
use Illuminate\Cache\RateLimiting\Limit;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\RateLimiter;

RateLimiter::for('login', function (Request $request) {
    return [
        Limit::perMinute(5)->by($request->ip()),
        Limit::perMinute(5)->by(strtolower((string) $request->input('email'))),
    ];
});
```

## 密钥与凭证 (Secretos y Credenciales)

- 绝不将密钥提交到版本控制系统
- 使用环境变量和密钥管理器
- 泄露后轮换密钥并销毁会话

## 加密属性 (Atributos Encriptados)

对敏感数据列使用加密转换（encrypted casts）。

```php
protected $casts = [
    'api_token' => 'encrypted',
];
```

## 安全头 (Cabeceras de Seguridad)

- 在适当位置添加 CSP、HSTS 和帧保护（frame protection）
- 使用信任代理配置强制 HTTPS 重定向

设置安全头的中间件示例：

```php
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;

final class SecurityHeaders
{
    public function handle(Request $request, \Closure $next): Response
    {
        $response = $next($request);

        $response->headers->add([
            'Content-Security-Policy' => "default-src 'self'",
            'Strict-Transport-Security' => 'max-age=31536000', // 仅在所有子域名都使用 HTTPS 时添加 includeSubDomains/preload
            'X-Frame-Options' => 'DENY',
            'X-Content-Type-Options' => 'nosniff',
            'Referrer-Policy' => 'no-referrer',
        ]);

        return $response;
    }
}
```

## CORS 与 API 暴露 (CORS y Exposición de API)

- 在 `config/cors.php` 中限制来源（origins）
- 避免对已认证路由使用通配符来源

```php
// config/cors.php
return [
    'paths' => ['api/*', 'sanctum/csrf-cookie'],
    'allowed_methods' => ['GET', 'POST', 'PUT', 'PATCH', 'DELETE'],
    'allowed_origins' => ['https://app.example.com'],
    'allowed_headers' => [
        'Content-Type',
        'Authorization',
        'X-Requested-With',
        'X-XSRF-TOKEN',
        'X-CSRF-TOKEN',
    ],
    'supports_credentials' => true,
];
```

## 日志记录与 PII (Logging y PII)

- 绝不记录密码、令牌或完整的信用卡数据
- 在结构化日志中屏蔽敏感字段

```php
use Illuminate\Support\Facades\Log;

Log::info('User updated profile', [
    'user_id' => $user->id,
    'email' => '[REDACTED]',
    'token' => '[REDACTED]',
]);
```

## 依赖安全 (Seguridad de Dependencias)

- 定期运行 `composer audit`
- 谨慎锁定依赖版本，发现 CVE 后及时更新

## 签名 URLs (URLs Firmadas)

使用签名路由（signed routes）创建防篡改的临时链接。

```php
use Illuminate\Support\Facades\URL;

$url = URL::temporarySignedRoute(
    'downloads.invoice',
    now()->addMinutes(15),
    ['invoice' => $invoice->id]
);
```

```php
use Illuminate\Support\Facades\Route;

Route::get('/invoices/{invoice}/download', [InvoiceController::class, 'download'])
    ->name('downloads.invoice')
    ->middleware('signed');
```
