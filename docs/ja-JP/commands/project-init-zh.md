---
description: 检测项目技术栈，并使用仓库的安装清单和技术栈映射生成预演 ECC 接入规划方案。
translated_from: project-init.md
translated_at: 2026-06-21
---

# /project-init

为当前项目创建一个安全且可审查的 ECC 接入规划方案。该命令以预演模式启动，仅在用户明确批准后才写入文件。

## 使用方法

```text
/project-init
/project-init --dry-run
/project-init --target claude
/project-init --target cursor
/project-init --skills continuous-learning-v2,security-review
/project-init --config ecc-install.json
```

## 安全规则

1. 默认为预演模式。在用户批准具体规划之前，不得修改 `CLAUDE.md`、配置文件、规则、技能或安装状态。
2. 保留现有项目指导。如果 `CLAUDE.md`、`.claude/settings.local.json`、`.cursor/`、`.codex/`、`.gemini/`、`.opencode/`、`.codebuddy/`、`.joycode/` 或 `.qwen/` 已存在，检查其内容并建议合并/追加方案而非覆盖。
3. 使用 ECC 的安装器和清单工具。不要手动复制文件或克隆任意远程仓库作为安装快捷方式。
4. 保持权限最小化。生成的配置应与检测到的构建/测试/代码检查工具匹配，避免广泛的 shell 访问。
5. 在应用任何变更之前，报告具体会更改什么。

## 检测输入

读取当前项目根目录，检测以下来源的技术栈信号：

- 包管理器文件: `package.json`、`package-lock.json`、`pnpm-lock.yaml`、`yarn.lock`、`bun.lockb`
- 语言清单: `pyproject.toml`、`requirements.txt`、`go.mod`、`Cargo.toml`、`pom.xml`、`build.gradle`、`build.gradle.kts`
- 框架文件: `next.config.*`、`vite.config.*`、`tailwind.config.*`、`Dockerfile`、`docker-compose.yml`
- ECC 配置: `ecc-install.json`
- 可选的技术栈映射: ECC 仓库内的 `config/project-stack-mappings.json`

如果 ECC 检出可用，将 `config/project-stack-mappings.json` 用作技术栈到规则/技能的参考。如果文件不可用，则回退到已安装的 ECC 清单和用户明确选择。

## 规划流程

1. 识别目标框架。除非用户要求 `cursor`、`codex`、`gemini`、`opencode`、`codebuddy`、`joycode` 或 `qwen`，否则默认为 `claude`。
2. 从项目文件中检测技术栈，并显示每个匹配的证据。
3. 解析最小有用的 ECC 规划方案：
   - 项目包含 `ecc-install.json`：`node scripts/install-plan.js --config ecc-install.json --json`
   - 用户指定了配置文件：`node scripts/install-plan.js --profile <profile> --target <target> --json`
   - 用户指定了技能：`node scripts/install-plan.js --skills <skill-ids> --target <target> --json`
   - 仅检测到语言技术栈：使用这些语言名称进行旧版语言安装的预演
4. 在写入之前执行预演应用命令：

```bash
node scripts/install-apply.js --target <target> --dry-run --json <language-or-profile-args>
```

5. 汇总检测到的技术栈、选定的模块/组件/技能、目标路径、跳过的未支持模块以及将被更改的文件。
6. 在应用非预演命令之前请求批准。

## 输出约定

返回内容：

1. 检测到的技术栈证据
2. 建议的目标框架
3. 使用的具体预演命令
4. 批准后将执行的具体应用命令
5. 将要创建或更改的文件/目录
6. 关于现有文件、广泛权限、缺失脚本、不支持目标的警告

## CLAUDE.md 指南

如果用户要求 `CLAUDE.md` 入门模板，请与安装器规划方案分开生成，并保持最小化：

- 构建命令（如果检测到）
- 测试命令（如果检测到）
- 代码检查/类型检查命令（如果检测到）
- 开发服务器命令（如果检测到）
- 来自现有包脚本或清单的仓库特定备注

未显示 diff 并获得批准之前，不得替换现有的 `CLAUDE.md`。

## 相关

- `config/project-stack-mappings.json` — 技术栈到表面的提示
- `scripts/install-plan.js` — 确定性规划方案解析
- `scripts/install-apply.js` — 预演与应用操作
- `/ecc-guide` — 安装前的交互式功能发现
