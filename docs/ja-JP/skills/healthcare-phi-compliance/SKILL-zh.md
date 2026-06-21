---
name: healthcare-phi-compliance
description: 受保护医疗信息（PHI）合规、HIPAA 合规以及数据安全。
origin: Health1 Super Speciality Hospitals — contributed by Dr. Keyur Patel
version: "1.0.0"
translated_from: SKILL.md
translated_at: 2026-06-21
---

# 医疗 PHI/PII 合规模式（Healthcare PHI/PII Compliance Patterns）

在医疗应用中保护患者数据、临床医生数据和财务数据的模式。适用于 HIPAA（美国）、DISHA（印度）、GDPR（欧盟）以及通用医疗数据保护。

## 何时使用（When to Use）

- 构建任何涉及患者记录的功能时
- 为临床系统实施访问控制或身份认证时
- 设计医疗数据的数据库模式时
- 构建返回患者或临床医生数据的 API 时
- 实施审计追踪或日志记录时
- 审查代码是否存在数据暴露漏洞时
- 为多租户医疗系统设置行级安全（Row-Level Security, RLS）时

## 工作原理（How It Works）

医疗数据保护在三个层面上运作：**分类**（什么数据是敏感的）、**访问控制**（谁能看到它）和**审计**（谁看到了它）。

### 数据分类（Data Classification）

**PHI（受保护健康信息，Protected Health Information）** —— 任何能够识别患者身份且与其健康相关的数据：患者姓名、出生日期、地址、电话、电子邮件、国家身份证件号码（SSN、Aadhaar、NHS 号码）、病历号、诊断信息、用药记录、化验结果、影像资料、保险单和索赔详情、预约和入院记录，或以上信息的任意组合。

**PII（非患者敏感的个人身份信息，Personally Identifiable Information）** 在医疗系统中包括：临床医生/工作人员的个人详细信息、医生费用结构和付款金额、员工工资和银行详细信息、供应商付款信息。

### 访问控制：行级安全（Access Control: Row-Level Security）

```sql
ALTER TABLE patients ENABLE ROW LEVEL SECURITY;

-- 按机构限定访问范围
CREATE POLICY "staff_read_own_facility"
  ON patients FOR SELECT TO authenticated
  USING (facility_id IN (
    SELECT facility_id FROM staff_assignments
    WHERE user_id = auth.uid() AND role IN ('doctor','nurse','lab_tech','admin')
  ));

-- 审计日志：仅插入（防篡改）
CREATE POLICY "audit_insert_only" ON audit_log FOR INSERT
  TO authenticated WITH CHECK (user_id = auth.uid());
CREATE POLICY "audit_no_modify" ON audit_log FOR UPDATE USING (false);
CREATE POLICY "audit_no_delete" ON audit_log FOR DELETE USING (false);
```

### 审计追踪（Audit Trail）

每次 PHI 访问或修改都必须记录：

```typescript
interface AuditEntry {
  timestamp: string;
  user_id: string;
  patient_id: string;
  action: 'create' | 'read' | 'update' | 'delete' | 'print' | 'export';
  resource_type: string;
  resource_id: string;
  changes?: { before: object; after: object };
  ip_address: string;
  session_id: string;
}
```

### 常见泄露途径（Common Leak Vectors）

**错误消息：** 切勿在抛给客户端的错误消息中包含患者身份识别数据。细节仅在服务端记录。

**控制台输出：** 切勿记录完整的患者对象。使用不透明的内部记录 ID（UUID）—— 不要使用病历号、国家身份证件号或姓名。

**URL 参数：** 切勿将患者身份识别数据放在查询字符串或路径片段中，这些信息可能出现在日志或浏览器历史记录中。仅使用不透明的 UUID。

**浏览器存储：** 切勿将 PHI 存储在 localStorage 或 sessionStorage 中。仅在内存中保留 PHI，按需获取。

**服务角色密钥（service_role key）：** 切勿在客户端代码中使用 service_role 密钥。始终使用匿名/可发布密钥（anon/publishable key），让 RLS 来强制访问控制。

**日志和监控：** 切勿记录完整的患者记录。仅使用不透明的记录 ID（不要使用病历号）。在发送到错误跟踪服务之前，对堆栈跟踪进行清理。

### 数据库模式标记（Database Schema Tagging）

在模式层面标记 PHI/PII 列：

```sql
COMMENT ON COLUMN patients.name IS 'PHI: patient_name';
COMMENT ON COLUMN patients.dob IS 'PHI: date_of_birth';
COMMENT ON COLUMN patients.aadhaar IS 'PHI: national_id';
COMMENT ON COLUMN doctor_payouts.amount IS 'PII: financial';
```

### 部署检查清单（Deployment Checklist）

每次部署前：
- 错误消息或堆栈跟踪中不包含 PHI
- console.log/console.error 中不包含 PHI
- URL 参数中不包含 PHI
- 浏览器存储中不包含 PHI
- 客户端代码中不使用 service_role 密钥
- 所有 PHI/PII 表已启用 RLS
- 所有数据修改都有审计追踪
- 会话超时已配置
- 所有 PHI 端点都有 API 身份认证
- 跨机构数据隔离已验证

## 示例（Examples）

### 示例 1：安全与非安全的错误处理

```typescript
// 错误做法——在错误中泄露 PHI
throw new Error(`Patient ${patient.name} not found in ${patient.facility}`);

// 正确做法——通用错误信息，详情仅在服务端使用不透明 ID 记录
logger.error('Patient lookup failed', { recordId: patient.id, facilityId });
throw new Error('Record not found');
```

### 示例 2：多机构隔离的 RLS 策略

```sql
-- A 机构的医生无法看到 B 机构的患者
CREATE POLICY "facility_isolation"
  ON patients FOR SELECT TO authenticated
  USING (facility_id IN (
    SELECT facility_id FROM staff_assignments WHERE user_id = auth.uid()
  ));

-- 测试：以 doctor-facility-a 身份登录，查询机构 B 的患者
-- 预期：返回 0 行
```

### 示例 3：安全日志记录

```typescript
// 错误做法——记录了可识别身份的患者数据
console.log('Processing patient:', patient);

// 正确做法——仅记录不透明的内部记录 ID
console.log('Processing record:', patient.id);
// 注意：即使是 patient.id 也应为不透明的 UUID，而非病历号
```
