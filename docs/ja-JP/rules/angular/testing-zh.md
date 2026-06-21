---
paths:
  - "**/*.spec.ts"
  - "**/*.test.ts"
translated_from: testing.md
translated_at: 2026-06-21
---

# Angular 测试

> 此文件使用 Angular 特有的内容对 [common/testing.md](../common/testing.md) 进行扩展。

## 测试运行器

请使用项目中配置的测试运行器。请确认 `angular.json` 和 `package.json`。Angular 项目通常使用 Vitest、Jest 或 Jasmine + Karma。

```bash
ng test               # 监视模式
ng test --no-watch    # CI 模式
```

## TestBed 设置

对于独立组件，直接导入组件。对于含有外部模板的组件，请调用 `compileComponents()`。

```typescript
describe('UserCardComponent', () => {
  let fixture: ComponentFixture<UserCardComponent>;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      imports: [UserCardComponent],
    }).compileComponents();

    fixture = TestBed.createComponent(UserCardComponent);
  });
});
```

## 信号输入 (Signal Input)

基于信号的输入通过 `fixture.componentRef.setInput()` 进行设置：

```typescript
fixture.componentRef.setInput('user', mockUser);
fixture.detectChanges();
```

## 组件测试工具 (Component Harness)

在 UI 交互中，应优先使用 Angular CDK 组件测试工具 (Component Harness) 而非直接的 DOM 查询。测试工具对标记更改具有更强的抵抗能力。

```typescript
import { HarnessLoader } from '@angular/cdk/testing';
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { MatButtonHarness } from '@angular/material/button/testing';

let loader: HarnessLoader;

beforeEach(() => {
  loader = TestbedHarnessEnvironment.loader(fixture);
});

it('triggers save on button click', async () => {
  const button = await loader.getHarness(MatButtonHarness.with({ text: 'Save' }));
  await button.click();
  expect(saveSpy).toHaveBeenCalled();
});
```

## 路由器测试 (Router Test)

对于依赖路由器的组件，请使用 `RouterTestingHarness`：

```typescript
import { RouterTestingHarness } from '@angular/router/testing';

it('renders user on navigation', async () => {
  const harness = await RouterTestingHarness.create();
  const component = await harness.navigateByUrl('/users/1', UserDetailComponent);
  expect(component.userId()).toBe('1');
});
```

## 异步测试

对于受控的异步操作，请使用 `fakeAsync` + `tick`。对于实际的异步操作，请使用 `waitForAsync` 和 `fixture.whenStable()`。

```typescript
it('loads user after delay', fakeAsync(() => {
  const service = TestBed.inject(UserService);
  vi.spyOn(service, 'getUser').mockReturnValue(of(mockUser));

  fixture.detectChanges();
  tick();
  fixture.detectChanges();

  expect(fixture.nativeElement.querySelector('.name').textContent).toBe(mockUser.name);
}));
```

## HTTP 测试

```typescript
import { provideHttpClientTesting } from '@angular/common/http/testing';
import { HttpTestingController } from '@angular/common/http/testing';

beforeEach(() => {
  TestBed.configureTestingModule({
    providers: [provideHttpClient(), provideHttpClientTesting()],
  });
  httpMock = TestBed.inject(HttpTestingController);
});

afterEach(() => httpMock.verify());
```

## 服务测试

无需组件 fixture，直接注入服务：

```typescript
describe('UserService', () => {
  let service: UserService;

  beforeEach(() => {
    TestBed.configureTestingModule({
      providers: [provideHttpClient(), provideHttpClientTesting()],
    });
    service = TestBed.inject(UserService);
  });
});
```

## 测试对象

- **服务 (Service)**：所有公共方法、错误路径、HTTP 交互
- **组件 (Component)**：输入/输出绑定、主要状态的渲染结果、使用 Harness 进行的用户交互
- **管道 (Pipe)**：纯转换 — 无需 TestBed 的纯单元测试
- **守卫/解析器 (Guard/Resolver)**：使用 `RouterTestingHarness` 测试授权和拒绝状态的返回值

## E2E 测试

对于重要的用户流程，请使用项目中配置的 E2E 框架（如 Cypress 或 Playwright）。

```typescript
describe('Login flow', () => {
  it('redirects to dashboard on valid credentials', () => {
    cy.visit('/login');
    cy.get('[data-cy=email]').type('user@example.com');
    cy.get('[data-cy=password]').type('password123');
    cy.get('[data-cy=submit]').click();
    cy.url().should('include', '/dashboard');
  });
});
```

- 为交互式元素添加 `data-cy` 属性，以便使用稳定的选择器
- E2E 测试中不要依赖 CSS 类或文本内容作为选择器

## 覆盖率

服务和管道的覆盖率目标应达到 80% 以上。组件：测试行为而非实现细节。

## 技能参考

关于全面的测试模式、Harness 用法和异步最佳实践，请参考技能：`angular-developer`。
