---
name: instinct-export
description: 将项目范围/全局的本能（instincts）导出到文件
command: /instinct-export
translated_from: instinct-export.md
translated_at: 2026-06-21
---

# Instinct Export 命令

将本能（instincts）导出为可共享的格式。适用于：
- 与团队成员分享
- 迁移到新机器
- 贡献项目约定

## 用法

```
/instinct-export                           # 导出所有个人本能
/instinct-export --domain testing          # 仅导出测试领域的本能
/instinct-export --min-confidence 0.7      # 仅导出高置信度的本能
/instinct-export --output team-instincts.yaml
/instinct-export --scope project --output project-instincts.yaml
```

## 操作步骤

1. 检测当前项目上下文
2. 按所选范围加载本能：
   - `project`：仅当前项目
   - `global`：仅全局
   - `all`：项目 + 全局合并（默认）
3. 应用过滤器（`--domain`、`--min-confidence`）
4. 将导出内容以 YAML 格式写入文件（若未提供输出路径，则输出到 stdout）

## 输出格式

创建一个 YAML 文件：

```yaml
# Instinct 导出
# 生成日期：2025-01-22
# 来源：personal
# 数量：12 个本能

---
id: prefer-functional-style
trigger: "when writing new functions"
confidence: 0.8
domain: code-style
source: session-observation
scope: project
project_id: a1b2c3d4e5f6
project_name: my-app
---

# 偏好函数式风格

## 操作
使用函数式模式而非类。
```

## Flags

- `--domain <名称>`：仅导出指定的领域
- `--min-confidence <n>`：最低置信度阈值
- `--output <文件>`：输出文件路径（省略时打印到 stdout）
- `--scope <project|global|all>`：导出范围（默认：`all`）
