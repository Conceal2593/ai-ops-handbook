# Mexico Monthly Tax — Service Playbook

Type: **Recurring** (monthly)
Deadline: **17th of each month** (for prior month's filing)
Assignee: ==🔵Operator==

> This playbook is included as an archetypal example of an **international federal tax filing** (complement to US state sales tax). The lifecycle — source documents → workpaper → review → portal filing → client payment notification — generalises to any monthly federal tax service.

---

## Overview

Monthly ISR provisional payment + IVA definitive declaration for Mexico *persona moral* (PM) entities. Filed on SAT portal (Servicio de Declaraciones y Pagos).

Key concepts:
- **ISR**: monthly payments are **provisional** (pagos provisionales) — reconciled in annual return
- **IVA**: monthly payments are **definitive** — no annual reconciliation needed
- **DIOT**: monthly informative declaration of transactions with suppliers (due same day)

---

## Monthly Filing — Recurring Job

1. **Collect Bank Statements:** — ==🔵Operator==
   - Request client's bank statements for the prior month (MXN + USD accounts)
   - Collect any new CFDI invoices issued or received
   - Upload to Documents tab in your operational portal
   ==@email1== (to client)

2. **Workpaper Preparation:** — ==🔵Operator== ⚠️ TBD
   - ❓ Currently outsourced to an external CPA (per your CPA's pricing); considering in-house or AI-assisted preparation
   - Forward bank statements and CFDI data to CPA/vendor (or prepare internally)
   - Output: IVA & ISR calculation workpapers (Excel)
   - Expected sheets: Summary, I&E, Banco-MXN, Banco-USD
   - Deadline: 10th of the month

3. **Review Workpapers:** — ==🔵Operator==
   - Check ISR calculation:
     * Cumulative income × coeficiente de utilidad
     * Subtract authorized deductions and prior provisional payments
     * Verify ISR credit carryforwards
   - Check IVA calculation:
     * IVA cobrado (collected) − IVA acreditable (creditable)
     * Check for IVA a favor (credit carryforward)
   - Verify CFDI invoices:
     * MetodoPago: PUE (single payment) vs PPD (deferred payment)
     * FormaPago matches actual payment method
     * All income/expense CFDIs accounted for
   - ⚠️ **验算 Summary vs 明细一致性（必做）：**
     * Summary 页的结论数字必须能从 I&E 明细表推导出来
     * 用 I&E 明细表的 PUE 行项分别汇总 Expenses/IVA/ISR Ret，与 Summary 交叉核对
     * 如 Summary 数字和明细推算不一致，**必须退回 CPA 要求解释**，不得直接采信 Summary
     * 教训来源：Client A YYYY-MM，某版 Summary 写 -$X,XXX 但明细推不出来（见 client workpaper archive `workpaper-YYYY-MM.md`）
   - If discrepancies found → send back to CPA with questions

4. **Fix CFDI Issues (if needed):** — ==🔵Operator==
   - Cancel incorrect invoices on SAT Portal
   - Requirements: CSD certificate (NOT e.firma)
   - Cancellation reason 01 = "emitido con errores con relación" + replacement UUID
   - Wait up to 72h for receiver to accept (auto-approved if no response)
   - Save acuse de cancelación PDF to Documents tab

5. **File Declarations on SAT:** — ==🔵Operator==
   - Log into SAT Portal → Servicio de Declaraciones y Pagos
   - File ISR pago provisional (monthly provisional payment)
   - File IVA declaración definitiva (monthly definitive declaration)
   - File DIOT (Declaración Informativa de Operaciones con Terceros)
   - Download acuse de recibo (filing confirmation) for each
   - Upload all confirmations to Documents tab in operational portal

6. **Generate Payment Invoice (待付):** — ==🔵Operator==
   - Based on filed declarations, prepare payment summary for client:
     * ISR amount to pay (or $0 if credit available)
     * IVA amount to pay (or $0 if saldo a favor)
   - Create invoice / payment notification in operational portal
   ==@email2== (to client)

7. **Completion & Delivery:** — ==🔵Operator==
   - Upload to operational portal Documents tab:
     * Reviewed workpapers (Excel)
     * SAT filing confirmations (acuse de recibo PDFs)
     * Payment invoice
     * CFDI cancellation receipts (if any)
   - Send external communication confirming filing is complete
   ==@email3== (to client)

---

## External Communication Templates

### @email1 — Request for Monthly Documents
> Subject: [Month] Tax Filing — Documents Needed
>
> Dear [Client],
>
> We are starting the tax filing process for [Month Year]. Please provide:
> 1. Bank statements for all accounts (MXN and USD) for [Month]
> 2. Any new invoices (CFDI) issued or received that are not yet in our records
>
> Please upload the documents to the Documents tab in your portal, or reply to this message with the attachments.
>
> Deadline: [5th of current month]
>
> Thank you,
> [Your Team]

### @email2 — Payment Notification (待付)
> Subject: [Month] Tax Filing — Payment Due
>
> Dear [Client],
>
> We have completed and filed your [Month Year] tax declarations with SAT. Below is the payment summary:
>
> - ISR (provisional): $[amount] MXN
> - IVA (definitive): $[amount] MXN
> - Total due to SAT: $[total] MXN
>
> Payment deadline: [17th of current month]
>
> The filing confirmations and workpapers have been uploaded to your Documents tab for reference.
>
> Please confirm once payment has been made, or let us know if you need assistance.
>
> Best regards,
> [Your Team]

### @email3 — Filing Completion Confirmation
> Subject: [Month] Tax Filing — Complete
>
> Dear [Client],
>
> Your [Month Year] monthly tax declarations have been successfully filed with SAT:
>
> - ISR provisional payment: Filed ✓
> - IVA definitive declaration: Filed ✓
> - DIOT: Filed ✓
>
> All documents have been uploaded to your portal. [If applicable: Please note the ISR/IVA payment of $X MXN is due by [date].]
>
> If you have any questions, please don't hesitate to reach out.
>
> Best regards,
> [Your Team]

### @email4 — 进项核对结果回复（给客户方会计 / 代账顾问，中文）

> 针对[月份]进项核对，会计师已完成审查（底稿版本：V[X]），具体说明如下：
>
> **[月份]进项发票核对结果**
>
> 本月共收到进项发票（CFDI Recibidas）[总数]张，其中[取消数]张已取消，实际有效发票[有效数]张。
>
> **PUE/PPD 分类：**
> - PUE（已付款，当月可抵扣IVA）：[供应商列表] 共[X]张
> - PPD（分期/延期，当月不可抵扣IVA）：[供应商列表] 等其余发票——需等收到 Complemento de Pago 后才可抵扣
>
> **[如有]美元发票：**
> [供应商] 共[X]张美元发票，各发票采用CFDI开票当日SAT官方汇率。
>
> **[如有]销项发票异常：**
> [说明取消/重开情况]
>
> **[月份]申报数字（V[X] 底稿）：**
>
> | 义务 | 金额 | 状态 |
> |---|---|---|
> | ISR Ret R14 | $[X] | [已提交/待提交] |
> | IVA Ret R15 | $[X] | [已提交/待提交] |
> | IVA personas morales | $[X] (a favor/a cargo) | [已提交/待提交] |
> | ISR personas morales | $[X] | [已提交/待提交] |
> | DIOT | [待定/已提交] | [状态] |
>
> [如有待确认事项，在此列出]

⚠️ **使用此模板的注意事项：**
- 所有金额必须从底稿 I&E 明细表反推验算后再填入，**不能直接抄 Summary 页**
- IVA 口径只含 PUE 发票（进项 + 销项）
- ISR Ret 口径是"当月实际付款"，不限于 PUE 发票
- 不要混用不同口径的数字（如 IVA 口径的收入不能用全量收入）
- 教训来源：Client A YYYY-MM，混用口径 + 未验算导致发送错误数字

---

## 实战注意事项（calibration lessons, abstracted from Client A YYYY-MM）

### IVA personas morales 申报逻辑
- 金额即使是 $0 或 saldo a favor（留抵），**仍然必须提交申报**，不能跳过
- 申报 = 两步：① 底稿算出净额 → ② 有人登 SAT Portal 实际提交
- 底稿做好了不等于申报完成——最后一步必须有人去 Portal 按提交并下载 acuse
- 留抵（saldo a favor）会滚入下月，需在底稿里追踪累计余额

### 进项差异核对
- "进项差异" = 底稿里的 IVA acreditable 和 CFDI 系统里实际发票数字对不上
- 核对要点：发票币种（MXN vs USD）、PUE/PPD 区分（PPD 未收款不确认 IVA）、UUID 完整性
- 差异原因必须写一句话留档，不能直接改数字不解释

### SAT Portal 登录权限
- 需要客户的 **e.firma（电子签名）** 或 **CIEC 密码** 才能操作 SAT Portal
- e.firma = 文件（.cer + .key + 密码），需要客户提供并安全存储
- **CSD ≠ e.firma**：CSD 用于 CFDI 开票/取消，e.firma 用于申报登录，两者不同

### 新旧 Portal 区分
- R14（ISR ret. servicios profesionales）→ **旧版系统**
- R15（IVA ret.）→ **新版 Portal**（部分义务已迁移）
- ISR personas morales / ISR ret. salarios / IVA personas morales → **新版 Portal**
- 迁移节奏按 SAT 官方公告为准——每年年初需核对最新版本

### 角色分工（典型模式）
- **客户方会计顾问（Chinese 代账）** = 监督交付质量；提供历史账务数据；**不是你方的供应商**
- **Your operational team** = 全套服务商：记账 + 电子会计（Contabilidad Electrónica，上传 SAT Buzón）+ SAT 申报（ISR/IVA/DIOT）+ 交付管理
- **Client** = 最终客户
- 历史电子会计若由前代理 CPA 完成，数据可能有缺失——接手时需要让客户方会计顾问补整一版 Auxiliares 交接

---

## Key References

- SAT Portal: `portalsat.plataforma.sat.gob.mx`
- CSD (Certificado de Sello Digital) required for CFDI cancellations — different from e.firma/FIEL
- CFDI 4.0 standard
- ISR coeficiente de utilidad: calculated from prior year's annual return
- IVA rate: 16% standard

## Notes

- If doing this in-house instead of outsourcing: budget for a CPA review on the first 1-2 months until your own workpaper process is calibrated
- DIOT is filed monthly alongside ISR/IVA — same deadline (17th)
- If 17th falls on weekend/holiday, deadline extends to next business day
- RFC 6th digit may grant 1-5 extra days for filing
