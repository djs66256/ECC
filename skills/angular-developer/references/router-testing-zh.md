# 使用 RouterTestingHarness 进行测试

在测试涉及路由的组件时，关键是**不要模拟 Router 或相关服务**。相反，应使用 `RouterTestingHarness`，它提供了一种健壮且可靠的方式，在与真实应用高度相似的环境中测试路由逻辑。

使用 harness 可确保你测试的是实际的路由配置、守卫（guards）和解析器（resolvers），从而产生更有意义的测试。

## 设置路由测试

`RouterTestingHarness` 是测试路由场景的主要工具。你还需要在 `TestBed` 配置中使用 `provideRouter` 函数提供测试路由。

### 示例设置

```ts
import {TestBed} from '@angular/core/testing';
import {provideRouter} from '@angular/router';
import {RouterTestingHarness} from '@angular/router/testing';
import {Dashboard} from './dashboard.component';
import {HeroDetail} from './hero-detail.component';

describe('Dashboard Component Routing', () => {
  let harness: RouterTestingHarness;

  beforeEach(async () => {
    // 1. 配置 TestBed 并设置测试路由
    await TestBed.configureTestingModule({
      providers: [
        // 使用 provideRouter 传入测试专属的路由配置
        provideRouter([
          {path: '', component: Dashboard},
          {path: 'heroes/:id', component: HeroDetail},
        ]),
      ],
    }).compileComponents();

    // 2. 创建 RouterTestingHarness
    harness = await RouterTestingHarness.create();
  });
});
```

### 关键概念

1. **`provideRouter([...])`**：提供测试专属的路由配置。这应包含被测组件正常运行所需的路径。
2. **`RouterTestingHarness.create()`**：异步创建并初始化 harness，并执行根路径（`/`）的初始导航。

## 编写路由测试

创建 harness 后，你可以使用它来驱动导航，并对路由状态和已激活组件做出断言。

### 示例：测试导航

```ts
it('should navigate to a hero detail when a hero is selected', async () => {
  // 1. 导航到初始组件并获取其实例
  const dashboard = await harness.navigateByUrl('/', Dashboard);

  // 假设 dashboard 有一个选择英雄的方法
  const heroToSelect = {id: 42, name: 'Test Hero'};
  dashboard.selectHero(heroToSelect);

  // 在触发导航的操作后等待稳定
  await harness.fixture.whenStable();

  // 2. 对 URL 做出断言
  expect(harness.router.url).toEqual('/heroes/42');

  // 3. 获取导航后的已激活组件
  const heroDetail = await harness.getHarness(HeroDetail);

  // 4. 对新组件的状态做出断言
  expect(await heroDetail.componentInstance.hero.name).toBe('Test Hero');
});

it('should get the activated component directly', async () => {
  // 一步完成导航并获取组件实例
  const dashboardInstance = await harness.navigateByUrl('/', Dashboard);

  expect(dashboardInstance).toBeInstanceOf(Dashboard);
});
```

### 最佳实践

- **使用 Harness 进行导航**：始终使用 `harness.navigateByUrl()` 模拟导航。该方法返回一个 Promise，其解析值为已激活组件的实例。
- **访问路由状态**：使用 `harness.router` 访问实时路由实例并对其状态做出断言（例如 `harness.router.url`）。
- **获取已激活组件**：使用 `harness.getHarness(ComponentType)` 获取当前已激活路由组件的组件 harness 实例，或使用 `harness.routeDebugElement` 获取 `DebugElement`。
- **等待稳定**：在执行触发导航的操作后，始终使用 `await harness.fixture.whenStable()` 确保路由完成后再做出断言。
