# 12. Troubleshooting, Rate Limits & FAQ

## Frequently Asked Questions

- **Why do API endpoints return `401 api_key_required`, or why are Sandbox `/api/v1/catalog` results capped at 15 rows with `remediation_locked: true`?**  
  All REST data, AI recommender, pricing estimator, Foundry render, and Tenant Audit routes plus MCP `tools/call` invocations require an active `Authorization: Bearer sc_live_...` API key or signed-in browser session (`401 api_key_required` or JSON-RPC `-32001` without credentials; `?api_key=` / `?token=` query credentials return `401 api_key_in_query_forbidden`). Free `sandbox` (`free`) keys receive a fixed stratified 15-row preview without offset pagination (`offset > 0` returns `403`) or vendor fix links. Authenticate with an active paid key (`standard`, `pro`, `enterprise`, or `custom`) via `Authorization: Bearer sc_live_...` or sign in at `https://stackcaliper.ca/account/` to unlock all 2,100+ deduplicated records across 714 feeds, all 1812 interactive charts (SVG + `&format=json`), Shared Team Workspace seats, and official remediation URLs.

- **How can I test my `sc_live_*` key and why might an API key return `401 invalid_or_revoked_api_key`?**  
  Click **Verify Key Live** in `https://stackcaliper.ca/account/` or run `curl -s -H "Authorization: Bearer ${STACKCALIPER_API_KEY}" "https://stackcaliper.ca/api/v1/auth/verify"`. Keys are isolated per environment host (preview/staging vs production `https://stackcaliper.ca`): make sure your key was minted on the same origin you are querying. Also note that `/api/v1/foundry/render` requires an active `Authorization: Bearer sc_live_...` key or browser session (`401 api_key_required` on anonymous requests), and `format=json`, `provider=` filtering, and non-sample presets require Pro, Enterprise, or unlocked Custom plans (`403 pro_tier_required`), while the 8 sample portal SVGs under `/foundry/` remain browsable interactively.

- **Why did my portal session sign out automatically after 1 hour?**  
  For credential hygiene, StackCaliper browser sessions expire automatically after 60 minutes (`3600` seconds), refreshing the page and clearing browser storage with a notification. Re-authenticate on `https://stackcaliper.ca/account/` to start a fresh 1-hour window.

- **How do I check my remaining Requests Per Minute quota?**  
  Inspect the response headers returned on every `/api/v1/*` request:
  `X-RateLimit-Limit`, `X-RateLimit-Remaining`, and `Retry-After` (returned on HTTP `429`).

- **Why did `POST /api/v1/account/alerts` reject my webhook URL with HTTP `400`?**  
  StackCaliper enforces SSRF safeguards on all outbound webhook destinations: only public `https://` URLs without embedded credentials are permitted. `http://`, `localhost`, loopback (`127.0.0.1`), cloud metadata (`169.254.169.254`), and private LAN IPs are blocked.

- **Why did password update return `password_recently_used` (`HTTP 400`)?**  
  To protect account credentials, resetting or rotating your password checks your previous **5 passwords** and rejects reuse. Choose a new 12+ character passphrase with uppercase, lowercase, digit, and symbol characters.

- **How fast does live data refresh?**  
  Upstream pricing, CISA KEV exploits, EPSS scores, OSV advisories, FX rates, and EOL trackers poll conditionally (`ETag` / `Last-Modified` -> `304 Not Modified`) every **15 minutes** at the edge, with full snapshot archival committed every **6 hours**.

- **Need support or want to request a new upstream feed?**  
  Email [`support@stackcaliper.ca`](mailto:support@stackcaliper.ca) or [open an issue on GitHub](https://github.com/slader123456/stackcaliper/issues).

---
[<- Previous: 11. 1812 Technical Vector Plates, JSON & Badges](11-Technical-Vector-Plates-and-Live-Repo-Badges)
<div align="right"><a href="Home"><strong>Next Page: Return to Wiki Home -&gt;</strong></a></div>
