---
paths:
  - "**/nuxt.config.*"
  - "**/server/**/*.ts"
  - "**/pages/**"
  - "**/layouts/**"
  - "**/middleware/**"
translated_from: testing.md
translated_at: 2026-06-22
---

# Nuxt 测试

> 本文件以 Nuxt 特定内容扩展 [common/testing.md](../common/testing.md)。

包：`@nuxt/test-utils`。单元测试和组件测试以 Vitest 优先，内置 Playwright 浏览器 E2E 支持。nuxt-vitest 和 vitest-environment-nuxt 已被取代并整合到其中。

## 设置

- 安装开发依赖：`@nuxt/test-utils vitest @vue/test-utils happy-dom playwright-core`。
- 配置：从 `@nuxt/test-utils/config` 使用 `defineVitestConfig({ test: { environment: 'nuxt' } })`。对多项目（分离的单元 / nuxt / e2e 环境）使用 `defineVitestProject`。
- 将 `@nuxt/test-utils/module` 添加到 `nuxt.config`。通过 `// @vitest-environment nuxt` 实现按文件选择加入。

## 运行时辅助函数

从 `@nuxt/test-utils/runtime` 导入。

- `mountSuspended(component, opts)` 在 Nuxt 环境中挂载组件，支持异步 setup 和插件注入（接受 `@vue/test-utils` 挂载选项及 `route`）。
- `renderSuspended(component, opts)` 是 Testing Library 变体（需要 `@testing-library/vue`）。
- `mockNuxtImport(name, factory)` 模拟自动导入（例如 `useState`）。每个文件每个导入仅一次，使用 `vi.hoisted()`。
- `mockComponent(name, factory)` 按 PascalCase 名称或路径模拟组件。
- `registerEndpoint(path, handler|opts)` 模拟 Nitro 端点，用于测试服务端路由或桩模拟后端。支持 method 和 `once`。

## E2E 辅助函数

从 `@nuxt/test-utils/e2e` 导入。

- 在 describe 块内使用 `await setup({ rootDir, server, browser, ... })`（管理 beforeAll/afterAll）。
- 然后使用 `$fetch(url)`（渲染后的 HTML）、`fetch(url)`（响应对象）、`url(path)`（带端口的完整 URL）、`createPage(url)`（Playwright）。
- Playwright 集成：从 `@nuxt/test-utils/playwright` 导入 `expect` / `test`。

## 测试内容与方式

- 组合式函数 (Composables)：使用 `mockNuxtImport` 模拟自动导入，通过 `mountSuspended` 挂载宿主组件，以在 Nuxt 运行时中执行 `useState` / `useFetch`。
- 服务端路由：使用 `registerEndpoint` 进行桩模拟，或通过 e2e 的 `$fetch` / `fetch` 对接真实 Nitro 服务器。

## 参考

- ECC 技能：`nuxt4-patterns`、`e2e-testing`、`vite-patterns`。
- [Nuxt 测试文档](https://nuxt.com/docs/getting-started/testing)
- [@nuxt/test-utils npm 包](https://www.npmjs.com/package/@nuxt/test-utils)
