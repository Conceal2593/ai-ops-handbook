---
name: payment-auditor
description: Vendor 付款核验。从 Order DB 当月 recurring job 出发，以 recurringordernews 做 recurring 身份验证，逐层检查 vendor 分配 → transaction 配置 → 付款状态。Use when user says "/vendor-payment-check", "vendor付款核验", or "查vendor付款".
mode: confirmed
verified: YYYY-MM-DD
---

# Payment Auditor（Vendor 付款核验）

> 这是一个**跨系统核验类 skill 的典型例子**——从主数据源出发，用辅助数据源做身份验证，逐层下钻到终点状态。结构可推广到任何 "recurring 订单 → 执行任务 → 外部付款" 的审计场景。

## 触发方式

- `/vendor-payment-check`
- "vendor 付款核验"
- "查 vendor 付款"

## 核心设计

**以 Order DB 当月 job 为地基，recurringordernews 做身份验证，transactions 为终点。**

自动化系统（例如 Make scenario）每月 1 号自动创建 recurring job——这是最接近事实的数据源。`recurringordernews` 作为辅助验证（确认该 invoiceId 确实是 recurring 订单），不作为起点。

```
Order DB jobs（当月新建）
  → 过滤：invoiceId 在 recurringordernews（active）里 → 确认是 recurring 订单
  → 去重：同一 invoiceId 取最优 job（状态最靠前的）
  → 有 vendor? → 有 transaction? → paid?
```

**为什么不从 recurringordernews 出发：**
- recurringordernews 有 serviceId 遗漏（有些新服务还没进这张表）
- expirationDate/status 过滤可能误排活跃订单
- Order DB 的 job 是自动化实际跑的结果，不依赖数据质量

## 数据源

- **Order DB jobs** → Order DB API 直查（起点）
- **recurringordernews** → 镜像 DB `<ops_data>.<ops>.recurringordernews`（recurring 身份验证）
- **Order DB transactions** → Order DB API 直查（终点）

**⚠️ 不用镜像 DB 查 transactions。** 镜像 `Date_Paid` 有 30-60% 的滞后。只用 Order DB API 直查。

## 前置准备

1. Read `tools/knack-api-guide.md` — Order DB API 字段、查询脚本用法
2. Read your own recurring-order schema notes — deliverySchedules 映射

> 本示例用 Knack-shape 的 `object_N` / `field_N` ID 展示查询结构。你的 Order DB 可能字段名不同，照搬结构、替换字段名。

## Step 0 — 确定审查月份

默认上个月（已经有完整数据）。用户可以指定。

```python
import datetime
target_month = (datetime.date.today().replace(day=1) - datetime.timedelta(days=1))
month_start = target_month.replace(day=1)  # e.g. YYYY-03-01
month_end = (month_start + datetime.timedelta(days=32)).replace(day=1)  # e.g. YYYY-04-01
# Order DB date format: MM/DD/YYYY
month_start_fmt = month_start.strftime("%m/%d/%Y")  # "03/01/YYYY"
month_end_fmt   = month_end.strftime("%m/%d/%Y")    # "04/01/YYYY"
```

## Step 1 — 从 recurringordernews 获取 active invoiceId 集合

用镜像 DB 查询，排除纯年度服务（例如 RA / VO），其余不过滤 serviceId：

```sql
SELECT DISTINCT invoiceId
FROM [<ops_data>].[<ops>].[recurringordernews]
WHERE status IN ('active', 'Active')
  AND (expirationDate >= '{month_start}' OR expirationDate IS NULL)
  AND serviceId NOT LIKE '%SERVICE_RA_XX%'
  AND serviceId NOT LIKE '%_VO_%'
```

**Blacklist 说明：**
- `SERVICE_RA_XX` 类 = 年度续签（如 Registered Agent），自动化不建月度 job
- `_VO_` 类 = Virtual Office 年度续签，同上
- 其他所有月度/季度服务均保留

⚠️ 同一 invoiceId 可能有多条记录（不同 serviceId）——`DISTINCT invoiceId` 确保每个订单只进一次。只要该订单有任意一条月度服务通过过滤，就会被包含。

这个集合作为"recurring 身份验证集合"，在 Step 2 过滤时使用。

## Step 2 — 从 Order DB 拉当月所有 recurring job 并去重

**2a. 拉取当月所有新建 job**

分页查询 Order DB jobs 表（示例：`object_19`），拉取目标月创建的全部 job（rows_per_page=1000 逐页）：

```python
filters = {
    "match": "and",
    "rules": [
        {"field": "field_146", "operator": "is after",  "value": "<last day of prev month>"},  # e.g. "02/28/YYYY"
        {"field": "field_146", "operator": "is before", "value": "<first day of next month>"}, # e.g. "04/01/YYYY"
    ]
}
```

关键字段（示例 object_19 = jobs）:
- `field_1052` = Invoice Order Number（纯文本）
- `field_146` = Date Created
- `field_127` = AutoID（数字，越大越新）
- `field_169` = Status：Not Started / Preview / In-Process / Error / Complete / Stopped
- `field_1009` = Vendor_1_Name（纯文本）/ `field_507` = Vendor_1（connection）
- `field_589` = Error/Warning 标记（如 "Missing Payments", "Missing Job Manager"）

> 以上字段 ID 是示例——你的 Order DB 字段 ID 会不同。用 `tools/knack-api-guide.md` 里的字段发现方法对齐。

**2b. 过滤：只保留 invoiceId 在 Step 1 集合里的 job**

自动排除 Formation、ADDPAY 等一次性 job（它们不在 recurringordernews 里）。

**2c. 去重：同一 invoiceId 取最优 job**

自动化偶发重复创建（calibration 发现最多 6 个重复 job/invoice）：

```
状态优先级（高→低）：Complete > In-Process > Preview > Not Started > Error > Stopped
```

同一 invoiceId 取状态最优的 job。状态相同时取 AutoID 最大（最新）的。其余记录标为 DUPLICATE_JOB，在报告末尾单独列出（供数据质量追踪）。

**2d. 标记 NO_JOB**

Step 1 集合里有、但 Order DB 当月没有任何 job 的 invoiceId → 🔴 NO_JOB（自动化未创建，需查自动化 scenario 日志）。

## Step 3 — 检查链路（逐层判断）

```
3a. Job 有没有创建？
    └─ NO → 🔴 NO_JOB → 历史检查 (3x)
    └─ YES → 3b

3b. Job 状态是什么？
    └─ Error → 🔴 JOB_ERROR → 历史检查 (3x)
    └─ Not Started / Preview → 🟡 JOB_NOT_STARTED → 历史检查 (3x)
    └─ Stopped → 🔴 JOB_STOPPED → 历史检查 (3x)
    └─ In-Process / Complete → 3c

3c. 有没有分配 Vendor？
    └─ NO → 查历史月份同 invoice 的 job 有没有 vendor
        └─ 历史有 → 🟡 NO_VENDOR_REGRESSION（之前有，这个月没了）
        └─ 历史也没有 → 🟡 NEVER_HAD_VENDOR
    └─ YES → 3d

3d. 有没有 Vendor Transaction（To Vendor 1）？
    └─ NO → 🟡 NO_TRANSACTION（有 vendor 但没建 transaction）
    └─ YES → 3e

3e. Job 是否 Complete？
    └─ In-Process → ⏳ IN_PROGRESS（正常，还在做）
    └─ Complete → 3f

3f. Transaction 付款状态？
    └─ Date Paid 有值 → ✅ OK（已付）
    └─ OKToPay = Yes → ✅ OK_PENDING_PAY（已审批，等付款）
    └─ Due Date 未到 → ⏳ WAITING（还没到付款日）
    └─ Due Date 已过 + 未付 → ⚠️ OVERDUE（该付未付）
```

### 历史检查（3x）— 适用所有 issue 分类

对每个 NO_JOB / JOB_ERROR / JOB_STOPPED / JOB_NOT_STARTED 订单，查过去 3 个月的 job（Date Created 在 `[month_start - 3 months, month_start)` 之间），按以下逻辑分类：

```
最近断裂（RECENTLY_BROKEN）
  → 近 3 个月内有 Complete 或 In-Process job → 之前正常，本月断了

一直有问题（ALWAYS_BROKEN）
  → 近 3 个月内 job 全是 Error / Stopped / 无 job → 从来就没跑起来

无历史（NO_HISTORY）
  → 查无任何过去 job → 新订单或从未建过 job
```

在报告里对 JOB_ERROR 等分类内部再细分：

```python
# 历史查询
filters = {
    "match": "and",
    "rules": [
        {"field": "field_1052", "operator": "is", "value": invoice_id},
        {"field": "field_146", "operator": "is after",  "value": three_months_ago_fmt},
        {"field": "field_146", "operator": "is before", "value": month_start_fmt},
    ]
}
result = order_db_api("object_19", filters, rows_per_page=10)
hist_statuses = [r.get("field_169", "") for r in result.get("records", [])]

if any(s in ("Complete", "In-Process") for s in hist_statuses):
    history_tag = "最近断裂"
elif hist_statuses:
    history_tag = "一直有问题"
else:
    history_tag = "无历史"
```

报告输出格式（以 JOB_ERROR 为例）：

```
JOB_ERROR: 60 条
  [最近断裂 36条] — 之前有正常交付，本月自动化创建后 JM 未分配
    CO-YYYYMMDD-476 | SERVICE_MANA_03 | 历史: Jan=In-Process
    ...
  [一直有问题 24条] — 从未完整交付
    CO-YYYYMMDD-135-1 | SERVICE_TAXSUB_03A（销售税组，详见附页）
    ...
```

### 查 Vendor Transaction

```python
# Order DB API: 查 job 关联的 vendor transaction
# 注意：某些查询脚本不支持 "is blank" operator，这种情况需直接调 REST API：
filters = {
    "match": "and",
    "rules": [
        {"field": "field_133", "operator": "is", "value": job_record_id},
        {"field": "field_202", "operator": "is", "value": "To Vendor 1"}
    ]
}
```

Transaction 关键字段（示例 object_10）:
- `field_79` = Amount
- `field_113` = Date Paid
- `field_468` = Due Date（equation 字段）
- `field_469` = OKToPay?（boolean）
- `field_133` = Job（connection）
- `field_202` = To Type
- `field_466` = Account / Vendor

### 查历史 Vendor

```python
# 同 invoice 的更早月份 job
# 查询示例: filter field_1052=invoiceId AND field_146<month_start, limit 5
# 检查 field_507（Vendor_1 connection）或 field_1009（Vendor_1_Name text）是否有值
```

## Step 4 — 输出报告

```
=== Payment Auditor — March YYYY ===

扫描 active recurring orders: N 条
找到当月 recurring job: M 条

── 🔴 严重问题 ──────────────────────────────
  NO_JOB: X 条（当月 job 未创建）
    [最近断裂 n1条]
      CO-YYYYMMDD-567 | SERVICE_MANA_01 | 历史: Feb=In-Process
    [一直有问题 n2条]
      CO-YYYYMMDD-721 | SERVICE_EMP_99Z | 无完整交付历史

  JOB_ERROR: Y 条（缺 JM/CS，job 无法启动）
    [最近断裂 n1条] — 之前正常，本月断裂
      CO-YYYYMMDD-476 | SERVICE_MANA_03 | 历史: Jan=In-Process
    [一直有问题 n2条] — 含销售税组，详见附页
      CO-YYYYMMDD-135-1 | SERVICE_TAXSUB_03A

  JOB_STOPPED: Z 条
    [最近断裂 / 一直有问题 ...]
    ...

── 🟡 需要关注 ─────────────────────────────
  NO_VENDOR_REGRESSION: A 条（之前有 vendor，本月没了）
    CO-YYYYMMDD-968 | SERVICE_MANA_01A | 历史 vendor: <vendor_name>
  NEVER_HAD_VENDOR: B 条
    ...
  NO_TRANSACTION: C 条（有 vendor 但无 transaction）
    ...
  OVERDUE: D 条（Complete + due date 已过 + 未付）
    CO-... | $XXX | vendor: <vendor_name> | due: 03/05/YYYY

── ⏳ 正常进行中 ─────────────────────────────
  IN_PROGRESS: E 条
  WAITING: F 条（Complete，等 due date 到）
  OK_PENDING_PAY: G 条（已审批，等付款执行）

── ✅ 正常完成 ────────────────────────────────
  OK: H 条（Complete + Paid）

合计: N recurring orders → M jobs checked

── 📋 附页：销售税组（SERVICE_TAXSUB_03A）──────────
  客户: CO-YYYYMMDD-135（11 sub-orders）
  状态: 全部 JOB_ERROR，历史：一直有问题（从未 Complete）
  处理建议: 独立排查，与系统性 JM 断裂问题无关
```

## 注意事项

- **不用镜像 DB 查付款状态** — `Date_Paid` 滞后率 30-60%（calibration 发现：镜像显示 709 条未付，Order DB 实际只有 268 条未付）
- **Order DB API 直查** — 用你的 order-db-query 脚本或直接 `urllib.request` 调 REST API
- **`field_468`（Due Date）是 equation 字段** — Order DB API "is blank" 可以正确判断。Due Date = `01/11/1970` 在 API 里不算 blank，是默认值
- **Job Error = 缺 JM/CS** — 这是最大的前置问题（calibration 发现某月 128 个 recurring job 里 ~70% 是 Error）
- **每月 recurring job 由自动化 scenario 在 1 号自动创建** — 如果 NO_JOB，检查 scenario 是否正常
- **`field_469`（OKToPay）** — boolean，审批通过后设为 Yes，触发付款流程
- **IP/Trademark 类 vendor 付款** — 不在 recurring scope 内，但常占 vendor 未付的大头。如需审查，单独跑

## Calibration Lessons

### Round 1 — 初次 calibration

1. **镜像 DB 不可信用于付款判断** — `Date_Paid` 滞后严重。709 条镜像显示未付，Order DB 实际只有 268 条（62% 假阳性）
2. **从 transactions 出发会拉出 42K+ 条无关记录** — 先确定"本月该交付的订单"，再查 job 和 payment
3. **Job Error 是最大问题** — 某月 recurring job 中大多数是 Error 状态（缺 JM/CS）。vendor 付款问题是下游症状
4. **字段确认：**
   - Invoice Order Number = `field_1052`（纯文本），不是 connection 字段
   - Date Created = `field_146`
   - Vendor = `field_507`（connection）/ `field_1009`（text）
   - Order DB API 对不可 filter 的字段**静默返回全库**，不报错
5. **Transaction `Job` 是 connection 字段** — 可直接用 job record_id filter
6. **Due Date = `01/11/1970` = 默认空值**（API "is blank" 不匹配此值）
7. **真正的 OVERDUE 很少** — 大部分问题在上游（job 没启动、vendor 没分配）

### Round 2 — 第二次 calibration

8. **serviceId 白名单设计错误** — 导致漏掉不在白名单里的服务。正确做法：去掉白名单，改为从 Order DB job 出发 + recurringordernews 身份验证
9. **自动化会重复创建 job** — 同一 invoiceId 可出现 4-6 个月内 Error job。必须按 invoiceId 去重，否则 JOB_ERROR 计数严重虚高
10. **JOB_NOT_STARTED 没有显示在报告里** — 脚本有此分类但未在输出中展示，是 bug。需要在报告里显示
11. **从 vendor 维度反查是有效补充** — 通过查某个 vendor 的所有当月 job，可能发现 recurringordernews 漏掉的订单。非 recurring（Formation、ADDPAY）的可正确排除
12. **一次性服务（Formation 等）不是 recurring 服务** — 即使出现在当月 job 里也不应进入审计范围，recurringordernews 身份验证会自然过滤掉
