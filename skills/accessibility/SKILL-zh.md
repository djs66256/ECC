---
name: 无障碍 (accessibility)
description: 使用 WCAG 2.2 Level AA 标准设计、实现和审核包容性数字产品。使用本技能可为 Web 生成语义化 ARIA，并为 Web 和原生平台（iOS/Android）生成无障碍特征。
metadata:
  origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-22
---

# 无障碍 (WCAG 2.2)

本技能确保数字界面对所有用户（包括使用屏幕阅读器、开关控制或键盘导航的用户）而言，具备可感知性、可操作性、可理解性和健壮性（POUR）。它专注于 WCAG 2.2 成功标准的技术实现。

## 何时使用

- 为 Web、iOS 或 Android 定义 UI 组件规范。
- 审核现有代码中的无障碍障碍或合规性差距。
- 实施新的 WCAG 2.2 标准，如目标尺寸（最小）和焦点外观。
- 将高层级设计需求映射到技术属性（ARIA 角色、特征、提示）。

## 核心概念

- **POUR 原则**：WCAG 的基础（可感知、可操作、可理解、健壮）。
- **语义映射**：使用原生元素而非通用容器，以提供内置的无障碍支持。
- **无障碍树**：辅助技术实际"读取"的 UI 表示形式。
- **焦点管理**：控制键盘/屏幕阅读器光标的顺序和可见性。
- **标签与提示**：通过 `aria-label`、`accessibilityLabel` 和 `contentDescription` 提供上下文。

## 工作原理

### 第 1 步：识别组件角色

确定功能用途（例如，这是一个按钮、一个链接还是一个标签页？）。在求助于自定义角色之前，优先使用最语义化的原生元素。

### 第 2 步：定义可感知属性

- 确保文本对比度达到 **4.5:1**（正常文本）或 **3:1**（大文本/UI 组件）。
- 为非文本内容（图片、图标）添加文本替代方案。
- 实现响应式重排（放大至 400% 后功能不丢失）。

### 第 3 步：实现可操作控件

- 确保最小 **24x24 CSS 像素**的目标尺寸（WCAG 2.2 SC 2.5.8）。
- 验证所有可交互元素均可通过键盘访问，并具有可见的焦点指示器（SC 2.4.11）。
- 为拖拽操作提供单指针替代方案。

### 第 4 步：确保可理解逻辑

- 使用一致的导航模式。
- 提供描述性的错误消息和修正建议（SC 3.3.3）。
- 实现"冗余输入"（SC 3.3.7），避免要求用户重复输入相同数据。

### 第 5 步：验证健壮兼容性

- 使用正确的名称、角色、值（Name, Role, Value）模式。
- 为动态状态更新实现 `aria-live` 或活动区域。

## 无障碍架构图

```mermaid
flowchart TD
  UI["UI Component"] --> Platform{Platform?}
  Platform -->|Web| ARIA["WAI-ARIA + HTML5"]
  Platform -->|iOS| SwiftUI["Accessibility Traits + Labels"]
  Platform -->|Android| Compose["Semantics + ContentDesc"]

  ARIA --> AT["Assistive Technology (Screen Readers, Switches)"]
  SwiftUI --> AT
  Compose --> AT
```

## 跨平台映射

| 功能           | Web (HTML/ARIA)          | iOS (SwiftUI)                        | Android (Compose)                                           |
| :------------- | :----------------------- | :----------------------------------- | :---------------------------------------------------------- |
| **主标签**     | `aria-label` / `<label>` | `.accessibilityLabel()`              | `contentDescription`                                        |
| **辅助提示**   | `aria-describedby`       | `.accessibilityHint()`               | `Modifier.semantics { stateDescription = ... }`             |
| **操作角色**   | `role="button"`          | `.accessibilityAddTraits(.isButton)` | `Modifier.semantics { role = Role.Button }`                 |
| **实时更新**   | `aria-live="polite"`     | `.accessibilityLiveRegion(.polite)`  | `Modifier.semantics { liveRegion = LiveRegionMode.Polite }` |

## 示例

### Web：无障碍搜索

```html
<form role="search">
  <label for="search-input" class="sr-only">Search products</label>
  <input type="search" id="search-input" placeholder="Search..." />
  <button type="submit" aria-label="Submit Search">
    <svg aria-hidden="true">...</svg>
  </button>
</form>
```

### iOS：无障碍操作按钮

```swift
Button(action: deleteItem) {
    Image(systemName: "trash")
}
.accessibilityLabel("Delete item")
.accessibilityHint("Permanently removes this item from your list")
.accessibilityAddTraits(.isButton)
```

### Android：无障碍开关

```kotlin
Switch(
    checked = isEnabled,
    onCheckedChange = { onToggle() },
    modifier = Modifier.semantics {
        contentDescription = "Enable notifications"
    }
)
```

## 需避免的反模式

- **Div 模拟按钮**：使用 `<div>` 或 `<span>` 处理点击事件，但未添加角色和键盘支持。
- **仅靠颜色传达含义**：仅通过颜色变化（如将边框变红）来表示错误或状态。
- **模态框焦点未锁定**：模态框未锁定焦点，导致键盘用户可以在模态框打开时导航背景内容。焦点必须被锁定，并且能够通过 `Escape` 键或显式的关闭按钮退出（WCAG SC 2.1.2）。
- **冗余替代文本**：在替代文本中使用"图像…"或"图片…"（屏幕阅读器已宣布"图像"角色）。

## 最佳实践检查清单

- [ ] 可交互元素满足 **24x24px**（Web）或 **44x44pt**（原生）的目标尺寸。
- [ ] 焦点指示器清晰可见且对比度高。
- [ ] 模态框在打开时**锁定焦点**，关闭时干净地释放焦点（`Escape` 键或关闭按钮）。
- [ ] 下拉菜单和弹出面板在关闭时将焦点恢复到触发元素。
- [ ] 表单提供基于文本的错误建议。
- [ ] 所有纯图标按钮都有描述性文本标签。
- [ ] 文本缩放时内容能够正确重排。

## 参考资料

- [WCAG 2.2 指南](https://www.w3.org/TR/WCAG22/)
- [WAI-ARIA 创作实践](https://www.w3.org/TR/wai-aria-practices/)
- [iOS 无障碍编程指南](https://developer.apple.com/documentation/accessibility)
- [iOS 人机界面指南 - 无障碍](https://developer.apple.com/design/human-interface-guidelines/accessibility)
- [Android 无障碍开发指南](https://developer.android.com/guide/topics/ui/accessibility)

## 相关技能

- `frontend-patterns`
- `design-system`
- `liquid-glass-design`
- `swiftui-patterns`
