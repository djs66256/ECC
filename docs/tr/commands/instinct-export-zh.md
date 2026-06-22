---
name: instinct-export
description: 将 Instincts 从项目/全局范围导出到文件
command: /instinct-export
translated_from: instinct-export.md
translated_at: 2026-06-22
---

# Instinct Export 命令

将 Instincts 导出为可共享的格式。适用于以下场景：
- 与团队成员分享
- 迁移到新机器
- 贡献到项目约定中

## 使用方式

```
/instinct-export                           # 导出所有个人 instincts
/instinct-export --domain testing          # 仅导出 testing 领域的 instincts
/instinct-export --min-confidence 0.7      # 仅导出高置信度的 instincts
/instinct-export --output team-instincts.yaml
/instinct-export --scope project --output project-instincts.yaml
```

## 步骤

1. 检测当前项目上下文
2. 按选定范围加载 instincts：
   - `project`：仅当前项目
   - `global`：仅全局
   - `all`：项目 + 全局合并（默认）
3. 应用过滤器（`--domain`、`--min-confidence`）
4. 以 YAML 格式写入文件（若未提供输出路径，则输出到 stdout）

## 输出格式

生成一个 YAML 文件：

```yaml
# Instincts Export
# Generated: 2025-01-22
# Source: personal
# Count: 12 instincts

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

# Prefer Functional Style

## Action
Use functional patterns over classes.
```

## 选项

- `--domain <name>`：仅导出指定领域
- `--min-confidence <n>`：最低置信度阈值
- `--output <file>`：输出文件路径（省略时打印到 stdout）
- `--scope <project|global|all>`：导出范围（默认：`all`）
