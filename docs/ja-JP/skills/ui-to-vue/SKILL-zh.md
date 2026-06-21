---
name: ui-to-vue
description: 用于将 UI 截图或设计导出批量转换为 Vue 3 组件。支持 Vant、Element Plus 和 Ant Design Vue。
origin: community
translated_from: SKILL.md
translated_at: 2026-06-21
---

# UI To Vue

将 UI 设计截图批量转换为 Vue 3 Composition API 组件代码。

## 使用时机

- 用户提供设计截图或设计导出图片目录时。
- 目标应用程序使用 Vue 3 时。
- 用户希望首次转换页面组件、共享组件和路由配置时。
- 用户指定 Vant、Element Plus 或 Ant Design Vue 作为组件库时。

## 不使用时机

- 用户只有一张截图，且希望生成特定组件时。
- 目标项目不是 Vue 时。
- 设计需要详细的交互逻辑、数据流或无障碍审查时。
- 截图中包含无法发送给外部模型 API 的私密客户数据时。

## 输入

使用按模块和页面状态对截图进行分组后的目录作为输入。

支持的截图输出目录名称：`assets`、`icons`、`sprites`、`cut`、`images`、`cut-images`。

## 转换模型

- 页面分组：将表示列表、详情、表单、加载或空状态的相关截图合并为一个页面组件。
- UI 库映射：尽可能将原生视觉元素映射到 Vant、Element Plus 或 Ant Design Vue 组件。
- 截图资源优先级：优先使用页面级资源，其次是模块级，最后是全局共享资源。
- 组件提取：重复出现的 UI 区域出现两次以上时，提取为共享组件。

## CLI 使用方法

不依赖全局二进制文件，使用 `npx` 运行转换器以确保文档中的命令正常工作：

```bash
export DASHSCOPE_API_KEY=your_key
npx ui-to-vue-converter@1.0.2 --input ./screenshots --ui vant --output ./src
```

## 选项

| 选项 | 说明 | 默认值 |
| --- | --- | --- |
| `--input` | 设计图片目录 | `./screenshots` |
| `--ui` | UI 库：`vant`、`element-plus` 或 `antd-vue` | `vant` |
| `--output` | 输出目录 | `./src` |
| `--config` | 配置文件路径 | `./.ui-to-vue.config.json` |

## 安全与隐私

- 将设计截图视为可能被发送到外部模型 API 的源素材。
- 未经许可，不要在私密客户设计上运行此流程。
- 在可重现的工作流中，固定转换器的版本，不要使用 `@latest`。
- 提交前审查生成的 Vue 代码。
- 不要提交 `.ui-to-vue.config.json`、API 密钥、生成的密钥或客户截图。

## 输出审查清单

- [ ] 页面组件已生成在 `views/` 或所选输出目录下。
- [ ] 重复的 UI 区域仅在复用明确时提取到 `components/` 中。
- [ ] 路由器输出与目标项目的路由风格兼容。
- [ ] 生成的组件一致地使用所要求的 UI 库。
- [ ] 生成的 CSS 单位与设计的基准一致。
- [ ] 代码通过了项目的格式化工具、代码检查工具、类型检查器和构建。
- [ ] 提交前已审查占位符文案、模拟数据和生成的资源。

## 故障排查

| 问题 | 检查项 |
| --- | --- |
| `401` 或认证错误 | 确认运行命令的 shell 中已设置 `DASHSCOPE_API_KEY`。 |
| `command not found: ui-to-vue` | 使用 `npx ui-to-vue-converter@1.0.2` 格式，或全局安装该包。 |
| 截图资源被忽略 | 确认资源目录名称受支持，并且嵌套在对应的页面或模块目录下。 |
| 组件忽略了所要求的 UI 库 | 使用明确的 `--ui` 值重新运行，并检查生成的导入语句。 |
| 生成布局的尺寸异常 | 确认截图导出宽度与目标库的基准宽度一致。 |

## 参考

- npm 包：`ui-to-vue-converter`
