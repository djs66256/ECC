---
name: liquid-glass-design
description: iOS 26 液态玻璃（Liquid Glass）设计系统 — 具备模糊、反射和交互变形的动态玻璃材质，适用于 SwiftUI、UIKit 和 WidgetKit
translated_from: "community"
translated_at: "2026-06-22"
---

# 液态玻璃设计系统 (Liquid Glass Design System) (iOS 26)

实现苹果液态玻璃（Apple's Liquid Glass）的设计模式 — 一种动态材质，可模糊其背后的内容，反射周围内容的色彩与光线，并对触控和指针交互做出反应。涵盖 SwiftUI、UIKit 和 WidgetKit 的集成方式。

## 何时激活（When to Activate）

- 正在构建或更新面向 iOS 26+ 且采用新设计语言的应用
- 实现玻璃风格的按钮、卡片、工具栏或容器
- 在玻璃元素之间创建变形过渡
- 将液态玻璃（Liquid Glass）效果应用于小组件
- 将现有的模糊/材质效果迁移至新的液态玻璃（Liquid Glass）API

## 核心模式 — SwiftUI

### 基础玻璃效果（Basic Glass Effect）

为任意视图添加液态玻璃的最简单方式：

```swift
Text("Hello, World!")
    .font(.title)
    .padding()
    .glassEffect()  // Default: regular variant, capsule shape
```

### 自定义形状与色调（Customizing Shape and Tint）

```swift
Text("Hello, World!")
    .font(.title)
    .padding()
    .glassEffect(.regular.tint(.orange).interactive(), in: .rect(cornerRadius: 16.0))
```

关键自定义选项：
- `.regular` — 标准玻璃效果
- `.tint(Color)` — 添加颜色色调以增强醒目度
- `.interactive()` — 对触控和指针交互做出反应
- 形状：`.capsule`（默认）、`.rect(cornerRadius:)`、`.circle`

### 玻璃按钮样式（Glass Button Styles）

```swift
Button("Click Me") { /* action */ }
    .buttonStyle(.glass)

Button("Important") { /* action */ }
    .buttonStyle(.glassProminent)
```

### 多元素的 GlassEffectContainer

始终将多个玻璃视图包裹在容器中，以获得更好的性能和变形效果：

```swift
GlassEffectContainer(spacing: 40.0) {
    HStack(spacing: 40.0) {
        Image(systemName: "scribble.variable")
            .frame(width: 80.0, height: 80.0)
            .font(.system(size: 36))
            .glassEffect()

        Image(systemName: "eraser.fill")
            .frame(width: 80.0, height: 80.0)
            .font(.system(size: 36))
            .glassEffect()
    }
}
```

`spacing` 参数控制合并距离 — 距离越近的元素，其玻璃形状会融合在一起。

### 合并玻璃效果（Uniting Glass Effects）

使用 `glassEffectUnion` 将多个视图合并为单个玻璃形状：

```swift
@Namespace private var namespace

GlassEffectContainer(spacing: 20.0) {
    HStack(spacing: 20.0) {
        ForEach(symbolSet.indices, id: \.self) { item in
            Image(systemName: symbolSet[item])
                .frame(width: 80.0, height: 80.0)
                .glassEffect()
                .glassEffectUnion(id: item < 2 ? "group1" : "group2", namespace: namespace)
        }
    }
}
```

### 变形过渡（Morphing Transitions）

在玻璃元素出现/消失时创建平滑变形：

```swift
@State private var isExpanded = false
@Namespace private var namespace

GlassEffectContainer(spacing: 40.0) {
    HStack(spacing: 40.0) {
        Image(systemName: "scribble.variable")
            .frame(width: 80.0, height: 80.0)
            .glassEffect()
            .glassEffectID("pencil", in: namespace)

        if isExpanded {
            Image(systemName: "eraser.fill")
                .frame(width: 80.0, height: 80.0)
                .glassEffect()
                .glassEffectID("eraser", in: namespace)
        }
    }
}

Button("Toggle") {
    withAnimation { isExpanded.toggle() }
}
.buttonStyle(.glass)
```

### 水平滚动延伸至侧边栏下方

若要允许水平滚动内容延伸至侧边栏或检查器下方，需确保 `ScrollView` 的内容达到容器的前缘/后缘。当布局延伸至边缘时，系统会自动处理侧边栏下方的滚动行为 — 无需额外的修饰器。

## 核心模式 — UIKit

### 基础 UIGlassEffect

```swift
let glassEffect = UIGlassEffect()
glassEffect.tintColor = UIColor.systemBlue.withAlphaComponent(0.3)
glassEffect.isInteractive = true

let visualEffectView = UIVisualEffectView(effect: glassEffect)
visualEffectView.translatesAutoresizingMaskIntoConstraints = false
visualEffectView.layer.cornerRadius = 20
visualEffectView.clipsToBounds = true

view.addSubview(visualEffectView)
NSLayoutConstraint.activate([
    visualEffectView.centerXAnchor.constraint(equalTo: view.centerXAnchor),
    visualEffectView.centerYAnchor.constraint(equalTo: view.centerYAnchor),
    visualEffectView.widthAnchor.constraint(equalToConstant: 200),
    visualEffectView.heightAnchor.constraint(equalToConstant: 120)
])

// Add content to contentView
let label = UILabel()
label.text = "Liquid Glass"
label.translatesAutoresizingMaskIntoConstraints = false
visualEffectView.contentView.addSubview(label)
NSLayoutConstraint.activate([
    label.centerXAnchor.constraint(equalTo: visualEffectView.contentView.centerXAnchor),
    label.centerYAnchor.constraint(equalTo: visualEffectView.contentView.centerYAnchor)
])
```

### 多元素的 UIGlassContainerEffect

```swift
let containerEffect = UIGlassContainerEffect()
containerEffect.spacing = 40.0

let containerView = UIVisualEffectView(effect: containerEffect)

let firstGlass = UIVisualEffectView(effect: UIGlassEffect())
let secondGlass = UIVisualEffectView(effect: UIGlassEffect())

containerView.contentView.addSubview(firstGlass)
containerView.contentView.addSubview(secondGlass)
```

### 滚动边缘效果（Scroll Edge Effects）

```swift
scrollView.topEdgeEffect.style = .automatic
scrollView.bottomEdgeEffect.style = .hard
scrollView.leftEdgeEffect.isHidden = true
```

### 工具栏玻璃集成（Toolbar Glass Integration）

```swift
let favoriteButton = UIBarButtonItem(image: UIImage(systemName: "heart"), style: .plain, target: self, action: #selector(favoriteAction))
favoriteButton.hidesSharedBackground = true  // Opt out of shared glass background
```

## 核心模式 — WidgetKit

### 渲染模式检测（Rendering Mode Detection）

```swift
struct MyWidgetView: View {
    @Environment(\.widgetRenderingMode) var renderingMode

    var body: some View {
        if renderingMode == .accented {
            // Tinted mode: white-tinted, themed glass background
        } else {
            // Full color mode: standard appearance
        }
    }
}
```

### 强调分组实现视觉层级（Accent Groups for Visual Hierarchy）

```swift
HStack {
    VStack(alignment: .leading) {
        Text("Title")
            .widgetAccentable()  // Accent group
        Text("Subtitle")
            // Primary group (default)
    }
    Image(systemName: "star.fill")
        .widgetAccentable()  // Accent group
}
```

### 强调模式下的图片渲染（Image Rendering in Accented Mode）

```swift
Image("myImage")
    .widgetAccentedRenderingMode(.monochrome)
```

### 容器背景（Container Background）

```swift
VStack { /* content */ }
    .containerBackground(for: .widget) {
        Color.blue.opacity(0.2)
    }
```

## 关键设计决策（Key Design Decisions）

| 决策 | 理由 |
|------|------|
| GlassEffectContainer 包裹 | 性能优化，支持玻璃元素之间的变形 |
| `spacing` 参数 | 控制合并距离 — 精细调节元素需多近才能融合 |
| `@Namespace` + `glassEffectID` | 在视图层级变化时实现平滑变形过渡 |
| `interactive()` 修饰器 | 显式选择触控/指针响应 — 并非所有玻璃都需响应 |
| UIKit 中的 UIGlassContainerEffect | 与 SwiftUI 保持一致的容器模式 |
| 小组件中的强调渲染模式（Accented rendering mode） | 当用户选择带色调的主屏幕时，系统自动应用带色调的玻璃效果 |

## 最佳实践（Best Practices）

- **务必使用 GlassEffectContainer** — 对多个同级视图应用玻璃效果时，它可实现变形并提升渲染性能
- **在其他外观修饰器（frame、font、padding）之后** 应用 `.glassEffect()`
- **仅在响应交互的元素**（按钮、可切换项）上使用 `.interactive()`
- **在容器中谨慎选择 spacing** 以控制玻璃效果的合并时机
- **在更改视图层级时使用 `withAnimation`** 以实现平滑的变形过渡
- **在不同外观下测试** — 浅色模式、深色模式以及强调/着色模式
- **确保无障碍对比度** — 玻璃上的文字必须保持可读性

## 需避免的反模式（Anti-Patterns to Avoid）

- 在多个独立的 `.glassEffect()` 视图外不使用 GlassEffectContainer
- 嵌套过多玻璃效果 — 会降低性能和视觉清晰度
- 对所有视图都应用玻璃效果 — 仅保留给交互元素、工具栏和卡片
- 在 UIKit 中使用圆角时忘记设置 `clipsToBounds = true`
- 忽略小组件中的强调渲染模式 — 会破坏带色调主屏幕的外观
- 在玻璃后面使用不透明背景 — 会破坏半透明效果

## 适用场景（When to Use）

- 采用 iOS 26 新设计的导航栏、工具栏和标签栏
- 浮动操作按钮和卡片式容器
- 需要视觉深度和触控反馈的交互控件
- 需要与系统液态玻璃外观集成的小组件
- 相关 UI 状态之间的变形过渡
