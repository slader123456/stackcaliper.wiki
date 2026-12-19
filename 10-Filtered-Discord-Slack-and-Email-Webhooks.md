# 10. Filtered Discord, Slack, Email & Signed Webhooks

Route high-signal alerts only for matching vendors, categories, severities, and CISA KEV status instead of noisy channel firehoses.

## Alert Filter Controls (POST /api/v1/account/alerts)

| Field | Example | Effect |
| :--- | :--- | :--- |
| `categories` | `["security_advisories", "cloud_ai_pricing"]` | Restrict alerts to selected data verticals |
| `min_severity` | `"high"` | Suppress lower-urgency noise (low, medium, high, critical) |
| `only_kev` | `true` | Deliver security alerts strictly for CISA KEV exploited vulnerabilities |
| `keywords` | `["netscaler", "anthropic", "urllib3"]` | Case-insensitive keyword filter matching summary, title, provider, notes, or SKU |

Supported channels: Email digests (alerts@stackcaliper.ca), Discord embeds, Slack Block Kit cards, and HMAC-SHA256 signed custom HTTPS webhooks (X-StackCaliper-Signature). Outbound targets strictly enforce public HTTPS with loopback and private IP blocking.

---
[<- Previous: 09. Plans, Teams, Org & 2FA](09-Account-Plans-Multi-Key-Vault-and-Security)
<div align="right"><a href="11-Technical-Vector-Plates-and-Live-Repo-Badges"><strong>Next Page: 11. 1812 Charts, JSON &amp; Badges -&gt;</strong></a></div>
