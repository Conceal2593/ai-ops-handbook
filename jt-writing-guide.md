# Job Template Writing Guide

> Reference manual for writing service execution templates (what we call "Job Templates" or JTs) with AI assistance.
> Distilled from empirical analysis of ~1,000 production JTs across multiple service lines.

---

## 1. What Is a Job Template

A Job Template (JT) is a defined service execution workflow, typically stored in your order DB (e.g. Knack). Each JT corresponds to a **Service Option** and contains an ordered list of **Tasks**, each with an assignee, instructions, and optional linked email templates.

**A JT's basic elements:**
- **Name:** clearly describes the service + phase (e.g. "US LLC Formation - Own Address", not "Order Confirmation")
- **Status:** `Approved` = usable in production; `Under Review` = drafting; `Rejected` = deprecated
- **Tasks:** ordered steps, each with name, order number, assignment type

---

## 2. Role System (Assignment Types)

| Role | Responsibility | Typical Use |
|---|---|---|
| **CS General** | Client-facing interface: intake, questionnaire confirmation, delivery, follow-up | Intake, delivery, system entry |
| **CS Assignee** | Senior CS, handles escalation or judgment-required steps | Complex follow-up, signature chasing |
| **PM** | Process manager: assigns vendor, QC review, vendor rating | Assignment, review, vendor rating |
| **Vendor 1** | Primary execution vendor: government filing, legal documents, professional work | Govt submission, legal analysis, document prep |
| **Vendor 2** | Second vendor: multi-vendor scenarios (common in IP) | POA preparation, second professional document |
| **Automation** | System-triggered steps | Auto confirmation emails, system notifications |

**Core principles:**
- CS handles the client interface, not professional judgment
- PM is the gatekeeper: assigns vendor before vendor work, reviews after vendor work
- Vendors handle professional execution, no direct client communication
- Government submission: ~50% Vendor-executed for IP, mostly CS for other service types

---

## 3. Standard Phase Mapping

Most JTs consist of these phases in order:

| Phase | Typical Owner | Key Task Names |
|---|---|---|
| **INTAKE** | CS General | "Order Acknowledgement", "Confirm questionnaire completion" |
| **ASSIGN** | PM | "Review questionnaire and assign vendor" |
| **KYC** | CS General | "Background check", "KYC verification" |
| **PREPARE** | CS / Vendor | "Prepare documents", "Legal analysis" |
| **SIGN** | CS / CSA | "Send signing request", "Follow up re: signature" |
| **FILE** | Vendor / CS | "File with government", "Submit application" |
| **REVIEW** | PM | "PM review", "QC check" |
| **DELIVER** | CS General | "Send completion email", "Deliver documents to client" |
| **VENDOR_RATE** | PM | "Vendor rating and comments" |
| **SYSTEM** | CS General | "Register in docket system", "Calendar renewal event" |

---

## 4. Universal Standard Flow (7 Steps)

Applies to: simple services (EIN application, annual report, VO address setup, single registration, etc.).

```
1. [CS General]   Order Acknowledgement
2. [CS General]   Confirm questionnaire completion
3. [PM]           Review questionnaire and assign vendor tasks
4. [Vendor 1]     Execute core work
5. [PM]           Review results
6. [CS General]   Deliver to client / Send completion notice
7. [PM]           Vendor rating and comments
```

---

## 5. Templates by Service Type

### 5.1 Corporate Formation

Average 7–10 tasks. Applies to: LLC/Corp formation, annual return filing, dissolution.

```
 1. [CS General]   Order Acknowledgement
 2. [PM]           Review questionnaire and complete missing info
 3. [CS General]   Email client to confirm questionnaire completion
 4. [Vendor 1]     File documents with government authority
 5. [PM]           Pay government fees (if applicable)
 6. [Vendor 1]     Upload filing receipt and proof documents
 7. [PM]           Review filing results
 8. [CS Assignee]  Email client completion notice with documents
 9. [PM]           Vendor rating and comments
10. [CS General]   Docket system entry / Set calendar renewal reminder
```

### 5.2 Tax & Accounting

Average 7 tasks. Cleanest PM-as-gatekeeper pattern.

```
1. [CS General]   Order Acknowledgement
2. [CS General]   Confirm questionnaire completion and gather required documents
3. [PM]           Review questionnaire and assign vendor
4. [Vendor 1]     Prepare tax return / compliance document and submit filing
5. [PM]           Review filing results and approve
6. [CS General]   Deliver filed documents and notify client
7. [PM]           Vendor rating and comments
```

Notes:
- Initial setup (new client) vs. renewal (existing client) should be two separate JTs
- Monthly recurring JTs are typically shorter (4–5 tasks); annual JTs longer (7–10)
- Zero-return filing is a separate simplified flow

### 5.3 IP / Intellectual Property

Average 7–11 tasks. Highest vendor involvement; often multi-vendor (V1 legal + V2 POA/filing).

```
 1. [CS General]   Order Acknowledgement
 2. [CS Assignee]  Confirm questionnaire completion
 3. [PM]           Review questionnaire and assign vendor(s)
 4. [Vendor 1]     Legal analysis / Prepare filing documents
 5. [Vendor 2]     Prepare POA / authority documents (if multi-vendor)
 6. [CS General]   Send document package to client for signature
 7. [CS Assignee]  Follow up on signature
 8. [PM]           Approve documents for filing (QC gate)
 9. [Vendor 1/2]   Submit application to government authority
10. [CS General]   Send filing receipt and completion email to client
11. [PM]           Vendor rating and comments
```

### 5.4 Virtual Office

Average 8–9 tasks. Most standardized type — many country variants are structurally identical.

```
1. [CS General]   Order Acknowledgement
2. [CS General]   Confirm questionnaire completion
3. [PM]           Assign vendor
4. [Vendor 1]     Set up Virtual Office; record address in internal comment
5. [CS General]   Send VO address to client
6. [Vendor 1]     Upload scanned copies of received mail/documents
7. [CS General]   Follow up with client; complete task when subscription expires
8. [PM]           Vendor rating
```

### 5.5 Employment & HR

Average 6–7 tasks (standard); immigration/visa cases up to 13.

```
1. [CS General]   Order Acknowledgement
2. [CS Assignee]  Confirm questionnaire and upload client documents
3. [PM]           Review questionnaire and assign vendor
4. [Vendor 1]     Execute legal/HR work
5. [CS General]   Send confirmation and results to client
6. [PM]           Vendor rating
```

### 5.6 On-going Management / E-commerce Store Setup

Average 5–8 tasks.

```
1. [CS General]   Order Acknowledgement
2. [CS General]   Confirm questionnaire and gather store credentials
3. [PM]           Review requirements and assign vendor
4. [Vendor 1]     Execute setup
5. [PM]           QC review of setup
6. [CS General]   Send setup confirmation and instructions to client
7. [PM]           Vendor rating
```

---

## 6. When CS-Only Is Appropriate

Services where **no PM/Vendor needed** — don't force-add roles:

| Service | Why |
|---|---|
| EIN Application | Pure government form submission, CS can handle |
| Annual Report Filing | Standard state process, CS can file directly |
| BOI Filing | Online system, CS submits |
| Registered Agent Renewal | Internal system operation |
| Vendor Invitation / Onboarding | Internal vendor management |

Services where **CS-only is a problem** — should add PM review or Vendor execution:

| Service | What's Missing |
|---|---|
| Company Formation (with government submission) | Should have Vendor for filing + PM review |
| Complex Income Tax Filing | Should have Vendor prep + PM QC |
| IP Applications | Should have Vendor 1/2 for professional execution |
| Multi-jurisdiction Formation | Should have local vendor |

---

## 7. Task Naming Conventions

**Format:** Verb first + object, clearly stating "who does what to what degree"

| ✅ Good | ❌ Bad |
|---|---|
| "Order Acknowledgement" | "Order" |
| "Confirm questionnaire completion" | "Questionnaire" |
| "Review questionnaire and assign vendor" | "PM task" |
| "File annual return with Companies House" | "Filing" |
| "Send completion email with certificate" | "Email" |
| "Vendor rating and comments" | "Rate" |

**Forbidden placeholder names:**
- "Need Process"
- "Need to write process"
- "Required process"
- "Template pending"
- "Task pending"
- "Order Confirmation" (when standalone with no actual content)

---

## 8. Task Order Numbers

- Use multiples of 5 or 10 (5, 10, 15, 20...) to allow future insertions
- Or sequential integers
- Don't set all to 0 (system can't sort)
- Order reflects execution sequence: intake first, system entry last

---

## 9. Anti-patterns

| Problem | Example | Fix |
|---|---|---|
| Only placeholder tasks | JT's only task is "Need Process" | Rebuild from standard template |
| Empty JT (0 tasks) | Approved status with no tasks | Change to Under Review, complete, then Approve |
| Lifecycle mismatch | Registration service has a Termination JT attached | Termination only belongs to services with a termination lifecycle |
| Frequency mismatch | Monthly compliance has an Annual filing JT attached | Different frequency = different JT |
| Scope mismatch | "Trademark Consultation" has "OA Response" JT | Consultation ≠ OA handling; two separate services |
| Oversized JT (>15 tasks) | 21-task mega-JT | Split into sub-jobs |
| All-CS on complex services | 15-task formation all assigned to CS | Add PM review + Vendor for government submission |

---

## 10. Quick Check Checklist

After writing a JT, run through:

- [ ] JT name clearly describes the service (not vague "Order Confirmation")
- [ ] At least Order Ack (intake) and Deliver/Notify (delivery)
- [ ] PM assign step before Vendor work
- [ ] PM review step after Vendor work
- [ ] Vendor Rating at the end (if Vendor involved)
- [ ] Government submission step assigned to Vendor (for IP / complex Corp Formation)
- [ ] No placeholder tasks
- [ ] Task order not all 0s; reflects execution sequence
- [ ] Task count 4–12 (recurring may be 3–4, complex legal services up to 15)

---

## 11. Example: Writing a JT from Scratch

**Scenario:** Mexico Company Formation — SAS

**Service type:** Corporate Formation
**Expectation:** Standard company registration, requires local vendor

```
JT Name: Mexico SAS Company Formation
Status:  Under Review (change to Approved once complete)

Tasks:
 5. [CS General]   Order Acknowledgement
10. [PM]           Review questionnaire: confirm company name, shareholders, directors
15. [CS General]   Email client to confirm questionnaire completion
20. [Vendor 1]     Prepare SAS formation documents (articles, bylaws)
25. [CS General]   Send documents to client for signature
30. [CS Assignee]  Follow up client signature
35. [PM]           Review signed documents
40. [Vendor 1]     File SAS formation with government registry
45. [Vendor 1]     Upload certificate of incorporation and tax ID
50. [PM]           Review filing results
55. [CS Assignee]  Send formation certificate to client
60. [PM]           Vendor rating and comments
65. [CS General]   Docket entry; set 1-year renewal reminder
```

---

## 12. Task Template Detail Format

Each task is a record in your order DB with fields like:

| Field | Content | Notes |
|---|---|---|
| **Name** | Task name, verb-first | See §7 naming conventions |
| **Order** | Sort number (5, 10, 15...) | Don't all set to 0 |
| **Assignment Type** | CS General / PM / Vendor 1 / Vendor 2 / CS Assignee / Automation | See §2 roles |
| **Days to Complete** | Estimated days | Simple steps 1 day; government wait = actual days |
| **Instructions** | Detailed guidance for the executor | What to do, what to check, which template to use |
| **Auto Email** (e.g. `field_850`) | Auto-sent email template ID | Static text only, no placeholders, sends on task completion |
| **Manual Email** (e.g. `field_849`) | Manually-sent email template ID | Can contain [placeholders]; operator edits before sending |

### Task Instructions Writing

Instructions are for the executor — be specific:

```
✅ Good:
"Confirm the questionnaire is 100% complete. Check: company name (exact legal name),
state of formation, registered agent address, and all shareholder info with ownership %.
If anything is missing, email client using the Document Request template.
Do NOT proceed to step 4 until all info is confirmed."

❌ Bad:
"Check questionnaire"
```

Key elements:
- What to **check** (specific fields/files)
- Conditional branches (what if material missing, what if client unresponsive)
- Which **email template** to use
- What the **next step depends on**

---

## 13. Email Template Writing Guide

### The 4-Email Standard Lifecycle

| # | Name | Trigger | Focus |
|---|---|---|---|
| **Email 1** | Order Acknowledgement | Intake / Task 1 completion | Service scope, required materials, timeline, next steps |
| **Email 2** | Draft Ready for Review | Draft ready | Draft attachment/link, review deadline, how to respond |
| **Email 3** | Filing Confirmation | Government submission complete | Submission date, confirmation number, proof, wait time |
| **Email 4** | Completion | Government returns result | Final deliverables, post-filing notes |

> Exception: if government submission returns results immediately, skip Email 4 and fold deliverables into Email 3.

**Supplementary emails (as needed):**
- **Document Request** — need additional materials from client
- **Status Update** — proactive update when exceeding expected timeline
- **Conditional Notification** — conditional outcomes (e.g. lottery results)
- **RFE Notification** — government request for additional evidence

### Auto-send vs Manual-send

| Type | Field Pattern | When to Use | Constraints |
|---|---|---|---|
| **Auto-send** | e.g. `field_850` | Sends automatically on task completion | **Must be static text with no placeholders** — automation has no substitution engine. Safe for generic confirmations (Order Ack, Filing Confirmation with date/number hardcoded). |
| **Manual-send** | e.g. `field_849` | Operator reviews + sends | Can contain [placeholders]. Safe for case-specific content (Draft Review, Document Request) |
| **Scheduled** | e.g. `field_851` | Time-delayed send (e.g. renewal reminder) | Use sparingly |

### Email Format Standard

```
Subject: [English title] | [Other-language title if bilingual]

Dear customer,

[Body — English]

If you have any questions, please contact us:
• Support portal: support.example.com
• Email: support@example.com / sales@example.com
• Schedule a call: [calendar link]

{CompanyName}
```

Format notes:
- Fixed opening: `Dear customer,`
- Fixed closing: support block + company name
- Plain text only (the order DB sends as text, not markdown)
- Omission rule: don't mention steps that don't exist ("no draft review needed" → just skip)

---

## 14. Agent Workflow for "Write a JT"

1. **Read existing first** — if the JT or email templates already exist, read and preserve organization-specific wording/rules/disclaimers
2. **Gather service info** — service scope, government processing time, deliverables, required materials
3. **Produce task template** — per §§3–6 service-type standard
4. **Produce 4+ emails** — standard 4 + any supplementary (Document Request etc.)
5. **Mark email references in task instructions** — which task sends which email, auto vs manual
6. **Write to order DB** — draft in project doc first, confirm, then create records and link to task templates in same session
