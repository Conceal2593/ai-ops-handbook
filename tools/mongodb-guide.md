# Operational DB Guide (MongoDB pattern)

> Pattern reference for an operational MongoDB that supplements your order DB. Collection names and schemas are illustrative.

## Connection Discipline

Keep three connection strings, clearly separated:

| Env var | Permission | Default? |
|---|---|---|
| `MONGO_URI` | Read-only, primary region | **Yes. Default. Use unless explicitly approved otherwise.** |
| `MONGO_URI_RW` | Read-write, primary region | Requires explicit user approval per session |
| `MONGO_URI_CN` (or other region) | Read-write, secondary region | Requires explicit user approval per session |

Always parse `.env` manually in Python — `source` does not export to subprocesses.

## Local Development — Never Write to Production

Two acceptable paths for development:

**Path A — mongomock fixtures** (preferred for unit tests)
```python
import mongomock
client = mongomock.MongoClient()
db = client['your_db']
col = db['recurringordernews']
col.insert_many([...])  # hand-written fixtures
```

**Path B — Dedicated test DB** (preferred for integration tests)
A separate MongoDB instance that mirrors production schema but has no real customer data. Connect via a read-write client explicitly scoped to this instance only.

**Never** give a development script the production RW connection string "just to try something." Make the separation physical.

## Key Collections (illustrative)

| Collection | Purpose |
|---|---|
| `orders` | Legacy orders (camelCase keys, e.g. `invoiceNumber`) |
| `neworders` | Current orders (snake_case keys, e.g. `invoice_number`) |
| `orderitems` | Service items; links to order via ObjectId |
| `services` | Service catalog (pricing, questionnaire routing) |
| `questionnaires` | Legacy question templates |
| `servicequestions` | Bridge table: question ↔ service + display priority |
| `simplequestionnaires` | Current questionnaire responses |
| `unifiedquestionnaires` | Aggregated inquiry sessions |
| `recurringordernews` | Recurring service records — one row per client + per jurisdiction/service unit |
| `suborderreminders` | Renewal reminder signals |
| `entity-companies` | Entity hub — company registration info across jurisdictions |

## Common Gotcha — Legacy vs. New Schema

If you have both an old and a new order system (very common during migration), watch for:
- Different key casing (`invoiceNumber` vs `invoice_number`)
- Different ID formats (`FF-1140` vs `CO-20240205-565`)
- Duplicate data during migration window — a record may exist in both

Always check **which collection the query tool points at** before trusting a "not found" result.

## Query Pattern — `recurringordernews` Example

```sql
SELECT invoiceId, company_state, status, expirationDate, fulfillmentCycle, firstMonth
FROM recurringordernews
WHERE invoiceId IN ('CO-20240101-001', 'CO-20240102-002')
  AND status = 'active'
```

Field guide:
- `status` — `active` / `Pending` / `Expired` / `Terminated`
- `expirationDate` — timestamp; don't file for expired services
- `fulfillmentCycle` — 1=monthly, 3=quarterly
- `firstMonth` — quarter start month (for quarterly)

## Cross-Collection Queries

If your query tool only supports flat queries (e.g. CData SQL), multi-collection joins require multiple round trips — not a single aggregation pipeline. Plan your reads:

1. Query primary collection → extract ObjectId references
2. Query joined collections by ObjectId list
3. Merge in code

For pipelines that truly need `$lookup` (e.g. suborder reminders joined to orders joined to users), use a Python client with full aggregation support rather than the flat-SQL tool.

## Aggregation Example (pseudo)

```python
pipeline = [
    {"$match": {"status": {"$in": [0, 1]}}},
    {"$lookup": {
        "from": "neworders",
        "localField": "newOrder",
        "foreignField": "_id",
        "as": "order_info"
    }},
    {"$unwind": "$order_info"},
    {"$project": {
        "title": 1,
        "deadline": 1,
        "invoice_number": "$order_info.invoice_number",
        "payment_status": "$order_info.payment_status"
    }}
]
results = db.suborderreminders.aggregate(pipeline)
```

---

## Separate Cluster Pattern — USPTO / Secondary Data

If you have a second MongoDB for a different domain (e.g. trademark data, patent data), treat it as a **fully separate resource**:
- Separate `.env` variable
- Separate connection string
- Separate permission model (often read-only for research use)

**Example:** trademark data cluster with collections like `daily_apps`, `annual_apps`, `annual_apps_info` (header-only for fast lookup). Use the header collection for status checks; use the full collection for rich data (G&S descriptions, event history).

Keep secondary-cluster access code in a separate module so it can't accidentally get the primary connection string.
