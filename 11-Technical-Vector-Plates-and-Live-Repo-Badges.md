# 11. 1812 Technical Vector Charts, JSON Workflow API & 14 Live Badges

StackCaliper generates 1812 deterministic A3 landscape technical charts (3,624 Archival Light & Instrument Dark SVGs + &format=json workflow endpoints) grouped evenly across 4 engineering domains (453 charts each), plus 14 live README badges.

## 4 Chart Domains & Live JSON Workflow Query

- **AI Benchmarks (453 charts): **Pareto coding/writing/reasoning frontiers, SWE-bench/Aider/Elo heatmaps, switch savings waterfalls.
- **Security & CVEs (453 charts): **CISA KEV vs EPSS matrices, CVSS distributions, supply-chain and edge patch backlogs.
- **Runtime Sunsets (453 charts): **Python, Node, Go, Rust, Kubernetes, container OS, and database EOL timelines.
- **Cloud & FinOps (453 charts): **Multi-currency FX drift, regional GPU & storage/egress TCO, and 714-feed telemetry topologies.

```bash
# Fetch structured chart JSON for CI or dashboards (Pro, Enterprise, or Custom)
curl -s -H "Authorization: Bearer sc_live_your_key_here" \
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
[<- Previous: 10. Filtered Webhook Alerts](10-Filtered-Discord-Slack-and-Email-Webhooks)
<div align="right"><a href="12-Troubleshooting-Rate-Limits-and-FAQ"><strong>Next Page: 12. Troubleshooting &amp; FAQ -&gt;</strong></a></div>
