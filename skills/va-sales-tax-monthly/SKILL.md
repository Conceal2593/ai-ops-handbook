---
name: va-sales-tax-monthly
description: Virginia monthly sales tax filing (ST-1), via the Virginia Tax Business iFile client portal. Trigger via "/va-sales-tax" or "file VA sales tax" or "VA monthly filing".
mode: confirmed
verified: 2024-03-19
---

# Virginia Monthly Sales Tax Filing Skill (ST-1)

**Scope:** Virginia monthly sales tax return (Out-of-State Dealer, Tax Type 12)
**Portal:** Virginia Tax Business iFile — https://www.business.tax.virginia.gov/
**Form:** ST-1 (replaced ST-9/ST-8/ST-7/ST-6 starting April 2025)
**Version:** ✅ Confirmed (calibrated on Client A Feb filing)

> This is an archetypal example of a **state sales-tax filing skill**. The structure (dependencies → data prep → login → form-filling → submission → record) generalises to any state's monthly filing.

---

## Tech Dependencies

| Dependency | Use | Install |
|---|---|---|
| Python 3.11+ | Data aggregation script | system |
| `iconv` | CSV GBK → UTF-8 transcode | system |
| Playwright MCP | Browser automation (login, fill, submit) | Claude Code built-in |
| Pillow (PIL) | Screenshot redaction (for Instruction PDF) | `pip3 install Pillow` |
| WeasyPrint | HTML → PDF render | `pip3 install weasyprint` |
| Order DB query script | Fetch client-uploaded files | `scripts/order-db-query.py` |

---

## Prerequisites

| Input | Source | Use |
|---|---|---|
| Client iFile account (Account #, User ID, Password) | Client baseline sheet | Login |
| Account # = EIN with dashes removed (e.g. 93-XXXXXXX → 93XXXXXXX) | Same | Login field |
| Filing period sales data (platform tax export CSV) | Client upload in order DB | Compute per-jurisdiction totals |

---

## Data Preparation

### 1. Download and transcode the client CSV

```bash
# Platform exports are often GBK-encoded when the client uses Chinese tooling
iconv -f GBK -t UTF-8 raw-platform-data.csv > platform-utf8.csv
```

### 2. Aggregate by jurisdiction

```python
import csv
from collections import defaultdict

def calc_va_st1(filepath):
    rows = []
    with open(filepath, newline='') as f:
        reader = csv.DictReader(f)
        for row in reader:
            if row.get('DestinationState', '').strip() == 'Virginia':
                rows.append(row)

    # Aggregate by locality code
    gross_sales = 0
    by_locality = defaultdict(lambda: {'taxable': 0, 'collected': 0})
    for row in rows:
        locality = row['LocalityCode']
        taxable = float(row.get('Taxable', 0) or 0)
        collected = float(row.get('TaxCollected', 0) or 0)
        by_locality[locality]['taxable'] += taxable
        by_locality[locality]['collected'] += collected
        gross_sales += float(row.get('GrossSales', 0) or 0)
    return {
        'gross_sales': gross_sales,
        'by_locality': dict(by_locality)
    }
```

Output: per-locality totals + overall gross sales, ready for form entry.

---

## Filing Steps

### Step 1 — Log in

**URL:** `https://www.business.tax.virginia.gov/VTOL/Login.seam`

**Expected:** land on the Business iFile home page after login.

Fields:
| Field | How to fill |
|---|---|
| Account Number | EIN with dashes removed |
| User ID | Client baseline |
| Password | Client baseline (rotate per your credential-rotation policy) |

### Step 2 — Open a new ST-1 return

From the home page, click **File a Return** → **Sales Tax** → **ST-1**.

### Step 3 — Select period

Pick the filing month. The system will prefill blank or prior values depending on configuration.

### Step 4 — Fill gross sales and taxable sales

| Field (original label) | How to fill |
|---|---|
| Gross Sales | `gross_sales` from data prep |
| Exempt Sales | (if any, from platform exempt flag; usually 0 for out-of-state dealer) |
| Taxable Sales (State) | Sum of taxable across all VA localities |

### Step 5 — Locality breakdown

VA requires per-locality taxable amounts. The system has a Schedule where you enter locality code + taxable amount per row.

**Playwright mode:**
```
for locality_code, data in by_locality.items():
    browser_click: [add row button]
    browser_fill: [locality code input] → locality_code
    browser_fill: [taxable amount input] → str(data['taxable'])
    browser_press_key: Tab
```

⚠️ After filling all rows, verify the system-calculated tax matches the `collected` total from platform data. Discrepancies usually indicate:
- A locality was missing from the breakdown (platform had it, you didn't enter)
- Rate mismatch (platform used old rate, system uses new rate or vice versa)
- Exempt-sale handling differs

### Step 6 — Review summary page

**Don't submit yet.** Screenshot the summary. Verify:
- [ ] Gross sales matches data-prep output
- [ ] Locality lines match per-locality totals
- [ ] System-calculated tax roughly matches platform's `tax collected`
- [ ] Penalty/interest = $0 (if you're filing on time)

### Step 7 — HITL: stop before submit

Tell the user: "I'm ready to submit. Here's the summary screenshot. Confirm to proceed."

Only after explicit "confirm" / "submit" → click the Submit button.

### Step 8 — Capture confirmation

After submit, the system shows a confirmation page with a confirmation number.
- `browser_take_screenshot` — confirmation page (mandatory)
- Record the confirmation number

---

## After Completion

- [ ] Screenshots saved to `~/Desktop/Filings/VA-YYYY-MM/`
- [ ] Confirmation number recorded in filing calendar
- [ ] Confirmation PDF uploaded to order DB: find the current month's job → upload to that job's Documents field (not the order itself — upload to the right job)
- [ ] Update `active-work.md` VA section

---

## FAQ

| Issue | Handling |
|---|---|
| "Account not found" at login | Verify EIN format (no dashes) + account type = Retail Sales |
| Locality code not accepted | Refer to VA Tax locality code list (ask the webhook if stale) |
| System tax vs. platform tax diverge | Recompute per-locality; likely a missing locality or rate drift |
| Forgot to save before logout | VA iFile doesn't auto-save; restart from Step 2 |

---

## Calibration Lessons

> Source: Client A Feb filing, 2024-03-19
> - VA iFile requires EIN without dashes for the Account Number field — system silently fails with dashes
> - Platform CSV 'Destination State' column appears only when client has sales in multi-state regions; filter carefully
> - Summary page's rate display is the current effective rate, not the historical rate — reconciliation must account for rate changes mid-period
