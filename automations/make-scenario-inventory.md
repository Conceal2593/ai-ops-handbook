# Workflow Automation Inventory — Worked Example

> An illustrative cataloguing of 11 Make.com scenarios drawn from a real production ops environment, abstracted and generalised. The goal is to show **how to document scenarios for an ops handover** — risks, systems touched, hardcoded values, gotchas.
>
> IDs like `4450517`, field names, and webhook references are preserved as **structural examples**; real tokens, org-specific strings, vendor names, and customer-identifying details have been removed.
>
> **The most useful thing in this file is probably the "General Risks" section at the end** — those patterns apply to any visual-automation platform.

---

## Category: AI / LLM

### 4450517 — Ask Gemini

**Purpose:** General-purpose LLM proxy. External systems POST a prompt to a webhook, get back a completion. Shared AI service layer so callers don't need their own credentials.

**Data flow:**
1. Webhook receives POST with `prompt_text`, `supplementary_instruction`, `variables`, `file`
2. LLM module sends two user messages to a configured model
3. Webhook Response returns result text as HTTP 200

**Systems:** LLM API (via platform's built-in module)

**Side effects:** Consumes API tokens. No writes to any database.

**Hardcoded values:** Webhook hook ID, LLM connection ID, model version

**Maintenance risk:**
- Model deprecation — preview/pinned model versions will be retired
- No input validation — malformed payloads pass through silently
- No rate limiting or cost controls

---

### 4220265 — AI Proposal Generation (2-stage pipeline, stage 2)

**Purpose:** Second stage of a two-stage AI proposal pipeline. Receives matched service IDs from stage 1, fetches service details + customer inquiry context, generates a rich-text proposal, writes it back to the inquiry record.

**Data flow:**
1. Webhook receives `inquiry_id` and `match_result` (service IDs, clarified needs)
2. HTTP GET to internal API for full inquiry data
3. MongoDB query on `services` collection with `$in` filter for matched service IDs
4. Regex strips non-English locale fields to reduce token usage
5. MongoDB query on `ai-prompts` for the proposal-generation prompt template
6. LLM generates proposal from prompt + service data + customer context
7. Parallel outputs: (a) HTTP PUT updates inquiry with proposal visible to customer, (b) webhook response returns proposal text

**Systems:** Internal API (read + write), MongoDB (`services` + `ai-prompts`), LLM API

**Side effects:**
- Updates customer-visible inquiry record
- Consumes LLM tokens

**Hardcoded values:**
- Internal API endpoints
- MongoDB connection + collections
- Prompt name (read from DB by string match)
- Model + max tokens
- Locale regex (won't catch new languages — Japanese, Korean etc.)

**Maintenance risk:**
- Prompt edits in DB silently affect output quality
- If HTTP PUT fails, webhook still responds success — silent inconsistency
- Adding auth headers to the API breaks the HTTP modules

---

### 4270893 — Simplified Compliance Risk Assessment

**Purpose:** AI-powered compliance / IP risk assessment. Receives product details, fetches prompt from MongoDB, calls a search-capable LLM (e.g. Perplexity Sonar) with web search enabled, returns risk assessment.

**Data flow:**
1. Webhook receives `product_name`, `product_description`, `product_category`
2. MongoDB query on `ai-prompts` for the risk-assessment prompt
3. Search-capable LLM (temperature 0.7, web search on, medium context) generates assessment
4. Webhook response returns text

**Systems:** MongoDB (`ai-prompts`), LLM+search API

**Side effects:** Consumes LLM credits. No data writes.

**Hardcoded values:** MongoDB connection + collection, prompt name, model, temperature

**Maintenance risk:**
- Prompt document rename/deletion breaks scenario
- Model name change
- No timeout handling — caller may timeout on slow responses
- No input validation

> **Pattern of interest:** storing prompts in a database (not in the automation) means they can be edited without re-deploying. Trade-off: no version control on prompts, silent quality drift.

---

## Category: Customer-Pending Escalation

### 4579461 — Customer-Pending Daily Trigger

**Purpose:** Daily escalation for stalled orders. Finds jobs waiting 3+ days on customer action, uses LLM to triage (escalate or skip), creates support tickets for sales follow-up.

**Data flow:**
1. Order DB search for jobs with pending-type = "Customer", status = "In-Process", pending-time-update-field not blank
2. Code module calculates days-since-pending-start
3. Router: only continues if days = 3 (**exact match**)
4. Calls subscenario 4579501 (`get_job_context`) for task/comment/document aggregation
5. LLM triages: ESCALATE (bilingual summary) or SKIP (with reason)
6. Skip path: clears tracking fields on job, creates internal comment
7. Escalate path: MongoDB lookup for sales agent → support-system user search → ticket creation with complex routing (standard vs special-prefix orders vs fallback unassigned)

**Conditional logic:**
- Day = 3 exact match (⚠️ NOT ≥ 3)
- LLM response starts with "skip" → clear fields; else → create ticket
- Order prefix routing: different assignee logic per prefix

**Systems:** Order DB (read + write), MongoDB (inquiry records), support ticketing (create tickets), LLM

**Side effects:**
- Creates support tickets (one per escalated job)
- Clears tracking fields on skipped jobs
- Creates internal comments
- Consumes LLM tokens

**Hardcoded values:**
- Ticketing requester ID, group ID, custom field IDs
- VP URL pattern
- **Day threshold `3` (exact, not ≥)**
- Order prefix patterns
- MongoDB database + collection

**Maintenance risk:**
- **🔴 CRITICAL: day = 3 exact match** — jobs pending 4+ days are never escalated. If scenario fails on day 3, that job is permanently missed. Should be `>= 3`.
- MongoDB actor lookup assumes inquiry exists with sales role
- Ticketing group/requester IDs break if the support system is reorganized
- Order prefix routing is brittle

> **Pattern of interest:** the subscenario pattern (`get_job_context`) isolates data aggregation from business logic. The daily trigger owns *when* and *why*; the subscenario owns *what data*. Easy to reuse the subscenario from other scenarios.

---

### 4579501 — get_job_context (subscenario)

**Purpose:** Reusable subscenario (called by 4579461). Aggregates all context for a single job from the order DB: tasks, internal comments, external comms, documents. Returns a single JSON blob.

**Data flow:**
1. Receives `{ job: record_id }` from calling scenario
2. Order DB search on Tasks by job → Aggregator collects task fields
3. Order DB search on Internal Comments → Aggregator
4. Order DB search on External Comms → Aggregator
5. Order DB search on Documents → Aggregator
6. Returns `{ tasks, internal_comments, external_comms, documents }`

**Conditional logic:** None. Pure data aggregation.

**Systems:** Order DB (4 read-only searches)

**Side effects:** None. Read-only.

**Hardcoded values:** All order DB object IDs and field references (40+ `field_*` IDs in aggregator mappings)

**Maintenance risk:**
- Field ID coupling — schema changes require updating multiple aggregator mappings
- No pagination — default limit 100 per query. Jobs with 100+ tasks/comments have **silently truncated context**.

---

## Category: Operations Automation

### 3302777 — Order Acknowledgement

**Purpose:** The main new-order processing pipeline. Polls for new orders, checks questionnaire status, logs to a tracking spreadsheet, marks confirmation tasks complete, sends customer confirmation email, updates job status, flags missing questionnaires to team comms, triggers specialised flows for certain service types.

**Data flow:**
1. Reads latest processed auto-ID from a Google Sheet cell
2. Order DB search for orders with auto_id > latest (limit 1000)
3. HTTP GET to internal API for canonical order data (domain selected by order-ID prefix)
4. Router splits by order state:
   - **Main path:** add tracking row to Sheet → search confirmation tasks → mark complete → load email template from DB → send via transactional email provider → update job status to "QS Pending"
   - **Missing questionnaire:** if URL contains placeholder → create team-comms alert card
   - **Free-trial special case:** if service ID matches → trigger transactional-email journey
   - **Auto-ID watermark:** update Sheet with highest processed ID

**Conditional logic (10+ filters):**
- Order prefix routing
- Questionnaire status ≠ "Completed"
- Task name contains "order acknowledgement/confirmation/acknowledgment"
- Placeholder questionnaire detection
- Specific service ID match
- Auto-ID watermark comparison

**Systems:** Google Sheets, order DB (orders/tasks/jobs/email templates), internal API, transactional email provider, team comms, transactional-email journey tool

**Side effects:**
- Tracking spreadsheet updates
- Task completion marks in order DB
- Job status updates
- Customer-facing confirmation email
- Team-comms alert cards for missing questionnaires
- Journey triggers

**Hardcoded values:** Google Sheet ID + specific cell references, email template record ID, all order DB field IDs, team-comms IDs, email sender, journey ID, service ID, 3 order prefix patterns

**Maintenance risk (this is the highest-risk scenario in the inventory):**
- **🔴 Internal API call has no visible auth** — if auth is added, the entire QS check breaks
- **🔴 Prefix-based domain routing** — new order ID formats could route to wrong API
- Email template is a single hardcoded DB record — deletion = blank customer emails
- Task name matching depends on exact wording
- Sheet column positions by **index** — any column insertion breaks everything
- Watermark cell can advance past partially-processed orders on mid-batch failure (silent data loss)

> **Anti-pattern: Sheet-as-state.** Using a spreadsheet for both the watermark and the state tracker makes the scenario fragile in non-obvious ways. Anyone editing the sheet (reordering columns, sorting rows, pasting values) can break the scenario.

---

### 3445735 — Mark All Tasks As Complete

**Purpose:** Receives a job auto-ID via email, looks up all tasks for that job, marks each complete, then marks the job complete with a default PM.

**Data flow:**
1. Mailhook receives email → regex extracts trailing digits as job auto-ID
2. Order DB search for job → search for all tasks
3. Iterates tasks: sets "remaining work" = 0, "complete" = true
4. After last task: updates job status to Complete and force-assigns PM to a hardcoded user ID

**Conditional logic:** "Last task" filter ensures job update only after all tasks processed

**Systems:** Order DB (tasks + jobs)

**Side effects:** Marks **ALL tasks complete**. Sets job Complete. Force-assigns PM to hardcoded person **even if a different PM was already set**.

**Hardcoded values:** PM record ID (`<REDACTED_USER_ID>`), all order DB field IDs

**Maintenance risk:**
- **🔴 Hardcoded PM** — if that person leaves, every completed job gets an invalid PM assignment
- Regex fragility for email body parsing
- No validation for zero-task jobs

> **Two anti-patterns in one scenario:** (1) regex parsing of email bodies as an integration surface, (2) hardcoded user IDs for assignment. Either alone is a time bomb.

---

### 4668608 — Job XXXXXX One-Shot: Set PM + Task Assignee + Status

**Purpose:** One-shot script for a specific job. Sets PM + status to "In-Process". **NOT reusable.**

**Data flow:** 4 sequential order-DB updates on hardcoded record IDs.

**Maintenance risk:** Disposable. Should be disabled/deleted after use. **Its existence in an "active" state is the problem** — one-shot scenarios accumulate and create noise in the inventory.

> **Anti-pattern: one-shot scenarios that stay ON.** If you build a one-shot, schedule a self-disable (or at least add an `[ONE-SHOT YYYY-MM-DD]` prefix so future maintainers know).

---

## Category: Training / Access Control

### 4661076 — Training Page Loader

**Purpose:** Backend for a training quiz page. Returns quiz content (questions, sections, pass status) for a given token.

**Data flow:** Webhook → Datastore lookup by token → returns JSON with quiz data

**Side effects:** None. Read-only.

**Hardcoded values:** Datastore ID, **CORS set to `*`**

**Maintenance risk:**
- **🔴 CORS `*`** — the webhook is callable from any origin. For a read-only quiz-content endpoint with token auth this is *probably* fine, but it invites scraping and analysis of the training format.
- No token validation — invalid tokens return empty data, not errors

### 4655430 — Training Submit Handler

**Purpose:** Handles quiz submission. Validates token (exists + not expired), scores answers, updates session record.

**Data flow:** Webhook → datastore lookup → token validation → score calculation → datastore update → returns pass/fail

**Conditional logic:**
- Token invalid/expired → 400 error
- Token valid → score + update

**Side effects:** Updates datastore with pass/fail, score, incremented attempts.

**Hardcoded values:** Datastore ID, 80% passing threshold, 10-question fixed format

**Maintenance risk:** Adding/removing questions requires editing the scoring formula. Shared datastore with Page Loader — coupled deploys.

### 4663767 — Training Init (Generate Session)

**Purpose:** Generates AI-powered training material for users who failed quality review. Uses LLM to create sections + quiz, stores in datastore.

**Data flow:** StartSubscenario → SetVariables (all test values) → LLM generates training JSON → parse → datastore write → returns URL

**Side effects:** Creates datastore record with training content.

**Hardcoded values:** **All test values still present** (test order ID, test service ID, test user IDs), **localhost URL**, answer pattern (A-B-C-D repeating)

**Maintenance risk:**
- **🔴 All values are test harnesses** — must be parameterized for production use
- **🔴 `localhost` URL in output** — not production-ready
- **🔴 Fixed answer key pattern (A,B,C,D,A,B,C,D,A,B)** — users can pass by memorizing the sequence. Any one of these three issues alone is disqualifying for production.

> **Anti-pattern: test harness in production scenario.** A scenario labelled `[Init]` or `[Setup]` that still has `INV-TEST-001` style values isn't ready. If you can't parameterise the inputs before turning it ON, don't turn it ON.

---

## Category: Other Integrations

### 4668564 — Integration Webhook + Transactional Email

**Purpose:** Generic email-sending webhook. External systems POST recipient/subject/body, email is sent via a transactional provider. Centralised email dispatch.

**Data flow:** Webhook → transactional-email send (from configured sender) → webhook response 200

**Side effects:** Sends real customer-facing email.

**Hardcoded values:** Sender email/name, webhook hook ID

**Maintenance risk:**
- **🔴 Provider connection expiry stops ALL automated customer emails** (including the order-confirmation flow above that depends on this as a primitive)
- No BCC handling despite accepting a `bcc` field
- No rate limiting or validation — a leaked webhook URL is an abuse vector

> **Pattern of interest:** a centralised email-send webhook means credential rotation happens in one place. Worth the extra indirection for any org with >5 scenarios sending email.

---

## General Risks (most important section)

These are the risks that showed up repeatedly across the inventory. They generalise to any visual-automation platform.

1. **Hardcoded IDs everywhere** — webhook IDs, datastore IDs, Sheet IDs, order-DB record IDs, support-system field IDs. Any system migration or reorganisation breaks scenarios silently.

2. **API keys embedded in scenarios** — each rotation requires updating every scenario individually, often in multiple modules. Use the platform's connections feature; never paste keys as literal strings.

3. **Regex dependencies on message format** — Front message parsing, email body parsing. Template changes break extraction silently.

4. **Google Sheets as state storage** — fragile. Column positions referenced by **index**; any insertion breaks everything. Users who have edit access to the Sheet can break automations without realising.

5. **`[TEST]` scenarios still ON** — label-only markers aren't enforcement. Either promote or disable.

6. **No deduplication** — most scenarios create duplicate outputs if triggered twice (webhook retries, re-runs, scheduled re-enters). Design for idempotency: keyed state, skip-if-exists.

7. **Chained scenarios via webhook** — one scenario POSTs to another's webhook URL. Change the URL and the chain breaks with no error. Consider calling subscenarios via the native mechanism instead.

8. **Hardcoded user emails/IDs in integration logic** — creates personnel dependencies that break silently on team turnover.

9. **Test harnesses in production** — variable defaults that were meaningful during development (`INV-TEST-001`, `localhost`) leak into production outputs.

10. **Race conditions around "synced" flags** — setting a "synced=true" flag *before* the downstream API call, so that a failed call still looks synced. Always flag *after* the thing that could fail.

---

## Recommended Practice

When cataloguing your own scenarios, use the template in `../tools/make-guide.md § Scenario Inventory Pattern`. For each scenario capture:

- **What it does** in one sentence
- **Trigger** (webhook / schedule / watch / on-demand)
- **Systems touched** — be explicit about anything customer-facing
- **Hardcoded values** — especially IDs, keys, regex, magic strings
- **Maintenance risk** — honest about what breaks silently

A well-maintained inventory is your organisation's **insurance policy** against staff turnover. When the person who built these scenarios leaves, the inventory is what lets someone else take over without a six-month discovery phase.
