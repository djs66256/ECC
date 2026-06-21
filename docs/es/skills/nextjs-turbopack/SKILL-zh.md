---
name: nextjs-turbopack
description: Next.js 16+ 与 Turbopack — 增量打包、文件系统缓存、开发速度，以及何时使用 Turbopack 而非 webpack。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# Next.js 与 Turbopack

Next.js 16+ 默认使用 Turbopack 进行本地开发：这是一个用 Rust 编写的增量打包工具，能显著加快开发服务器的启动速度和热更新速度。

## 何时使用

- **Turbopack（默认开发模式）**：用于日常开发。冷启动和 HMR 更快，尤其是在大型应用中。
- **Webpack（传统开发模式）**：仅当遇到 Turbopack 的 bug 或依赖 webpack 独有的插件时使用。通过 `--webpack`（或 `--no-turbopack`，具体取决于 Next.js 版本；请查阅你版本的文档）禁用 Turbopack。
- **生产环境**：生产构建（`next build`）的行为可能使用 Turbopack 或 webpack，具体取决于 Next.js 版本；请查阅你对应版本的 Next.js 官方文档。

适用场景：开发或调试 Next.js 16+ 应用、诊断开发启动缓慢或 HMR 问题、优化生产环境打包时使用。

## 工作原理

- **Turbopack**：Next.js 开发的增量打包工具。利用文件系统缓存使重启速度大幅提升（例如，大型项目中可达 5-14 倍）。
- **开发模式下默认使用**：从 Next.js 16 开始，`next dev` 默认使用 Turbopack 运行，除非手动禁用。
- **文件系统缓存**：重启时复用之前的工作；缓存通常位于 `.next` 目录；基本使用无需额外配置。
- **Bundle Analyzer (Next.js 16.1+)**：用于检查输出并发现重量级依赖的实验性 Bundle Analyzer；通过配置或实验性标志启用（请参阅你对应版本的 Next.js 文档）。

## 示例

### 命令

```bash
next dev
next build
next start
```

### 用法

运行 `next dev` 使用 Turbopack 进行本地开发。使用 Bundle Analyzer（参阅 Next.js 文档）优化代码分割 (code-splitting) 并移除大型依赖。尽可能优先使用 App Router 和服务器组件 (Server Components)。

## 中间件文件命名

Next.js 16 引入了 `proxy.ts` 作为中间件文件名，取代了之前的 `middleware.ts` 约定：

- **Next.js 16+**：在项目根目录使用 `proxy.ts`
- **Next.js 16 之前的版本**：在项目根目录使用 `middleware.ts`

文件名的更改与 **Next.js 版本**相关，而与所使用的打包工具（Turbopack 或 webpack）无关。请始终查阅你所使用版本的官方文档。

**不要在 Next.js 16 项目中标记 `proxy.ts` 为命名错误或缺失的中间件文件。** 该文件是正确的且是有意为之。建议重命名为 `middleware.ts` 将会破坏中间件的执行。

## 最佳实践

- 保持使用较新的 Next.js 16.x 版本，以获得稳定的 Turbopack 和缓存行为。
- 如果开发速度缓慢，请确保正在使用 Turbopack（默认），并且缓存没有被不必要地清除。
- 对于生产环境中的打包体积 (bundle size) 问题，请使用适用于你版本的 Next.js 官方打包分析工具。
