# 09. Account Plans, Team Workspaces, Verified Orgs, Multi-Key Vault & 2FA

Each paid plan cumulatively includes all capabilities from the tiers below it. Compare interactive bundles on the Plans page or manage keys, workspaces, Verified Organization domain claims, alerts, and 2FA inside My Account.

## Cumulative Plan Tiers (Default Display Currency: CAD)

| Plan | Monthly (USD / approx CAD) | Rate Limit | Team Seats | Keys | Cumulative Capabilities |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `sandbox` | $0 / CA$0 | 30 RPM | 1 seat | 1 key | 15-row sample preview, calculator, 8 sample charts, PR Guard CLI & Action |
| `standard` | $19 / ~CA$27/mo | 300 RPM | 3 seats | 3 keys | Everything in Sandbox + 100% AI pricing, benchmarks & cloud CSV/JSON + Email digests |
| `pro` | $39 / ~CA$55/mo | 600 RPM | 5 seats | 5 keys | Everything in Standard + all 1812 A3 Charts (3,624 SVGs + JSON API), Remote MCP & Slack/Discord |
| `enterprise` | $99 / ~CA$140/mo | 1,800 RPM | 15 seats | 10 keys | Everything in Pro + full CISA KEV fix URLs, Org domain verification & Tenant Cost/Risk Auditor |
| `custom` | Tailored Quote | 5,000+ RPM | 25+ seats | Configurable | Everything in Enterprise + bespoke custom seat/RPM overrides, custom feeds & CAD invoicing |

## Shared Team Workspaces, Verified Organizations & Per-Member Limits

- **Team Invites: **Create 7-day single-use workspace links or emails via POST /api/v1/account/team/invite and assign granular per-member RPM, key, daily request, and chart limits via /api/v1/account/team/limits.
- **Verified Organization Domain Ownership: **Claim your company domain via /api/v1/account/team/org/claim and verify via a 6-digit @yourdomain email code or _stackcaliper-verify DNS TXT record so team seats inherit the Verified Org badge.
- **Multi-Key Vault & Security: **Issue up to 10 labeled integration keys (/keys/create), revoke keys individually (/keys/revoke), enforce 1-hour browser sessions and last-5 password history, and enable QR TOTP 2FA with 8 backup recovery codes.

---
[<- Previous: 08. CVE, KEV & EOL Tracking](08-CVE-CISA-KEV-and-Runtime-Sunset-Tracking)
<div align="right"><a href="10-Filtered-Discord-Slack-and-Email-Webhooks"><strong>Next Page: 10. Filtered Webhook Alerts -&gt;</strong></a></div>
