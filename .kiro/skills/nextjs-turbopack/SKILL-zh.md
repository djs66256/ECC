---
name: nextjs-turbopack
description: Next.js 16+ 与 Turbopack — 增量式打包、文件系统缓存、开发速度，以及何时使用 Turbopack 与 webpack
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# Next.js 与 Turbopack

Next.js 16+ 在本地开发中默认使用 Turbopack：这是一个用 Rust 编写的增量式打包工具，能够显著提升开发启动速度和热更新速度。

## 适用场景

- **Turbopack（默认开发模式）**：日常开发使用。冷启动和 HMR 更快，特别是在大型应用中。
- **Webpack（传统开发模式）**：仅在遇到 Turbopack 的 Bug，或在开发环境中依赖 webpack 独有的插件时使用。通过 `--webpack` 参数禁用（或根据你的 Next.js 版本使用 `--no-turbopack`；请查阅对应版本的文档）。
- **生产构建**：生产环境构建行为（`next build`）可能使用 Turbopack 或 webpack，具体取决于 Next.js 版本；请查阅对应版本的官方文档。

适用于：开发或调试 Next.js 16+ 应用、诊断开发启动缓慢或 HMR 问题、优化生产构建产物。

## 工作原理

- **Turbopack**：Next.js 开发环境的增量式打包工具。利用文件系统缓存，重启速度大幅提升（大型项目可达 5–14 倍）。
- **开发环境默认启用**：从 Next.js 16 开始，`next dev` 默认使用 Turbopack 运行，除非手动禁用。
- **文件系统缓存**：重启时复用之前的编译结果；缓存通常位于 `.next` 目录下；基本使用无需额外配置。
- **Bundle Analyzer（Next.js 16.1+）**：实验性的 Bundle Analyzer（打包分析器），用于检查构建产物并发现体积较大的依赖；通过配置或实验性标志启用（请查阅对应版本的 Next.js 文档）。

## 示例

### 命令

```bash
next dev
next build
next start
```

### 使用方式

运行 `next dev` 进行本地开发（使用 Turbopack）。使用 Bundle Analyzer（打包分析器，参见 Next.js 文档）优化代码拆分并精简大型依赖。尽可能优先使用 App Router 和 Server Components（服务端组件）。

## 中间件文件命名

Next.js 16 引入了 `proxy.ts` 作为中间件文件名，取代了之前的 `middleware.ts` 约定：

- **Next.js 16+**：在项目根目录使用 `proxy.ts`
- **Next.js 16 之前**：在项目根目录使用 `middleware.ts`

文件名变更与 **Next.js 版本**相关，而与使用哪个打包工具（Turbopack 或 webpack）无关。请务必查阅你所审查版本的官方文档。

**不要在 Next.js 16 项目中将 `proxy.ts` 标记为命名错误或缺失的中间件文件。** 该文件名是正确的且是有意为之。建议重命名为 `middleware.ts` 将导致中间件无法执行。

参考： [Next.js proxy 文档](https://nextjs.org/docs/app/getting-started/proxy)

## 最佳实践

- 使用较新的 Next.js 16.x 版本以获得稳定的 Turbopack 和缓存行为。
- 如果开发速度较慢，请确保你正在使用 Turbopack（默认）且缓存未被不必要地清除。
- 对于生产构建包体积问题，请使用对应版本官方的 Next.js 打包分析工具。
