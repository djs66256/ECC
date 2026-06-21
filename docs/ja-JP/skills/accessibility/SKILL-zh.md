---
name: accessibility
description: 依据 WCAG 2.2 Level AA 标准设计、实现和审计包容性数字产品。用于生成 Web 的语义 ARIA 以及 Web 和原生平台（iOS/Android）的无障碍特性。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# 无障碍（WCAG 2.2）

本技能确保数字界面对所有用户（包括使用屏幕阅读器、开关控制和键盘导航的用户）都是**可感知、可操作、可理解和健壮（POUR）** 的。重点在于 WCAG 2.2 成功标准的技术实现。

## 使用时机

- 为 Web、iOS、Android 定义 UI 组件规范。
- 审计现有代码中的无障碍障碍和合规性差距。
- 实现新的 WCAG 2.2 标准，例如 Target Size（最低要求）和 Focus Appearance（焦点外观）。
- 将高层设计需求映射到技术属性（ARIA 角色、特性、提示）。

## 核心概念

- **POUR 原则**：WCAG 的基础（可感知、可操作、可理解、健壮）。
- **语义映射**：优先使用原生元素而非通用容器，以提供内置无障碍支持。
- **无障碍树（Accessibility Tree）**：辅助技术实际"读取"的 UI 表示。
- **焦点管理**：控制键盘和屏幕阅读器光标的顺序与可见性。
- **标签与提示**：通过 `aria-label`、`accessibilityLabel`、`contentDescription` 提供上下文。

## 工作原理

### 步骤 1：确定组件角色

确定功能目的（例如：这是按钮、链接还是标签页）。在依赖自定义角色之前，优先使用最具语义的原生元素。

### 步骤 2：定义可感知属性

- 确保文本对比度满足 **4.5:1**（正常文本）或 **3:1**（大文本 / UI 组件）。
- 为非文本内容（图片、图标）添加文本替代。
- 实现响应式重排（responsive reflow），在 400% 缩放时功能不受影响。

### 步骤 3：实现可操作控件

- 确保目标尺寸至少为 **24x24 CSS 像素**（WCAG 2.2 SC 2.5.8）。
- 确保所有交互元素可通过键盘到达，并具有可见的焦点指示器（SC 2.4.11）。
- 为拖拽操作提供单指针替代方案。

### 步骤 4：确保可理解的逻辑

- 使用一致的导航模式。
- 提供描述性错误消息和修改建议（SC 3.3.3）。
- 实现"冗余输入预防"（SC 3.3.7），避免重复索取相同数据。

### 步骤 5：验证健壮的兼容性

- 使用正确的 `Name, Role, Value` 模式。
- 为动态状态更新实现 `aria-live` 或实时区域（live region）。

## 无障碍架构图

```mermaid
flowchart TD
  UI["UI 组件"] --> Platform{"平台?"}
  Platform -->|Web| ARIA["WAI-ARIA + HTML5"]
  Platform -->|iOS| SwiftUI["无障碍特性 + 标签"]
  Platform -->|Android| Compose["语义 + 内容描述"]

  ARIA --> AT["辅助技术（屏幕阅读器、开关）"]
  SwiftUI --> AT
  Compose --> AT
```

## 跨平台映射

| 功能                   | Web (HTML/ARIA)          | iOS (SwiftUI)                        | Android (Compose)                                           |
| :----------------- | :----------------------- | :----------------------------------- | :---------------------------------------------------------- |
| **主要标签**        | `aria-label` / `<label>` | `.accessibilityLabel()`              | `contentDescription`                                        |
| **辅助提示**        | `aria-describedby`       | `.accessibilityHint()`               | `Modifier.semantics { stateDescription = ... }`             |
| **操作角色**        | `role="button"`          | `.accessibilityAddTraits(.isButton)` | `Modifier.semantics { role = Role.Button }`                 |
| **实时更新**        | `aria-live="polite"`     | `.accessibilityLiveRegion(.polite)`  | `Modifier.semantics { liveRegion = LiveRegionMode.Polite }` |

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

## 应避免的反模式

- **Div 按钮**：使用 `<div>` 或 `<span>` 绑定点击事件，而未添加角色和键盘支持。
- **仅用颜色传递信息**：_仅仅_通过颜色变化（例如将边框变为红色）来表示错误或状态。
- **模态框未封闭焦点**：未将焦点封闭在模态框内，导致键盘用户在模态框打开时仍能导航到背景内容。焦点必须被封闭，_并且_能通过 `Escape` 键或显式的关闭按钮退出（WCAG SC 2.1.2）。
- **冗余的替代文本**：在 alt 文本中使用"图片..."或"图像..."——屏幕阅读器已经会播报"图片"角色。

## 最佳实践检查清单

- [ ] 交互元素满足 **24x24px**（Web）或 **44x44pt**（原生）的目标尺寸。
- [ ] 焦点指示器清晰可见且具有高对比度。
- [ ] 模态框在打开时**封闭焦点**，关闭时干净释放（`Escape` 键或关闭按钮）。
- [ ] 下拉菜单和菜单在关闭后将焦点返回到触发元素。
- [ ] 表单提供基于文本的错误建议。
- [ ] 仅图标按钮具有描述性文本标签。
- [ ] 文本缩放时内容能够正确重排。

## 参考资料

- [WCAG 2.2 指南](https://www.w3.org/TR/WCAG22/)
- [WAI-ARIA 创作实践](https://www.w3.org/TR/wai-aria-practices/)
- [iOS 无障碍编程指南](https://developer.apple.com/documentation/accessibility)
- [iOS 人机界面指南 - 无障碍](https://developer.apple.com/design/human-interface-guidelines/accessibility)
- [Android 无障碍开发者指南](https://developer.android.com/guide/topics/ui/accessibility)

## 相关技能

- `frontend-patterns`
- `design-system`
- `liquid-glass-design`
- `swiftui-patterns`
