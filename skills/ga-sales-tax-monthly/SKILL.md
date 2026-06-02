---
name: ga-sales-tax-monthly
description: Georgia monthly sales tax filing (ST-3), via Georgia Tax Center (GTC) template upload. Trigger via "/ga-sales-tax" or "file GA sales tax" or "GA monthly filing".
mode: confirmed
verified: 2024-03-21
---

# Georgia Monthly Sales Tax Filing Skill (ST-3 / GTC Template Upload)

**Scope:** Georgia monthly sales tax (Sales and Use Tax)
**Portal:** Georgia Tax Center (GTC) — https://gtc.dor.ga.gov/
**Filing method:** Excel template fill → upload to GTC → submit + pay
**Version:** ✅ Confirmed (calibrated on Client A Feb filing)

> This skill shows how to handle a state that **does not support online form entry** — you prepare an Excel template offline and upload it. The gotchas around the Excel encryption and save-as step are the meat of the skill.

---

## Tech Dependencies

| Dependency | Use | Install |
|---|---|---|
| Python 3.11+ | Data aggregation | system |
| `iconv` | CSV transcode | system |
| Microsoft Excel | Open GA DOR encrypted template (.xls) | installed |
| `fill-ga-gtc.py` | Auto-fill Excel template (via AppleScript) | `scripts/fill-ga-gtc.py` |
| Playwright MCP | GTC login, upload, submit | Claude Code built-in |

---

## Prerequisites

| Input | Source | Use |
|---|---|---|
| GTC account (Logon ID, Password) | Client baseline | Log in to GTC |
| Sales & Use Tax Account # | Same (format `175-XXXXXX`) | Account identifier |
| Filing period sales CSV | Client upload | Compute per-jurisdiction totals |
| GA DOR Excel template (.xls) | `dor.georgia.gov/sales-use-tax-import` | Fill and upload |

---

## GA Tax Structure

| Level | Rate | Notes |
|---|---|---|
| State | 4% | Uniform |
| County | 1–4% | Varies (LOST / SPLOST / HOST / ELOST) |
| Total | 5–8% | State + County |

> GA has no city-level rate except Atlanta (special codes `060A`/`044A`). County rate bundles all local taxes (LOST, SPLOST etc).

---

## Key Rules

- **Deadline:** 20th of the following month. Weekend/holiday rollover to next business day.
- **Zero return:** required even with $0 sales.
- **Template version:** GA DOR publishes a new template every quarter (e.g. `Version1_1Q26.xls`) with embedded current-quarter rates. **You must use the correct quarter's template.**
- **Vendor's Compensation:** 3% discount for on-time filing (on first $3,000 of tax due).
- **Late penalty:** 5% of tax due + 1%/month (capped at 25%).
- **Template encryption:** the .xls has workbook encryption — only Excel can open it; Python libraries (openpyxl, xlrd) cannot.

---

## Filing Steps

### Step 1 — Prepare data

Aggregate platform data by GA jurisdiction (county code). Output a per-jurisdiction CSV.

### Step 2 — Fill the GA template

```bash
python3 scripts/fill-ga-gtc.py \
  --csv /path/to/ga-jurisdictions.csv \
  --template /path/to/GA-Template-QxYY.xls \
  --output /path/to/filled-template.xls
```

Under the hood, this uses AppleScript to drive Excel (required for the encrypted .xls). The script:
1. Opens the template in Excel
2. Prompts Excel to Enable Content (VBA macro trust)
3. Runs the VBA `Calculate` macro to seed rate columns
4. Writes per-jurisdiction rows to the Distribution sheet
5. Saves

### Step 3 — ⚠️ Save as .xlsx (CRITICAL)

The GTC portal **rejects the raw encrypted .xls format**. Before upload, save the filled template as .xlsx:
1. In Excel, File → Save As
2. Format: `.xlsx` (Excel Workbook)
3. Overwrite or save alongside

### Step 4 — ⚠️ Delete the `000 - State` row

On the Distribution sheet, there's a header-like row labelled `000 - State`. **GTC's upload will error if this row is present** — delete it before saving the final .xlsx.

### Step 5 — Log in to GTC

**URL:** `https://gtc.dor.ga.gov/`

Log in with client credentials. Navigate to: Sales & Use Tax account → **Upload Return**.

### Step 6 — Upload the .xlsx

- Click Upload
- Select the .xlsx file
- GTC validates and displays totals
- If validation fails, GTC returns specific errors (rate mismatch, locality code unknown, total doesn't reconcile). Investigate and re-upload.

### Step 7 — Review and HITL

GTC displays a summary page. Same HITL pattern as VA — screenshot, confirm with user, then submit.

### Step 8 — Pay

GTC prompts for payment after return submission. Pay via:
- Client's linked bank account (ACH) — set up during account initial setup
- Or credit card (fee applies)

Don't submit payment without explicit user confirmation (irreversible).

### Step 9 — Capture confirmation

GTC generates a confirmation number. Screenshot and record.

---

## After Completion

Same as VA — screenshots, filing calendar, upload to order DB job, `active-work.md`.

---

## FAQ

| Issue | Handling |
|---|---|
| "File type not supported" | Saved as .xls instead of .xlsx — re-save and re-upload |
| "Row 000 - State not permitted" | Delete that row from Distribution sheet and re-upload |
| Locality code unknown | Reference GA DOR locality code table for the current quarter |
| VBA macro doesn't fire | Manually: Excel → Developer → Macros → run `Calculate` |
| Client has no linked bank in GTC | Set up via Payments → Bank Accounts → Add (one-time setup) |

---

## Calibration Lessons

> Source: Client A Feb filing, 2024-03-21
> - GTC strictly rejects encrypted .xls — must save-as .xlsx after filling
> - `000 - State` row in Distribution sheet is a legacy artifact; delete before upload or the upload errors with no clear message
> - VBA Calculate macro must run before save, or rate columns are blank (rows show taxable but no calculated tax)
