# Team Comms API Guide (Basecamp pattern)

> Pattern reference for integrating with a team comms / card-table system. Basecamp's quirks generalize to most card-table APIs — opaque numeric IDs, nested list resources, HTML-only rendering.

## Auth — OAuth Setup

Most team comms APIs require OAuth with a per-integration `client_id` / `client_secret` and a refresh token pattern.

### Step 1: Register Integration

1. Go to the provider's developer / integration registration page
2. Create a new integration with:
   - **Name:** `AcmeOps Ops Agent` (or your app name)
   - **Company:** your company
   - **Redirect URI:** `http://localhost:9999/callback` (local callback — no need to actually deploy a server)
3. Save the resulting **Client ID** and **Client Secret**

### Step 2: Get Authorization Code

Open in browser (replace `YOUR_CLIENT_ID`):
```
https://launchpad.37signals.com/authorization/new?type=web_server&client_id=YOUR_CLIENT_ID&redirect_uri=http://localhost:9999/callback
```

Authorize → browser redirects to `http://localhost:9999/callback?code=XXXX`. The page will error (nothing listening on localhost), but the authorization code is in the URL. Copy it.

### Step 3: Exchange for Tokens

```bash
curl -s -X POST "https://launchpad.37signals.com/authorization/token" \
  -d "type=web_server" \
  -d "client_id=YOUR_CLIENT_ID" \
  -d "client_secret=YOUR_CLIENT_SECRET" \
  -d "redirect_uri=http://localhost:9999/callback" \
  -d "code=AUTHORIZATION_CODE"
```

Response contains `access_token` and `refresh_token`. Save both.

### Step 4: Save to `.env`

```
COMMS_ACCESS_TOKEN=<access_token>
COMMS_REFRESH_TOKEN=<refresh_token>
COMMS_CLIENT_ID=<client_id>
COMMS_CLIENT_SECRET=<client_secret>
COMMS_TOKEN_EXPIRES=<today + 14 days, YYYY-MM-DD>
COMMS_ACCOUNT_ID=<your_account_id>
```

### Step 5: Verify

```bash
source .env
curl -s -H "Authorization: Bearer $COMMS_ACCESS_TOKEN" \
  "https://3.basecamp.com/$COMMS_ACCOUNT_ID/projects.json" | head -20
```

If you see a project list, setup is complete.

### Token Refresh

Access tokens typically expire (commonly 14 days). Use a `refresh-token.sh` script in your CLAUDE.md Session Start hook to auto-refresh when nearing expiry.

### Common Issues

- **401 Unauthorized** → token expired → run `refresh-token.sh`
- **404 Not Found** → wrong account ID → verify via `GET /authorization.json`
- **Transient 401 immediately after refresh** → wait a few seconds and retry

---

## Resource Hierarchy (Basecamp-shape)

Most card-table APIs have the shape:

```
Account
  └── Project (or "bucket")
        └── Card Table
              └── Column (or "list")
                    └── Card
                          └── Comment
```

## Common API Patterns

### Listing Cards on a Board

A single GET on the board usually returns **columns only**, not cards. Each column has a `cards_url` you must follow:

```
GET card_tables/{board_id}.json           → lists[].cards_url
GET card_tables/lists/{column_id}/cards.json  → cards[]
```

### Reading Card Details

Many APIs have inconsistent paths for card reads. In Basecamp specifically:
```
GET card_tables/cards/{card_id}.json  → 404
GET recordings/{card_id}.json         → ✅ use this
```

Lesson: when a "natural-looking" path 404s, check for a generic `recordings/` or `resources/` fallback.

### Comments

- **List:** `GET /buckets/{project_id}/recordings/{card_id}/comments.json`
- **Post:** `POST /buckets/{project_id}/recordings/{card_id}/comments.json` with `{"content": "<html>"}`
- **Update:** `PUT /buckets/{project_id}/comments/{comment_id}.json` with `{"content": "<html>"}`

### ⚠️ Critical: HTML-Only, Not Markdown

Basecamp (and several other team comms tools) render **HTML**, not Markdown. Use:
- `<strong>` for bold
- `<em>` for italic
- `<ul>/<li>`, `<ol>/<li>` for lists
- `<br>` for line breaks

**Do NOT use** Markdown tables, code blocks (```), or heading syntax (#). They render as literal text.

Workaround for tables: either format as a plain `<ul>` or send the data as an attached file.

---

## Example: Creating a Card

```
POST /buckets/{project_id}/card_tables/lists/{column_id}/cards.json
{
  "title": "Follow up on Client A filing",
  "content": "<p>Filing needs review. <strong>Deadline: 2024-04-20.</strong></p>"
}
```

## Example: Posting a Comment

```
POST /buckets/{project_id}/recordings/{card_id}/comments.json
{
  "content": "<p>Filed and confirmed. <a href=\"...\">Confirmation link</a></p>"
}
```

---

## Agent Behavior Rules

When drafting team-comms content from inside a Claude Code session:
- **Plain-text or HTML only** — no Markdown tables or code fences
- **Draft first, confirm before post** — posts are visible to the whole team; always HITL
- **Keep card titles short** (~60 char) and actionable — the title is the headline
- **Use card `content` for the full context**, comments for updates
