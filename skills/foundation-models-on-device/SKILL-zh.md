---
name: foundation-models-on-device
description: Apple FoundationModels 框架 — 设备端大语言模型（on-device LLM），支持文本生成、基于 @Generable 的引导生成（guided generation）、工具调用（tool calling）以及 iOS 26+ 上的快照流式输出（snapshot streaming）。
translated_from: foundation-models-on-device/SKILL.md
translated_at: 2026-06-22
---

# FoundationModels：设备端大语言模型（iOS 26）

整合 Apple 设备端语言模型到应用中的模式，基于 FoundationModels 框架。涵盖文本生成、通过 `@Generable` 的结构化输出、自定义工具调用以及快照流式输出（snapshot streaming）——全部在设备端运行，保障隐私和离线支持。

## 何时激活

- 使用 Apple Intelligence 设备端能力构建 AI 功能
- 在无云端依赖的情况下生成或总结文本
- 从自然语言输入中提取结构化数据
- 为特定领域的 AI 操作实现自定义工具调用
- 流式输出结构化响应，实现实时 UI 更新
- 需要保护隐私的 AI（数据不离开设备）

## 核心模式 — 可用性检查

创建会话前务必检查模型可用性：

```swift
struct GenerativeView: View {
    private var model = SystemLanguageModel.default

    var body: some View {
        switch model.availability {
        case .available:
            ContentView()
        case .unavailable(.deviceNotEligible):
            Text("设备不满足 Apple Intelligence 要求")
        case .unavailable(.appleIntelligenceNotEnabled):
            Text("请在设置中启用 Apple Intelligence")
        case .unavailable(.modelNotReady):
            Text("模型正在下载或尚未就绪")
        case .unavailable(let other):
            Text("模型不可用：\(other)")
        }
    }
}
```

## 核心模式 — 基础会话

```swift
// 单轮：每次创建新会话
let session = LanguageModelSession()
let response = try await session.respond(to: "去巴黎旅游哪个月份好？")
print(response.content)

// 多轮：复用会话以保持对话上下文
let session = LanguageModelSession(instructions: """
    你是一个烹饪助手。
    根据食材提供食谱建议。
    建议要简洁实用。
    """)

let first = try await session.respond(to: "我有鸡肉和米饭")
let followUp = try await session.respond(to: "素食选项呢？")
```

指令的关键要点：
- 定义模型角色（"你是一个导师"）
- 指定要做什么（"帮助提取日历事件"）
- 设置风格偏好（"尽可能简短地回答"）
- 添加安全措施（"对于危险请求回复'我无法帮助处理此事'"）

## 核心模式 — 使用 @Generable 进行引导生成

生成结构化的 Swift 类型而非原始字符串：

### 1. 定义 Generable 类型

```swift
@Generable(description: "关于一只猫的基本档案信息")
struct CatProfile {
    var name: String

    @Guide(description: "猫的年龄", .range(0...20))
    var age: Int

    @Guide(description: "一句话描述猫的性格")
    var profile: String
}
```

### 2. 请求结构化输出

```swift
let response = try await session.respond(
    to: "生成一只可爱的待领养猫",
    generating: CatProfile.self
)

// 直接访问结构化字段
print("姓名：\(response.content.name)")
print("年龄：\(response.content.age)")
print("简介：\(response.content.profile)")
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
    let description = "根据给定搜索词查找食谱并返回结果列表。"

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

### 2. 创建带工具的会话

```swift
let session = LanguageModelSession(tools: [RecipeSearchTool()])
let response = try await session.respond(to: "帮我找一些意面食谱")
```

### 3. 处理工具错误

```swift
do {
    let answer = try await session.respond(to: "找一份番茄汤的食谱。")
} catch let error as LanguageModelSession.ToolCallError {
    print(error.tool.name)
    if case .databaseIsEmpty = error.underlyingError as? RecipeSearchToolError {
        // 处理特定的工具错误
    }
}
```

## 核心模式 — 快照流式输出

使用 `PartiallyGenerated` 类型流式输出结构化响应，实现实时 UI：

```swift
@Generable
struct TripIdeas {
    @Guide(description: "即将到来的旅行灵感")
    var ideas: [String]
}

let stream = session.streamResponse(
    to: "有哪些令人兴奋的旅行建议？",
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
|------|------|
| 设备端执行 | 隐私保护——数据不离开设备；支持离线运行 |
| 4,096 token 限制 | 设备端模型约束；跨会话对大数据进行分块 |
| 快照流式输出（非增量差异） | 结构化输出友好；每个快照是一个完整的局部状态 |
| `@Generable` 宏 | 编译时安全的结构化生成；自动生成 `PartiallyGenerated` 类型 |
| 每个会话单次请求 | `isResponding` 防止并发请求；如有需要可创建多个会话 |
| `response.content`（而非 `.output`） | 正确的 API——始终通过 `.content` 属性访问结果 |

## 最佳实践

- **创建会话前务必检查 `model.availability`** ——处理所有不可用情况
- **使用 `instructions`** 引导模型行为——其优先级高于提示词
- **发送新请求前检查 `isResponding`** ——每个会话一次处理一个请求
- **访问 `response.content`** 获取结果——而非 `.output`
- **将大输入拆分为多个块** ——4,096 token 限制适用于指令 + 提示词 + 输出的总和
- **使用 `@Generable`** 处理结构化输出——比解析原始字符串更有保障
- **使用 `GenerationOptions(temperature:)`** 调节创造性（值越高越有创意）
- **使用 Instruments 监控** ——通过 Xcode Instruments 分析请求性能

## 应避免的反模式

- 未检查 `model.availability` 就创建会话
- 发送超出 4,096 token 上下文窗口的输入
- 在单个会话上尝试并发请求
- 使用 `.output` 而非 `.content` 访问响应数据
- 在 `@Generable` 结构化输出可用的场景下解析原始字符串响应
- 在单个提示词中构建复杂的多步骤逻辑——应拆分为多个聚焦的提示词
- 假设模型始终可用——设备兼容性和设置因人而异

## 何时使用

- 隐私敏感应用中需要设备端文本生成的场景
- 从用户输入（表单、自然语言命令）中提取结构化数据
- 必须支持离线运行的 AI 辅助功能
- 渐进式展示生成内容的流式 UI
- 通过工具调用实现特定领域的 AI 操作（搜索、计算、查询）
