---
description: 创建多模型实现计划，不修改生产代码。
translated_from: multi-plan.md
translated_at: 2026-06-21
---

# Plan - 多模型协作规划

多模型协作规划 - 上下文检索 + 双模型分析 → 生成逐步实现计划。

$ARGUMENTS

---

## 核心协议

- **仅限规划**：此命令允许读取上下文并写入 `.claude/plan/*` 计划文件，但**绝不修改生产代码**
- **代码主权**：外部模型**对文件系统零写入权限**，所有修改由 Claude 执行
- **强制并行**：对 Codex/Gemini 的调用必须使用 `run_in_background: true`

---

## 执行流程

**规划任务**：$ARGUMENTS

### 阶段 1：完整上下文检索

`[模式：调研]`

1. **提示词优化**（如果 MCP ace-tool 可用）
2. **上下文检索**：获取相关类、函数和变量的完整定义和签名
3. **完整性验证**：如果需求仍存在歧义，**必须**向用户提出引导性问题

### 阶段 2：多模型协作分析

`[模式：分析]`

**并行调用** Codex 和 Gemini：

1. **Codex 后端分析**：技术可行性、架构影响、性能考量
2. **Gemini 前端分析**：UI/UX 影响、用户体验、视觉设计

**保存 SESSION_ID**（`CODEX_SESSION` 和 `GEMINI_SESSION`）。

**交叉验证**：
1. 识别共识（强信号）
2. 识别分歧（需权衡）
3. 互补优势：后端逻辑遵循 Codex，前端设计遵循 Gemini

### 阶段 2：生成实现计划（Claude 最终版本）

综合两个分析，生成**逐步实现计划**：

```markdown
## Plan de Implementación: <Nombre de Tarea>

### Tipo de Tarea
- [ ] Frontend (→ Gemini)
- [ ] Backend (→ Codex)
- [ ] Fullstack (→ Paralelo)

### Solución Técnica
<Solución óptima sintetizada del análisis de Codex + Gemini>

### Pasos de Implementación
1. <Paso 1> - Entregable esperado
2. <Paso 2> - Entregable esperado
...

### Archivos Clave
| Archivo | Operación | Descripción |
|---------|-----------|-------------|
| ruta/al/archivo.ts:L10-L50 | Modificar | Descripción |

### SESSION_ID (para uso de /ccg:execute)
- CODEX_SESSION: <session_id>
- GEMINI_SESSION: <session_id>
```

### 阶段 2 结束：提交计划（不执行）

**`/ccg:plan` 的职责在此结束**：

1. 向用户展示完整计划
2. 将计划保存到 `.claude/plan/<功能名称>.md`
3. 请求用户审阅

**绝对禁止**：
- 询问"是/否"后自行执行（执行是 `/ccg:execute` 的职责）
- 任何对生产代码的写入操作
- 自动调用 `/ccg:execute` 或任何实现操作

---

## 关键规则

1. **仅规划，不实现** – 此命令不执行任何代码变更
2. **无是/否提示** – 仅展示计划，让用户决定后续步骤
3. **信任规则** – 后端遵循 Codex，前端遵循 Gemini
4. 外部模型**对文件系统零写入权限**
5. **SESSION_ID 交接** – 计划必须在末尾包含 `CODEX_SESSION` / `GEMINI_SESSION`
