# AI-Ops Handbook

> **Patterns for building an AI-assisted operations workspace** — methodology, service playbooks, tool-API guides, workflow-automation catalogues, and skill-library structure — distilled from building a production AI-assisted ops system at a B2B SaaS company.

The premise of this handbook: if a team's operational knowledge is structured deliberately — playbooks written for AI to guide humans, tool APIs documented for AI to query without trial-and-error, automations catalogued with their risks explicit — then a **non-engineering operator with a capable AI assistant** can execute work that used to require a senior specialist.

This repository is **not** software. It is a reference template. The methodology is the product.

## What's In Here

| Folder / File | What It Is | When to Read |
|---|---|---|
| `CLAUDE.md` | Top-level AI instructions. How the AI should work in this workspace — read before act, cross-validate, HITL gate, etc. | Start here. The AI reads this every session. |
| `methodology.md` | Full decision framework: information-gathering, research, decision-making, execution, reporting, exception handling, knowledge capture. | When CLAUDE.md's compressed rules aren't enough and the AI needs the full reasoning. |
| `conventions.md` | Domain-specific conventions (email framework, template style, ID conventions, government-portal registration standard, etc.). Adapt to your domain. | When writing new workflows that need to match house style. |
| `jt-writing-guide.md` | Job Template writing guide: how to structure service execution workflows in a task-based DB (Knack-style). | When writing a new service's job template. |
| `onboarding.md` | Human-facing onboarding for a new ops person adopting this workspace. | When handing this workspace to someone new. |
| `playbooks/` | Service-specific playbooks. Currently: US Sales Tax (state-level) and Mexico Monthly Tax (federal/international). | When executing a specific service. |
| `tools/` | Tool API guides — Knack (order DB), MongoDB (operational DB), Basecamp (team comms), Make (automations). | Before querying a system for the first time; when you hit a gotcha. |
| `automations/` | Workflow-automation catalogue — 11 annotated Make.com scenarios showing the cataloguing pattern + anti-patterns to avoid (bilingual EN + CN). | When inventorying your own automations; when someone asks "what does scenario X do?" |
| `skills/` | Claude Code skills — `write-gov-sop`, `review-completed-jobs`, `payment-auditor`, 3 state sales tax skills (TN/VA/GA). | As templates for your own skills. |
| `examples/` | Worked examples of outputs (compliance screening report etc.). | When you need a shape to aim at. |

---

## How to Use This

### As a template for your own ops workspace

1. **Clone this repo** into `~/Documents/<your-ops-name>/` or similar.
2. **Find-and-replace `AcmeOps`** with your company name. Watch for `example.com`, `CO-YYYYMMDD-NNN` placeholders.
3. **Delete or replace the playbooks** — `us-sales-tax.md` and `mexico-monthly-tax.md` are examples, not your service. Write your own playbooks in the same shape (state-level and federal-level are both represented so you can pick the closer fit).
4. **Rewrite `tools/*.md`** for your actual systems. The "knack-api-guide" captures a lot of generally-useful gotchas for any field-ID-based API, but your DB will have different IDs.
5. **Build your own `automations/make-scenario-inventory.md`** by reading through each of your scenarios and writing the one-paragraph description + risk section. This is tedious but worth doing — it's your insurance policy against turnover.
6. **Keep the `skills/` directory structure** — even if you replace the contents, the pattern (SKILL.md with frontmatter + triggers + step-by-step) is worth preserving.
7. **Set up the research webhook.** The "Perplexity + Gemini" research webhook (described in `methodology.md` and `tools/make-guide.md`) is the single highest-leverage piece of infrastructure. It replaces WebSearch in your agent's day-to-day workflow.

### As a reference for designing an AI-assisted handoff

If you're building an operational knowledge base that a future team member + their AI assistant can pick up:

- `methodology.md` + `CLAUDE.md` describe **what the AI needs to know about how to work**.
- `playbooks/us-sales-tax.md` and `playbooks/mexico-monthly-tax.md` show **what a service playbook looks like** — how to structure it so an AI can guide a human operator through execution without requiring the operator to be a domain expert.
- `automations/make-scenario-inventory.md` shows **how to catalogue production automations with risks made explicit**. The "General Risks" section at the bottom is the most universal part.
- `tools/knack-api-guide.md` shows **how to document an opaque-field-ID API** so the AI doesn't burn an hour guessing field names.

### As a reference for writing skills

Each `skills/*/SKILL.md` file demonstrates:
- Frontmatter (`name`, `description`, `mode: draft|confirmed`, `verified: YYYY-MM-DD`)
- Trigger phrases (`/slug`, natural language equivalents)
- Dual-mode steps (manual mode for the operator; Playwright mode for automated takeover)
- Prerequisites, data preparation, step-by-step, after-completion, FAQ, calibration lessons

The `write-gov-sop` skill is a meta-skill: **it generates other skills**. If you have a portal you need to automate, use `write-gov-sop` to produce the first draft, then calibrate on a real filing.

---

## Core Design Principles

These recur through the repo:

1. **Read before act.** Before any API call or query, read the tool's guide. Before any service execution, read the playbook. Guessing is expensive and silent.
2. **Cross-validate.** Never trust a single system. Order DB + operational DB + comms system should agree; if they don't, that's the finding.
3. **Human-in-the-loop on anything visible or irreversible.** Send, write, pay, publish → always confirm explicitly before executing.
4. **Severity + specificity in reports.** 🔴 / 🟡 / ✅, with owner + since-when + fallback for every exception.
5. **Capture learning immediately.** A gotcha discovered at 4pm should be in the tool guide by 4:05pm, not after the task is done.
6. **Parallel when independent, sequential when dependent.** When a task needs data from three systems and none depends on another, parallelise.

---

## What's NOT Here

This repo is deliberately incomplete — to stay useful and generic:

- **No credentials, tokens, webhook URLs, or real API keys.** Anywhere.
- **No client names, real staff names, or real financial figures.** Illustrative placeholders (`Client A`, `CS Lead`, `$X,XXX`) are used consistently.
- **No full skill library** — only 5 skills out of ~30. The point is to show the shape, not exhaustive coverage.
- **No client-case files, business-line-specific projects, or pricing data.** These were redacted from the source because they don't generalise.
- **No vendor-specific integrations** (e.g. a specific partner's SDK). The tool guides stay at the level of "any Knack-style API" / "any Basecamp-style API".

See `REDACTION_LOG.md` for the full list of categories scrubbed.

---

## Credits & License

- Author: [Conceal2593](https://github.com/Conceal2593)
- License: [MIT](LICENSE)

Feedback, forks, and adaptations welcome. If you build something cool with this structure, I'd like to hear about it.
