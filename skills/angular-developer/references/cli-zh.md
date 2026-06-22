# 面向 Agent 的 Angular CLI 指南

Angular CLI（`ng`）是管理 Angular 工作区的首要工具。在修改项目结构或添加 Angular 特定依赖时，始终优先使用 CLI 命令，而非手动创建文件或使用通用 `npm` 命令。

## 1. 管理依赖

处理 Angular 库时**始终使用 `ng add`** 而非 `npm install`。`ng add` 不仅安装包，还会运行初始化示意图（schematic）（例如，配置 `angular.json`、更新根提供者）。

```bash
ng add @angular/material
ng add tailwindcss
ng add @angular/fire
```

更新应用及其依赖项（此操作会自动运行代码迁移）：

```bash
ng update @angular/core@<latest or specific version> @angular/cli<latest or specific version>
```

## 2. 生成代码（`ng generate` 或 `ng g`）

始终使用 CLI 生成代码，以确保其符合 Angular 标准并自动更新必要的配置文件。

| 目标       | 命令                    | 说明                                                                                             |
| :--------- | :---------------------- | :----------------------------------------------------------------------------------------------- |
| 组件 (Component)    | `ng g c path/to/name` | 生成一个组件。如果需要，使用 `--inline-style`（`-s`）或 `--inline-template`（`-t`）。 |
| 服务 (Service)      | `ng g s path/to/name` | 生成一个 `@Injectable({providedIn: 'root'})` 服务。                                               |
| 指令 (Directive)    | `ng g d path/to/name` | 生成一个指令。                                                                                    |
| 管道 (Pipe)         | `ng g p path/to/name` | 生成一个管道。                                                                                    |
| 守卫 (Guard)        | `ng g g path/to/name` | 生成一个函数式路由守卫。                                                                         |
| 环境 (Environments) | `ng g environments`   | 搭建 `src/environments/` 目录并更新 `angular.json` 中的文件替换配置。                             |

_注意：没有用于生成单个路由定义的命令。请先生成组件，然后手动将其添加到 `app.routes.ts` 的 `Routes` 数组中。_

## 3. 开发服务器与代理

启动带有热模块替换（HMR）的本地开发服务器：

```bash
ng serve
```

### 后端 API 代理

在开发过程中代理 API 请求（例如，将 `/api` 重路由到本地 Node 服务器）：

1. 创建 `src/proxy.conf.json`：
   ```json
   {
     "/api/**": {"target": "http://localhost:3000", "secure": false}
   }
   ```
2. 更新 `angular.json` 中 `serve` 目标下的配置：
   ```json
   "serve": {
     "builder": "@angular/build:dev-server",
     "options": { "proxyConfig": "src/proxy.conf.json" }
   }
   ```

## 4. 构建应用

将应用编译到输出目录（默认：`dist/<project-name>/browser`）。现代 Angular 使用 `@angular/build:application` 构建器（基于 esbuild）。

```bash
ng build
```

- `ng build` 默认使用生产配置，该配置启用了预先编译（AOT）、代码压缩和摇树优化（tree-shaking）。
- 使用 `--configuration` 指定 `angular.json` 中定义的特定配置：`ng build --configuration=staging`。

## 5. 测试

- **单元测试**：运行 `ng test` 通过已配置的测试运行器（如 Karma 或 Vitest）执行单元测试。
- **端到端（E2E）**：运行 `ng e2e`。如果未配置 E2E 框架，CLI 将提示安装一个（Cypress、Playwright、Puppeteer 等）。

## 6. 部署

要部署应用，必须首先添加部署构建器，然后运行部署命令：

```bash
# Firebase 示例
ng add @angular/fire
ng deploy
```
