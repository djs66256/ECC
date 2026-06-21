---
name: angular-developer
description: 生成 Angular 代码并提供架构指导。在创建项目、组件或服务，或涉及响应式编程（信号、linkedSignal、资源）、表单、依赖注入、路由、SSR、可访问性（ARIA）、动画、样式（组件样式、Tailwind CSS）、测试或 CLI 工具开发的最佳实践时触发。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# Angular 开发者指南

## 何时激活

- 在任意 Angular 项目或代码库中工作时
- 创建或搭建新的 Angular 项目、应用程序或库时
- 生成组件、服务、指令、管道、守卫或解析器时
- 使用 Angular 信号、`linkedSignal` 或 `resource` 实现响应式编程时
- 处理 Angular 表单（信号表单、响应式表单或模板驱动表单）时
- 设置依赖注入、路由、懒加载或路由守卫时
- 添加可访问性（ARIA）、动画或组件样式时
- 编写或调试 Angular 专属测试（单元测试、组件测试工具、E2E）时
- 开发 Angular CLI 工具或配置 Angular MCP 服务器时

1. 在提供指导之前，务必先分析项目的 Angular 版本。最佳实践和可用功能在不同版本之间可能有显著差异。使用 Angular CLI 创建新项目时，除非用户提示，否则不要指定版本。

2. 生成代码时，请遵循 Angular 风格指南和 Angular 最佳实践，以确保可维护性和性能。使用 Angular CLI 搭建组件、服务、指令、管道和路由，以保持一致性。

3. 完成代码生成后，请运行 `ng build` 检查是否存在构建错误。如果有错误，请先分析错误消息并进行修复，然后再继续。切勿跳过此步骤，务必确保生成的代码能正常工作。

## 创建新项目

如果用户未提供指导，则在创建新的 Angular 项目时使用以下默认配置。

1. 除非用户另有指定，否则使用 Angular 的最新稳定版本。
2. 仅当目标 Angular 版本支持信号表单时，新项目才优先使用信号表单。查看[详细信息](references/signal-forms.md)。

**`ng new` 的执行规则：**
当被要求创建新的 Angular 项目时，请严格按照以下步骤确定正确的执行命令。

**步骤 1：检查用户是否显式指定了版本。**

- **如果**用户请求了特定版本（例如 Angular 15），则绕过本地安装，严格使用 `npx`。
- **命令：** `npx @angular/cli@<requested_version> new <project-name>`

**步骤 2：检查现有 Angular 安装。**

- **如果**未指定特定版本，请在终端中运行 `ng version`，检查系统是否已安装 Angular CLI。
- **如果**命令成功执行并返回已安装的版本，则直接使用本地/全局安装。
- **命令：** `ng new <project-name>`

**步骤 3：回退到最新版本**

- **如果**未指定特定版本，且 `ng version` 命令执行失败（表示未安装 Angular），则使用 `npx` 获取最新版本。
- **命令：** `npx @angular/cli@latest new <project-name>`

## 组件

处理 Angular 组件时，请根据任务参考以下文档。

- **基础：** 组件结构、元数据、核心概念和模板控制流（@if、@for、@switch）。阅读 [components.md](references/components.md)。
- **输入：** 基于信号的输入、转换和模型输入。阅读 [inputs.md](references/inputs.md)。
- **输出：** 基于信号的输出和自定义事件最佳实践。阅读 [outputs.md](references/outputs.md)。
- **宿主元素：** 宿主绑定和属性注入。阅读 [host-elements.md](references/host-elements.md)。

如果上述参考文档中未找到更详细的说明，请查阅 `https://angular.dev/guide/components` 的官方文档。

## 响应式与数据管理

管理状态和数据响应式时，请使用 Angular 信号并参考以下文档。

- **信号概述：** 核心信号概念（`signal`、`computed`）、响应式上下文和 `untracked`。阅读 [signals-overview.md](references/signals-overview.md)。
- **依赖状态（`linkedSignal`）：** 创建关联到源信号的可写状态。阅读 [linked-signal.md](references/linked-signal.md)。
- **异步响应式（`resource`）：** 直接将异步数据获取到信号状态中。阅读 [resource.md](references/resource.md)。
- **副作用（`effect`）：** 日志记录、第三方 DOM 操作（`afterRenderEffect`）以及不使用副作用的模式。阅读 [effects.md](references/effects.md)。

## 表单

在大多数情况下，**新应用**应**优先使用信号表单**。在进行表单决策时，请分析项目并参考以下指南。

- 如果应用版本支持信号表单且这是新表单，则**优先使用信号表单**。
- 对于旧应用或现有表单，请与应用当前的表单策略保持一致。

- **信号表单：** 使用信号进行表单状态管理。阅读 [signal-forms.md](references/signal-forms.md)。
- **模板驱动表单：** 用于简单表单。阅读 [template-driven-forms.md](references/template-driven-forms.md)。
- **响应式表单：** 用于复杂表单。阅读 [reactive-forms.md](references/reactive-forms.md)。

## 依赖注入

在 Angular 中实现依赖注入时，请遵循以下指南。

- **基础：** 依赖注入概述、服务和 `inject()` 函数。阅读 [di-fundamentals.md](references/di-fundamentals.md)。
- **创建和使用服务：** 创建服务、`providedIn: 'root'` 选项以及注入到组件或其他服务中。阅读 [creating-services.md](references/creating-services.md)。
- **定义依赖提供者：** 自动与手动提供、`InjectionToken`、`useClass`、`useValue`、`useFactory` 和作用域。阅读 [defining-providers.md](references/defining-providers.md)。
- **注入上下文：** `inject()` 允许的位置、`runInInjectionContext` 和 `assertInInjectionContext`。阅读 [injection-context.md](references/injection-context.md)。
- **分层注入器：** `EnvironmentInjector` 和 `ElementInjector`、解析规则、修饰符（`optional`、`skipSelf`）以及 `providers` 与 `viewProviders`。阅读 [hierarchical-injectors.md](references/hierarchical-injectors.md)。

## Angular Aria

构建可访问的自定义组件时，例如 Accordion、Listbox、Combobox、Menu、Tabs、Toolbar、Tree、Grid 等模式，请参考以下文档。

- **Angular Aria 组件：** 构建无样式可访问组件（Accordion、Listbox、Combobox、Menu、Tabs、Toolbar、Tree、Grid）以及 ARIA 属性样式。阅读 [angular-aria.md](references/angular-aria.md)。

## 路由

在 Angular 中实现导航时，请参考以下文档。

- **定义路由：** URL 路径、静态与动态片段、通配符和重定向。阅读 [define-routes.md](references/define-routes.md)。
- **路由加载策略：** 懒加载和上下文感知加载。阅读 [loading-strategies.md](references/loading-strategies.md)。
- **使用路由出口显示：** 使用 `<router-outlet>`、嵌套出口和命名出口。阅读 [show-routes-with-outlets.md](references/show-routes-with-outlets.md)。
- **导航到路由：** 使用 `RouterLink` 进行声明式导航和使用 `Router` 进行编程式导航。阅读 [navigate-to-routes.md](references/navigate-to-routes.md)。
- **控制路由访问：** 实现 `CanActivate`、`CanMatch` 等守卫以确保安全。阅读 [route-guards.md](references/route-guards.md)。
- **数据解析器：** 使用 `ResolveFn` 在路由激活前预取数据。阅读 [data-resolvers.md](references/data-resolvers.md)。
- **路由器生命周期与事件：** 导航事件的时间顺序与调试。阅读 [router-lifecycle.md](references/router-lifecycle.md)。
- **渲染策略：** CSR、SSG（预渲染）以及含水合（Hydration）的 SSR。阅读 [rendering-strategies.md](references/rendering-strategies.md)。
- **路由过渡动画：** 启用和自定义视图过渡 API。阅读 [route-animations.md](references/route-animations.md)。

如需更详细的文档或深入的上下文，请查阅[官方 Angular 路由指南](https://angular.dev/guide/routing)。

## 样式与动画

在 Angular 中实现样式和动画时，请参考以下文档。

- **在 Angular 中使用 Tailwind CSS：** 将 Tailwind CSS 集成到 Angular 项目中。阅读 [tailwind-css.md](references/tailwind-css.md)。
- **Angular 动画：** 使用原生 CSS（推荐）或旧版 DSL 实现动态效果。阅读 [angular-animations.md](references/angular-animations.md)。
- **组件样式：** 组件样式和封装的最佳实践。阅读 [component-styling.md](references/component-styling.md)。

## 测试

编写或更新测试时，请根据任务参考以下文档。

- **基础：** 单元测试、异步模式和 `TestBed` 的最佳实践。阅读 [testing-fundamentals.md](references/testing-fundamentals.md)。
- **组件测试工具（Component Harness）：** 组件操作的标准模式。阅读 [component-harnesses.md](references/component-harnesses.md)。
- **路由器测试：** 使用 `RouterTestingHarness` 进行可靠的导航测试。阅读 [router-testing.md](references/router-testing.md)。
- **端到端（E2E）测试：** 使用 Cypress 或 Playwright 进行 E2E 测试的最佳实践。阅读 [e2e-testing.md](references/e2e-testing.md)。

## 工具

开发 Angular 工具时，请参考以下文档。

- **Angular CLI：** 创建应用、生成代码（组件、路由、服务）、构建和部署。阅读 [cli.md](references/cli.md)。
- **Angular MCP 服务器：** 可用工具、配置和实验性功能。阅读 [mcp.md](references/mcp.md)。

## 反模式

- 在信号表单字段值中使用 `null` 或 `undefined` —— 应使用 `''`、`0` 或 `[]` 代替。
- 不调用字段就直接访问表单字段状态标志：`form.field.valid()` —— 应使用 `form.field().valid()` 代替。
- 在目标 Angular 版本支持信号表单时，仍使用旧版表单 API 创建新表单。
- 在 `[formField]` 输入中设置 `min`、`max`、`value`、`disabled` 或 `readonly` HTML 属性 —— 应将它们定义为 schema 规则。
- 在注入上下文之外调用 `inject()` —— 如需调用，请使用 `runInInjectionContext`。
- 使用 `effect()` 处理派生状态 —— 应使用 `computed()` 代替。
- 在嵌套的 `@for` 循环中引用 `$parent.$index` —— Angular 不支持 `$parent`。应使用 `let outerIdx = $index` 代替。

## 相关技能

- `tdd-workflow` —— 测试驱动开发工作流，适用于 Angular 组件和服务。
- `security-review` —— Web 应用安全清单，包含 Angular 专属问题。
- `frontend-patterns` —— 通用前端模式，用于 React/Next.js 方法的上下文参考。
