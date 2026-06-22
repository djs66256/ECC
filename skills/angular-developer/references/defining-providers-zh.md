# 定义依赖提供者 (Defining Dependency Providers)

Angular 提供自动和手动两种方式，为它的依赖注入 (Dependency Injection, DI) 系统提供依赖。

## 自动提供 (Automatic Provision)

最常用的方式是在 `@Injectable()` 上使用 `providedIn: 'root'`。

### InjectionToken

对于非类依赖（配置对象、函数、基本类型），使用 `InjectionToken`。`InjectionToken` 也可以自动提供。

```ts
import {InjectionToken} from '@angular/core';

export interface AppConfig {
  apiUrl: string;
}

export const APP_CONFIG = new InjectionToken<AppConfig>('app.config', {
  providedIn: 'root',
  factory: () => ({apiUrl: 'https://api.example.com'}),
});
```

## 手动提供 (Manual Provision)

当服务没有 `providedIn`、需要为特定组件创建新实例、或需要配置运行时值时，使用 `providers` 数组。

```ts
@Component({
  providers: [
    // Shorthand for { provide: LocalService, useClass: LocalService }
    LocalService,

    // useClass: 替换实现
    {provide: Logger, useClass: BetterLogger},

    // useValue: 提供静态值
    {provide: API_URL_TOKEN, useValue: 'https://api.example.com'},

    // useFactory: 动态生成值
    {
      provide: ApiClient,
      useFactory: (http = inject(HttpClient)) => new ApiClient(http),
    },

    // useExisting: 创建别名
    {provide: OldLogger, useExisting: NewLogger},

    // multi: 为同一个 token 提供多个值，以数组形式返回
    {provide: INTERCEPTOR_TOKEN, useClass: AuthInterceptor, multi: true},
  ],
})
export class Example {}
```

## 提供者的作用域 (Scopes of Providers)

- **应用启动期 (Application Bootstrap)**：全局单例。用于 HTTP 客户端、日志记录或全局配置。
- **组件/指令 (Component/Directive)**：隔离实例。用于组件特定状态或表单。服务在组件销毁时一并销毁。
- **路由 (Route)**：按需加载的特性特定服务，仅在特定路由下加载。

## 库模式：`provide*` 函数 (Library Pattern: `provide*` functions)

库作者应导出返回提供者数组的函数，以封装配置：

```ts
export function provideAnalytics(config: AnalyticsConfig): Provider[] {
  return [{provide: ANALYTICS_CONFIG, useValue: config}, AnalyticsService];
}
```
