# 04. Complete REST API Endpoint & Tenant Auditor Reference

Base URL: [https://stackcaliper.ca](https://stackcaliper.ca) | Machine-Readable OpenAPI 3.1 Spec: [https://stackcaliper.ca/openapi.json](https://stackcaliper.ca/openapi.json)

Send your active API key via Authorization: Bearer sc_live_... across all data, AI, Foundry, and Tenant Auditor endpoints (2,100+ deduplicated records across 714 curated feeds, 1,900+ diffs, and official vendor patch links).

## Intelligence, Rendering & Metadata Endpoints

| Method | Path | Purpose |
| :--- | :--- | :--- |
| `GET` | `/api/v1/health` | Public service availability and refresh cycle status |
| `GET` | `/api/v1/auth/verify` | Verify Bearer sc_live_* key or session tier, RPM limit, and capabilities |
| `GET` | `/api/v1/currencies` | Supported ISO 4217 currencies (CAD default + USD, EUR, GBP, AUD, JPY) and FX rates |
| `GET` | `/api/v1/languages` | 12 supported UI & API display locales (including RTL Arabic) |
| `GET` | `/api/v1/site-config` | Dynamic public banner, pricing tiers, currency, and language defaults |
| `GET` | `/api/v1/catalog` | Multi-filter catalog across 2,100+ models, cloud SKUs, EOLs, and CVEs (Bearer key required) |
| `GET` | `/api/v1/diffs` | Priority-sorted 1,900+ diffs (critical exploits and sunsets first; Bearer key required) |
| `GET` | `/api/v1/advisories` | Security and runtime deprecation advisories (CISA KEV, EPSS, EOL; Bearer key required) |
| `GET` | `/api/v1/pricing/estimate` | Live monthly token cost estimation across providers (Bearer key required) |
| `GET` | `/api/v1/benchmarks/recommend` | Pareto Coding/Writing/Reasoning recommender with savings delta (Bearer key required) |
| `GET` | `/api/v1/foundry/render` | Authenticated SVG or Pro+ workflow JSON render across 1812 charts (Bearer key required) |
| `POST` | `/api/v1/tenant/audit` | Enterprise Cloud Tenant Cost & Risk Auditor (read-only manifests/CSV/TSV/CLI; raw secrets rejected with HTTP 400) |
| `GET` | `/api/v1/badges/{id}.svg` | Render any of 14 live repository telemetry SVG badges |
| `GET / HEAD` | `/api/v1/guard/live-rules` | Signed 15-minute additive PR Guard delta rules with CWE/OWASP metadata and ETag/304 sync (public, zero repo upload) |
| `POST` | `/api/v1/guard/scan` | In-memory PR Guard & CWE scanner for manifests, workflows, IaC, markup, or code snippets (Bearer key or session; rejects raw secrets) |
| `GET / HEAD` | `/feed.xml` | Public preview Atom 1.0 RSS feed (15 stratified rows; supports ?currency= and ?lang=) |
| `GET / HEAD` | `/api/v1/feed.xml` | Public preview Atom 1.0 RSS API alias (15 stratified rows) |
| `GET / HEAD` | `/api/v1/feed/live.xml` | Full Standard+ subscriber Atom 1.0 feed with official vendor fix URLs (Bearer key or session) |
| `GET / HEAD` | `/api/v1/feed/pro.xml` | Alias for full Standard+ subscriber Atom 1.0 feed (Bearer key or session) |
| `GET / HEAD` | `/feed/s/{feed_token}.xml` | Rotatable private RSS reader URL for Standard+ accounts (no Bearer header required) |
| `POST` | `/mcp` | Streamable HTTP MCP JSON-RPC 2.0 endpoint (Bearer key required on tools/call) |

## Authenticated Account, Team, Verified Org & Security Endpoints

| Method | Path | Auth | Purpose |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/v1/auth/register` | Public | Create account (12+ char strong password) and issue initial API key |
| `POST` | `/api/v1/auth/login` | Public | Authenticate with optional 6-digit TOTP or recovery code challenge |
| `POST` | `/api/v1/auth/forgot-password` | Public | Anti-enumeration password reset email dispatch (15m single-use token) |
| `POST` | `/api/v1/auth/reset-password` | Public | Complete password reset (blocks reuse of last 5 passwords) |
| `GET` | `/api/v1/account/me` | Session | Inspect active tier, org verification, team seats, alert filters, and key vault |
| `POST` | `/api/v1/account/password` | Session | Change password while signed in (blocks reuse of last 5 passwords) |
| `POST` | `/api/v1/account/keys/create` | Paid Session | Create extra labeled sc_live_* integration key (up to 10/account) |
| `POST` | `/api/v1/account/keys/revoke` | Paid Session | Revoke individual integration key immediately (HTTP 401) |
| `POST` | `/api/v1/account/keys/rotate` | Session | Rotate compromised primary API key immediately |
| `POST` | `/api/v1/account/feed-token/rotate` | Paid Session | Rotate private RSS/Atom reader feed token immediately |
| `POST` | `/api/v1/account/alerts` | Session | Save Email, Discord, Slack, and signed HTTPS webhook filter rules |
| `POST` | `/api/v1/account/alerts/test` | Session | Dispatch test alert matching current filter settings |
| `POST` | `/api/v1/account/team/invite` | Paid Session | Invite teammate to Shared Team Workspace (3/5/15/25+ seats) |
| `GET` | `/api/v1/account/team/invite-info` | Public | Inspect workspace invitation token details before sign-in |
| `POST` | `/api/v1/account/team/accept` | Session | Accept single-use workspace invite token while signed in |
| `POST` | `/api/v1/account/team/limits` | Paid Session | Configure per-member RPM, key count, daily quota, or charts access cap |
| `POST` | `/api/v1/account/team/remove` | Paid Session | Remove teammate or cancel pending invitation immediately |
| `POST` | `/api/v1/account/team/leave` | Session | Leave Shared Team Workspace and revert to personal plan |
| `POST` | `/api/v1/account/team/org/claim` | Paid Session | Claim corporate Organization Name and generate DNS/email challenge |
| `POST` | `/api/v1/account/team/org/verify` | Paid Session | Verify domain ownership via @domain 6-digit email code or DNS TXT |
| `POST` | `/api/v1/account/team/org/remove` | Paid Session | Release Organization association with explicit 2-step confirm=true |
| `POST` | `/api/v1/account/2fa/setup` | Session | Generate pending TOTP 2FA secret and QR code SVG |
| `POST` | `/api/v1/account/2fa/enable` | Session | Confirm 6-digit authenticator code and issue 8 XXXX-XXXX recovery codes |
| `POST` | `/api/v1/account/2fa/disable` | Session | Disable TOTP 2FA using password plus active TOTP or recovery code |
| `POST` | `/api/v1/account/custom-plan` | Public / Session | Submit Custom / Enterprise seat & feed inquiry |

## Enterprise Cloud Tenant Cost & Risk Auditor

Enterprise & Custom plans can submit read-only Azure, AWS, GCP, or OCI resource manifests or zero-format CSV/TSV/CLI exports via POST /api/v1/tenant/audit (raw secrets are rejected before parsing with HTTP 400).

```bash
# 1. Submit sanitized read-only JSON inventory (zero secrets; rejects secrets with HTTP 400)
curl -s -X POST -H "Authorization: Bearer sc_live_your_enterprise_key" \
  -H "Content-Type: application/json" \
  -d '{"provider": "azure", "currency": "CAD", "resources": [{"service": "Azure Cobalt 100 ARM64 D4ps v6", "units": 4, "monthly_hours": 720}]}' \
  "https://stackcaliper.ca/api/v1/tenant/audit"

# 2. Or paste zero-format CSV, TSV, pipe table, or CLI output directly via raw_text
curl -s -X POST -H "Authorization: Bearer sc_live_your_enterprise_key" \
  -H "Content-Type: application/json" \
  -d '{"provider": "multi", "currency": "CAD", "raw_text": "provider,sku,monthly_spend_usd,runtime\\nazure,Azure AKS,280,Kubernetes 1.30\\naws,AWS EC2 Graviton4 c8g.2xlarge,340,Amazon Linux 2023"}' \
  "https://stackcaliper.ca/api/v1/tenant/audit"
```

---
[<- Previous: 03. SARIF Code Scanning](03-SARIF-and-GitHub-Code-Scanning)
<div align="right"><a href="05-Filtering-Currencies-and-12-Language-Localization"><strong>Next Page: 05. Filtering, Currencies &amp; i18n -&gt;</strong></a></div>
