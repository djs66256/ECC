---
description: 检测项目的技术栈，并利用仓库的安装清单和技术栈映射生成一份只读的 ECC 接入方案。
translated_from: project-init.md
translated_at: 2026-06-21
---

# /project-init

为当前项目创建一份安全、可审查的 ECC 接入方案。本命令应以 dry-run（只读预览）模式启动，仅在用户明确批准后才写入文件。

## 用法

```text
/project-init
/project-init --dry-run
/project-init --target claude
/project-init --target cursor
/project-init --skills continuous-learning-v2,security-review
/project-init --config ecc-install.json
```

## 安全规则

1. 默认使用 dry-run 模式。在用户批准具体方案之前，不得修改 `CLAUDE.md`、设置文件、规则、技能或安装状态。
2. 保留现有的项目指导文件。如果 `CLAUDE.md`、`.claude/settings.local.json`、`.cursor/`、`.codex/`、`.gemini/`、`.opencode/`、`.codebuddy/`、`.joycode/` 或 `.qwen/` 已存在，应先进行检查并提出合并/追加方案，而非直接覆盖。
3. 使用 ECC 的安装程序和清单工具。不得手动复制文件或克隆任意远程仓库作为安装捷径。
4. 保持权限范围最小化。任何生成的设置应与检测到的构建/测试/代码检查工具匹配，避免宽泛的 shell 访问权限。
5. 在应用任何更改之前，精确报告将要变更的内容。

## 检测输入

读取当前项目根目录，从以下文件检测技术栈信号：

- 包管理器文件：`package.json`、`package-lock.json`、`pnpm-lock.yaml`、`yarn.lock`、`bun.lockb`
- 语言清单：`pyproject.toml`、`requirements.txt`、`go.mod`、`Cargo.toml`、`pom.xml`、`build.gradle`、`build.gradle.kts`
- 框架文件：`next.config.*`、`vite.config.*`、`tailwind.config.*`、`Dockerfile`、`docker-compose.yml`
- ECC 配置：`ecc-install.json`
- 可选技术栈映射：ECC 仓库中的 `config/project-stack-mappings.json`

当 ECC 检出目录可用时，使用 `config/project-stack-mappings.json` 作为技术栈到规则/技能的参考。如果该文件不可用，则回退到已安装的 ECC 清单和用户的明确选择。

## 规划流程

1. 确定目标运行环境。默认为 `claude`，除非用户指定 `cursor`、`codex`、`gemini`、`opencode`、`codebuddy`、`joycode` 或 `qwen`。
2. 从项目文件检测技术栈，并为每项匹配展示证据。
3. 解析出最小的实用 ECC 方案：
   - 项目包含 `ecc-install.json`：`node scripts/install-plan.js --config ecc-install.json --json`
   - 用户指定了 profile：`node scripts/install-plan.js --profile <profile> --target <target> --json`
   - 用户指定了技能：`node scripts/install-plan.js --skills <skill-ids> --target <target> --json`
   - 仅检测到语言技术栈：使用该语言名称的传统语言安装 dry-run
4. 在写入前执行 dry-run 应用命令：

```bash
node scripts/install-apply.js --target <target> --dry-run --json <language-or-profile-args>
```

5. 总结检测到的技术栈、选定的模块/组件/技能、目标路径、跳过的未支持模块以及将要变更的文件。
6. 在应用非 dry-run 命令之前征求用户批准。

## 输出约定

返回以下内容：

1. 检测到的技术栈证据
2. 建议的目标运行环境
3. 使用的精确 dry-run 命令
4. 批准后执行的确切应用命令
5. 将要创建或变更的文件/目录
6. 关于现有文件、宽泛权限、缺失脚本或不支持目标的警告

## CLAUDE.md 指导

如果用户需要一个 `CLAUDE.md` 起始文件，请将其与安装方案分开生成，并保持最小化：

- 构建命令（如检测到）
- 测试命令（如检测到）
- 代码检查/类型检查命令（如检测到）
- 开发服务器命令（如检测到）
- 来自现有 package 脚本或清单的仓库特定说明

绝不替换现有的 `CLAUDE.md`，除非展示 diff 并获得批准。

## 相关参考

- `config/project-stack-mappings.json`：技术栈到表现层提示的映射
- `scripts/install-plan.js`：确定性方案解析
- `scripts/install-apply.js`：dry-run 与应用操作
- `/ecc-guide`：安装前的交互式功能探索
