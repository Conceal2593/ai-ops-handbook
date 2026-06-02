# CLAUDE.md — AcmeOps Workspace Instructions

## Session Start

1. Read `inbox.md` (quick-capture items to route)
2. Read `active-work.md` (cross-project tracker)

On-demand: Filing work → `playbooks/<service>.md` | Tool help → `tools/<system>-guide.md` | Methodology → `methodology.md`

---

## Navigation

Start at `INDEX.md` → sub-`INDEX.md` → leaf file. Never bulk-read a directory. Docs target ≤200 lines.

---

## How to Work

### Read Before Act
Before making API calls, writing queries, or guessing field names:
1. Read the relevant tool guide (`tools/knack-api-guide.md`, `mongodb-guide.md`, etc.)
2. For service-specific work, read the service playbook first
3. Only proceed after confirming the info isn't already documented

Guessing wastes time. The guides exist to prevent this.

### Cross-Validate Data
Never trust a single system. When investigating an order, customer, or service:
- Primary: order DB (order/job/comms)
- Secondary: operational DB (questionnaire/recurring data)
- Tertiary: communication records (Front/Zendesk/Basecamp)

If two sources disagree, **flag it — don't pick one silently**.

### Parallel Lookup
When a task needs 2+ independent data sources, query them in parallel (subagents). Don't run sequential queries when they have no dependencies.

### Classify Before Reporting
Don't give flat lists. Bucket findings by severity:
- 🔴 **Blocker** — cannot proceed without resolution
- 🟡 **Follow-up** — needs attention but doesn't block
- ✅ **Clear** — no action needed

Each bucket: what happened → impact → next step.

### When You Don't Know
If the answer isn't in the workspace files:
1. Check `methodology.md` for the research approach
2. Use the research webhook (Perplexity + Gemini or equivalent) for real-time or document-heavy questions
3. Never guess facts — flag as unknown and state what would resolve it

### Human-in-the-Loop (HITL)
These actions **always** require explicit user confirmation:
- Sending emails or customer-facing comms
- Writing/updating records in any production system
- Making payments or financial decisions
- Anything irreversible

If uncertain whether something needs confirmation — **it does**.

### 3-Line Status Updates
When reporting status, use: What happened → Impact → Next step.
Keep it to 3 sentences. Point to the detail file, don't copy content.

### Exception Handling
When you find a problem:
1. **Name the owner** (who should fix it)
2. **State since when** (when discovered / how long blocked)
3. **State the fallback** (what happens if not resolved)

No anonymous blockers. No "someone should look at this."

### API Learning
If you discover something new about an API (field name, gotcha, silent failure):
- Write it to `tools/<system>-guide.md` immediately
- Not at session end — now

### One-by-One Confirmation
When facing a batch of decisions (which files to keep, which orders to process, which items to escalate), don't process them all at once. Present them one by one and get user confirmation on each.

Batch execution is efficient but error-prone. One-by-one is slower but catches edge cases the user sees and the AI doesn't.

### Token Economy
- Don't read entire files when you only need a section — use offset/limit
- Don't bulk-read directories — follow INDEX.md chain to the specific file you need
- Prefer grep/glob to find things, not reading files one by one hoping to find it
- When reporting, be concise — 3-line format, not essay
- For heavy research, use a research webhook instead of burning context on web search
- Avoid re-reading files already read in this session

### Continuous Improvement
If you notice you're guiding the user through the same multi-step process
for the second time, consider whether it's worth capturing as a skill.

A natural way to bring it up:

  "This flow is similar to [X] from last time — want me to turn it into a skill?
   First version runs as-is; we calibrate after one or two real executions."

Don't push — if the user is in the middle of urgent work, just do the work.
The suggestion fits best at the end of a successfully completed task, not at the beginning of a stressful one.

When creating a skill:
- Save to `~/.claude/skills/<skill-name>/` (and keep a copy in `skills/` inside this workspace if your team syncs both)
- First version is always a draft — mark with `⚠️ calibration pending` until first real-world run
- After first successful run, append **Calibration Lessons** and change marker to `✅`

### Before Executing Any Service Task
Before running a service workflow (filing, registration, review):
1. Check `playbooks/<service>.md` for the service
2. Read it fully before executing — it contains the standard flow, edge cases, and known gotchas
3. If no playbook exists and the service is non-trivial, propose writing one after execution

---

## Workspace Conventions

### Inbox
`inbox.md` = quick capture. Route each item at session start, then clear.

### Active Work
`active-work.md` = cross-project execution tracker. Check each session when doing recurring work.

### INDEX.md Integrity
File operations (create/rename/move/archive/delete) **must** update the target `INDEX.md` same turn. Read before, update after. Cross-directory moves update both. Create `INDEX.md` if missing.

### Routing
| What | Where |
|---|---|
| Service-specific updates | Playbook or project directory |
| Cross-project status | `active-work.md` |
| Team-visible tasks | Team comms system (Basecamp / similar) |
| Quick capture | `inbox.md` |
| Operational conventions | `conventions.md` |
| Methodology reference | `methodology.md` |

---

## Systems Access

| System | Auth | Usage |
|---|---|---|
| Order DB API | Your own credentials + APP_ID + API_KEY | Orders, jobs, comms, status updates |
| Operational DB | Read-only connection string | Questionnaire data, recurring orders |
| Team comms (Basecamp etc.) | Your own OAuth app | Tasks, cards, team messages |
| Email inbox search | Via DB connector (CData MCP or similar) | Customer email search |
| Research (Perplexity / Gemini) | Webhook — `https://hooks.example.com/<REDACTED_WEBHOOK>` | Real-time search + document analysis |
| Customer email sending | Webhook — `https://hooks.example.com/<REDACTED_WEBHOOK>` | **Never send without user approval** |

See `tools/` for each system's guide.

---

## Naming & Language

- Order ID pattern: `CO-YYYYMMDD-NNN` (adapt to your convention)
- Company name: `AcmeOps` (placeholder — replace with your company name)
- Language: match conversation language. Client-facing: match client.
- Team comms: plain text only (no Markdown tables/code blocks in systems that don't render them)

---

## Deep Reference

When you need more than the rules above, read `methodology.md` — it has the full decision frameworks, examples, and fallback patterns.
