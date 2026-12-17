# 09. Account Plans, Multi-Key Vault & Password Security

Compare cumulative bundles at **[https://stackcaliper.ca/plans/](https://stackcaliper.ca/plans/)** (plus complete specs at **[https://stackcaliper.ca/plans/details/](https://stackcaliper.ca/plans/details/)**) and manage keys or webhook alerts inside **[https://stackcaliper.ca/account/](https://stackcaliper.ca/account/)**.

## Cumulative Plan Tiers (Default Display Currency: `CAD`)

Each paid tier automatically includes every capability from the tiers below it:

| Plan | Monthly (`USD` / approx `CAD`) | Rate Limit | Keys per Account | Cumulative Capabilities |
| :--- | :--- | :--- | :--- | :--- |
| `free` (Sandbox) | `$0` / `CA$0` | `30` Requests/Min | `1` key | 15-row sample preview, calculator & StackCaliper PR Guard CLI/Action |
| `standard` | `$19` / `~CA$26/mo` | `300` Requests/Min | `3` keys | Everything in Sandbox + 100% of AI pricing, benchmarks & cloud CSV/JSON + Email digests |
| `pro` | `$39` / `~CA$54/mo` | `600` Requests/Min | `5` keys | Everything in Standard + all 100 A3 Vector Charts (200 SVGs in UI + Render API), Remote MCP & Slack/Discord webhooks |
| `enterprise` | `$99` / `~CA$137/mo` | `1,800` Requests/Min | `10` keys | Everything in Pro + full CISA KEV CVEs, official fix links, Org PR Guard rulesets & filtered webhooks |
| `custom` | Tailored Quote | `3,000+` Requests/Min | Custom | Everything in Enterprise + 25+ team seats, volume agreements, custom feeds & direct CAD invoicing |

## Multi-Key Vault

Paid subscribers (`standard`, `pro`, `enterprise`, `custom`) can generate separate labeled `sc_live_*` keys for CI runners, local IDE MCP clients, staging monitoring, and cron workers:

- **Create Key:** `POST /api/v1/account/keys/create` with `{"label": "github-ci-runner"}` -> displays secret once.
- **Revoke Single Key:** `POST /api/v1/account/keys/revoke` with `{"key_id": "..."}` -> invalidates that key immediately (`401`) without disrupting your other integrations.
- **Primary Key Rotation:** `POST /api/v1/account/keys/rotate` swaps your primary key immediately in one click.

## Account Security Standards & 1-Hour Session Expiry

- **1-Hour Automatic Sign-Out:** Browser sessions expire strictly after **1 hour (`3600` seconds)**; active tabs automatically refresh and clear local credentials with an on-screen expiry notification.
- **Password Policy:** Minimum 12 characters requiring uppercase, lowercase, digit, and symbol characters, blocking common sequences.
- **Password Reuse Protection:** Changing or resetting a password blocks reuse of any of your **last 5 passwords** (`HTTP 400 password_recently_used`).
- **Session Isolation:** Browser sessions use `HttpOnly; Secure; SameSite=Strict` cookies plus same-origin POST verification.

---
[<- Previous: 08. CVE, KEV & Sunset Tracking](08-CVE-CISA-KEV-and-Runtime-Sunset-Tracking)
<div align="right"><a href="10-Filtered-Discord-Slack-and-Email-Webhooks"><strong>Next Page: 10. Filtered Discord, Slack &amp; Email Webhooks -&gt;</strong></a></div>
