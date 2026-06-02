---
name: write-gov-sop
description: Generate a Standard Operating Procedure (SOP) skill for any service that requires operating a government portal. Applies to state registrations, renewals, sales tax, tax agency filings, import/compliance registrations, etc. Trigger via "/write-sop <service>" or "write SOP for <filing>".
---

# Write-Gov-SOP Skill

## Core Principle

**The SOP is the asset; the first filing is the calibration.**

- An SOP is a generic reusable procedure. Customer-specific info stays as placeholders (`{{RFC}}`, `{{EIN}}`, "see order questionnaire").
- The first real filing's purpose is **not just to complete that filing** — it's to calibrate the SOP.
- Output lives in two versions: ⚠️ draft (from research) → ✅ confirmed (after hands-on verification).
- **Final form is a Claude Code skill**, in `~/.claude/skills/`, runnable in two modes:
  - **Manual mode:** the operator reads the steps and does them; Claude assists from the side.
  - **Playwright mode:** Claude drives the browser via the Playwright MCP; the operator confirms only at key gates.

## Triggers

- `/write-sop <service description>` — e.g. `/write-sop PA toy registration renewal` or `/write-sop SAT CFDI invoicing`
- `/write-sop <order ID>` — pull service type from the order, but **the SOP itself is generic**
- "Write SOP for [filing type]"
- "Generate an operations guide for [service]"

---

## Phase A — Generic SOP Draft

### A1 — Confirm Scope

Before researching, confirm with the user:
- Service type / country / state / agency
- Which portal or government system
- New application vs. renewal vs. periodic filing
- Any historical reference materials (prior filings, confirmations, screenshots)

**Prerequisite checks by service type:**
- US federal tax: does the entity have an SSN/ITIN? If not → paper path
- US state-level: varies; confirm during research
- Mexican SAT: are e.firma / CSD / RFC + contraseña in hand?
- Other jurisdictions: corresponding authentication

### A2 — Research the Procedure

Use a **research webhook** (Perplexity + Gemini style, not raw Perplexity) — the combined search-and-analysis approach is materially better at field-level accuracy than raw web search.

```bash
curl -s -X POST "$RESEARCH_WEBHOOK_URL" \
  -H "Content-Type: application/json" \
  -d '{"query": "...", "context": "..."}'
```

**The prompt must explicitly distinguish two kinds of information:**
1. **System-enforced requirements** — what the online system actually requires/validates before it lets you submit
2. **Legal compliance advice** — what's legally advisable, regardless of whether the system enforces it

> Search-LLMs tend to conflate legal advice with system prerequisites. Always ask: "Is X actually enforced by the registration system, or is it a separate legal compliance step?"

Research checklist:
- Is there an online portal? URL?
- Required documents list
- Official fees
- Processing time
- Portal account registration process (if needed)
- Foreign-entity special requirements
- **Any prerequisite government steps** — confirm whether the registration system enforces them or whether they're compliance-only

### A3 — Cross-Verify (Don't Skip)

After the webhook returns, **verify; don't trust**.

Verification methods:
1. **WebFetch the official page** — pull the actual portal page, FAQ, form fields
2. **Rank sources** — official government page > webhook synthesis > third-party blog
3. **Flag doubts** — if research says "you must first do X" but the official page doesn't mention it → tag as "compliance note" rather than a hard step
4. **Cross-check fees** — the official portal's displayed fee wins over any researched number
5. **Historical materials** — if the user has a prior filing, use the physical artefact to verify codes and field values (far more reliable than research)

Self-audit checklist:
- [ ] Is every "prerequisite step" backed by an official source as system-enforced?
- [ ] Are codes/IDs cross-verified against historical materials → official directory → research results?
- [ ] Are fee figures from an official source?
- [ ] Is the operational path based on an actual portal entry point?

**If you're still unsure after verification → tell the user where and why.** Don't dump every finding; only escalate genuine doubts.

**⚠️ Search-LLM limits (operational lesson):**
- Search-LLMs are decent on legal text and general procedure; they **hallucinate on government-portal specifics** (button positions, field names, migration status between old/new portals)
- Example: a search-LLM claimed a tax portal had migrated to a new system; in practice (verified with real filing) it was still on the legacy portal
- **Reliability order:** hands-on screenshots / direct observation > official announcements > search-LLM > third-party blogs
- For portal-operation questions, treat search-LLM output as "hypotheses to verify," not SOP content

### A4 — Generate the Generic SOP Draft

The output is a **skill-ready markdown file** with frontmatter + dual-mode steps.

**Frontmatter:**
```yaml
---
name: [service-slug]        # e.g. file-xx-yy, renew-pa-toy-reg
description: [trigger description]. Use when user says "/[slug]" or "[trigger phrase]".
mode: draft                 # draft → confirmed after calibration
verified: null              # date after calibration
---
```

**Step structure (every step has both modes):**

```markdown
## Step N — [Action]

**URL:** [specific portal URL]
**Expected result:** [observable page/state change]

### Manual mode
> Field-by-field:
| Field (original label) | How to fill | Source |
|---|---|---|
| RFC / EIN | See CSF / Customer order | Order |
| [Field] | Hardcoded: 82101603 | Fixed value |
| [Field] | System-auto, leave blank | — |

### Playwright mode
\```
browser_navigate: [URL]
browser_fill: [selector] → [placeholder, e.g. {{RFC}}]
browser_select_option: [selector] → [option value]
browser_click: [selector]
browser_wait_for: [expected element/state]
browser_take_screenshot: [archive path]
\```
> ⚠️ Selector not yet validated in production — calibrate with `browser_snapshot` on first real run.
```

**Full file structure:**
```markdown
---
[frontmatter]
---

# [Service Name] SOP Skill

**Scope:** [service / system]
**Entry URL:** [portal homepage]
**Version:** ⚠️ Draft — calibration pending first real filing

## Prerequisites
| Material | Source | Use |

## Step 1 — ...
[dual-mode format]

## Step 2 — ...
...

## After Completion
- [ ] Expected result
- [ ] Archive: screenshots → [path convention]

## FAQ
| Question | Handling |

## Legal/Compliance Notes (separate from operational steps)
```

**Key conventions:**
- **Customer info is ALWAYS `{{placeholder}}`** — Playwright substitutes directly; manual mode shows the source
- **Hardcoded values stated explicitly** — e.g. `ClaveProdServ = 82101603`, written verbatim in both modes
- Field names use the **system's original language** (English / Spanish / other); explanations in the operator's language
- Dropdowns: write out the exact option value; if unsure → tag ⚠️ with "confirm during calibration"
- **⚠️ Any step/selector/field not yet verified live → tag ⚠️**

**Standard default values (your team's conventions):**
- Registration email: team support account
- Passwords: save to 1Password immediately
- Company address/phone: your company's operational address
- Uncertain fields: screenshot and ask, don't guess

### A5 — Save the Draft

**Output:** skill markdown → `~/.claude/skills/[service-slug]/SKILL.md` (for Claude to load)

> Phase A only produces the skill markdown. The human-readable Instruction PDF (Phase B4) comes after calibration, because it needs real screenshots.

Tell the user: draft skill written to `~/.claude/skills/[slug]/SKILL.md`. **Needs Phase B calibration before the CS Instruction PDF can be generated.**

---

## Phase B — Calibrate via First Real Filing

> Tell the user: "The SOP draft is ready. Now run one real filing end-to-end — the goal is to calibrate the SOP, not just complete this one case."

### B1 — Prepare Calibration Inputs

Gather this specific filing's materials (client questionnaire, order info, etc.). Optionally generate a **pre-filled operations sheet** (generic SOP with placeholders replaced by this filing's specific values) so the operator has something to execute from.

### B2 — Live Calibration

**⚠️ Context-awareness rule (prevent long-session amnesia):**

Government-portal operations often span many steps, many pages, long waits — easy to fill up Claude's context. So:

1. **Write back to the SOP as you go** — every time you finish a form page, **immediately** write observed field names, field order, dropdown option values, system behavior back to the SOP markdown file. Don't batch.
2. **Writeback takes priority over continuing** — if the current page has 5+ new discoveries, stop and update the SOP before moving on. The SOP is persistent; the context isn't.
3. **Record fields as tables** — system form fields in the SOP markdown as `| Field | Description | Action |` table. More precise than prose.
4. **Note system behavior** — mark auto-calculated fields "system auto"; annotate load times; note pop-up/dialog behavior ("XXX pops up, click YYY to dismiss").
5. **If nearing context limit** — save current findings to the SOP, then tell the user current progress + remaining steps so the next session can resume cleanly.

**Mode A — Playwright takes over (Claude Code environment, preferred):**
1. `browser_navigate` to the portal entry
2. User/operator handles login (includes e.firma / captcha / other manual gates)
3. After login, Claude takes over: `browser_snapshot` the real page structure, page by page, compare against the SOP draft:
   - Field names / selectors match?
   - Order match?
   - Dropdown values match?
   - Any missing / extra fields?
4. After each page, immediately update the corresponding step's Playwright block (replace placeholder selectors with live values)
5. `browser_take_screenshot` for every key step
6. Record every deviation

**Mode B — Operator screenshots & feeds back (when browser takeover isn't possible):**
1. Operator works the draft SOP manually, screenshotting each step
2. Claude reviews screenshots, reconciles fields and flow
3. Record deviations, update manual-mode tables

### B3 — Update to Confirmed Version

Based on calibration findings:
1. Correct wrong field names / codes / ordering (manual-mode tables)
2. Replace placeholder Playwright selectors with live ones
3. Add missing fields and steps
4. Remove nonexistent fields
5. Drop ⚠️ tags, replace with ✅
6. Update frontmatter: `mode: confirmed`, `verified: [date]`
7. **Embed lesson sources** — for each calibration fix, annotate the relevant step:
   ```
   > Lesson source: [client pseudonym] [date], [event description]
   ```
8. The skill file stays at `~/.claude/skills/[slug]/SKILL.md`; update in place. Claude auto-loads on next trigger.

### B4 — Generate the CS Instruction PDF

**The skill markdown is for the agent. The Instruction PDF is for humans. Same content, totally different format.**

**Instruction PDF requirements:**
- Pure steps + screenshots, **no Playwright code blocks**
- Explanations in operator's language; field names in original language
- Screenshots embedded under each step so the operator knows what the finished step should look like
- **Screenshots must be redacted** — client-specific info (EIN, account, password, bank info, company name, address) is masked, so operators don't accidentally copy a prior client's values

**Generation flow:**

1. **Collect screenshots** → `~/.claude/skills/[slug]/screenshots/`
2. **Redact screenshots** → `screenshots/redacted/`
   ```python
   from PIL import Image, ImageDraw
   img = Image.open(path)
   draw = ImageDraw.Draw(img)
   draw.rectangle((x1, y1, x2, y2), fill='#555555')
   img.save(redacted_path)
   ```
3. **Generate HTML** (screenshots embedded as base64, no external dependencies)
   - Style: readable font, sensible font sizes, clear section headings, tip/warning colour blocks
   - Structure: metadata box → prerequisites → each step (description + screenshot + caption) → FAQ table
   - `page-break-before: always` to control paging
4. **Render PDF**
   ```python
   from weasyprint import HTML
   HTML(filename=html_path).write_pdf(pdf_path)
   ```
5. **Output locations:**
   - HTML source: `~/.claude/skills/[slug]/[Name]-Instruction.html`
   - PDF: `~/Desktop/[Name]-Instruction.pdf`

---

## Notes

- Fees are collected **after** the flow is confirmed to work end-to-end. Don't ask the client for payment at step 1.
- For government-account services, first check if the client or a historical agent already has an account before registering a new one
- Renewals are usually much simpler than new applications — triage first
- Official portal's displayed fee is the source of truth; search-LLM numbers are reference-only
- **"Legal compliance advice" ≠ "System prerequisite"** — search-LLMs often conflate these. Operational steps = what the system actually requires. Compliance notes = separate tail section.
- **Historical materials are the most reliable validation source**. If you have a prior filing, use it to verify codes and fields.

**Sales-tax SOPs — special conventions:**
- The skill markdown must include a **Data Preparation** section: parse the client's uploaded CSV/Excel → aggregate by jurisdiction/tax type → output per-jurisdiction totals for form-filling
- Data-prep scripts live in the skill markdown (for agent execution); the Instruction PDF just says "data prepared by agent, CS confirms totals"
- Clients uploading from Chinese systems may send GBK/GB2312-encoded CSVs — document the transcoding step

**Tax-return SOPs — special conventions:**
- **Cite legal provisions** — next to each calculation or filing rule, note the legal authority (e.g. local tax code article numbers)
- **Separate "system operation" from "legal logic"** — steps describe what to click; legal rationale in blockquote
- **Date/deadline rules** — note weekend/holiday rollover behavior and validity windows for payment codes
- **Calculation formulas must be complete** — don't skip intermediate variables
- **Invoice classification impact** — if the system classifies invoices (e.g. PUE/PPD/REP equivalents), document each classification's different calculation effect
