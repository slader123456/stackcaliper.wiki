# 05. Multi-Field Filtering, 6 Currencies & 12 Languages

Every list endpoint supports stackable query parameters across nested attributes, numeric floors, sorting, currency conversion, and 12-language localization.

## Multi-Field Query Parameters

| Parameter | Example | Description |
| :--- | :--- | :--- |
| `q` | `?q=coding tools` | Multi-token search across top-level and nested record/diff attributes |
| `attr.<key> / <key>` | `?attr.capabilities=vision` | Match any nested attribute directly (comma-separated OR list) |
| `min_coding / min_writing / min_reasoning / min_value` | `?min_coding=70` | Minimum AI capability benchmark score (0..100) |
| `min_cvss / min_epss` | `?min_cvss=8&min_epss=0.5` | Minimum CVSS severity and FIRST EPSS probability thresholds |
| `min_context / max_price / max_output_price` | `?min_context=200000&max_output_price=15` | Context length floor and output token price ceiling |
| `field` | `?field=primary_price_usd` | Filter /api/v1/diffs by changed attribute or field name |
| `vertical / category` | `?vertical=cloud_ai_pricing` | Filter by cloud_ai_pricing, runtime_deprecations, or security_advisories |
| `provider` | `?provider=Anthropic,OpenAI` | Exact or comma-separated vendor/provider match |
| `severity / status` | `?severity=critical,high` | Filter by critical, high, medium, low, info or active/deprecated/retired |
| `ecosystem` | `?ecosystem=pypi` | Filter vulnerability advisories by package ecosystem (pypi, npm, cargo, go, container) |
| `change_type` | `?change_type=modified` | Diff event filter: added, modified, deprecated, removed |
| `only_kev` | `?only_kev=true` | Restrict advisories strictly to CISA Known Exploited Vulnerabilities |
| `sort / order / limit / offset` | `?sort=cvss_score&order=desc&limit=100` | Custom sort key, order (asc/desc), and pagination window (Paid plans allow offset > 0) |
| `currency` | `?currency=CAD` | Live FX conversion across CAD (default), USD, EUR, GBP, AUD, JPY |
| `lang` | `?lang=fr` | Localized field labels, summaries, and Content-Language across 12 locales |

## Authenticated REST & JavaScript Query Examples

```bash
# 1. Benchmark lookup converted to CAD in your chosen language (Bearer key required)
curl -s -H "Authorization: Bearer sc_live_your_key_here" \
  "https://stackcaliper.ca/api/v1/benchmarks/recommend?task=coding&input_millions=25&output_millions=5&currency=CAD&lang=en&current_sku=claude-sonnet-4-6"

# 2. Paid key query filtering models by vision support and cost ceiling
curl -s -H "Authorization: Bearer sc_live_your_key_here" \
  "https://stackcaliper.ca/api/v1/catalog?attr.capabilities=vision&min_coding=70&max_output_price=15&currency=CAD"

# 3. Paid security query filtering actively exploited KEV items only
curl -s -H "Authorization: Bearer sc_live_your_key_here" \
  "https://stackcaliper.ca/api/v1/advisories?q=netscaler&min_epss=0.5&only_kev=true&currency=CAD"
```

```javascript
// Fetch filtered AI pricing rows using an authenticated bearer key
const res = await fetch("https://stackcaliper.ca/api/v1/catalog?vertical=cloud_ai_pricing&provider=Anthropic&currency=CAD&lang=fr", {
  headers: { Authorization: "Bearer sc_live_your_key_here" }
});
const data = await res.json();
console.log(data.records);
```

## Supported Currencies (CAD Default) & 12 Display Languages

Currencies supported: CAD (default), USD, EUR, GBP, AUD, and JPY. Languages supported: en, fr, es, de, pt, it, nl, ja, ko, zh, hi, ar (Arabic enables automatic RTL layout). Invalid codes strictly return HTTP 400.

---
[<- Previous: 04. REST API & Tenant Audit](04-REST-API-Complete-Endpoint-Reference)
<div align="right"><a href="06-MCP-Server-Setup-Cursor-Claude-Windsurf-VSCode"><strong>Next Page: 06. MCP Setup (Editors) -&gt;</strong></a></div>
