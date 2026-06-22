---
name: angular-developer
description: 生成 Angular 代码并提供架构指导。在创建项目、组件或服务时触发，或用于响应式编程（signals、linkedSignal、resource）、表单、依赖注入、路由、SSR、无障碍（ARIA）、动画、样式（组件样式、Tailwind CSS）、测试或 CLI 工具方面的最佳实践。
metadata:
  origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-22
---

# Angular 开发者指南

## 何时激活

- 在任何 Angular 项目或代码库中工作
- 创建或搭建新的 Angular 项目、应用或库
- 生成组件、服务、指令、管道、守卫或解析器
- 使用 Angular Signals、`linkedSignal` 或 `resource` 实现响应式编程
- 处理 Angular 表单（Signal 表单、响应式表单或模板驱动表单）
- 设置依赖注入、路由、懒加载或路由守卫
- 添加无障碍（ARIA）、动画或组件样式
- 编写或调试 Angular 特定测试（单元测试、组件 Harness、E2E）
- 配置 Angular CLI 工具或 Angular MCP 服务器

1. 在提供指导前，务必分析项目的 Angular 版本，因为最佳实践和可用功能在不同版本间可能有显著差异。如果使用 Angular CLI 创建新项目，除非用户提示，否则不要指定版本。

2. 生成代码时，遵循 Angular 的风格指南和最佳实践，以确保可维护性和性能。使用 Angular CLI 搭建组件、服务、指令、管道和路由，以保证一致性。

3. 生成代码后，运行 `ng build` 确保没有构建错误。如果有错误，分析错误信息并在继续之前修复它们。不要跳过此步骤，因为它对于确保生成的代码正确且功能正常至关重要。

## 创建新项目

如果用户未提供指导，创建新 Angular 项目时使用以下默认值：

1. 除非用户另有指定，否则使用最新的稳定版 Angular。
2. 仅在目标 Angular 版本支持时，新项目优先使用 Signal Forms。了解更多](references/signal-forms.md)

**`ng new` 的执行规则：**
当被要求创建新 Angular 项目时，必须通过以下严格步骤确定正确的执行命令：

**步骤 1：检查用户是否明确指定了版本。**

- **如果**用户请求特定版本（例如 Angular 15），绕过本地安装，严格使用 `npx`。
- **命令：** `npx @angular/cli@<requested_version> new <project-name>`

**步骤 2：检查现有的 Angular 安装。**

- **如果**没有请求特定版本，在终端中运行 `ng version` 检查 Angular CLI 是否已安装在系统上。
- **如果**命令成功执行并返回已安装的版本，直接使用本地/全局安装。
- **命令：** `ng new <project-name>`

**步骤 3：回退到最新版本。**

- **如果**没有请求特定版本**且** `ng version` 命令失败（表示不存在 Angular 安装），必须使用 `npx` 获取最新版本。
- **命令：** `npx @angular/cli@latest new <project-name>`

## 组件

处理 Angular 组件时，根据任务参考以下文档：

- **基础**：结构、元数据、核心概念和模板控制流（@if、@for、@switch）。阅读 [components.md](references/components.md)
- **输入**：基于 Signal 的输入、转换和 model 输入。阅读 [inputs.md](references/inputs.md)
- **输出**：基于 Signal 的输出和自定义事件最佳实践。阅读 [outputs.md](references/outputs.md)
- **宿主元素**：宿主绑定和属性注入。阅读 [host-elements.md](references/host-elements.md)

如果以上参考资料未能提供足够的文档，请阅读 `https://angular.dev/guide/components` 上的文档。

## 响应式编程与数据管理

管理状态和数据响应性时，使用 Angular Signals 并参考以下文档：

- **Signals 概述**：核心 signal 概念（`signal`、`computed`）、响应式上下文和 `untracked`。阅读 [signals-overview.md](references/signals-overview.md)
- **依赖状态（`linkedSignal`）**：创建链接到源 signal 的可写状态。阅读 [linked-signal.md](references/linked-signal.md)
- **异步响应式（`resource`）**：将异步数据直接获取到 signal 状态中。阅读 [resource.md](references/resource.md)
- **副作用（`effect`）**：日志记录、第三方 DOM 操作（`afterRenderEffect`）以及何时**不**应使用 effect。阅读 [effects.md](references/effects.md)

## 表单

在新应用中，大多数情况下**优先使用 Signal 表单**。做出表单决策时，分析项目并考虑以下指导：

- 如果应用版本支持 Signal Forms 且这是一个新表单，**优先使用 Signal 表单**。
- 对于较旧的应用程序或现有表单，匹配应用程序当前的表单策略。

- **Signal 表单**：使用 signals 管理表单状态。阅读 [signal-forms.md](references/signal-forms.md)
- **模板驱动表单**：适用于简单表单。阅读 [template-driven-forms.md](references/template-driven-forms.md)
- **响应式表单**：适用于复杂表单。阅读 [reactive-forms.md](references/reactive-forms.md)

## 依赖注入

在 Angular 中实现依赖注入时，遵循以下指导：

- **基础**：依赖注入概述、服务和 `inject()` 函数。阅读 [di-fundamentals.md](references/di-fundamentals.md)
- **创建和使用服务**：创建服务、`providedIn: 'root'` 选项以及注入到组件或其他服务中。阅读 [creating-services.md](references/creating-services.md)
- **定义依赖提供者**：自动与手动提供、`InjectionToken`、`useClass`、`useValue`、`useFactory` 和作用域。阅读 [defining-providers.md](references/defining-providers.md)
- **注入上下文**：`inject()` 允许的位置、`runInInjectionContext` 和 `assertInInjectionContext`。阅读 [injection-context.md](references/injection-context.md)
- **层次化注入器**：`EnvironmentInjector` 与 `ElementInjector`、解析规则、修饰符（`optional`、`skipSelf`）以及 `providers` 与 `viewProviders`。阅读 [hierarchical-injectors.md](references/hierarchical-injectors.md)

## Angular Aria

当为以下任何模式构建可访问的自定义组件时：Accordion（手风琴）、Listbox（列表框）、Combobox（组合框）、Menu（菜单）、Tabs（选项卡）、Toolbar（工具栏）、Tree（树形控件）、Grid（网格），请参考以下文档：

- **Angular Aria 组件**：构建无头、可访问的组件（Accordion、Listbox、Combobox、Menu、Tabs、Toolbar、Tree、Grid）以及设置 ARIA 属性样式。阅读 [angular-aria.md](references/angular-aria.md)

## 路由

在 Angular 中实现导航时，参考以下文档：

- **定义路由**：URL 路径、静态与动态段、通配符和重定向。阅读 [define-routes.md](references/define-routes.md)
- **路由加载策略**：立即加载与懒加载，以及上下文感知加载。阅读 [loading-strategies.md](references/loading-strategies.md)
- **使用 Outlet 显示路由**：使用 `<router-outlet>`、嵌套 outlet 和命名 outlet。阅读 [show-routes-with-outlets.md](references/show-routes-with-outlets.md)
- **导航到路由**：使用 `RouterLink` 进行声明式导航，使用 `Router` 进行编程式导航。阅读 [navigate-to-routes.md](references/navigate-to-routes.md)
- **控制路由访问（守卫）**：实现 `CanActivate`、`CanMatch` 和其他守卫以确保安全。阅读 [route-guards.md](references/route-guards.md)
- **数据解析器**：在路由激活前使用 `ResolveFn` 预取数据。阅读 [data-resolvers.md](references/data-resolvers.md)
- **路由器生命周期和事件**：导航事件的时间顺序和调试。阅读 [router-lifecycle.md](references/router-lifecycle.md)
- **渲染策略**：CSR、SSG（预渲染）和带水合（Hydration）的 SSR。阅读 [rendering-strategies.md](references/rendering-strategies.md)
- **路由过渡动画**：启用和自定义 View Transitions API。阅读 [route-animations.md](references/route-animations.md)

如果需要更深入的文档或更多上下文，请访问[官方 Angular 路由指南](https://angular.dev/guide/routing)。

## 样式与动画

在 Angular 中实现样式和动画时，参考以下文档：

- **在 Angular 中使用 Tailwind CSS**：将 Tailwind CSS 集成到 Angular 项目中。阅读 [tailwind-css.md](references/tailwind-css.md)
- **Angular 动画**：使用原生 CSS（推荐）或传统 DSL 实现动态效果。阅读 [angular-animations.md](references/angular-animations.md)
- **组件样式**：组件样式和封装的的最佳实践。阅读 [component-styling.md](references/component-styling.md)

## 测试

编写或更新测试时，根据任务参考以下文档：

- **基础**：单元测试最佳实践、异步模式和 `TestBed`。阅读 [testing-fundamentals.md](references/testing-fundamentals.md)
- **组件 Harness**：可靠组件交互的标准模式。阅读 [component-harnesses.md](references/component-harnesses.md)
- **路由测试**：使用 `RouterTestingHarness` 进行可靠的导航测试。阅读 [router-testing.md](references/router-testing.md)
- **端到端（E2E）测试**：使用 Cypress 或 Playwright 进行 E2E 测试的最佳实践。阅读 [e2e-testing.md](references/e2e-testing.md)

## 工具

使用 Angular 工具时，参考以下文档：

- **Angular CLI**：创建应用、生成代码（组件、路由、服务）、启动服务和构建。阅读 [cli.md](references/cli.md)
- **Angular MCP 服务器**：可用工具、配置和实验性功能。阅读 [mcp.md](references/mcp.md)

## 反模式

- 使用 `null` 或 `undefined` 作为 Signal 表单字段的初始值 —— 应使用 `''`、`0` 或 `[]`
- 在未调用字段的情况下访问表单字段状态标志：`form.field.valid()` —— 应使用 `form.field().valid()`
- 在目标 Angular 版本支持 Signal 表单的情况下，仍使用旧版表单 API 创建新表单
- 在 `[formField]` 输入上设置 `min`、`max`、`value`、`disabled` 或 `readonly` HTML 属性 —— 应将这些定义为 schema 规则
- 在注入上下文之外调用 `inject()` —— 必要时使用 `runInInjectionContext`
- 使用 `effect()` 处理应由 `computed()` 处理的派生状态
- 在嵌套的 `@for` 循环中引用 `$parent.$index` —— Angular 不支持 `$parent`；应使用 `let outerIdx = $index` 代替

## 相关技能

- `tdd-workflow` —— 测试驱动开发工作流，适用于 Angular 组件和服务
- `security-review` —— Web 应用安全检查清单，包括 Angular 特定注意事项
- `frontend-patterns` —— 通用前端模式，用于了解 React/Next.js 方法的上下文
