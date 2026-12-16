# 10. Filtered Discord, Slack, Email & Signed Webhooks

Instead of blasting noisy channels with hundreds of unrelated diffs, StackCaliper lets every account subscribe specifically to the vendors, severities, and keywords it cares about.

## Alert Filter Controls (`POST /api/v1/account/alerts`)

| Field | Example | Effect |
| :--- | :--- | :--- |
| `categories` | `["security_advisories", "cloud_ai_pricing"]` | Restrict notifications to matching data categories |
| `min_severity` | `"high"` | Ignore `low`/`medium` noise (`low`, `medium`, `high`, `critical`) |
| `only_kev` | `true` | Only alert when CISA KEV active exploitation is confirmed |
| `keywords` | `["netscaler", "anthropic", "urllib3"]` | Case-insensitive match against summary, title, provider, notes, SKU |

## Channels Supported

1. **Email Digests (`alerts@stackcaliper.ca`):** Rich text + HTML digest with clickable **Official Source** and **Remediation Documentation** links.
2. **Discord Webhooks (`https://discord.com/api/webhooks/...`):** Branded embeds with clickable vendor source & remediation links (`View Official Fix Docs`) and clean word-boundary summaries (no cut-off mid-word lines).
3. **Slack Incoming Webhooks (`https://hooks.slack.com/services/...`):** Clean Block Kit cards with linked titles and remediation links.
4. **Signed Custom HTTPS Webhooks:** Delivers JSON payloads signed with HMAC-SHA256 in the `X-StackCaliper-Signature` header.

All outbound URLs strictly require public `https://` hosts; localhost and private IP ranges (`127.0.0.1`, `169.254.x.x`, `10.x.x.x`, `192.168.x.x`) are blocked (`400`) to prevent SSRF abuse.

---
[<- Previous: 09. Plans, Multi-Key Vault & Security](09-Account-Plans-Multi-Key-Vault-and-Security)
<div align="right"><a href="11-Technical-Vector-Plates-and-Live-Repo-Badges"><strong>Next Page: 11. Technical Vector Plates &amp; Badges -&gt;</strong></a></div>
