# Onboarding Guide

## What Claude Code Is

Claude Code is an AI assistant that runs in a desktop app. You talk to it in natural language (English or any other language) and it can read files, run scripts, fill forms in a browser, query databases, and execute multi-step automations called **skills**.

**Core concepts:**
- **Skills** — preset workflows. Type a trigger (e.g. `/filing-XX` or "start order") and Claude executes the whole flow.
- **MCP Tools** — connect to external systems (databases, browsers, ticketing tools).
- **Permission gates** — Claude asks before any risky action (send email, submit form). Final decision is yours.

---

## What This Folder Is

The `ai-ops-handbook` folder (or your adapted version of it) is a **pre-loaded toolbox**.

Inside:
- System guides (how to query your order DB, operational DB, etc.)
- Service playbooks (step-by-step workflows for each service your team delivers)
- Automation inventory (your Make/Zapier/n8n scenarios with risks explicit)
- Operational conventions and SOPs
- A `CLAUDE.md` "onboarding note" for the AI itself

**Key point:** when you open this folder in Claude Code, Claude automatically becomes an AI that understands your operations. It reads `CLAUDE.md`, knows how to query your data, which workflows to follow, and what to confirm with you before acting. You don't re-teach it every session — the rules are written down.

In other words:
- Open a generic folder → Claude is a generic AI
- Open this folder → Claude knows your systems, processes, and conventions

---

## Before You Start

| What You Need | Where to Get It | Notes |
|---|---|---|
| **Claude Code desktop app** | Install yourself | claude.ai/code |
| **`ai-ops-handbook` folder** (or your adapted version) | Team Lead | USB drive, cloud folder, or zip |
| **API credentials** | Team Lead | Order DB key, operational DB connection string, etc. |
| **Database client access** | Team Lead | If your team uses a connector like CData or similar |

Everything else (Python dependencies, browser automation tools, skill installation) — Claude auto-detects and installs on first launch.

---

## First Launch

1. Place the folder in a fixed location on your machine
2. Open Claude Code desktop app, select the folder
3. Claude auto-checks the environment and tells you what's missing
4. Fill in credentials when prompted — ask Team Lead for values

Verify: type "read `CLAUDE.md` and tell me how many skills you can see." If it lists your skill count, you're set up.

---

## Using It Day-to-Day

1. **Be specific in requests** — "check order CO-20240101-123 status" is better than "check an order". Include IDs, client names, dates.
2. **Correct immediately** — just say "no, should be..." or "different approach". Claude adjusts in the same session.
3. **Use skills for recurring work** — if a skill exists (see CLAUDE.md § "Available Skills"), trigger it; don't describe steps manually.
4. **Inspect before approving** — when Claude drafts an email or form, read before saying "confirmed".
5. **Ask when unclear** — "what does this field mean?" "why did you do that?" Claude can explain its reasoning.

---

## Daily Workflow

1. Open Claude Code, select this folder
2. Claude auto-reads `inbox.md` and any active-work tracker
3. You tell it what to do — query an order, run a filing, draft an email, review a questionnaire...
4. Claude works; it stops to ask when confirmation is needed
5. When done, Claude updates the relevant tracker file

Skills are your biggest leverage. For example: `/filing-XX`. Give it client login + data, and it will log into the government site, fill the form, screenshot each step, and stop before submit for your approval.

---

## Troubleshooting

### "I don't have permission to run this command"
Click **Allow** or **Allow Always**. For trusted operations (running a script, reading a file), Allow Always stops future prompts.

### Skill not appearing / trigger not working
Say: "the skill doesn't seem installed, check for me." Claude will detect and fix.

### Database client errors
Ask Team Lead to confirm your client has the right connections.

### Browser automation not working
Say: "Playwright seems broken." Claude will reinstall.

### Claude looks confused / makes mistakes
Say "stop" or "that's wrong" and rephrase. If it keeps failing, start a new conversation (each new conversation is clean — Claude doesn't remember prior chats).
