---
name: laravel-security
description: Laravel 安全最佳实践（best practices），涵盖认证/授权（authn/authz）、验证（validation）、CSRF、批量赋值（mass assignment）、文件上传、机密信息、速率限制（rate limiting）和安全部署（secure deployment）。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-22
---

# Laravel 安全最佳实践（Güvenlik En İyi Uygulamaları）

保护 Laravel 应用程序免受常见安全漏洞影响的综合安全指南。

## 何时使用（Ne Zaman Aktif Edilir）

- 添加身份验证（authentication）或授权（authorization）
- 处理用户输入和文件上传
- 创建新的 API 端点（endpoint）
- 管理机密信息和环境设置
- 加固生产环境部署（production deployment）

## 工作原理（Nasıl Çalışır）

- 中间件（middleware）提供基本保护（CSRF 使用 `VerifyCsrfToken`，安全标头使用 `SecurityHeaders`）。
- 守卫（Guard）和策略（Policy）强制执行访问控制（`auth:sanctum`、`$this->authorize`、策略中间件）。
- 表单请求（Form Request）在到达服务层之前验证和格式化输入（`UploadInvoiceRequest`）。
- 速率限制（Rate limiting）与身份验证控制相结合，提供滥用防护（`RateLimiter::for('login')`）。
- 数据安全性来自加密转换（encrypted cast）、批量赋值保护（mass-assignment protection）和签名路由（signed route）（`URL::temporarySignedRoute` + `signed` 中间件）。

## 基本安全设置（Temel Güvenlik Ayarları）

- 生产环境中 `APP_DEBUG=false`
- `APP_KEY` 必须设置，并在泄露时轮换
- 设置 `SESSION_SECURE_COOKIE=true` 和 `SESSION_SAME_SITE=lax`（敏感应用可使用 `strict`）
- 配置可信代理（trusted proxy）以正确检测 HTTPS

## Session 和 Cookie 加固（Session ve Cookie Sertleştirme）

- 设置 `SESSION_HTTP_ONLY=true` 以防止 JavaScript 访问
- 高风险流程使用 `SESSION_SAME_SITE=strict`
- 在登录和权限变更时重新生成 session

## 身份验证和令牌（Kimlik Doğrulama ve Token'lar）

- API 身份验证使用 Laravel Sanctum 或 Passport
- 敏感数据优先使用带有刷新流程的短生命周期令牌（short-lived token）
- 在注销和账户泄露时撤销令牌

路由保护示例：

```php
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Route;

Route::middleware('auth:sanctum')->get('/me', function (Request $request) {
    return $request->user();
});
```

## 密码安全（Parola Güvenliği）

- 使用 `Hash::make()` 对密码进行哈希处理，绝不存储明文
- 重置流程使用 Laravel 的密码代理（password broker）

```php
use Illuminate\Support\Facades\Hash;
use Illuminate\Validation\Rules\Password;

$validated = $request->validate([
    'password' => ['required', 'string', Password::min(12)->letters()->mixedCase()->numbers()->symbols()],
]);

$user->update(['password' => Hash::make($validated['password'])]);
```

## 授权：策略和守卫（Policy'ler ve Gate'ler）

- 模型级别的授权使用策略（policy）
- 在控制器和服务中强制执行授权

```php
$this->authorize('update', $project);
```

使用策略中间件进行路由级别的强制控制：

```php
use Illuminate\Support\Facades\Route;

Route::put('/projects/{project}', [ProjectController::class, 'update'])
    ->middleware(['auth:sanctum', 'can:update,project']);
```

## 验证和数据清理（Validation ve Veri Temizleme）

- 始终使用表单请求（Form Request）验证输入
- 使用严格的验证规则和类型检查
- 绝不信任派生字段的请求负载（request payload）

## 批量赋值保护（Mass Assignment Koruması）

- 使用 `$fillable` 或 `$guarded`，避免使用 `Model::unguard()`
- 优先使用数据传输对象（DTO）或显式的属性映射（attribute mapping）

## SQL 注入防御（SQL Injection Önleme）

- 使用 Eloquent 或查询构建器的参数绑定（parameter binding）
- 除非绝对必要，避免使用原始 SQL

```php
DB::select('select * from users where email = ?', [$email]);
```

## XSS 防御（XSS Önleme）

- Blade 默认对输出进行转义（escape）（`{{ }}`）
- `{!! !!}` 仅用于可信、已清理的 HTML
- 富文本使用专门的库进行清理

## CSRF 保护（CSRF Koruması）

- 保持 `VerifyCsrfToken` 中间件启用
- 在表单中添加 `@csrf`，SPA 请求发送 XSRF 令牌

使用 Sanctum 进行 SPA 身份验证时，确保配置了有状态（stateful）请求：

```php
// config/sanctum.php
'stateful' => explode(',', env('SANCTUM_STATEFUL_DOMAINS', 'localhost')),
```

## 文件上传安全（Dosya Yükleme Güvenliği）

- 验证文件大小、MIME 类型和扩展名
- 尽可能将上传文件存储在公共路径之外
- 必要时对文件进行恶意软件扫描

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
    config('filesystems.private_disk', 'local') // 请将其设置为非公共磁盘
);
```

## 速率限制（Rate Limiting）

- 在身份验证和写入端点应用 `throttle` 中间件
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

## 机密信息和凭证（Gizli Bilgiler ve Kimlik Bilgileri）

- 切勿将机密信息提交到源代码管理
- 使用环境变量和机密管理器（secret manager）
- 泄露后轮换密钥并使 session 失效

## 加密属性（Şifreli Attribute'lar）

对存储的敏感列使用加密转换（encrypted cast）。

```php
protected $casts = [
    'api_token' => 'encrypted',
];
```

## 安全标头（Güvenlik Başlıkları）

- 在适当位置添加 CSP、HSTS 和框架保护
- 使用可信代理配置强制 HTTPS 重定向

设置标头的示例中间件：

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
            'Strict-Transport-Security' => 'max-age=31536000', // 所有子域名均为 HTTPS 时添加 includeSubDomains/preload
            'X-Frame-Options' => 'DENY',
            'X-Content-Type-Options' => 'nosniff',
            'Referrer-Policy' => 'no-referrer',
        ]);

        return $response;
    }
}
```

## CORS 和 API 访问（CORS ve API Erişimi）

- 在 `config/cors.php` 中限制来源（origin）
- 对需要身份验证的路由避免使用通配符来源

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

## 日志记录和 PII（Loglama ve PII）

- 绝不记录密码、令牌或完整的卡片数据
- 在结构化日志中编辑（redact）敏感字段

```php
use Illuminate\Support\Facades\Log;

Log::info('User updated profile', [
    'user_id' => $user->id,
    'email' => '[REDACTED]',
    'token' => '[REDACTED]',
]);
```

## 依赖安全（Bağımlılık Güvenliği）

- 定期运行 `composer audit`
- 谨慎锁定依赖，在出现 CVE 时及时更新

## 签名 URL（Signed URL'ler）

对临时、防篡改链接使用签名路由（signed route）。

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
