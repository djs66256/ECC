---
paths:
  - "**/*.ets"
  - "**/*.ts"
  - "**/ohosTest/**"
translated_from: testing.md
translated_at: 2026-06-21
---
# HarmonyOS / ArkTS 测试

> 该文件扩展了 [common/testing.md](../common/testing.md)，增加了 HarmonyOS 特有的测试实践。

## 测试框架

HarmonyOS 使用内置的测试框架，具有 `@ohos.test` 功能:

- **单元测试**: 放置在 `src/ohosTest/ets/test/` 目录
- **UI 测试**: 使用 `@ohos.UiTest` 进行组件测试
- **插装测试**: 在设备/模拟器上运行

## 测试目录结构

```
module/
  |-- src/
  |   |-- main/ets/          # 生产代码
  |   |-- ohosTest/ets/      # 测试代码
  |       |-- test/
  |       |   |-- Ability.test.ets
  |       |   |-- List.test.ets
  |       |-- TestAbility.ets
  |       |-- TestRunner.ets
```

## 运行测试

```bash
# 运行模块的所有测试
hvigorw testHap -p product=default

# 在已连接的设备上运行测试
hdc shell aa test -b com.example.app -m entry_test -s unittest /ets/TestRunner/OpenHarmonyTestRunner
```

## 单元测试示例

```typescript
import { describe, it, expect } from '@ohos/hypium';

export default function UserViewModelTest() {
  describe('UserViewModel', () => {
    it('should_initialize_with_empty_state', 0, () => {
      const vm = new UserViewModel();
      expect(vm.userName).assertEqual('');
      expect(vm.isLoading).assertFalse();
    });

    it('should_update_user_name', 0, () => {
      const vm = new UserViewModel();
      vm.updateUserName('Alice');
      expect(vm.userName).assertEqual('Alice');
    });

    it('should_handle_empty_input', 0, () => {
      const vm = new UserViewModel();
      vm.updateUserName('');
      expect(vm.userName).assertEqual('');
      expect(vm.hasError).assertFalse();
    });
  });
}
```

## UI 测试示例

```typescript
import { describe, it, expect } from '@ohos/hypium';
import { Driver, ON } from '@ohos.UiTest';

export default function HomePageUITest() {
  describe('HomePage_UI', () => {
    it('should_display_title', 0, async () => {
      const driver = Driver.create();
      await driver.delayMs(1000);

      const title = await driver.findComponent(ON.text('Home'));
      expect(title !== null).assertTrue();
    });

    it('should_navigate_to_detail_on_click', 0, async () => {
      const driver = Driver.create();
      const button = await driver.findComponent(ON.id('detailButton'));
      await button.click();
      await driver.delayMs(500);

      const detailTitle = await driver.findComponent(ON.text('Detail'));
      expect(detailTitle !== null).assertTrue();
    });
  });
}
```

## HarmonyOS 的 TDD 工作流

遵循适用于 HarmonyOS 的标准 TDD 周期:

1. **RED**: 在 `ohosTest/ets/test/` 中编写失败的测试
2. **GREEN**: 在 `main/ets/` 中实现通过测试所需的最小代码量
3. **REFACTOR**: 保持测试通过的同时进行代码清理
4. **构建**: 运行 `hvigorw assembleHap` 确认编译成功
5. **验证**: 在设备/模拟器上运行测试

## 测试覆盖率要求

- 所有关键应用程序代码（ViewModels、服务、工具类）的最低覆盖率为 80%
- **单元测试**: 所有工具函数、ViewModel 逻辑、数据模型
- **集成测试**: API 调用、数据库操作、跨模块交互
- **E2E / UI 测试**: 关键用户流程（登录、导航、数据提交）
- **边界情况测试**: 空数据、网络错误、权限被拒绝

## 测试最佳实践

- 保持测试独立 — 测试之间不共享可变状态
- 在单元测试中模拟网络调用和系统 API
- 使用有意义的测试名称: `should_[预期行为]_when_[条件]`
- 测试 V2 状态管理的响应性: 确认 `@Trace` 属性能够触发 UI 更新
- 测试 Navigation 流程: 确认 `NavPathStack` 的推入/弹出/替换操作
- 避免测试框架内部实现 — 专注于业务逻辑和用户可见的行为
