---
name: swiftui-patterns
description: 使用 @Observable 进行状态管理、视图合成、导航、性能优化以及现代 iOS/macOS UI 最佳实践的 SwiftUI 架构模式。
translated_from: SKILL.md
translated_at: 2026-06-21
---

# SwiftUI 模式 (SwiftUI Patterns)

面向 Apple 平台的现代 SwiftUI 模式。用于构建声明式、高性能的用户界面。涵盖 Observation 框架、视图合成、类型安全导航和性能优化。

## 触发条件

* 构建 SwiftUI 视图并管理状态时（`@State`、`@Observable`、`@Binding`）
* 使用 `NavigationStack` 设计导航流程时
* 构建视图模型 (ViewModel) 和数据流时
* 优化列表和复杂布局的渲染性能时
* 在 SwiftUI 中使用环境值 (Environment Values) 和依赖注入 (Dependency Injection) 时

## 状态管理

### 属性包装器的选择

选择最合适的简单包装器：

| 包装器 (Wrapper) | 使用场景 |
|---------|----------|
| `@State` | 视图局部的值类型（开关、表单字段、弹出视图控制） |
| `@Binding` | 对父视图 `@State` 的双向引用 |
| `@Observable` 类 + `@State` | 拥有多个属性的模型 (Model) |
| `@Observable` 类（无包装器） | 从父视图传入的只读引用 |
| `@Bindable` | 对 `@Observable` 属性的双向绑定 |
| `@Environment` | 通过 `.environment()` 注入的共享依赖 |

### @Observable 视图模型 (ViewModel)

使用 `@Observable` 而非 `ObservableObject`——它能跟踪属性级别的变化，SwiftUI 只会重新渲染读取了已变更属性的视图：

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

### 使用 ViewModel 的视图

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

### 注入到环境中

使用 `@Environment` 替代 `@EnvironmentObject`：

```swift
// 注入 (Inject)
ContentView()
    .environment(authManager)

// 消费 (Consume)
struct ProfileView: View {
    @Environment(AuthManager.self) private var auth

    var body: some View {
        Text(auth.currentUser?.name ?? "Guest")
    }
}
```

## 视图合成

### 提取子视图以限制重新渲染

将视图拆分为小而专注的结构体。当状态发生变化时，只有读取了该状态的子视图会重新渲染：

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

### 使用 ViewModifier 实现可复用样式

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

## 导航

### 类型安全的 NavigationStack

使用 `NavigationStack` 和 `NavigationPath` 实现程序化且类型安全的路由：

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

## 性能

### 对大型集合使用懒加载容器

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

### 稳定的标识符

在 `ForEach` 中始终使用稳定的唯一 ID——避免使用数组索引：

```swift
// Use Identifiable conformance or explicit id
ForEach(items, id: \.stableID) { item in
    ItemRow(item: item)
}
```

### 避免在 body 中执行高开销操作

* 绝不要在 `body` 内执行 I/O、网络请求或密集计算
* 异步处理使用 `.task {}`——视图消失时会自动取消
* 在滚动视图中谨慎使用 `.sensoryFeedback()` 和 `.geometryGroup()`
* 在列表中尽量减少 `.shadow()`、`.blur()` 和 `.mask()` 的使用——它们会触发离屏渲染

### 遵守 Equatable

对于 body 计算开销较大的视图，通过遵守 `Equatable` 来跳过不必要的重新渲染：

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

## 预览

使用 `#Preview` 宏配合内联模拟数据来实现快速迭代：

```swift
#Preview("Empty state") {
    ItemListView(viewModel: ItemListViewModel(repository: EmptyMockRepository()))
}

#Preview("Loaded") {
    ItemListView(viewModel: ItemListViewModel(repository: PopulatedMockRepository()))
}
```

## 应避免的反模式

* 在新代码中使用 `ObservableObject` / `@Published` / `@StateObject` / `@EnvironmentObject`——请迁移到 `@Observable`
* 在 `body` 或 `init` 中直接放置异步处理——请使用 `.task {}` 或显式的加载方法
* 在不拥有数据的子视图中以 `@State` 创建 ViewModel——应从父视图传入
* 使用 `AnyView` 进行类型擦除——条件视图请优先使用 `@ViewBuilder` 或 `Group`
* 在与 Actor 的数据交互中忽略 `Sendable` 要求

## 参考

关于基于 Actor 的持久化模式，请参考技能 `swift-actor-persistence`。
关于基于协议 (Protocol-based) 的依赖注入和使用 Swift Testing 进行测试，请参考技能 `swift-protocol-di-testing`。
