---
name: tn-sales-tax-monthly
description: Tennessee monthly sales tax filing, via TNTAP (Tennessee Taxpayer Access Point) client account. Trigger via "/tn-sales-tax" or "file TN sales tax" or "TN monthly filing".
mode: confirmed
verified: 2024-04-16
---

# Tennessee Monthly Sales Tax Filing Skill

**Scope:** Tennessee monthly sales tax (Remote Seller)
**Portal:** TNTAP — https://tntap.tn.gov/eservices/
**Form:** Online form (no paper form number). Includes Schedule B (Local), Schedule C (Single Article), Schedule I (Transit Surcharge).
**Version:** ✅ Confirmed (calibrated on Client A monthly filings)

> This skill is a worked example showing how to handle a state portal with a **per-county line-item schedule** (Schedule B with ~36 TN counties that the client has nexus in).

---

## Tech Dependencies

Same as `va-sales-tax-monthly` — see that skill for details.

---

## TN Tax Structure (agent must-read)

### Rate Structure

| Level | Rate | Notes |
|---|---|---|
| State | 7% | Uniform |
| Local (County/City) | 1.5% – 2.75% | Varies by county; Schedule B |

### Single Article Cap (important)

TN local tax only applies to the **first $1,600** of each item. Above $1,600:
- **$1,600–$3,200:** state tax drops to **2.75%** (Schedule C, Line 2)
- **Above $3,200:** state tax returns to 7%
- **Local tax:** only on the first $1,600; remainder is local-tax-free

### Filing deadline

20th of the following month. Weekend/holiday rollover to next business day.

---

## Data Preparation

Aggregate platform data by TN county. Output:
- `gross_sales` (TN total)
- `exempt_sales` (if any)
- `by_county[county_name] = {taxable, tax_collected}` for ~all counties with sales
- Reconciliation: `sum(by_county.taxable) == taxable_total`

---

## Filing Steps

### Step 1 — Log in

**URL:** `https://tntap.tn.gov/eservices/`

Fields: Username, Password (from client baseline / credential store).

### Step 2 — Navigate to a new monthly return

Home → accounts list → "Sales and Use Tax" account → "File Return" for the current period.

### Step 3 — Header page

Fill:
- Gross Sales
- Exempt Sales
- Toggle "Do you have sales in TN localities?" → **Yes**

⚠️ **CRITICAL:** once you toggle "Yes" and save a draft, **do not toggle Yes→No→Yes** on a later visit. Doing so **wipes the Schedule B county data**. If you must stop partway, leave the toggle as Yes and save the draft as-is.

### Step 4 — Schedule B (per-county line items)

This is the longest part of the filing — each county the client has nexus in is one row.

**Automation strategy (preferred):**

```javascript
// For each county in by_county:
// 1. Click an empty Location cell (the grid has pre-allocated empty rows)
const emptyCell = page.locator('[role="gridcell"].CellCombobox').filter({ hasText: /^$/ }).first();
await emptyCell.click({ timeout: 8000 });
await page.waitForTimeout(1200);

// 2. Pick the county from the dropdown by exact name
const item = page.getByRole('listitem', { name: 'Anderson County - 0100', exact: true });
await item.scrollIntoViewIfNeeded({ timeout: 5000 });
await item.click({ timeout: 8000 });
await page.waitForTimeout(1000);

// 3. Click State Net Taxable Total cell and enter amount
const taxableCell = countyRow.locator('[role="gridcell"].CellCurrency.CellEditable').first();
await taxableCell.click({ timeout: 5000 });
await page.keyboard.press('Meta+a');  // ⚠️ Mac: MUST use Meta+a, not Control+a!
await page.keyboard.type(String(amount));
await page.keyboard.press('Tab');
```

### Critical Gotchas

1. **Mac Control vs. Meta** — `Control+a` on Mac is NOT select-all, leading to "669" becoming "6690.00" (10× error). Always use `Meta+a`.
2. **Filter textbox picks wrong row** — if you type in TNTAP's filter textbox to find a county, it sometimes selects a different jurisdiction. Scroll and select exact match instead.
3. **Draft-save then toggle wipes Schedule B** — see Step 3 warning.
4. **`page.evaluate(click)` doesn't open the dropdown** — TNTAP's dropdown requires a native Playwright `locator.click()` event; synthesised clicks fail silently.
5. **Schedule B total must equal Gross Sales − Exempt** — per-county rounding can leave a $1–$3 discrepancy. Adjust **Gross Sales (Line 1)** to match the county total, NOT the county values themselves.
6. **Retries time out** — some counties are slow to load (session cache). Increase `waitForTimeout` to 1200–1500ms + `scrollIntoViewIfNeeded`.
7. **Duplicate county rows** — TNTAP permits the same county to appear twice. If a script retry creates a zero-value duplicate row, delete it manually.

### Deleting a row
Click the X at the row head → "Delete Row" confirmation overlay → click Yes. The overlay blocks other operations until dismissed.

### Step 5 — Schedule C (Single Article)

Only applies if the client has items >$1,600 each. Most clients with small-ticket SKUs have zero here.

### Step 6 — Review summary, HITL, submit

Same pattern as VA — summary screenshot → HITL confirmation → submit.

Both **Save Draft** and **Submit** re-prompt for password confirmation in TNTAP. Have the credential ready.

### Step 7 — Capture confirmation

TNTAP returns a confirmation number (e.g. `1-XXX-XXX-XXX`). Screenshot and record.

---

## After Completion

Same as VA — screenshots, filing calendar, order DB upload, `active-work.md` update.

---

## FAQ

| Issue | Handling |
|---|---|
| Schedule B amount 10× expected | Meta+a vs Control+a — redo that row |
| Schedule B total ≠ Gross − Exempt | Adjust Gross Sales, not county values |
| Toggled Yes→No→Yes and lost data | Restart from Step 4; don't toggle again |
| Some counties keep timing out | Increase `waitForTimeout` and retry; consider running in smaller batches |

---

## Calibration Lessons

> Source: Client A March filing, 2024-04-16 (Schedule B with 36 counties automated successfully)
> - Native Playwright `locator.click()` is required for TNTAP's dropdown; `page.evaluate` silently fails
> - Always use `Meta+a` on Mac-based CI/workstation; Ctrl+a concatenates instead of replaces
> - Scroll+wait before click is essential for slower counties (Hamblen, Hamilton observed)
