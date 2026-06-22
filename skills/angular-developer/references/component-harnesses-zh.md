# 使用组件测试工具进行测试 (Testing with Component Harnesses)

组件测试工具 (Component Harnesses) 是在测试中与组件交互的标准、推荐方式。它们提供了一套健壮的、以用户为中心的 API，通过将测试与组件内部 DOM 结构的变更隔离开来，使测试不易出错且更易阅读。

## 为什么要使用组件测试工具 (Why Use Harnesses)?

- **健壮性 (Robustness):** 重构组件的内部 HTML 或 CSS 类时，测试不会中断。
- **可读性 (Readability):** 测试从用户视角描述交互（例如 `button.click()`、`slider.getValue()`），而不是通过 DOM 查询（`fixture.nativeElement.querySelector(...)`）。
- **可复用性 (Reusability):** 同一个测试工具既可用于单元测试，也可用于端到端测试。

Angular Material 为其库中的每个组件都提供了一个测试工具。

## 在单元测试中使用组件测试工具 (Using a Harness in a Unit Test)

`TestbedHarnessEnvironment` 是在单元测试中使用测试工具的入口点。

### 示例：使用 `MatButtonHarness` 进行测试

```ts
import {TestbedHarnessEnvironment} from '@angular/cdk/testing/testbed';
import {MatButtonHarness} from '@angular/material/button/testing';
import {MyButtonContainerComponent} from './my-button-container.component';

describe('MyButtonContainerComponent', () => {
  let fixture: ComponentFixture<MyButtonContainerComponent>;
  let loader: HarnessLoader;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      imports: [MyButtonContainerComponent, MatButtonModule],
    }).compileComponents();

    fixture = TestBed.createComponent(MyButtonContainerComponent);
    // Create a harness loader for the component's fixture
    loader = TestbedHarnessEnvironment.loader(fixture);
  });

  it('should find a button with specific text', async () => {
    // Load the harness for a MatButton with the text "Submit"
    const submitButton = await loader.getHarness(MatButtonHarness.with({text: 'Submit'}));

    // Use the harness API to interact with the component
    expect(await submitButton.isDisabled()).toBe(false);
    await submitButton.click();

    // ... assertions
  });
});
```

### 核心概念 (Key Concepts)

1. **`HarnessLoader`**：用于查找和创建测试工具实例的对象。使用 `TestbedHarnessEnvironment.loader(fixture)` 获取组件 fixture 的加载器。

2. **`loader.getHarness(HarnessClass)`**：异步查找并返回第一个匹配组件的测试工具实例。

3. **`HarnessClass.with({ ... })`**：许多测试工具提供了一个静态的 `with` 方法，返回一个 `HarnessPredicate`。这允许你根据组件的属性（如文本、选择器或禁用状态）来筛选和查找组件。始终使用此方法来精确定位你要测试的组件。

4. **测试工具 API (Harness API):** 获取测试工具实例后，使用其方法（例如 `.click()`、`.getText()`、`.getValue()`）与组件进行交互。这些方法会自动处理异步操作的等待和变更检测。
