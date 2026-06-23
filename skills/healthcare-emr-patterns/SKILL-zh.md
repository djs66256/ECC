---
name: healthcare-emr-patterns
description: 适用于医疗应用的 EMR/EHR 开发模式。涵盖临床安全、就诊工作流、处方生成、临床决策支持系统集成以及面向无障碍的医疗数据录入 UI。
metadata:
  origin: Health1 Super Speciality Hospitals — contributed by Dr. Keyur Patel
version: "1.0.0"
translated_from: healthcare-emr-patterns/SKILL.md
translated_at: 2026-06-22
---

# 医疗 EMR 开发模式 (Healthcare EMR Development Patterns)

构建电子病历 (EMR, Electronic Medical Record) 和电子健康档案 (EHR, Electronic Health Record) 系统的模式。以患者安全、临床准确性和医生工作效率为优先考量。

## 何时使用 (When to Use)

- 构建患者就诊工作流（主诉、检查、诊断、处方）
- 实现临床笔记功能（结构化文本 + 自由文本 + 语音转文字）
- 设计配药/用药模块，包含药物相互作用检查
- 集成临床决策支持系统 (CDSS, Clinical Decision Support System)
- 构建带参考范围高亮显示的检验结果展示界面
- 实现临床数据的审计追踪 (audit trail)
- 设计适用于医疗场景的无障碍 UI，用于临床数据录入

## 工作原理 (How It Works)

### 患者安全优先 (Patient Safety First)

每一项设计决策都必须接受以下问题的检验："这会伤害患者吗？"

- 药物相互作用 (drug interactions) **必须**发出警报，不能静默通过
- 异常的检验值 (lab values) **必须**以视觉方式标记
- 危急生命体征 (critical vitals) **必须**触发上报工作流
- 任何临床数据的修改都必须有审计追踪

### 单页就诊流程 (Single-Page Encounter Flow)

临床就诊流程应在单个页面上垂直滚动，无需切换标签页：

```
Patient Header (sticky — always visible)
├── Demographics, allergies, active medications
│
Encounter Flow (vertical scroll)
├── 1. Chief Complaint (structured templates + free text)
├── 2. History of Present Illness
├── 3. Physical Examination (system-wise)
├── 4. Vitals (auto-trigger clinical scoring)
├── 5. Diagnosis (ICD-10/SNOMED search)
├── 6. Medications (drug DB + interaction check)
├── 7. Investigations (lab/radiology orders)
├── 8. Plan & Follow-up
└── 9. Sign / Lock / Print
```

### 智能模板系统 (Smart Template System)

```typescript
interface ClinicalTemplate {
  id: string;
  name: string;             // e.g., "Chest Pain"
  chips: string[];          // clickable symptom chips
  requiredFields: string[]; // mandatory data points
  redFlags: string[];       // triggers non-dismissable alert
  icdSuggestions: string[]; // pre-mapped diagnosis codes
}
```

任何模板中的红色警戒标志 (red flags) 都必须触发可见的、不可关闭的警报 (non-dismissable alert) —— 而不是一条 toast 通知。

### 用药安全模式 (Medication Safety Pattern)

```
User selects drug
  → Check current medications for interactions
  → Check encounter medications for interactions
  → Check patient allergies
  → Validate dose against weight/age/renal function
  → If CRITICAL interaction: BLOCK prescribing entirely
  → Clinician must document override reason to proceed past a block
  → If MAJOR interaction: display warning, require acknowledgment
  → Log all alerts and override reasons in audit trail
```

危急相互作用 (critical interactions) **默认阻止开药**。临床医生必须明确覆盖 (override)，并在审计追踪中记录理由。系统绝不允许静默通过任何危急相互作用。

### 锁定就诊模式 (Locked Encounter Pattern)

临床就诊记录一旦签署：
- 不允许编辑 —— 只能添加附记 (addendum，一条独立但关联的记录)
- 原始记录和附记都会显示在患者时间线上
- 审计追踪记录谁签署、何时签署以及所有附记记录

### 临床数据的 UI 模式 (UI Patterns for Clinical Data)

**生命体征显示：** 当前值带正常范围高亮（绿/黄/红），与前次值对比的趋势箭头，临床评分自动计算（NEWS2、qSOFA），内联显示上报指导。

**检验结果显示：** 正常范围高亮，与前次值对比，危急值用不可关闭的警报提示，记录采集/分析时间戳，待处理医嘱显示预计周转时间。

**处方 PDF：** 一键生成，包含患者人口统计信息、过敏史、诊断、药品详情（通用名 + 品牌名、剂量、给药途径、频率、疗程）、临床医生签名栏。

### 医疗场景的无障碍设计 (Accessibility for Healthcare)

医疗 UI 的要求比普通 Web 应用更严格：
- 最低 4.5:1 对比度（符合 WCAG (Web Content Accessibility Guidelines, 网页内容无障碍指南) AA 标准）—— 临床医生在多种光线条件下工作
- 大尺寸触摸目标（最小 44x44px）—— 适用于戴手套或匆忙操作
- 键盘导航 —— 供快速录入数据的高级用户使用
- 不使用仅靠颜色区分的指示器 —— 始终将颜色与文字/图标搭配（考虑到色盲临床医生）
- 所有表单字段均配备屏幕阅读器标签
- 临床警报不得使用自动消失的 toast —— 临床医生必须主动确认

### 反模式 (Anti-Patterns)

- 将临床数据存储在浏览器 localStorage 中
- 药物相互作用检查静默失败
- 危急临床警报使用可关闭的 toast
- 基于标签页的就诊 UI 割裂临床工作流
- 允许编辑已签署/锁定的就诊记录
- 显示临床数据而无审计追踪
- 对临床数据结构使用 `any` 类型

## 示例 (Examples)

### 示例 1：患者就诊流程 (Patient Encounter Flow)

```
Doctor opens encounter for Patient #4521
  → Sticky header shows: "Rajesh M, 58M, Allergies: Penicillin, Active Meds: Metformin 500mg"
  → Chief Complaint: selects "Chest Pain" template
    → Clicks chips: "substernal", "radiating to left arm", "crushing"
    → Red flag "crushing substernal chest pain" triggers non-dismissable alert
  → Examination: CVS system — "S1 S2 normal, no murmur"
  → Vitals: HR 110, BP 90/60, SpO2 94%
    → NEWS2 auto-calculates: score 8, risk HIGH, escalation alert shown
  → Diagnosis: searches "ACS" → selects ICD-10 I21.9
  → Medications: selects Aspirin 300mg
    → CDSS checks against Metformin: no interaction
  → Signs encounter → locked, addendum-only from this point
```

### 示例 2：用药安全工作流 (Medication Safety Workflow)

```
Doctor prescribes Warfarin for Patient #4521
  → CDSS detects: Warfarin + Aspirin = CRITICAL interaction
  → UI: red non-dismissable modal blocks prescribing
  → Doctor clicks "Override with reason"
  → Types: "Benefits outweigh risks — monitored INR protocol"
  → Override reason + alert stored in audit trail
  → Prescription proceeds with documented override
```

### 示例 3：锁定就诊 + 附记 (Locked Encounter + Addendum)

```
Encounter #E-2024-0891 signed by Dr. Shah at 14:30
  → All fields locked — no edit buttons visible
  → "Add Addendum" button available
  → Dr. Shah clicks addendum, adds: "Lab results received — Troponin elevated"
  → New record E-2024-0891-A1 linked to original
  → Timeline shows both: original encounter + addendum with timestamps
```
