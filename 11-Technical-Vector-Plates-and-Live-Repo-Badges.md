# 11. 1520 Technical Vector Plates, Workflow JSON API & 14 Live Badges

StackCaliper generates **1520 deterministic A3 landscape technical charts** (`3,040` theme-matched Archival Light & Instrument Dark SVGs with top `15m Auto-Refresh Window` `Updated:` headers + live `&format=json` workflow API endpoints) directly from verified telemetry, plus **14 embeddable badges** for GitHub READMEs.

## Browse, Integrate Into Workflows & Download Online

Sign in once on Pro, Enterprise, or an unlocked Custom plan and open [https://stackcaliper.ca/foundry/](https://stackcaliper.ca/foundry/) to browse 24/48/96 paginated charts across all 4 domains (`380` charts each), click any chart thumbnail to zoom Archival/Instrument previews, click **Use in Stack / CI** to copy ready-made Markdown README links, live `&format=json` curl snippets, GitHub Actions chart-sync YAML, HTML/Grafana/Confluence embeds, or Cursor/Claude MCP JSON, or download Light and Dark SVGs directly:
- **AI Benchmarks (`380` plates):** Coding/Writing/Reasoning Pareto curves, SWE-bench vs Aider vs Elo heatmaps, provider token frontiers, switch savings waterfalls
- **Security & CVEs (`380` plates):** CISA KEV vs EPSS quadrants, CVSS severity distributions, cloud/package advisory backlogs, patch remediation queues
- **Runtime Sunsets (`380` plates):** Python/Node/Go/Rust/Kubernetes/Ubuntu/Database EOL timelines, imminent sunset countdowns, payment rail migration paths
- **Cloud & FinOps (`380` plates):** Multi-currency FX drift, Azure/AWS/GCP/Oracle GPU & compute TCO, storage/egress curves, 273-feed telemetry topologies

Query structured JSON directly in any workflow:
```bash
curl -s -H "Authorization: Bearer ${STACKCALIPER_API_KEY}" \
  "https://stackcaliper.ca/api/v1/foundry/render?preset=ai-coding-pareto-frontier&format=json&provider=Anthropic&currency=CAD"
```

## Embed Any of the 14 Live Badges in Markdown

```markdown
[![Best Coding Model](https://stackcaliper.ca/api/v1/badges/best-coding.svg)](https://stackcaliper.ca/pricing-radar/)
[![Best Reasoning Model](https://stackcaliper.ca/api/v1/badges/best-reasoning.svg)](https://stackcaliper.ca/pricing-radar/)
[![Best Writing Model](https://stackcaliper.ca/api/v1/badges/best-writing.svg)](https://stackcaliper.ca/pricing-radar/)
[![Active CISA KEV](https://stackcaliper.ca/api/v1/badges/kev-watch.svg)](https://stackcaliper.ca/deprecations/)
[![EOL Runtimes](https://stackcaliper.ca/api/v1/badges/eol-alert.svg)](https://stackcaliper.ca/deprecations/)
[![Pareto Leader](https://stackcaliper.ca/api/v1/badges/pareto-leader.svg)](https://stackcaliper.ca/pricing-radar/)
[![Snapshot Freshness](https://stackcaliper.ca/api/v1/badges/snapshot-freshness.svg)](https://stackcaliper.ca/)
[![Guard Protected](https://stackcaliper.ca/api/v1/badges/guard-protected.svg)](https://stackcaliper.ca/docs/)
[![Best Value Model](https://stackcaliper.ca/api/v1/badges/best-value-model.svg)](https://stackcaliper.ca/pricing-radar/)
[![Node 24 CI Ready](https://stackcaliper.ca/api/v1/badges/node24-ci-ready.svg)](https://stackcaliper.ca/docs/)
[![Runtime EOL Shield](https://stackcaliper.ca/api/v1/badges/runtime-eol-shield.svg)](https://stackcaliper.ca/deprecations/)
[![AI Budget Caliper](https://stackcaliper.ca/api/v1/badges/ai-budget-caliper.svg)](https://stackcaliper.ca/pricing-radar/)
[![Dedup Feed Coverage](https://stackcaliper.ca/api/v1/badges/dedup-feed-coverage.svg)](https://stackcaliper.ca/)
[![Stack Risk Card](https://stackcaliper.ca/api/v1/badges/stack-risk-card.svg)](https://stackcaliper.ca/)
```

---
[<- Previous: 10. Filtered Discord, Slack & Email Webhooks](10-Filtered-Discord-Slack-and-Email-Webhooks)
<div align="right"><a href="12-Troubleshooting-Rate-Limits-and-FAQ"><strong>Next Page: 12. Troubleshooting, Rate Limits &amp; FAQ -&gt;</strong></a></div>
