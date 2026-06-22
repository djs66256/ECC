---
paths:
  - "**/*.spec.ts"
  - "**/*.test.ts"
translated_from: testing.md
translated_at: 2026-06-22
---
# Angular 测试 (Angular Testing)

> 本文件针对 Angular 特定内容，对 [common/testing.md](../common/testing.md) 进行扩展。

## 测试运行器 (Test Runner)

使用项目配置的测试运行器。查看 `angular.json` 和 `package.json`；Angular 项目通常使用 Vitest、Jest 或 Jasmine + Karma。

```bash
ng test               # 监听模式
ng test --no-watch    # CI 模式
```

## TestBed 设置 (TestBed Setup)

对于独立组件，直接导入该组件。对于使用外部模板的组件，调用 `compileComponents()`。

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

## Signal Inputs

通过 `fixture.componentRef.setInput()` 设置基于信号的输入：

```typescript
fixture.componentRef.setInput('user', mockUser);
fixture.detectChanges();
```

## 组件 Harnesses (Component Harnesses)

优先使用 Angular CDK 组件 harness 而非直接 DOM 查询进行 UI 交互。Harness 对标记变更具有更强的弹性。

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

## 路由测试 (Router Testing)

对于依赖于路由器的组件，使用 `RouterTestingHarness`：

```typescript
import { RouterTestingHarness } from '@angular/router/testing';

it('renders user on navigation', async () => {
  const harness = await RouterTestingHarness.create();
  const component = await harness.navigateByUrl('/users/1', UserDetailComponent);
  expect(component.userId()).toBe('1');
});
```

## 异步测试 (Async Testing)

使用 `fakeAsync` + `tick` 实现可控异步。对于与 `fixture.whenStable()` 配合的真实异步，使用 `waitForAsync`。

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

## HTTP 测试 (HTTP Testing)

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

## 服务测试 (Service Testing)

直接注入服务，无需组件 fixture：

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

## 测试内容 (What to Test)

- **Services（服务）**：所有公开方法、错误路径、HTTP 交互
- **Components（组件）**：输入/输出绑定、关键状态的渲染输出、通过 harness 进行用户交互
- **Pipes（管道）**：纯转换——普通单元测试，无需 TestBed
- **Guards（守卫）/Resolvers（解析器）**：使用 `RouterTestingHarness` 测试允许和拒绝状态的返回值

## 端到端测试 (E2E Testing)

使用项目配置的 E2E 框架（如 Cypress 或 Playwright）进行关键用户流程测试。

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

- 为交互元素添加 `data-cy` 属性以获得稳定的选择器
- 在 E2E 测试中，不要依赖 CSS 类或文本内容作为选择器

## 覆盖率 (Coverage)

服务和管道的目标覆盖率 ≥80%。组件：测试行为，而非实现细节。

## Skill 参考 (Skill Reference)

查看 `angular-developer` skill，了解全面的测试模式、harness 用法和异步最佳实践。
