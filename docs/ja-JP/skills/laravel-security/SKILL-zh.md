---
name: laravel-security
description: Laravel 安全最佳实践：认证与授权、验证、CSRF、批量赋值、文件上传、密钥管理、速率限制、安全部署
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# Laravel 安全最佳实践 (Laravel Security Best Practices)

保护 Laravel 应用程序免受常见漏洞攻击的全面安全指南。

## 激活时机 (When to Activate)

- 添加认证或授权功能时
- 处理用户输入和文件上传时
- 构建新的 API 端点时
- 管理密钥和环境配置时
- 加强生产环境部署时

## 工作原理 (How It Works)

- 中间件提供基本保护（CSRF 通过 `VerifyCsrfToken`，安全头通过 `SecurityHeaders`）
- 守卫 (Guard) 和策略 (Policy) 实施访问控制（`auth:sanctum`、`$this->authorize`、策略中间件）
- 表单请求 (Form Request) 在到达服务之前验证和格式化输入（`UploadInvoiceRequest`）
- 速率限制 (Rate Limiting) 增加滥用防护（`RateLimiter::for('login')`），与认证控制并行工作
- 数据安全性来自加密类型转换、批量赋值保护和签名路由（`URL::temporarySignedRoute` + `signed` 中间件）

## 核心安全配置 (Core Security Configuration)

- 在生产环境中设置 `APP_DEBUG=false`
- 设置 `APP_KEY`，泄露时必须轮换
- 设置 `SESSION_SECURE_COOKIE=true` 和 `SESSION_SAME_SITE=lax`（对敏感应用程序使用 `strict`）
- 配置受信任代理以确保正确的 HTTPS 检测

## 会话与 Cookie 加固 (Session & Cookie Hardening)

- 设置 `SESSION_HTTP_ONLY=true` 以防止 JavaScript 访问
- 对高风险流程使用 `SESSION_SAME_SITE=strict`
- 在登录和权限变更时重新生成会话

## 认证与令牌 (Authentication & Tokens)

- 使用 Laravel Sanctum 或 Passport 进行 API 认证
- 对于敏感数据，优先使用短有效期令牌和刷新流程
- 在登出和账户被入侵时使令牌失效

路由保护示例：

```php
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Route;

Route::middleware('auth:sanctum')->get('/me', function (Request $request) {
    return $request->user();
});
```

## 密码安全 (Password Security)

- 使用 `Hash::make()` 对密码进行哈希处理，不以明文存储
- 使用 Laravel 的密码代理 (Password Broker) 处理密码重置流程

```php
use Illuminate\Support\Facades\Hash;
use Illuminate\Validation\Rules\Password;

$validated = $request->validate([
    'password' => ['required', 'string', Password::min(12)->letters()->mixedCase()->numbers()->symbols()],
]);

$user->update(['password' => Hash::make($validated['password'])]);
```

## 授权：策略与门卫 (Authorization: Policies & Gates)

- 使用策略 (Policy) 进行模型级别的授权
- 在控制器和服务中实施授权

```php
$this->authorize('update', $project);
```

使用策略中间件进行路由级别的实施：

```php
use Illuminate\Support\Facades\Route;

Route::put('/projects/{project}', [ProjectController::class, 'update'])
    ->middleware(['auth:sanctum', 'can:update,project']);
```

## 验证与数据清理 (Validation & Data Sanitization)

- 始终在表单请求 (Form Request) 中验证用户输入
- 使用严格的验证规则和类型检查
- 不信任请求负载中的派生字段

## 批量赋值保护 (Mass Assignment Protection)

- 使用 `$fillable` 或 `$guarded`，避免使用 `Model::unguard()`
- 优先使用 DTO 或显式属性映射

## SQL 注入防护 (SQL Injection Prevention)

- 使用 Eloquent 或查询构建器的参数绑定
- 除非绝对必要，否则避免使用原生 SQL

```php
DB::select('select * from users where email = ?', [$email]);
```

## XSS 防护 (XSS Prevention)

- Blade 默认对输出进行转义（`{{ }}`）
- `{!! !!}` 仅用于可信且已清理的 HTML
- 使用专用库对富文本进行清理

## CSRF 保护 (CSRF Protection)

- 保持 `VerifyCsrfToken` 中间件启用
- 在表单中包含 `@csrf`，在 SPA 请求中发送 XSRF 令牌

对于 SPA 认证（Sanctum），确保有状态 (stateful) 请求已配置：

```php
// config/sanctum.php
'stateful' => explode(',', env('SANCTUM_STATEFUL_DOMAINS', 'localhost')),
```

## 文件上传安全 (File Upload Safety)

- 验证文件大小、MIME 类型和扩展名
- 尽可能将上传文件存储在公共路径之外
- 根据需要扫描文件的恶意软件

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
    config('filesystems.private_disk', 'local') // set this to a non-public disk
);
```

## 速率限制 (Rate Limiting)

- 对认证和写入端点应用 `throttle` 中间件
- 对登录、密码重置、OTP 使用更严格的限制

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

## 密钥与凭证 (Secrets & Credentials)

- 不要将密钥提交到源代码控制
- 使用环境变量和密钥管理器
- 泄露后轮换密钥，使会话失效

## 加密属性 (Encrypted Attributes)

对存储中的敏感列使用加密类型转换。

```php
protected $casts = [
    'api_token' => 'encrypted',
];
```

## 安全头 (Security Headers)

- 根据需要添加 CSP、HSTS、框架保护
- 使用受信任代理配置实施 HTTPS 重定向

用于设置安全头的中间件示例：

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
            'Strict-Transport-Security' => 'max-age=31536000', // add includeSubDomains/preload only when all subdomains are HTTPS
            'X-Frame-Options' => 'DENY',
            'X-Content-Type-Options' => 'nosniff',
            'Referrer-Policy' => 'no-referrer',
        ]);

        return $response;
    }
}
```

## CORS 与 API 暴露 (CORS & API Exposure)

- 在 `config/cors.php` 中限制来源
- 避免在已认证路由中使用通配符来源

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

## 日志与个人信息 (Logging & PII)

- 不要记录密码、令牌和完整卡号数据
- 在结构化日志中屏蔽敏感字段

```php
use Illuminate\Support\Facades\Log;

Log::info('User updated profile', [
    'user_id' => $user->id,
    'email' => '[REDACTED]',
    'token' => '[REDACTED]',
]);
```

## 依赖安全 (Dependency Security)

- 定期运行 `composer audit`
- 谨慎固定依赖版本，在出现 CVE 时迅速更新

## 签名 URL (Signed URLs)

使用签名路由生成临时的防篡改链接。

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
