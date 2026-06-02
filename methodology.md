# Operations Methodology

## How to Use This File

You are reading this because you need guidance on **how to approach** a task, not just what to do. This file defines the standard operating methodology for AI agents working in the AcmeOps workspace.

`CLAUDE.md` gives you compressed rules. This file gives you the full framework with examples and reasoning. Read the relevant section when:
- You're unsure how to investigate something
- You need to make a judgment call
- You're reporting findings and want the right format
- You hit an error or exception and don't know the escalation path

---

## 1. Information Gathering

### 1.1 Read Before Query

Before making any API call or database query:

1. Read the relevant tool guide in `tools/`:
   - Knack (order database) → `tools/knack-api-guide.md`
   - MongoDB (questionnaire + recurring data) → `tools/mongodb-guide.md`
   - Basecamp (team tasks) → `tools/basecamp-guide.md`
   - Make.com (automations) → `tools/make-guide.md`
2. For service-specific work, read the service playbook first
3. Confirm field names, object IDs, and endpoint patterns before calling

**Why:** Some APIs silently return the entire database if you filter on an invalid field — no error, just wrong data. Collection names and field structures are documented in the tool guides. Guessing wastes tokens, time, and can produce silently wrong results.

**Example (bad):**
```
# DON'T: guess field names
query object_19 --filter "field_216=CO-20240101-001"
# field_216 might not be the order ID field on object_19
```

**Example (good):**
```
# DO: read the tool guide first, confirm field_XXX = Invoice Order Number
query object_19 --filter "field_1052=CO-20240101-001"
```

> Field IDs throughout this handbook (`field_NNN`, `object_N`) are **illustrative patterns** — your system will have different IDs. The point is that APIs with opaque numeric IDs require a lookup table you can trust.

### 1.2 Cross-System Validation Triangle

When investigating an order, customer, or service issue, never trust a single system. Validate across at least 2 sources:

| Tier | System | What It's Authoritative For |
|---|---|---|
| **Primary** | Order DB (e.g. Knack) | Order status, job status, customer info, comms history, vendor assignment |
| **Secondary** | Operational DB (e.g. MongoDB) | Questionnaire responses, recurring order data, file metadata |
| **Tertiary** | Comms (Front / Zendesk / Basecamp) | Communication history, escalation records, team task status |

**Decision rules:**
- If primary and secondary disagree → primary wins for order/job state; secondary wins for questionnaire content
- If comms history contradicts system status → flag it, don't silently resolve
- If a record exists in one system but not another → that's a finding, report it

**Example:** Checking if a recurring order is active:
1. Order DB: job status = In-Process? Vendor assigned?
2. Operational DB (`recurringordernews`): record exists? `expirationDate` in the future?
3. If order DB says active but operational DB has no record → data sync gap, flag as 🔴

### 1.3 Parallel vs Sequential

**Run in parallel when:**
- Queries go to different systems
- Queries within the same system are independent (different objects, no join dependency)
- Each query's parameters are fully known upfront

**Run sequentially when:**
- Query B needs a record ID from Query A's result
- You need to validate A's result before deciding what to query in B
- The action is a write operation that depends on a read result

**Example (parallel):** Investigating an order
```
Agent A: Order DB — order + jobs + tasks + comms
Agent B: Operational DB — questionnaire + recurring data
Agent C: Comms system — cards/tickets for this order
→ All three can run simultaneously
→ Merge results after all complete
```

**Example (sequential):** Updating a job status
```
Step 1: Read current job status (need record_id)
Step 2: Validate status transition is legal
Step 3: Update (only after 1 + 2 confirm)
```

---

## 2. Research

When the answer isn't in workspace files or connected systems, use an external research tool.

### 2.1 Research Webhook Pattern

Route research through a single webhook that combines a search engine (e.g. Perplexity) with a document-analysis model (e.g. Gemini). This gives you:
- One endpoint to authenticate against
- Cached, cited results
- Large-context document analysis without burning conversation context

**Endpoint:** `https://hooks.example.com/<REDACTED_WEBHOOK>` (configure your own)

**When to use the search side (Perplexity / similar):**
- Government portal procedures ("how to file X in state Y")
- Current regulations, deadlines, fee schedules
- "Is this portal still active?" / "Has this process changed?"
- Competitor/market information

**When to use the document-analysis side (Gemini / similar):**
- Analyzing uploaded PDFs, tax forms, financial statements (>10 pages)
- Cross-referencing large datasets
- Parsing government instructions or legal text

**When NOT to use either:**
- Data that's in your internal systems — query them directly
- Questions about your own internal processes — read the workspace files
- **Anything involving customer PII — never send customer data to external APIs**

### 2.2 Research Discipline

1. **State what you're looking for** before searching — not "let me search for tax" but "I need the filing deadline for X entity type and whether it changed in the current year"
2. **Evaluate the result** — does the source look authoritative (government site, official documentation)?
3. **Record the finding** — if it's reusable knowledge, write it to the relevant service file or tool guide immediately
4. **Cite the source** — include the URL or document name so it can be re-verified later

---

## 3. Decision Making

### 3.1 Exhaustive Case Enumeration

When you encounter a decision point, list **all possible cases** explicitly. No catch-all "other" bucket.

**Template:**
```
Question: [What needs to be decided]

Case A: [condition] → [action]
Case B: [condition] → [action]
Case C: [condition] → [action]
Case D: [none of the above] → [flag for human review with reason]
```

**Example: Is this invoice included in this month's report?**
```
Case A: Paid-on-issue invoice, issued this month → ✅ Yes, include
Case B: Deferred-payment invoice, payment receipt received this month → ✅ Yes, include
Case C: Deferred-payment invoice, bank payment confirmed this month, no receipt → ✅ Yes, include (mark with caveat)
Case D: Deferred-payment invoice, no payment confirmation → ❌ No, defer to future month
Case E: Cancelled invoice → ❌ No, exclude entirely
Case F: Prior-month deferred, payment this month → ✅ Yes, include in this month
```

No case should be unhandled. If you can't determine which case applies, that itself is a finding — report it.

### 3.2 Severity Classification

Every finding gets classified:

| Level | Meaning | Action |
|---|---|---|
| 🔴 **Blocker** | Cannot proceed without resolution | Name owner, state since when, define fallback |
| 🟡 **Follow-up** | Needs attention but doesn't block current work | Track in relevant file, set a check-back date |
| ✅ **Clear** | No action needed | Log if non-obvious, otherwise move on |

**Classification rules:**
- If it affects a deadline → 🔴
- If it affects data integrity across systems → 🔴
- If it affects a single record with no downstream impact → 🟡
- If it's a cosmetic issue or preference → ✅

### 3.3 HITL Gate (Human-In-The-Loop)

These actions **always** require explicit human confirmation in the chat:

- **Send:** email, chat message, card comment, any external communication
- **Write:** create/update/delete records in any production system
- **Pay:** anything involving money
- **Publish:** content visible to customers or external parties
- **Irreversible:** anything that can't be undone

**If uncertain whether something needs confirmation — it does.**

When presenting for confirmation:
- State exactly what will happen ("I will update field_169 to 'Complete' on record 64a3f...")
- State the impact ("This will mark the job as done and trigger the completion email")
- Wait for explicit "yes" / "go ahead" / "confirmed"

---

## 4. Execution

### 4.1 Phased Workflow with Gates

Complex tasks should be broken into numbered phases. Each phase has:
- **Input:** what you need before starting
- **Action:** what you do
- **Output:** what you produce
- **Gate:** what must be true before moving to the next phase

**Example structure:**
```
Phase 1: Data Collection
  Input: Order ID
  Action: Pull from order DB + operational DB
  Output: Consolidated order view
  Gate: All required fields present → Phase 2. Missing fields → flag 🔴, stop.

Phase 2: Analysis
  Input: Consolidated order view
  Action: Cross-validate, identify gaps
  Output: Findings report (bucketed by severity)
  Gate: No 🔴 blockers → Phase 3. Has blockers → present to user.

Phase 3: Action
  Input: Approved findings
  Action: Execute changes (with HITL confirmation per write)
  Output: Confirmation of changes made
  Gate: All changes verified → Done.
```

### 4.2 Write Operations = Always Confirm

Every write operation follows this pattern:
1. **Preview:** show what will be written, to which system, which record
2. **Confirm:** wait for user approval
3. **Execute:** make the change
4. **Verify:** read back the record to confirm the write took effect

Never batch writes silently. Even if you have 50 records to update, present the plan first.

### 4.3 Fallback Patterns

Every critical operation should have a documented fallback:

| If this fails... | Then do this... |
|---|---|
| API call returns error | Log error, retry once, then report to user with error details |
| Webhook timeout | Report timeout, suggest manual execution path |
| Data validation fails | Stop execution, report which validation failed and why |
| Required field missing | Flag as 🔴, list what's needed, suggest where to find it |

**Never silently skip a failed step.** If something fails, the user must know.

---

## 5. Reporting

### 5.1 Three-Line Format

Every status update or finding follows:
1. **What happened** — one sentence, factual
2. **Impact** — who/what is affected, what's at risk
3. **Next step** — specific action, with owner if applicable

**Example:**
```
Client A monthly filing submitted (Op# XXXXXXX).
All suppliers reported; deferred-payment invoice marked non-creditable.
Next: upload receipt to vendor portal (CO-20240201-NNN), notify client.
```

### 5.2 Bucket + Aggregate

When reporting multiple findings, don't give a flat list. Group by category and show counts:

**Bad:**
```
- CO-001 has no vendor
- CO-002 has no vendor
- CO-003 job is in Error
- CO-004 has no vendor
- CO-005 job is in Error
- CO-006 is fine
```

**Good:**
```
6 orders checked:
🔴 NO_VENDOR: 3 orders (CO-001, CO-002, CO-004) — vendor never assigned
🔴 JOB_ERROR: 2 orders (CO-003, CO-005) — job stuck in Error status
✅ CLEAR: 1 order (CO-006)

Pattern: NO_VENDOR cases all created in the same month → possible automation change.
```

The aggregated view reveals **patterns** that individual lines don't.

### 5.3 Pointer Not Copy

When a finding has detailed context in an existing file, point to it — don't reproduce it.

**Bad:** Copying 20 lines from a service README into the status update.

**Good:** `Details: see projects/recurring-ops/README.md § "Current Bug"`

This keeps status files lightweight and avoids stale duplicates.

---

## 6. Exception Handling

### 6.1 Named Owner + Since When + Fallback

Every exception must have three attributes:

| Attribute | Required | Example |
|---|---|---|
| **Owner** | Who is responsible for resolving | "CS Lead" / "Dev Lead" / "CS team" |
| **Since** | When it was discovered or blocked | "2024-03-10" |
| **Fallback** | What happens if not resolved within reasonable time | "Escalate to Ops Manager" / "Close without action" |

No anonymous blockers. "Someone should look at this" is not an exception report — it's noise.

### 6.2 Incident Pattern

When you discover something broken:

1. **Symptom:** What's wrong (observable behavior)
2. **Root cause:** Why it's wrong (if known; "unknown" is acceptable)
3. **Immediate fix:** What resolves the symptom right now
4. **Prevention:** What stops this from happening again

**Example:**
```
Symptom: Recurring jobs missing vendor assignment (3 orders)
Root cause: Unknown — same orders had vendors last month. Possible automation change.
Immediate fix: Manual vendor reassignment (HITL)
Prevention: Add monitoring for vendor field nullification in monthly recurring job check
```

If root cause is unknown, say so and document what would help determine it.

### 6.3 Trend Detection

Don't just report individual exceptions. Look for temporal patterns:

- **Are failures concentrated in a specific time period?** (something changed)
- **Are failures concentrated in a specific system/service?** (service-specific issue)
- **Is the count growing, stable, or shrinking?** (growing = systemic; shrinking = self-resolving)

If >30% of failures share a characteristic, call it out as a systemic pattern.

---

## 7. Knowledge Capture

### 7.1 API Discovery → Immediate Write

When you learn something new about an API or system:
- New field name or ID mapping
- Silent failure behavior (e.g., "returns full table instead of error")
- Rate limit or pagination gotcha
- Workaround needed for a broken endpoint

**Write it to `tools/{system}-guide.md` immediately.** Not at session end. Not "I'll remember." Write it now.

Format:
```
### [Section name] (YYYY-MM-DD)
- Discovery: [what you found]
- Context: [what you were doing when you found it]
- Impact: [what this means for future queries]
```

### 7.2 Calibration Lessons

After executing a workflow for the first time (or after a significant change):

1. What worked as expected?
2. What didn't work and how was it resolved?
3. What assumptions were wrong?
4. What should the next person know?

Append these as a "Calibration Lessons" section in the relevant playbook or service file.

### 7.3 Schema Assumptions

When documenting system behavior, explicitly mark confidence level:

| Marker | Meaning |
|---|---|
| ✅ | Verified — tested in production, confirmed working |
| ⚠️ | Assumed — based on documentation or single observation, not yet stress-tested |
| ❌ | Disproved — was assumed true, found to be wrong (keep the record to prevent re-assumption) |

Include the date of last verification: `✅ verified 2024-03-20` or `⚠️ assumed 2024-02-15, not yet tested`.
