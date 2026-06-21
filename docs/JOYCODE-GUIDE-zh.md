# JoyCode 适配器指南 (JoyCode Adapter Guide)

JoyCode 可以通过选择性安装器来使用 ECC。该适配器将 ECC 共享的命令、代理、技能以及扁平化规则安装到项目本地的 `.joycode/` 目录中。

## 安装

预览安装计划：

```bash
node scripts/install-plan.js --target joycode --profile full
```

将其应用到当前项目：

```bash
node scripts/install-apply.js --target joycode --profile full
```

如需更小的安装体积，可以显式选择模块：

```bash
node scripts/install-apply.js --target joycode --modules rules-core,commands-core,workflow-quality
```

## 目录结构

项目适配器将受管理的文件写入以下路径：

```text
.joycode/
  agents/
  commands/
  rules/
  skills/
  mcp-configs/
  scripts/
  ecc-install-state.json
```

规则被扁平化为带命名空间前缀的文件名，因此 JoyCode 项目不会收到嵌套的规则目录（例如 `rules/common/coding-style.md`）。命令、代理和技能保持与 ECC 其他位置相同的结构。
完整配置还包括共享的 MCP 和设置辅助文件，供其他 ECC 项目本地适配器使用。

## 卸载

使用 ECC 的受管卸载路径，而非手动删除文件：

```bash
node scripts/uninstall.js --target joycode
```

卸载命令会读取 `.joycode/ecc-install-state.json`，仅删除 ECC 安装的文件。用户自行创建的 JoyCode 文件将得以保留。

## 来源 PR

该适配器从已过时的 PR #1429 中提取了有用的项目本地 JoyCode 意图，同时用 ECC 当前的安装状态和卸载机制替换了独立的 shell 安装器。
