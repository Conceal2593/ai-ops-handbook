# Redaction Log

This file documents what was removed / genericized when turning the source material into this public repo. For future reference and auditability.

> **Note on this log itself:** it describes redactions by *category*, not by reproducing the values that were scrubbed. A redaction log that lists the real company name, client names, staff, service codes, and IDs it "removed" would defeat its own purpose. Earlier revisions of this file did exactly that and have been rewritten (and history scrubbed) to fix it.

## Source

The source is an internal operations workspace built over ~6 months at a B2B SaaS compliance-services company. The workspace itself is not published. This repo is a **sanitized reference template** — structure and methodology preserved, identifying and sensitive information redacted.

## Redaction Categories

### Identity / PII

- **All staff names** (colleagues, the author of the source, CS/PM/Dev team members) → replaced with role labels ("CS Lead", "PM", "Dev Lead", "Team Lead")
- **All client / customer company names** (real brands that purchased services) → replaced with `Client A`, `Client B`, `Client C`, or removed entirely
- **All vendor / partner names** (specific CPAs, lawyers, compliance partners, individual contractor names) → abstracted to "vendor", "partner", "CPA partner", `<vendor_name>`, or removed
- **All external consulting / accounting firm names** (and the individuals at them) → abstracted to generic role descriptions
- **Personal email addresses** (staff + client) → replaced with `ops@example.com`, `support@example.com`, `vendor@example.com`
- **A real hardcoded staff email** found in one Make scenario's documentation → replaced with a generic example
- **The author's own name** is kept only in `LICENSE` and `README.md` credits. Not in example content.

### Company-specific identifiers

- **The source company's name** (in English, Chinese `.cn`, and internal-slang variants) → replaced with `AcmeOps`
- **Company domain** → replaced with `example.com`
- **Company physical address + phone** (used as default for government-portal registration) → removed; left as "your company's operational address"
- **Order ID patterns** (the real prefix conventions) → generic example `CO-YYYYMMDD-NNN`
- **Specific internal service codes** (the real internal service IDs) → generic `SERVICE_XXX_NN` format
- **Business-line names** — kept 1 as an archetypal example ("US Sales Tax") per the redaction brief; others abstracted or omitted
- **Vendor portal URL** → `vendor-portal.example.com`
- **Internal workspace paths** that embedded the company name → rewritten to the repo's generic equivalents

### Credentials & System IDs

- **All API tokens / keys / passwords** — searched for `Token:`, `Bearer`, `API_KEY`, `password`, `hook_id`, `.env` references. None present in output.
- **Live login credentials** discovered in one state sales-tax skill (a real portal username + password were literally in the frontmatter) → scrubbed; replaced with "from client baseline / credential store" phrasing
- **Webhook URLs** (Make.com hooks of the form `https://hook.us1.make.com/<hash>`) → replaced with `https://hooks.example.com/<REDACTED_WEBHOOK>` placeholder
- **MongoDB connection strings / cluster hostnames** → removed; replaced with env-var name pattern
- **Basecamp account ID, project IDs, list IDs** (numeric) → removed; only the shape is documented
- **Knack `APP_ID`** (real UUID) → described as pattern, not the specific value
- **Make `Team ID`, hook IDs, and numeric scenario IDs** → removed from examples; described as placeholders
- **Zendesk group IDs, requester IDs, custom field IDs** → removed; the shape is described
- **Google Sheet IDs** (URL paths) → removed; described as pattern
- **`profile_N` role IDs** in Knack — kept as pattern (illustrative) since they're generic role slots, not unique identifiers
- **`object_N`, `field_NNN`** — kept as pattern (illustrative) with a clarifying note that they're examples
- **Staff `record_id` values** (MongoDB ObjectIds) → scrubbed; replaced with `<REDACTED_USER_ID>` or removed entirely

### Financials

- **Specific dollar amounts tied to real transactions** (vendor payments, client pricing, CPA fees) → replaced with `$X,XXX` or "per your pricing"
- **Revenue numbers, growth figures, client count** → removed
- **Real bank / ACH / routing numbers** → none found in source; confirmed clean

### Personal / Dated Details

- **Specific filing confirmation numbers** (from real filings) → replaced with placeholder `XXX`
- **Real order IDs in example output** → generic `CO-YYYYMMDD-NNN`
- **Client-specific calibration notes** (which client, which filing month) → generalised ("Client A — Feb filing, YYYY-MM-DD") or to round numbers ("Round 1", "Round 2")
- **Real dates** tied to operational events — kept only when generic ("YYYY-MM-DD" format or illustrative); removed when tied to specific real filings

### Content Deletions (Not Ported at All)

Some source content was **not carried over** — deleted rather than redacted — because abstracting them would leave a shell with no value:

- **`clients/` folder** (real client files: tax returns, CFDI data, workpapers, screening reports). Deleted entirely. One representative report (EU Rep compliance screening) was **reconstructed as an abstracted example** in `examples/eu-rep-screening-example.md`.
- **Active handover snapshot + handover progress tracker** — highly sensitive (real client names, dollar amounts, staff names, live webhook URLs, live staff emails). Not ported.
- **`projects/` folder** (business-line-specific subfolders) — not in scope.
- **Full skill library** (30+ skills) — 6 ported: `write-gov-sop`, `review-completed-jobs`, `tn-sales-tax-monthly`, `va-sales-tax-monthly`, `ga-sales-tax-monthly`, `payment-auditor`. The other state sales-tax skills would be redundant copies; the business-specific ones don't generalise.
- **Secondary tool guides** — only 4 of ~30 ported. Others were vendor-specific or redundant with the 4 kept.
- **Secondary ops files** — `kpi.md`, `pricing-framework.md`, `service-index.json`, SOPs, templates — either business-specific or not generalisable.
- **`inbox.md`, `active-work.md`, `INDEX.md`** — dynamic state files. Not ported; users should create their own.
- **~Half the Make scenarios** — dropped per selection criteria (business-specific, vendor-specific, or low methodology value). A representative sample was kept.
- **All Python scripts** (`scripts/`) — not ported. Heavy lift to redact; deferred.

### Language / Terminology

- Source was bilingual (Chinese + English). Public version retains bilingual **only for the Make scenario inventory** (as a demonstration that bilingual docs can work). All other files are English-only for token efficiency — explained in the README.
- Domain-specific terms kept unchanged (GPSR, PUE/PPD/REP invoicing, EIN, ST-1, ST-3, TNTAP, GTC, SAT, CSD, e.firma, CFDI, DIOT, ISR, IVA, etc.) — these are public government/regulatory terminology, not source-specific.

---

## Verification

After redaction, grep passes confirmed zero occurrences of: the source company's name (in any form/language), real client brands, real client/vendor/staff/consulting-firm names, real internal service codes, real order IDs, real email domains, and real API tokens / webhook URLs / credentials. The search terms used for this pass are kept **out of this file by design** — listing them would re-introduce the leak.

If you find something that slipped through, please flag it — I'd rather fix than pretend.

---

## Second Commit (additional files ported)

Two additional files were ported after the initial commit, with the same category-level redactions applied:

1. `skills/payment-auditor/SKILL.md` — Chinese-language skill for cross-system vendor payment auditing. Redactions: source company name in the CData schema path → generic `<ops_data>.<ops>.recurringordernews`; real internal service codes → `SERVICE_XXX_NN`; internal workspace paths → repo equivalents; real order IDs → `CO-YYYYMMDD-NNN`; real vendor individual names → `<vendor_name>`; a real dollar amount → removed (methodological point kept); dated calibration headers → `Round 1` / `Round 2`; script names → generic "order-db-query script". Knack `object_N`/`field_N` IDs and the Chinese language were **kept** (illustrative / reads better in original).
2. `playbooks/mexico-monthly-tax.md` — Monthly ISR/IVA/DIOT filing lifecycle. Redactions: real client name → `Client A`; specific filing dates → `YYYY-MM`; internal archive references → generic patterns; external CPA pricing → "per your CPA's pricing"; "Vendor Portal" → "operational portal"; company name in email sign-offs → `[Your Team]`; `==🔵CS==` role markup → `==🔵Operator==`; specific consulting-firm name + individuals → abstracted to "客户方会计顾问 (Chinese 代账)"; specific handover detail → abstracted. All Mexican regulatory terminology kept (public terms).

---

## Items Flagged for User Decision

During redaction, these stood out as "not sure if this should stay":

1. **`field_NNN` / `object_N` identifiers** — kept as examples; the value of the tool guides is showing *how* to document opaque-ID APIs, and their specificity is low-risk (generic Knack-shape IDs, not customer-identifying).
2. **`write-gov-sop`'s references to regulatory frameworks** (SAT / CFDI / e.firma / EN 71 / REACH / ST-1 / DR-15 etc.) — kept; public regulatory terminology, not company-specific.
3. **The abstracted EU Rep screening example** — recognisable in structure to anyone who's seen one. The product category is genericized; the regulatory analysis is deliberately real because that's the point of the example.
4. **The "General Risks" section in the Make inventory** — reads as a retrospective of real issues, but the issues are universal to any Make deployment and the phrasing is generic.
