# 12. Troubleshooting, Rate Limits & FAQ

## Frequently Asked Questions

| Question / Error | Resolution |
| :--- | :--- |
| `401 api_key_required / -32001` | Send Authorization: Bearer sc_live_... across all REST data/Foundry/Tenant routes and MCP tools/call requests (query parameters like ?api_key= return 401 api_key_in_query_forbidden). Free sandbox keys show 15 sample rows without offset pagination. |
| `401 invalid_or_revoked_api_key / 403 pro_tier_required` | Verify key health via GET /api/v1/auth/verify or My Account -> Verify Key Live. Ensure the key was issued for the active host; non-sample presets, &format=json, and &provider= require Pro, Enterprise, or Custom. |
| Why did my portal session sign out after 1 hour? | Browser sessions expire automatically every 60 minutes (3600s) for credential hygiene, refreshing the page and clearing stored session state with a notification. |
| How do I check remaining rate limits? | Inspect HTTP response headers X-RateLimit-Limit, X-RateLimit-Remaining, and Retry-After (sent on HTTP 429). |
| `400 raw_credentials_rejected / webhook SSRF` | Tenant Auditor rejects raw secret keys/passwords before parsing; outbound alert webhooks require public https:// hosts (loopback and private IPs return HTTP 400). |
| `400 password_recently_used` | Choose a 12+ character passphrase with mixed case, digit, and symbol not matching any of your last 5 passwords. |
| How fast does live intelligence refresh? | Upstream AI pricing, CISA KEV, EPSS, OSV, NVD, FX rates, and EOL schedules poll conditionally every 15 minutes at the edge with snapshot archival. |
| Need support or want to request a new upstream feed? | Email support@stackcaliper.ca or open an issue at https://github.com/slader123456/stackcaliper/issues. |

---
[<- Previous: 11. 1812 Charts, JSON & Badges](11-Technical-Vector-Plates-and-Live-Repo-Badges)
<div align="right"><a href="Home"><strong>Next Page: Return to Wiki Home -&gt;</strong></a></div>
