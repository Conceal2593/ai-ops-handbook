---
name: review-completed-jobs
description: "Quality review of recently completed jobs. Scan jobs completed in the last N hours, compare against the task list to check delivery completeness, document presence, and closing-communication quality. Output issues to a PM for follow-up. Trigger via '/review-jobs' or 'review completed jobs'."
---

# Review Completed Jobs Skill

## Overview

Every N hours, scan recently completed jobs and review delivery quality using a "task list = contract" principle.

**Two dimensions:**
- **Task completeness** — all tasks done? File-required tasks have documents attached?
- **Communication quality** — is the last external comm clear, complete, professional?

## Architecture

| Data | Source | Tool |
|---|---|---|
| Job / Task / Document / Comms | Order DB API | `scripts/order-db-query.py` |
| PDF content review | Research webhook | curl |
| Output: internal comment | Order DB | `order-db-query.py add-comment` |
| Output: escalation card | Team comms (Basecamp etc.) | API |

## Triggers

### Mode 1: Single-job review
```
/review-jobs <job_autoid>
```

### Mode 2: Batch scan
```
/review-jobs scan
/review-jobs scan --hours 24
```

Scans jobs completed in the last N hours (default 24) with status = "Complete", runs single-job flow on each.

---

## Single-Job Flow

### Step 1 — Fetch the job

```bash
python3 scripts/order-db-query.py job <autoid>
```

Returns: service ID (`field_1231`), PM (`field_506`), RP (`field_1156`), completion date (`field_371`), parent project (`field_134`).

### Step 2 — Fetch the task list

```bash
python3 scripts/order-db-query.py query object_7 --filter field_126=<job_record_id> --limit 200
```

Key task fields:
- `field_125` — task name
- `field_263` — complete status (Yes/No)
- `field_131` — file required (Yes/No)

### Step 3 — Fetch documents

```bash
python3 scripts/order-db-query.py query object_20 --filter field_143=<job_record_id> --limit 100
```

Each document: name, URL, linked task.

### Step 4 — Fetch comms

```bash
# Internal comments
python3 scripts/order-db-query.py query object_55 --filter field_693=<job_record_id> --sort field_xxx --sort-order desc --limit 20

# External comms
python3 scripts/order-db-query.py query object_21 --filter field_182=<job_record_id> --sort field_189 --sort-order desc --limit 20
```

### Step 5 — Fetch sibling jobs (peer comparison)

```bash
python3 scripts/order-db-query.py query object_19 --filter field_134=<project_record_id> --limit 50
```

Other jobs under the same project, for consistency comparison.

### Step 6 — Analyse

#### 6.1 Job-level error flags (check first)

The job record may carry error flags. Even with all tasks complete, uncleared flags = critical issue:

| Flag | Meaning |
|---|---|
| `Error-MissingCustomerPayments?` | Customer payment missing |
| `Error - No Transactions?` | No transaction records |
| `Error?(GuidanceReport)` | Guidance report error |
| `Error Description` | Free-text error detail |

If any flag is set to Yes → mark as **FLAGGED** regardless of task status. Explain why.

#### 6.2 Task completeness check

For each task:
- Task marked complete? → if No on any task, flag
- Task has file_required = Yes? → cross-check documents collection, flag if no doc
- Task name suggests external comm? → cross-check external comms (Step 4), flag if no external comm found

#### 6.3 Task Instructions vs. actual

Pull each task's `Instructions` field — it describes **expected behaviour**. For example:
- "Notify the client" → expect a matching external comm in Step 4
- "Upload to docket" → expect a document upload record
- "Verify with partner" → expect an internal comment documenting verification

Compare instructions to actual artefacts. Discrepancies = issues.

#### 6.4 Communication quality

For the **last external comm**:
- Clear statement of what was delivered?
- All promised deliverables attached?
- Next-step expectations stated (e.g. "no further action needed" or "please renew by XXXX")?
- Tone appropriate (professional, client-appropriate language)?

Short / vague / missing deliverables → quality issue.

#### 6.5 Peer comparison (Step 5 output)

Look at sibling jobs on the same project:
- Is this job's document count typical? (if 5x less, suspicious)
- Is this job's completion time typical? (if 10x faster, may have skipped steps)
- Is this job's external-comm count typical?

---

## Output

### Classification

| Tag | Meaning | Output path |
|---|---|---|
| ✅ **PASS** | All checks clear | Log-only; no action |
| 🟡 **PASS w/ warnings** | Minor issues (formatting, missing nice-to-haves) | Internal comment on the job |
| 🔴 **FLAGGED** | Hard issues (error flags, missing deliverables, bad closing comm) | Internal comment + escalation card to PM on team comms |

### Report format

For each flagged job, produce:
```
Job CO-20240101-001-1 (service: SERVICE_XXX_01)
Flagged reason: Missing Payments flag not cleared + 0 external comms despite "notify client" task instruction
Evidence:
  - Error-MissingCustomerPayments? = Yes
  - Task "Notify client" marked complete but no external comm in last 30 days
  - Peer jobs on same project have avg 2 external comms
Recommended action: PM review before final closure
```

### Internal comment template

```
[Auto-review] Job review flagged. Issues:
- [issue 1]
- [issue 2]
Please review before final closure.
```

### Escalation card template

Title: `Job Review: {job_id} - {short reason}`
Body: full report as above, in HTML (if target system is Basecamp) or Markdown (Slack etc.).

---

## Calibration Lessons

When run for the first time, check:
1. False-positive rate — if >30% of flagged jobs turn out to be OK on human review, tune the heuristics
2. False-negative rate — ask PM to sample "passed" jobs occasionally; if problems are slipping through, strengthen checks
3. Noise in the sibling-comparison (§6.5) — different service types legitimately have different patterns; may need per-service baselines
