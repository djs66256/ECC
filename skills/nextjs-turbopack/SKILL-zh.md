---
name: nextjs-turbopack
description: Next.js 16+ 与 Turbopack — 增量打包、文件系统缓存、开发速度，以及何时使用 Turbopack 与 webpack 的对比
translated_from: "community"
translated_at: "2026-06-22"
metadata:
  origin: ECC
---

# Next.js 和 Turbopack

Next.js 16+ 默认使用 Turbopack 进行本地开发：这是一个用 Rust 编写的增量打包器，可显著提升开发启动速度和热更新性能。

## 何时使用

- **Turbopack（默认开发模式）**：用于日常开发。冷启动和 HMR 更快，尤其是在大型应用中。
- **Webpack（传统开发模式）**：仅当遇到 Turbopack 的 bug 或依赖仅 webpack 支持的插件时使用。通过 `--webpack` 参数禁用（或 `--no-turbopack`，具体取决于 Next.js 版本；请查阅对应版本的文档）。
- **生产环境**：生产构建行为（`next build`）可能使用 Turbopack 或 webpack，具体取决于 Next.js 版本；请查阅对应版本的官方 Next.js 文档。

适用场景：开发或调试 Next.js 16+ 应用、诊断开发启动缓慢或 HMR 问题、优化生产构建产物时使用。

## 工作原理

- **Turbopack**：Next.js 开发的增量打包器。利用文件系统缓存，使重启速度大幅提升（例如在大型项目中提升 5–14 倍）。
- **开发模式默认启用**：从 Next.js 16 开始，`next dev` 默认使用 Turbopack 运行，除非显式禁用。
- **文件系统缓存**：重启时复用之前的工作成果；缓存通常位于 `.next` 目录下；基本使用无需额外配置。
- **打包分析器（Next.js 16.1+）**：实验性的 Bundle Analyzer，用于检查输出内容并发现体积较大的依赖；通过配置或实验性标志启用（请查阅对应版本的 Next.js 文档）。

## 示例

### 命令

```bash
next dev
next build
next start
```

### 使用方式

运行 `next dev` 进行本地开发（使用 Turbopack）。使用 Bundle Analyzer（参见 Next.js 文档）优化代码分割并精简体积较大的依赖。尽可能使用 App Router 和服务端组件。

## 中间件文件命名

Next.js 16 引入 `proxy.ts` 作为中间件文件名，取代了旧版的 `middleware.ts` 约定：

- **Next.js 16+**：在项目根目录使用 `proxy.ts`
- **Next.js 16 之前**：在项目根目录使用 `middleware.ts`

文件名变更与 **Next.js 版本** 相关，而非与使用的打包器（Turbopack 或 webpack）有关。始终查阅你所使用版本的官方文档。

**在 Next.js 16 项目中，不要将 `proxy.ts` 标记为命名错误或缺失的中间件文件。** 该文件名是正确的且是有意为之。建议重命名为 `middleware.ts` 将导致中间件执行失败。

参考文档：[Next.js proxy 文档](https://nextjs.org/docs/app/getting-started/proxy)

## 最佳实践

- 使用最新的 Next.js 16.x 版本，以获得稳定的 Turbopack 和缓存行为。
- 如果开发速度较慢，请确保使用的是 Turbopack（默认）并且没有不必要地清除缓存。
- 对于生产环境构建体积问题，请使用适合你版本的官方 Next.js 构建分析工具。
