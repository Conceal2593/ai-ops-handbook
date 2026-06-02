# Order DB API Guide (Knack pattern)

> Pattern reference for working with a Knack-style order database. Names like `object_N` and `field_NNN` are **illustrative** — your deployment will have different IDs. The value here is the **structure and gotchas**, not the specific identifiers.

## Principles

- **Never guess field/object IDs.** Read this guide first.
- **Always use your wrapper script**, not a generic DB connector. Wrappers encode known gotchas; connectors do not.
- **Don't use an MCP DB connector for this system** if a wrapper exists — you'll lose the gotcha protections.

## Query Source Routing

| Data | Query |
|---|---|
| Orders, jobs, tasks, comms | Order DB (this guide) |
| Questionnaire structure / fields | Questionnaire engine API (e.g. Gavel) |
| Client questionnaire answers | Operational DB (`orderitems` or equivalent collection) |
| Service catalog | A static index file (e.g. `service-index.json`) |

## Key Objects (illustrative)

| Object | Purpose |
|---|---|
| object_2 | Projects / Orders |
| object_19 | Jobs (under orders) |
| object_7 | Tasks (under jobs) |
| object_20 | Documents / file attachments |
| object_21 | External communications |
| object_55 | Internal comments |
| object_3 | User accounts |
| object_10 | Financial transactions |
| object_73 | Invoices |

## Orders (object_2)

- `field_216` = Order ID (e.g. `CO-20240802-164`)

## Jobs (object_19) — common fields

| Field | Purpose | Notes |
|---|---|---|
| `field_127` | AutoID (numeric autoincrement) | NOT the order ID |
| `field_134` | Project (order) connection | NOT `field_130` — that's a different field |
| `field_1052` | **Invoice Order Number** (short_text) | Use this for direct `=` filter on order ID. ⚠️ Do NOT use `field_216` on object_19 — it doesn't exist here and will silently return the whole table |
| `field_146` | Date Created | ⚠️ Do NOT use `field_144` — that returns null on this object |
| `field_169` | **Status** (multiple choice): Not Started / Preview / In-Process / Error / Complete / Stopped | — |
| `field_262` | **Status Override** (multiple choice) | **Required field — can't be empty.** When set to anything other than `None`, overrides `field_169`. Must set `field_262="None"` before `field_169="In-Process"` will take effect. |
| `field_506` | Process Manager (PM) connection | The reviewer / QC role, NOT the daily CS owner |
| `field_1156` | **Responsible Person** connection | The daily CS owner. Don't confuse with `field_506` |
| `field_507` | Vendor 1 connection | ⚠️ NOT `field_1214` or `field_153` — those return empty |
| `field_589` | Error/Warning flag | e.g. "Missing Payments", "Missing Task Assignees" |

### Default Query Convention

When querying active orders or jobs, **exclude by default**: `Complete`, `Stopped`, `Not Started`.
Show only: `In-Process`.
**Surface separately**: `Preview` and `Error` — these need attention, always call them out.

### Finding Jobs for an Order

**Direct (preferred):** Query jobs by `field_1052={invoiceId}` — one query.
**Two-step (fallback):** Query orders by `field_216` → get record ID → query jobs by `field_134={record_id}`.

## Tasks (object_7)

- `field_36` = Task name
- `field_263` = Complete? (Yes/No)
- `field_126` = Job connection — **use `field_126_raw` for ID extraction**, not the HTML-formatted field. The HTML contains `<b>` tags that break regex parsing. `field_126_raw[0].id` is reliable.
- `field_481` = Assignee (connection) — often a generic placeholder, not useful for per-person tracking

### Per-Person Task Tracking

Task-level assignee (`field_481`) is usually a generic role, not a specific person. To track per-person work:

1. Get tasks completed today: `completion_date > yesterday` + `complete=Yes` → extract order IDs
2. For each person: get their jobs by `responsible_person = {person_id}` + `modified > yesterday` → extract order IDs
3. Intersect order IDs → count = tasks completed by that person

## Accounts (object_3) — User Management

- **Email field for filtering:** `field_14` (not `field_8` or `field_197`)
- **Query by email:** `query object_3 --filter "field_14~{email}"`

### Profile IDs (illustrative)

| Profile ID | Name |
|---|---|
| `profile_39` | Customer Service |
| `profile_74` | CS general sub |
| `profile_29` | Personnel |
| `profile_5` | Process Managers |
| `profile_6` | Vendors |

### Creating a Staff Account

POST to `object_3` with:
- `field_13`: `{"first": "Name", "last": ""}` (display name)
- `field_14`: email
- `field_15`: password (plain text — the DB hashes on save)
- `field_90`: profile array (e.g. `["profile_39", "profile_74", "profile_29"]`)
- `field_91`: `"active"`
- `field_336`: `false` (Require Password Change?)

## Documents (object_20)

- `field_156` = Native-upload file attachment (empty for external/S3 uploads)
- `field_139` = Filename (string) — populated for S3/URL uploads; use for display
- `field_219` = S3 / external URL (string) — direct link for externally-uploaded files
- `field_342` = Storage type: `"URL"` for S3/external, blank for native
- `field_143` = Job connection
- `field_142` = Project connection
- `field_159` = Attached By (connection)
- `field_941` = Document type (e.g. "Receipt")

**To get file URL:** check `field_219` first (S3/external). Fall back to `field_156.url` for legacy native uploads. `field_156` is empty for all externally-uploaded documents.

### Uploading Documents — Auth Gotcha

The native asset upload endpoint (`/v1/applications/{APP_ID}/assets/file/upload`, multipart) **requires a JWT session token** — an API key alone will hang indefinitely with no error, no response.

- Get token: `POST /v1/applications/{APP_ID}/session` with `{email, password}` → `result.session.user.token`
- The APP_ID must match the DB where the user account exists

### URL-Workaround Pitfalls

When native upload fails, you can write the record with `field_219` (URL) + `field_139` (filename) + `field_342="URL"`. This populates the record but has risks:
1. **Frontend may not render the link.** Your UI may check that the URL starts with your expected S3 prefix. A DB-CDN URL may show blank even though it's publicly accessible.
2. **Auxiliary metadata fields may be empty.** Real frontend uploads populate a structured metadata blob; manual inserts don't, and the UI may silently skip files that lack it.
3. **Some connection fields are API-key-only.** JWT auth returns 403 for "Attached By" (`field_159`) on some deployments. Use REST API key for that field.
4. **Formula fields cannot be set via API.** Fields like `Creator` (e.g. `field_343`) are computed, not writable.

## External Communications (object_21)

- `field_608` = **Instructions** (paragraph text) — **The primary customer-facing content field + email body**
- `field_180` = Comment (paragraph text) — backend field; NOT displayed in the UI
- `field_900` = Subtype — e.g. `"Send Comment to Customer"` (may trigger email dispatch)
- `field_188` = Sender account connection
- `field_182` = Job connection ← use this to filter by job
- `field_181` = Project connection
- `field_609` = Type: `"External"` (customer-facing) / `"Internal"` (cross-team note)
- `field_582` = ToCustomer (boolean) — counterintuitively `No` in manual UI sends
- `field_606` = "Job Waiting" flag — drives the unresolved-waiting counter on jobs

### ⚠️ Critical Distinction: object_21 ≠ object_55

The "Number of Unresolved 'Job Waiting' Comments" field on job records counts **object_21** records, NOT object_55. Querying only object_55 will show 0 comments even when the job has active waiting communications. **Always pull both** for a complete picture.

## Internal Comments (object_55)

- `field_691` = Comment text
- `field_693` = Job connection
- `field_692` = Project connection

---

## The "Silent Full-Table Return" Gotcha — Most Important

If you filter on a field that **doesn't exist on the object you're querying**, the API **does not error**. It returns the entire table as if no filter was applied.

**Symptoms:**
- Query that should return 1–5 records returns thousands
- Results look unrelated to your filter
- No error message anywhere

**Prevention:**
1. Before every query, confirm the field exists on that object (via a schema file or a known-good example)
2. Test each new filter with a narrow, verifiable case first
3. Wrap queries in a script that asserts result count is plausible before returning to caller

This is why a wrapper script (`knack-query.py` style) is worth the investment over a generic DB connector. The wrapper can hardcode known field↔object mappings and refuse invalid combinations.
