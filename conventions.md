# Operational Conventions

Domain-specific rules for running a services business with AI assistance. These are examples of the kind of conventions your team might encode — adapt to your own structure.

---

## Management Meeting Cadence

- **Weekly management meeting** — example: Friday 09:00
- Perspective: management layer (product progress, system/process improvements, team/hiring, risks), not execution detail
- AI's role: when asked, synthesize a management-layer summary from the cross-project tracker and canonical trackers. Don't proactively write a management report — pull on demand.

## Vendor/Job Mailbox Convention

- Vendor-facing per-job mailbox pattern: `u{user_id}j{job_id}@vendor-portal.example.com`
- For anonymous external registration use, prefer a generic mailbox: `u0000j{job_id}@vendor-portal.example.com`
- When vendor-side contact emails are needed, include both the job mailbox and the client mailbox
- Inbound vendor emails route to a dedicated comms inbox

## Process Template Conventions

- Templates should be **vendor-agnostic by default**: use role labels like `vendor` / `partner` instead of hardcoding names
- Exception: if a service line is vendor-locked by design, it's OK to name the vendor, but make it explicit
- Signing method can be `DocuSign`, `HelloSign`, or a vendor-proprietary system. In templates, prefer "signing method / e-signature envelope" unless a specific provider is required
- Job templates are **execution-only**: include only confirmed, actionable steps for operators
- Do not put `pending / todo / open questions / not finalized` sections inside job templates
- Route unresolved items to service/project docs and canonical trackers

## Questionnaire Drafting

- Draft questionnaires as **end-user webpage form copy** (section headings, field labels, short helper text, options, conditional questions). Avoid API/field-key style specs.
- Keep V0 minimal; add follow-up (V1) sections instead of stuffing SKU-level details into the first form
- Keep questionnaire body lightweight: move long-form service explanations to the service product page or submission consent step

## Standard Inquiry-to-Fulfillment Flow

- Inquiry enters the **inquiry hub**
- Sales drafts a proposal; customer Q&A resolves scope; then arrange **payment**
- After payment, the system creates an **order number**; each order has its own **order questionnaire** to collect required info/materials
- Fulfillment typically starts after the order questionnaire is submitted (and any required validation passes)
- Implementation note: Order (operational DB) has `questionnaire_status` (`incomplete` → `completed`). Execution job (order DB) has a parallel status (`QS Pending` → `QS Completed`). Status sync and reminder automations live in your workflow tool (e.g. Make).

## Client Direct Messaging (Escalation Only)

Applies when a senior operator steps in to communicate directly with clients. Normally the CS team handles all client-facing comms.

- **Colloquial tone** — no formal/bureaucratic phrasing; write like a person texting
- **No jargon** — avoid domain-specific or foreign-language terms the recipient won't understand; use plain-language equivalents
- **Length limit** — max 4–5 lines per message; split into two if longer
- **Error correction** — downplay the cause ("quoted the wrong number") + give the correct figure immediately + no internal details
- **No internal process exposure** — do not mention version numbers, named partners, or internal division of labor
- **Clear role positioning** — the senior operator is a coordinator, not the domain specialist. Attribute errors to "a colleague" or "the accountant", never imply the coordinator made the calculation error
- **Conclusion first** — lead with the correct number, background after

---

## Standard Service Email Templates (4-Email Framework)

Every service follows a 4-email lifecycle. When drafting job templates, produce both task steps AND these emails.

### The 4 Emails

| # | Name | Trigger | Content |
|---|---|---|---|
| 1 | **Order Acknowledgement** | Order created | Confirm receipt, describe service scope, material prep timeline, whether draft review is needed, submission timeline, proof of filing, government processing time, final deliverable format |
| 2 | **Draft Ready for Review** | Draft prepared | Draft attached for client review/signature, submission timeline after approval |
| 3 | **Filing Confirmation** | Submitted to authority | Submission completed, proof documents attached, government processing timeline, final deliverable expectations |
| 4 | **Completion** | Government returns result | Final deliverables delivered. **Skip if result is immediate at filing.** |

### Format Rules

- **Opening:** "Dear customer,"
- **Closing:** company name + standard support block:
  ```
  If you have any questions, please contact us:
  • Support portal: support.example.com
  • Email: support@example.com / sales@example.com
  • Schedule a call: [calendar link]
  ```
- **Language:** Default English. Concise, professional, clear.
- **Omission rule:** If a service has no draft review step, don't mention it (don't say "no draft confirmation needed" — just skip)
- **Conditional Email 4:** If the authority returns the result immediately upon filing, skip Email 4 and include the deliverable in Email 3

### Agent Workflow for "Write a Job Template"

When a user says "write a job template" for a service:

1. **Read existing first.** If the service already has task templates or email templates in the order DB, read them before making changes. Identify organization-specific customizations (branded phrasing, workflow rules, support links, legal disclaimers, operational conventions) and preserve them. Never drop specialized content just because it's not in the generic framework.
2. User provides service-specific info (scope, timelines, deliverables, government processing details)
3. Agent produces **both** the task template (task steps) **and** the 4+ emails (standard 4 + any service-specific supplementary emails like Document Request, RFE Notification, etc.)
4. **Review task list for additional emails:** beyond the standard 4, check if any task involves sending a client-facing email. If yes, draft a supplementary email template.
5. **Task instructions must reference email templates** — every task that sends an email should say which template to use (e.g. "Use Email 2 (Draft Ready) template")
6. **Default: write to the order DB.** Draft in a project doc first, then create in the DB in the same session
7. **Auto-send = static text only.** Automation-triggered templates must NOT contain placeholders or case-specific variables — the automation sends them as-is with no substitution engine. Only use auto-send for generic confirmations (Order Ack, Filing Confirmation). Emails that need operator input → manual send, template as suggested draft.

---

## Government Portal Account Registration

When registering accounts on government portals (e.g. state/federal agency portals) on behalf of clients:

- **Email:** always use your company support account (not personal, not client email)
- **Credentials:** save username/password to **1Password** (or equivalent) immediately after registration
- **Address/Phone:** use your company address + phone
- **Personal info fields** (name, DOB): use the operator's info, not the client's
- **Company info fields:** use client company details

Before starting any government filing, confirm:
1. Renewal vs. new application? (affects complexity, fee, required docs)
2. Online portal available? (check official agency site, not assumptions)
3. Does anyone already have an account for this registration?

## Critical ID Capture

When an order/invoice ID matches your convention (e.g. `CO-YYYYMMDD-ABC`):

Capture immediately in the relevant active project under a `Key IDs` section (with date + one-line context).

If the order represents an active exception/issue (blocked, disputed scope, compliance risk, vendor escalation, etc.), also add a short entry to a centralized `order-issues.md` (3 bullets + owner + link). Keep that file exceptions-only; move resolved items to a `Resolved` section.
