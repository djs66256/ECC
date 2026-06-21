---
name: healthcare-emr-patterns
description: 电子医疗记录（EMR）模式、互操作性以及 HL7/FHIR 集成。
origin: Health1 Super Speciality Hospitals — contributed by Dr. Keyur Patel
version: "1.0.0"
translated_from: SKILL.md
translated_at: "2026-06-21"
---

# 医疗 EMR 开发模式 (Healthcare EMR Development Patterns)

构建电子医疗记录 (Electronic Medical Record, EMR) 和电子健康档案 (Electronic Health Record, EHR) 系统的模式。优先考虑患者安全、临床准确性和临床医生工作效率。

## 何时使用 (When to Use)

- 构建患者就诊工作流（主诉、检查、诊断、处方）
- 实现临床笔记记录（结构化 + 自由文本 + 语音转文字）
- 设计含药物相互作用检查的处方/用药模块
- 集成临床决策支持系统 (Clinical Decision Support Systems, CDSS)
- 构建带参考范围高亮的化验结果展示
- 实现临床数据的审计追踪
- 设计适用于医疗场景的临床数据录入界面

## 工作原理 (How It Works)

### 患者安全优先 (Patient Safety First)

每个设计决策都必须通过以下问题评估："这可能会伤害患者吗？"

- 药物相互作用**必须**发出警报，不能静默通过
- 异常化验值**必须**有视觉标记
- 危急生命体征**必须**触发升级工作流
- 无审计追踪不得修改任何临床数据

### 单页就诊流程 (Single-Page Encounter Flow)

临床就诊应在单个页面上垂直流动——无需切换标签页：

```
Patient Header (sticky — always visible)     患者头部信息（固定显示——始终可见）
├── Demographics, allergies, active medications  人口统计学信息、过敏史、当前用药
│
Encounter Flow (vertical scroll)              就诊流程（垂直滚动）
├── 1. Chief Complaint (structured templates + free text)   主诉（结构化模板 + 自由文本）
├── 2. History of Present Illness                          现病史
├── 3. Physical Examination (system-wise)                  体格检查（按系统）
├── 4. Vitals (auto-trigger clinical scoring)              生命体征（自动触发临床评分）
├── 5. Diagnosis (ICD-10/SNOMED search)                   诊断（ICD-10/SNOMED 搜索）
├── 6. Medications (drug DB + interaction check)           用药（药品数据库 + 相互作用检查）
├── 7. Investigations (lab/radiology orders)               检查（化验/放射医嘱）
├── 8. Plan & Follow-up                                    计划与随访
└── 9. Sign / Lock / Print                                 签署 / 锁定 / 打印
```

### 智能模板系统 (Smart Template System)

```typescript
interface ClinicalTemplate {
  id: string;
  name: string;             // e.g., "Chest Pain"         例如 "胸痛"
  chips: string[];          // clickable symptom chips    可点击的症状标签
  requiredFields: string[]; // mandatory data points      必填数据项
  redFlags: string[];       // triggers non-dismissable alert  触发不可关闭的警报
  icdSuggestions: string[]; // pre-mapped diagnosis codes 预映射的诊断编码
}
```

任何模板中的红色警示 (red flag) 必须触发一个可见的、不可关闭的警报——而不是一个 Toast 通知。

### 用药安全模式 (Medication Safety Pattern)

```
User selects drug                                   用户选择药物
  → Check current medications for interactions       检查当前用药是否存在相互作用
  → Check encounter medications for interactions     检查就诊用药是否存在相互作用
  → Check patient allergies                          检查患者过敏史
  → Validate dose against weight/age/renal function  根据体重/年龄/肾功能验证剂量
  → If CRITICAL interaction: BLOCK prescribing entirely   如果是严重相互作用：完全阻止开药
  → Clinician must document override reason to proceed past a block  临床医生必须记录覆盖原因才能继续
  → If MAJOR interaction: display warning, require acknowledgment   如果是重大相互作用：显示警告，要求确认
  → Log all alerts and override reasons in audit trail   将所有警报和覆盖原因记录到审计追踪
```

严重相互作用 (Critical interactions) **默认阻止开药**。临床医生必须通过提供记录在审计追踪中的文档化原因来显式覆盖。系统从不静默地允许严重相互作用。

### 锁定就诊模式 (Locked Encounter Pattern)

一旦临床就诊被签署：
- 不允许编辑——仅可添加附录（一个单独的关联记录）
- 原文和附录均显示在患者时间线中
- 审计追踪记录签署人、签署时间以及任何附录记录

### 临床数据界面模式 (UI Patterns for Clinical Data)

**生命体征展示：** 当前值与正常范围高亮显示（绿/黄/红），与上次对比的趋势箭头，临床评分自动计算（NEWS2、qSOFA），内嵌升级指导。

**化验结果展示：** 正常范围高亮、与上次值对比、危急值显示不可关闭的警报、采集/分析时间戳、待处理医嘱及预期周转时间。

**处方 PDF：** 一键生成，包含患者人口统计学信息、过敏史、诊断、药物详情（通用名 + 品牌名、剂量、给药途径、频次、疗程）、临床医生签名栏。

### 医疗可访问性 (Accessibility for Healthcare)

医疗界面比典型 Web 应用有更严格的要求：
- 最低对比度 4.5:1（WCAG AA）——临床医生在不同光照条件下工作
- 大触控目标（最小 44x44px）——用于戴手套或匆忙操作
- 键盘导航——供快速录入数据的高级用户使用
- 不能仅依赖颜色指示——始终将颜色与文字/图标配对（色盲临床医生）
- 所有表单字段需有屏幕阅读器标签
- 临床警报不自动消失——临床医生必须主动确认

### 反模式 (Anti-Patterns)

- 将临床数据存储在浏览器 localStorage 中
- 药物相互作用检查的静默失败
- 对关键临床警报使用可关闭的 Toast 通知
- 基于标签页的就诊界面打破临床工作流的连续性
- 允许编辑已签署/锁定的就诊记录
- 显示临床数据但没有审计追踪
- 对临床数据结构使用 `any` 类型

## 示例 (Examples)

### 示例 1：患者就诊流程 (Patient Encounter Flow)

```
Doctor opens encounter for Patient #4521                             医生打开患者 #4521 的就诊
  → Sticky header shows: "Rajesh M, 58M, Allergies: Penicillin, Active Meds: Metformin 500mg"   固定头部显示："Rajesh M，58岁男性，过敏：青霉素，当前用药：二甲双胍 500mg"
  → Chief Complaint: selects "Chest Pain" template                   主诉：选择"胸痛"模板
    → Clicks chips: "substernal", "radiating to left arm", "crushing"   点击标签："胸骨后"、"放射至左臂"、"压榨性"
    → Red flag "crushing substernal chest pain" triggers non-dismissable alert   红色警示"压榨性胸骨后胸痛"触发不可关闭的警报
  → Examination: CVS system — "S1 S2 normal, no murmur"              检查：心血管系统——"S1 S2 正常，无杂音"
  → Vitals: HR 110, BP 90/60, SpO2 94%                             生命体征：心率 110，血压 90/60，血氧饱和度 94%
    → NEWS2 auto-calculates: score 8, risk HIGH, escalation alert shown   NEWS2 自动计算：评分 8，风险高，显示升级警报
  → Diagnosis: searches "ACS" → selects ICD-10 I21.9               诊断：搜索"ACS"→ 选择 ICD-10 I21.9
  → Medications: selects Aspirin 300mg                             用药：选择阿司匹林 300mg
    → CDSS checks against Metformin: no interaction                    CDSS 检查与二甲双胍的相互作用：无相互作用
  → Signs encounter → locked, addendum-only from this point         签署就诊 → 锁定，从此只能添加附录
```

### 示例 2：用药安全工作流 (Medication Safety Workflow)

```
Doctor prescribes Warfarin for Patient #4521                       医生为患者 #4521 开具华法林
  → CDSS detects: Warfarin + Aspirin = CRITICAL interaction         CDSS 检测到：华法林 + 阿司匹林 = 严重相互作用
  → UI: red non-dismissable modal blocks prescribing                界面：红色不可关闭的模态框阻止开药
  → Doctor clicks "Override with reason"                            医生点击"填写原因以覆盖"
  → Types: "Benefits outweigh risks — monitored INR protocol"       输入："获益大于风险——监测 INR 方案"
  → Override reason + alert stored in audit trail                   覆盖原因 + 警报存储于审计追踪
  → Prescription proceeds with documented override                  处方在已记录的覆盖原因下继续进行
```

### 示例 3：锁定就诊 + 附录 (Locked Encounter + Addendum)

```
Encounter #E-2024-0891 signed by Dr. Shah at 14:30                 就诊 #E-2024-0891 由 Dr. Shah 于 14:30 签署
  → All fields locked — no edit buttons visible                      所有字段已锁定——无编辑按钮可见
  → "Add Addendum" button available                                 "添加附录"按钮可用
  → Dr. Shah clicks addendum, adds: "Lab results received — Troponin elevated"   Dr. Shah 点击添加附录，补充："化验结果已收到——肌钙蛋白升高"
  → New record E-2024-0891-A1 linked to original                   新记录 E-2024-0891-A1 关联到原始记录
  → Timeline shows both: original encounter + addendum with timestamps   时间线同时显示：原始就诊 + 附录（带时间戳）
```
