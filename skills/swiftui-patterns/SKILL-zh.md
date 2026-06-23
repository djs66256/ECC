---
name: swiftui-patterns
description: SwiftUI 架构模式、基于 @Observable 的状态管理、视图组合、导航、性能优化及现代 iOS/macOS UI 最佳实践。
translated_from: SKILL.md
translated_at: "2026-06-22"
---

# SwiftUI Patterns (SwiftUI 模式)

在 Apple 平台上使用现代 SwiftUI 模式构建声明式、高性能的用户界面。涵盖 Observation 框架、视图组合、类型安全导航和性能优化。

## When to Activate (何时激活)

- 构建 SwiftUI 视图并管理状态（`@State`、`@Observable`、`@Binding`）
- 使用 `NavigationStack` 设计导航流程
- 结构化视图模型（View Model）与数据流
- 优化列表和复杂布局的渲染性能
- 在 SwiftUI 中处理环境值（Environment Values）和依赖注入（Dependency Injection）

## State Management (状态管理)

### Property Wrapper Selection (属性包装器选择)

选择最符合需求的简单包装器：

| Wrapper (包装器) | Use Case (使用场景) |
|---------|----------|
| `@State` | 视图本地的值类型（开关、表单字段、Sheet 弹窗） |
| `@Binding` | 对父视图 `@State` 的双向引用 |
| `@Observable` class + `@State` | 拥有多个属性的自有模型 |
| `@Observable` class (无包装器) | 从父视图传入的只读引用 |
| `@Bindable` | 对 `@Observable` 属性的双向绑定 |
| `@Environment` | 通过 `.environment()` 注入的共享依赖 |

### @Observable ViewModel (@Observable 视图模型)

使用 `@Observable`（而非 `ObservableObject`）——它追踪属性级别的变更，使 SwiftUI 仅重渲染读取了变更属性的视图：

```swift
@Observable
final class ItemListViewModel {
    private(set) var items: [Item] = []
    private(set) var isLoading = false
    var searchText = ""

    private let repository: any ItemRepository

    init(repository: any ItemRepository = DefaultItemRepository()) {
        self.repository = repository
    }

    func load() async {
        isLoading = true
        defer { isLoading = false }
        items = (try? await repository.fetchAll()) ?? []
    }
}
```

### View Consuming the ViewModel (消费视图模型的视图)

```swift
struct ItemListView: View {
    @State private var viewModel: ItemListViewModel

    init(viewModel: ItemListViewModel = ItemListViewModel()) {
        _viewModel = State(initialValue: viewModel)
    }

    var body: some View {
        List(viewModel.items) { item in
            ItemRow(item: item)
        }
        .searchable(text: $viewModel.searchText)
        .overlay { if viewModel.isLoading { ProgressView() } }
        .task { await viewModel.load() }
    }
}
```

### Environment Injection (环境注入)

用 `@Environment` 替代 `@EnvironmentObject`：

```swift
// Inject (注入)
ContentView()
    .environment(authManager)

// Consume (消费)
struct ProfileView: View {
    @Environment(AuthManager.self) private var auth

    var body: some View {
        Text(auth.currentUser?.name ?? "Guest")
    }
}
```

## View Composition (视图组合)

### Extract Subviews to Limit Invalidation (提取子视图以限制失效范围)

将视图拆分为小而专注的结构体。状态变更时，只有读取该状态的子视图会重新渲染：

```swift
struct OrderView: View {
    @State private var viewModel = OrderViewModel()

    var body: some View {
        VStack {
            OrderHeader(title: viewModel.title)
            OrderItemList(items: viewModel.items)
            OrderTotal(total: viewModel.total)
        }
    }
}
```

### ViewModifier for Reusable Styling (用于可复用样式的 ViewModifier)

```swift
struct CardModifier: ViewModifier {
    func body(content: Content) -> some View {
        content
            .padding()
            .background(.regularMaterial)
            .clipShape(RoundedRectangle(cornerRadius: 12))
    }
}

extension View {
    func cardStyle() -> some View {
        modifier(CardModifier())
    }
}
```

## Navigation (导航)

### Type-Safe NavigationStack (类型安全导航栈)

使用 `NavigationStack` 配合 `NavigationPath` 实现编程式、类型安全的路由：

```swift
@Observable
final class Router {
    var path = NavigationPath()

    func navigate(to destination: Destination) {
        path.append(destination)
    }

    func popToRoot() {
        path = NavigationPath()
    }
}

enum Destination: Hashable {
    case detail(Item.ID)
    case settings
    case profile(User.ID)
}

struct RootView: View {
    @State private var router = Router()

    var body: some View {
        NavigationStack(path: $router.path) {
            HomeView()
                .navigationDestination(for: Destination.self) { dest in
                    switch dest {
                    case .detail(let id): ItemDetailView(itemID: id)
                    case .settings: SettingsView()
                    case .profile(let id): ProfileView(userID: id)
                    }
                }
        }
        .environment(router)
    }
}
```

## Performance (性能)

### Use Lazy Containers for Large Collections (大型集合使用惰性容器)

`LazyVStack` 和 `LazyHStack` 仅在视图可见时才创建：

```swift
ScrollView {
    LazyVStack(spacing: 8) {
        ForEach(items) { item in
            ItemRow(item: item)
        }
    }
}
```

### Stable Identifiers (稳定标识符)

在 `ForEach` 中始终使用稳定、唯一的 ID —— 避免使用数组索引：

```swift
// Use Identifiable conformance or explicit id
ForEach(items, id: \.stableID) { item in
    ItemRow(item: item)
}
```

### Avoid Expensive Work in body (避免在 body 中执行高开销操作)

- 绝不在 `body` 内部执行 I/O、网络请求或重度计算
- 使用 `.task {}` 处理异步工作 —— 视图消失时它会自动取消
- 在滚动视图中谨慎使用 `.sensoryFeedback()` 和 `.geometryGroup()`
- 在列表中尽量减少 `.shadow()`、`.blur()` 和 `.mask()` —— 它们会触发离屏渲染

### Equatable Conformance (Equatable 遵循)

对于 body 开销较大的视图，遵循 `Equatable` 以跳过不必要的重渲染：

```swift
struct ExpensiveChartView: View, Equatable {
    let dataPoints: [DataPoint] // DataPoint must conform to Equatable

    static func == (lhs: Self, rhs: Self) -> Bool {
        lhs.dataPoints == rhs.dataPoints
    }

    var body: some View {
        // Complex chart rendering
    }
}
```

## Previews (预览)

使用 `#Preview` 宏配合内联模拟数据（Mock Data）实现快速迭代：

```swift
#Preview("Empty state") {
    ItemListView(viewModel: ItemListViewModel(repository: EmptyMockRepository()))
}

#Preview("Loaded") {
    ItemListView(viewModel: ItemListViewModel(repository: PopulatedMockRepository()))
}
```

## Anti-Patterns to Avoid (应避免的反模式)

- 在新代码中使用 `ObservableObject` / `@Published` / `@StateObject` / `@EnvironmentObject` —— 请迁移至 `@Observable`
- 将异步工作直接放在 `body` 或 `init` 中 —— 应使用 `.task {}` 或显式的加载方法
- 在不拥有数据的子视图中将视图模型创建为 `@State` —— 应从父视图传入
- 使用 `AnyView` 类型擦除 —— 条件视图优先使用 `@ViewBuilder` 或 `Group`
- 在向 Actor 传递数据或从 Actor 接收数据时忽略 `Sendable` 要求

## References (参考资料)

相关技能：`swift-actor-persistence` —— 基于 Actor 的持久化模式。
相关技能：`swift-protocol-di-testing` —— 基于协议的依赖注入和 Swift Testing 测试。
