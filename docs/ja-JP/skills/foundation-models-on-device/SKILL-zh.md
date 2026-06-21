---
name: foundation-models-on-device
description: 设备端基础模型的实现模式、量化、优化以及注重隐私的推理。
translated_from: SKILL.md
translated_at: 2026-06-21
---

# FoundationModels: 设备端 LLM (iOS 26)

使用 FoundationModels 框架将 Apple 设备端语言模型集成到应用中的模式。涵盖文本生成、使用 `@Generable` 的结构化输出、自定义工具调用以及快照流式传输——所有这些均在设备端运行，以保护隐私并支持离线使用。

## 何时激活

- 使用 Apple Intelligence 构建设备端 AI 驱动的功能
- 在没有云依赖的情况下生成或总结文本
- 从自然语言输入中提取结构化数据
- 为特定领域的 AI 操作实现自定义工具调用
- 流式传输结构化响应以实现实时 UI 更新
- 需要保护隐私的 AI（无数据离开设备）

## 核心模式 — 可用性检查

在创建会话之前始终检查模型可用性：

```swift
struct GenerativeView: View {
    private var model = SystemLanguageModel.default

    var body: some View {
        switch model.availability {
        case .available:
            ContentView()
        case .unavailable(.deviceNotEligible):
            Text("Device not eligible for Apple Intelligence")
        case .unavailable(.appleIntelligenceNotEnabled):
            Text("Please enable Apple Intelligence in Settings")
        case .unavailable(.modelNotReady):
            Text("Model is downloading or not ready")
        case .unavailable(let other):
            Text("Model unavailable: \(other)")
        }
    }
}
```

## 核心模式 — 基本会话

```swift
// 单轮对话：每次创建新会话
let session = LanguageModelSession()
let response = try await session.respond(to: "What's a good month to visit Paris?")
print(response.content)

// 多轮对话：复用会话以保持对话上下文
let session = LanguageModelSession(instructions: """
    You are a cooking assistant.
    Provide recipe suggestions based on ingredients.
    Keep suggestions brief and practical.
    """)

let first = try await session.respond(to: "I have chicken and rice")
let followUp = try await session.respond(to: "What about a vegetarian option?")
```

指令的关键要点：
- 定义模型的角色（"你是一名导师"）
- 指定要执行的操作（"帮助提取日历事件"）
- 设置风格偏好（"尽可能简短地回应"）
- 添加安全措施（"对危险请求回应'我无法协助'"）

## 核心模式 — 使用 @Generable 进行引导生成

生成结构化 Swift 类型而非原始字符串：

### 1. 定义 Generable 类型

```swift
@Generable(description: "Basic profile information about a cat")
struct CatProfile {
    var name: String

    @Guide(description: "The age of the cat", .range(0...20))
    var age: Int

    @Guide(description: "A one sentence profile about the cat's personality")
    var profile: String
}
```

### 2. 请求结构化输出

```swift
let response = try await session.respond(
    to: "Generate a cute rescue cat",
    generating: CatProfile.self
)

// 直接访问结构化字段
print("Name: \(response.content.name)")
print("Age: \(response.content.age)")
print("Profile: \(response.content.profile)")
```

### 支持的 @Guide 约束

- `.range(0...20)` — 数值范围
- `.count(3)` — 数组元素数量
- `description:` — 生成时的语义引导

## 核心模式 — 工具调用

让模型调用自定义代码以执行特定领域任务：

### 1. 定义工具

```swift
struct RecipeSearchTool: Tool {
    let name = "recipe_search"
    let description = "Search for recipes matching a given term and return a list of results."

    @Generable
    struct Arguments {
        var searchTerm: String
        var numberOfResults: Int
    }

    func call(arguments: Arguments) async throws -> ToolOutput {
        let recipes = await searchRecipes(
            term: arguments.searchTerm,
            limit: arguments.numberOfResults
        )
        return .string(recipes.map { "- \($0.name): \($0.description)" }.joined(separator: "\n"))
    }
}
```

### 2. 使用工具创建会话

```swift
let session = LanguageModelSession(tools: [RecipeSearchTool()])
let response = try await session.respond(to: "Find me some pasta recipes")
```

### 3. 处理工具错误

```swift
do {
    let answer = try await session.respond(to: "Find a recipe for tomato soup.")
} catch let error as LanguageModelSession.ToolCallError {
    print(error.tool.name)
    if case .databaseIsEmpty = error.underlyingError as? RecipeSearchToolError {
        // 处理特定工具错误
    }
}
```

## 核心模式 — 快照流式传输

使用 `PartiallyGenerated` 类型流式传输结构化响应以实现实时 UI：

```swift
@Generable
struct TripIdeas {
    @Guide(description: "Ideas for upcoming trips")
    var ideas: [String]
}

let stream = session.streamResponse(
    to: "What are some exciting trip ideas?",
    generating: TripIdeas.self
)

for try await partial in stream {
    // partial: TripIdeas.PartiallyGenerated（所有属性均为 Optional）
    print(partial)
}
```

### SwiftUI 集成

```swift
@State private var partialResult: TripIdeas.PartiallyGenerated?
@State private var errorMessage: String?

var body: some View {
    List {
        ForEach(partialResult?.ideas ?? [], id: \.self) { idea in
            Text(idea)
        }
    }
    .overlay {
        if let errorMessage { Text(errorMessage).foregroundStyle(.red) }
    }
    .task {
        do {
            let stream = session.streamResponse(to: prompt, generating: TripIdeas.self)
            for try await partial in stream {
                partialResult = partial
            }
        } catch {
            errorMessage = error.localizedDescription
        }
    }
}
```

## 关键设计决策

| 决策 | 理由 |
|----------|-----------|
| 设备端执行 | 隐私保护 — 无数据离开设备；支持离线使用 |
| 4,096 令牌限制 | 设备端模型约束；在多个会话间分块处理大数据 |
| 快照流式传输（非差异增量） | 利于结构化输出；每个快照都是一个完整的局部状态 |
| `@Generable` 宏 | 结构化生成的编译时安全；自动生成 `PartiallyGenerated` 类型 |
| 每个会话单个请求 | `isResponding` 防止并发请求；如有需要可创建多个会话 |
| `response.content`（而非 `.output`） | 正确的 API — 始终通过 `.content` 属性访问结果 |

## 最佳实践

- **始终检查 `model.availability`** 在创建会话之前 — 处理所有不可用情况
- **使用 `instructions`** 来引导模型行为 — 它们优先于提示词
- **在发送新请求前检查 `isResponding`** — 会话一次只处理一个请求
- **访问 `response.content`** 获取结果 — 而非 `.output`
- **将大输入拆分为多个块** — 4,096 令牌限制适用于指令 + 提示词 + 输出的总和
- **使用 `@Generable`** 进行结构化输出 — 比解析原始字符串提供更强保证
- **使用 `GenerationOptions(temperature:)`** 调节创造力（值越高 = 越有创意）
- **使用 Instruments 进行监控** — 使用 Xcode Instruments 分析请求性能

## 应避免的反模式

- 在未检查 `model.availability` 之前创建会话
- 发送超过 4,096 令牌上下文窗口的输入
- 在单个会话上尝试并发请求
- 使用 `.output` 而非 `.content` 访问响应数据
- 在可以使用 `@Generable` 结构化输出时解析原始字符串响应
- 在单个提示词中构建复杂的多步逻辑 — 应拆分为多个聚焦的提示词
- 假设模型始终可用 — 设备兼容性和设置各不相同

## 使用时机

- 面向隐私敏感应用的设备端文本生成
- 从用户输入中提取结构化数据（表单、自然语言命令）
- 必须支持离线工作的 AI 辅助功能
- 逐步显示生成内容的流式 UI
- 通过工具调用实现特定领域的 AI 操作（搜索、计算、查找）
