# 05. Multi-Field Filtering, 6 Currencies & 12 Languages

Every list endpoint (`/api/v1/catalog`, `/api/v1/diffs`, `/api/v1/advisories`) supports stackable query parameters so CI scripts, dashboards, and AI agents pull only the exact rows they care about.

## Multi-Field Query Parameters

| Parameter | Example | Description |
| :--- | :--- | :--- |
| `q` | `?q=coding tools` | Multi-token search across ALL top-level and nested record/diff attributes |
| `attr.<key>` / `<key>` | `?attr.capabilities=vision` | Match any catalog or nested attribute directly (comma-separated OR list) |
| `min_coding`, `min_writing`, `min_reasoning`, `min_value` | `?min_coding=88` | Minimum AI benchmark thresholds (`0..100`) |
| `min_cvss`, `min_epss` | `?min_cvss=8&min_epss=0.5` | Security exploit severity & EPSS probability floors |
| `min_context`, `max_output_price` | `?min_context=200000&max_output_price=5` | Model context window floor & output token cost ceiling |
| `field` | `?field=primary_price_usd` | Filter `/api/v1/diffs` by changed field name |
| `category` | `?category=security_advisories` | `cloud_ai_pricing`, `security_advisories`, `runtime_deprecations` |
| `provider` | `?provider=Anthropic,OpenAI` | Exact or comma-separated provider filter |
| `severity` | `?severity=critical,high` | `critical`, `high`, `medium`, `low` |
| `change_type` | `?change_type=added` | Diff event filter (`added`, `price_changed`, `eol_shifted`, `advisory`) |
| `task_focus` | `?task_focus=coding` | AI specialization (`coding`, `writing`, `reasoning`, `vision`, `edge`) |
| `only_kev` | `?only_kev=true` | Only records listed in CISA Known Exploited Vulnerabilities |
| `limit` | `?limit=500` | Maximum returned records (up to `2500` authenticated; capped preview otherwise) |

Examples combining universal attribute filters, numeric floors, currency conversion, and language localization:

```bash
curl -s -H "Authorization: Bearer ${STACKCALIPER_API_KEY}"   "https://stackcaliper.ca/api/v1/catalog?q=claude&category=cloud_ai_pricing&currency=CAD&lang=fr"

curl -s -H "Authorization: Bearer ${STACKCALIPER_API_KEY}"   "https://stackcaliper.ca/api/v1/catalog?attr.capabilities=vision&min_coding=70&max_output_price=15&currency=CAD"

curl -s -H "Authorization: Bearer ${STACKCALIPER_API_KEY}"   "https://stackcaliper.ca/api/v1/diffs?field=primary_price_usd&severity=high,critical"
```

## Supported Currencies (Default: `CAD`)

Pass `?currency=` with any of `CAD`, `USD`, `EUR`, `GBP`, `AUD`, or `JPY`. StackCaliper updates live Bank of Canada / European Central Bank FX conversion rates at the edge.

## Supported Languages (12 Languages)

Pass `?lang=` or send an `Accept-Language` header:
`en` (English), `fr` (French), `es` (Spanish), `de` (German), `pt` (Portuguese), `it` (Italian), `nl` (Dutch), `ja` (Japanese), `ko` (Korean), `zh` (Chinese), `hi` (Hindi), `ar` (Arabic with automatic `dir="rtl"` layout).

Unsupported `?currency=` or `?lang=` values strictly return HTTP `400 Bad Request` so bugs in client integrations never fail silently.

---
[<- Previous: 04. Complete REST API Reference](04-REST-API-Complete-Endpoint-Reference)
<div align="right"><a href="06-MCP-Server-Setup-Cursor-Claude-Windsurf-VSCode"><strong>Next Page: 06. MCP Server Setup (Editors) -&gt;</strong></a></div>
