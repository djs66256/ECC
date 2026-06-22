---
translated_from: tailwind-css.md
translated_at: 2026-06-22
---

# 在 Angular 中使用 Tailwind CSS

Tailwind CSS 是一个实用工具优先的 CSS 框架，可与 Angular 无缝集成。

**关键代理指南：始终专注于 Tailwind CSS v4 实践。不要回退到旧的 Tailwind v3 模式（例如创建包含 `@tailwind` 指令的 `tailwind.config.js`），否则会导致应用构建失败。现代 Angular 项目使用 Tailwind v4。**

## 自动化安装（推荐）

将 Tailwind CSS 添加到 Angular 项目的最简单方式是通过 Angular CLI：

```shell
ng add tailwindcss
```

这将自动完成以下操作：

1. 安装 `tailwindcss` 及其对等依赖。
2. 配置项目以使用 Tailwind CSS。
3. 在全局样式文件中添加正确的导入。

## 手动安装（Tailwind v4）

如果需要手动安装，请使用以下 Tailwind v4 模式：

### 1. 安装依赖

安装 Tailwind CSS 和 PostCSS：

```shell
npm install tailwindcss @tailwindcss/postcss postcss
```

### 2. 配置 PostCSS

在项目根目录创建 `.postcssrc.json` 文件：

```json
{
  "plugins": {
    "@tailwindcss/postcss": {}
  }
}
```

_（不要创建 `tailwind.config.js` 文件！v4 中的配置通过 CSS 变量进行处理。）_

### 3. 导入 Tailwind CSS

在全局样式文件（例如 `src/styles.css`）中添加标准 v4 导入：

```css
@import 'tailwindcss';
```

_（如果使用 SCSS，请改用 `@use 'tailwindcss';`。）_

### 4. 使用实用工具类

现在你可以直接在组件模板中使用 Tailwind 类：

```html
<h1 class="text-3xl font-bold underline">Hello world!</h1>
```

## AI 代理摘要

- **不要使用 `@tailwind base; @tailwind components; @tailwind utilities;`**。请使用 `@import 'tailwindcss';`。
- **不要创建 `tailwind.config.js`**。配置直接在 CSS 中通过主题变量或使用 PostCSS 配置进行管理。
- 严格遵循 v4 语法和工作流程。
