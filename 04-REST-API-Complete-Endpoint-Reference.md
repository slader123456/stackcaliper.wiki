# 04. Complete REST API Endpoint Reference

Base URL: `https://stackcaliper.ca`  
Machine-Readable Schema: [https://stackcaliper.ca/openapi.json](https://stackcaliper.ca/openapi.json)

Send your `sc_live_*` key in `Authorization: Bearer sc_live_...` to raise the limit from `30` to `300`-`1,800` Requests Per Minute (`standard`+) and unlock all 2,100+ deduplicated records across 714 feeds, 1,900+ diffs, and deep official vendor documentation URLs.

## Public Intelligence Endpoints

| Method | Path | Purpose |
| :--- | :--- | :--- |
| `GET` | `/api/v1/health` | Service status and edge clock check |
| `GET` | `/api/v1/auth/verify` | Verify Bearer `sc_live_*` key or session entitlement & live remaining RPM |
| `GET` | `/api/v1/catalog` | Multi-filter catalog of 2,100+ models, clouds, EOLs, CVEs |
| `GET` | `/api/v1/diffs` | Sorted `1,900+` diffs (critical exploits & deprecations first) |
| `GET` | `/api/v1/advisories` | Focused security & deprecation advisories (`CISA KEV`, `EPSS`, EOL) |
| `GET` | `/api/v1/pricing/estimate` | Live monthly token cost estimation across providers |
| `GET` | `/api/v1/benchmarks/recommend` | Cost vs Coding/Writing/Reasoning Pareto recommender |
| `GET` | `/api/v1/currencies` | Live FX table (`CAD` default + `USD`, `EUR`, `GBP`, `AUD`, `JPY`) |
| `GET` | `/api/v1/languages` | 12 supported UI & API language metadata (`ar` includes `rtl`) |
| `GET` | `/api/v1/foundry/render` | Authenticated Render API for 1812 A3 charts (`?format=svg`; `?format=json` & `?provider=` require Pro+) |
| `POST` | `/api/v1/tenant/audit` | Enterprise Cloud Tenant Cost & Risk Auditor (`Azure`, `AWS`, `GCP`, `OCI` read-only inventory JSON; rejects raw secrets with 400) |
| `GET` | `/api/v1/badges/{id}.svg` | Render any of 14 live repo telemetry badges |
| `GET` | `/feed.xml` | Atom XML feed of priority changes |
| `POST` | `/mcp` | JSON-RPC 2.0 Streamable HTTP MCP endpoint |

## Authenticated Account, Team & Alert Endpoints

| Method | Path | Auth | Purpose |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/v1/auth/register` | Public | Create account (`12+` char strong password) |
| `POST` | `/api/v1/auth/login` | Public | Create `HttpOnly; SameSite=Strict` session |
| `POST` | `/api/v1/auth/forgot-password` | Public | Dispatch single-use 15m password reset link |
| `POST` | `/api/v1/auth/reset-password` | Public | Set new password (blocks reuse of last 5) |
| `GET` | `/api/v1/account/me` | Session | Read active tier, team seat status, quota, alert filters, & keys |
| `POST` | `/api/v1/account/team/invite` | Paid Session | Invite teammate onto Shared Team Workspace (`3/5/15/25+` seats) |
| `POST` | `/api/v1/account/team/accept` | Session | Accept single-use workspace invitation token |
| `POST` | `/api/v1/account/team/remove` | Session | Remove teammate or revoke pending invite immediately |
| `POST` | `/api/v1/account/team/leave` | Session | Leave shared workspace and return to individual plan |
| `POST` | `/api/v1/account/keys/rotate` | Session | Rotate primary `sc_live_*` key immediately |
| `POST` | `/api/v1/account/keys/create` | Paid Session | Mint additional labeled key (up to 10/account) |
| `POST` | `/api/v1/account/keys/revoke` | Paid Session | Immediately revoke a specific secondary key |
| `POST` | `/api/v1/account/password` | Session | Rotate account password (enforces history check) |
| `POST` | `/api/v1/account/alerts` | Session | Save Slack/Discord/Webhook URLs & keyword filters |
| `POST` | `/api/v1/account/alerts/test` | Session | Send test digest matching your active filters |
| `POST` | `/api/v1/account/upgrade-request` | Session | Request upgrade toward paid tier |
| `POST` | `/api/v1/account/custom-plan` | Public / Session | Submit Custom / Enterprise volume inquiry |

See runnable scripts in [`examples/python_client.py`](https://github.com/slader123456/stackcaliper/blob/main/examples/python_client.py) and [`examples/curl_cookbook.sh`](https://github.com/slader123456/stackcaliper/blob/main/examples/curl_cookbook.sh).

---
[<- Previous: 03. SARIF & GitHub Code Scanning](03-SARIF-and-GitHub-Code-Scanning)
<div align="right"><a href="05-Filtering-Currencies-and-12-Language-Localization"><strong>Next Page: 05. Filtering, Currencies &amp; 12 Languages -&gt;</strong></a></div>
