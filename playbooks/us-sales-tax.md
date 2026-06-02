# US Sales Tax — Service Playbook

## Service Overview

AcmeOps provides US state sales tax registration and recurring filing services for cross-border e-commerce clients.

- **Registration:** clients must register for sales tax in each state where they have nexus
- **Recurring Filing:** monthly or quarterly sales tax returns per state
- **Pricing example:** $X,XXX/state/year (set your own)

> This playbook is included as an archetypal example — sales tax is a common compliance service with per-state filing requirements, so the workflow generalizes well.

---

## Current Clients (template)

| Client | Order ID | Active States | Notes |
|--------|----------|---------------|-------|
| Client A | CO-20240101-001, CO-20240102-002 | 16 (4 monthly + 12 quarterly) | Largest client; some states transitioned to quarterly |
| Client B | CO-20240201-010 | 10 (3 monthly + 7 quarterly) | Multiple monthly states |
| Client C | CO-20240301-020 | TBD | Data arrived, filing not yet started |

> Client names/IDs above are illustrative. Track real clients in a separate file (`us-sales-tax-client-baseline.md`) not committed to a public repo.

---

## Monthly / Quarterly Workflow

### 1. Pull and Process Data

**First step of every filing cycle.**

After the client provides sales data, process the raw data with a **sales tax aggregator**:
1. Open the aggregator tool (GUI or CLI)
2. Feed in the client's exported sales tax report (e.g. from Shopify)
3. Select the filing period (month / quarter)
4. Output: per-state `jurisdiction_XX.csv` for use in subsequent filings

**If the tool fails (environment issue, abnormal file format, etc.):** hand the raw CSV to an AI, ask it to aggregate by state — taxable sales + tax collected per jurisdiction. Result should be equivalent to the aggregator's output.

Data sources:
- **Platform tax report** (e.g. Shopify): export via Analytics → Reports → Finance → Tax. Contains gross sales, taxable sales, tax collected per jurisdiction.
- **Client self-aggregation:** some clients send Excel/CSV directly — run it through the aggregator the same way.
- **No data:** CS catches up with client; if still no data, set aside.

### 2. Confirm Filing Calendar

Check your filing calendar (e.g. `us-sales-tax-filing-calendar-YYYY.md`) for:
- Which states are due this month (monthly = every month; quarterly = Jan/Apr/Jul/Oct only)
- Specific deadlines (mind weekend rollover rules)
- Internal target = one business day before deadline

### 3. File

**States with a skill available (recommended):**

| State | Skill | Frequency | Notes |
|-------|-------|-----------|-------|
| TN | `/tn-sales-tax` | Monthly | TNTAP online form |
| CT | `/ct-sales-tax` | Monthly | myconneCT; radio buttons require `page.evaluate` workaround |
| CO | `/co-sales-tax` | Monthly | Revenue Online |
| GA | `/ga-sales-tax` | Monthly | GTC — template upload (not online form) |
| IL | `/il-sales-tax` | Monthly/Quarterly | MyTax Illinois, ST-1 + ST-2 |
| NY | `/ny-sales-tax` | Quarterly | NY Tax Online, ST-100 |
| VA | `/va-sales-tax` | Monthly | Virginia iFile |

**How to use:** tell Claude `/va-sales-tax`, provide client login + taxable sales / tax due data. Claude will:
1. Open browser → log in to the state portal
2. Fill form → screenshot every step
3. Stop before submit for your confirmation
4. Submit → screenshot confirmation page

**States without a skill:**
- Manually log in to each state's portal and file
- Or reference an existing skill's SKILL.md as a manual how-to

### 4. Record

- Save screenshots (confirmation page is mandatory)
- Update the filing calendar's Execution Log
- Upload confirmation to the vendor portal / order DB: find the order → find the **correct month's job** (not the order itself) → upload to the job's Documents field. Watch the month; don't upload to the wrong job.

---

## GA Special Flow

Georgia doesn't support row-by-row online entry — it requires an Excel template upload. Steps:

1. Extract GA jurisdiction detail from the platform data → CSV
2. Run `fill-ga-gtc.py` to fill the GTC Excel template from the CSV
3. The template is **workbook-encrypted .xls** → open in Excel → Enable Content → run the VBA Calculate macro → **save as .xlsx** (GTC rejects the raw encrypted .xls)
4. Upload the .xlsx to the GTC portal
5. **Caution:** delete the `000 - State` row from the Distribution sheet, or upload will error

This is a good example of a gotcha that wastes hours on the first run. Document it in a dedicated guide (`ga-gtc-template-automation.md`) so nobody hits it twice.

---

## Data Source Notes

### Platform Tax Report (e.g. Shopify)

Platform-exported reports contain:
- Per-state gross sales, taxable sales, tax collected
- Breakdown by county/city/district (jurisdiction level)

**Caution:** the platform's "tax collected" is what the platform itself collected — it's not always what you're obligated to report. States have different rules (e.g. Marketplace Facilitator collections that don't need to be re-reported by the seller).

### Sales Tax Aggregator

A tool that normalizes platform CSV exports and splits them into per-state files.

- **GUI:** double-click the app, select file, select period, run
- **CLI:** `python3 scripts/sales_tax_aggregator.py <input.csv> [--states AZ,CO] [--month 1] [--year 2024]`
- Supports multi-file merge, cross-month filtering, Marketplace-Facilitator row inclusion (default: excluded)

### jurisdiction_XX.csv

Aggregator output — per-state breakdown, consumed by skills or manual filing.

---

## Common Questions

### Client changed filing frequency — what do I do?
State revenue authorities may reassign frequency based on sales volume (e.g. IL from monthly to quarterly). When you receive the notice:
1. Update your filing calendar for this client + state
2. Confirm the first due date under the new frequency
3. You may need to submit a registration update (state-specific form)

### Should I file a $0 return?
**Yes.** Most states require a $0 return even with no sales, or they issue a notice / penalty.

### Client isn't providing data — what do I do?
1. CS follows up (they own client comms)
2. If deadline is imminent and no data: file $0, then amend once data arrives
3. Track in `active-work.md` or `inbox.md`

### How do I confirm which states to file this month?
If you maintain a recurring-order collection (e.g. `recurringordernews`), it's your authoritative source — each record is one client + one state. Use it to:
- Confirm which client/state services are **Active** (not expired, not terminated)
- Check `expirationDate` — don't file for states where service has lapsed (confirm with PM on renewal)

Example query:
```
SELECT invoiceId, company_state, status, expirationDate
FROM recurringordernews
WHERE invoiceId IN ('CO-20240101-001', 'CO-20240102-002')
  AND status = 'active'
```

**Monthly vs quarterly:** schema fields `fulfillmentCycle` (1=monthly, 3=quarterly) and `firstMonth` (quarter start month). If fields are null, fall back to the filing calendar.

### How do I handle notices / penalties?
1. Read the notice — late filing penalty, or assessment?
2. Late filing → file the return + draft a penalty waiver letter (use template)
3. Assessment → investigate; could be missed filings or data error
4. Record in client file

---

## Reference Files

| File | Content |
|------|---------|
| `us-sales-tax-client-baseline.md` | Client list + per-state status (not committed publicly) |
| `us-sales-tax-filing-calendar-YYYY.md` | Annual filing calendar + execution log |
| `scripts/fill-ga-gtc.py` | GA template fill script |
| `skills/ga-sales-tax-monthly/` | GA filing skill |
| `skills/tn-sales-tax-monthly/` | TN filing skill |
| `skills/va-sales-tax-monthly/` | VA filing skill |
