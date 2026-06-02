# Workflow Automation API Guide (Make / Integromat pattern)

> Pattern reference for programmatically inspecting and updating Make scenarios. Same principles apply to Zapier, n8n, and other visual automation platforms.

## Auth

Typical Make API auth:
```
Token: <YOUR_MAKE_API_TOKEN>
Team ID: <YOUR_TEAM_ID>
Base URL: https://us1.make.com/api/v2
```

Header: `Authorization: Token <token>`

Store in `.env`; never hardcode in scripts.

## Key Endpoints

| Operation | Method | Path |
|---|---|---|
| Fetch scenario blueprint | GET | `/scenarios/{id}/blueprint` |
| Update scenario | PATCH | `/scenarios/{id}` |
| List scenarios | GET | `/scenarios?teamId={team_id}` |

## Gotchas

### Blueprint PATCH — Must Be a String

When updating a scenario, the `blueprint` field in the payload must be a **JSON string**, not a nested object:

```json
{ "blueprint": "<JSON string of the blueprint>" }
```

```python
payload = {"blueprint": json.dumps(blueprint)}  # ✅
payload = {"blueprint": blueprint}              # ❌ 400 "Value has to be string"
```

### Cloudflare User-Agent Gate

Make's API is behind Cloudflare. Omitting a User-Agent returns 403 (Cloudflare error 1010). Add:
```
User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) ...
```

### Module ID References Span `filter` AND `mapper`

When editing module references in a scenario (e.g. renaming a module ID), both the `mapper` and `filter` sections need updating. `filter.conditions[][][a]` can contain `{{N.field}}` references just like mappers. Missing a filter reference means the scenario silently breaks.

---

## Scenario Inventory Pattern

Keep a living inventory of all active scenarios. For each, document:

| Column | Content |
|---|---|
| ID | Scenario numeric ID |
| Name | Human name (as shown in Make) |
| What it does | One-sentence purpose |
| Trigger | Webhook / schedule / watch / on-demand |
| Systems | Which external systems it touches |
| Side effects | What it writes — be explicit about any external-facing action |
| Maintenance risk | Hardcoded IDs, API keys, regex dependencies, etc. |

See `automations/make-scenario-inventory.md` in this repo for an example.

## Risk Categories to Flag

When cataloguing automations, explicitly mark:

- **Hardcoded IDs** — webhook IDs, datastore IDs, spreadsheet IDs, target record IDs. Migration or record renumbering will silently break the scenario.
- **Embedded API keys** — any key inside the scenario itself rather than referenced via connection. Rotating the key means editing every scenario.
- **Regex dependencies** — regex parsing of email bodies or free-text fields. Format change → silent failure.
- **Sheet-as-state** — scenarios that rely on a Google Sheet or similar for state management. Fragile; someone can edit the sheet and break the automation.
- **Test-status scenarios still running** — anything with `[TEST]` or `[DEV]` in the name but with the ON toggle on. Either promote or disable.
- **CORS: `*`** — webhook-triggered scenarios with wide-open CORS settings invite tokens-in-browser-abuse and should be reviewed.

## Research Webhook Pattern

A common and powerful pattern: a single webhook that combines a search engine with a document-analysis LLM.

**Shape:**
```
Webhook → Router
  ├─ Route 0 (file_url provided)      → HTTP GET download → upload to LLM → analyze → return
  ├─ Route 1 (no file)                → LLM analyzes search results → return
  └─ Route 2 (multipart file upload)  → upload to LLM → analyze → return
```

**Input parameters:**

| Param | Required | Purpose |
|---|---|---|
| `query` | ✅ | The question |
| `context` | Optional | Additional context |
| `file_url` | Optional | Public URL of file to analyze (triggers Route 0) |
| `file` | Optional | Multipart file upload (triggers Route 2) |

**Output:** `{ "answer": "...", "citations": [...] }`

**Why this is worth building:**
- Single endpoint for all research/analysis needs
- Cached, cited results
- Large-context document analysis without burning LLM tokens in your main agent context
- Easy to add logging / rate limiting centrally

### Example Calls

**Pure search:**
```bash
curl -s -X POST "$RESEARCH_WEBHOOK_URL" \
  -H "Content-Type: application/json" \
  -d '{"query": "what's the filing deadline for state X", "context": "optional"}'
```

**With document URL:**
```bash
curl -s -X POST "$RESEARCH_WEBHOOK_URL" \
  -H "Content-Type: application/json" \
  -d '{"query": "analyze this form", "file_url": "https://example.com/doc.pdf"}'
```

**With local file (multipart):**
```bash
curl -s -X POST "$RESEARCH_WEBHOOK_URL" \
  -F "query=analyze this document" \
  -F "file=@/path/to/local/file.pdf;type=application/pdf"
```

Notes:
- Local file must use `-F` (multipart), not `-d` (JSON)
- Explicit MIME type (`;type=application/pdf`) prevents the LLM from receiving `octet-stream`
- If the webhook returns `"Accepted"` instead of JSON, it's usually an LLM overload → retry after a short delay
