# 06. MCP Server Setup (Cursor, Claude Desktop, Windsurf & VS Code)

StackCaliper hosts a public Streamable HTTP Model Context Protocol endpoint speaking JSON-RPC 2.0 at https://stackcaliper.ca/mcp. An active Authorization: Bearer sc_live_... header is required on every tools/call request (anonymous calls return JSON-RPC -32001).

## Cursor (.cursor/mcp.json)

```json
{
  "mcpServers": {
    "stackcaliper": {
      "url": "https://stackcaliper.ca/mcp",
      "headers": {
        "Authorization": "Bearer sc_live_your_key_here"
      }
    }
  }
}
```

## VS Code Copilot (.vscode/mcp.json)

```json
{
  "servers": {
    "stackcaliper": {
      "type": "http",
      "url": "https://stackcaliper.ca/mcp",
      "headers": {
        "Authorization": "Bearer sc_live_your_key_here"
      }
    }
  }
}
```

## Windsurf (~/.codeium/windsurf/mcp_config.json) & Claude Desktop

```json
{
  "mcpServers": {
    "stackcaliper": {
      "serverUrl": "https://stackcaliper.ca/mcp",
      "headers": {
        "Authorization": "Bearer sc_live_your_key_here"
      }
    }
  }
}
```

## All 16 Available MCP Tools (Matched to tools/list Schema)

| Tool | Accepted Parameters | Purpose |
| :--- | :--- | :--- |
| `query_sku_diffs` | `vertical, category, provider, severity, field, min_cvss, min_epss, q, only_kev, lang` | Filter live pricing changes, sunsets, and exploited CVEs |
| `estimate_workload_cost` | `input_millions (req), output_millions (req), currency, lang` | Estimate monthly model spend in CAD or any supported currency |
| `recommend_model_for_task` | `task (coding\|writing\|reasoning\|value\|cheap), input_millions, output_millions, monthly_budget_usd, current_sku, currency, lang` | Rank top models by Pareto Value Score with baseline savings delta |
| `audit_cve_and_eol` | `ecosystem, severity, min_cvss, min_epss, q, query, only_kev, lang` | Inspect exploited KEVs, package advisories, and runtime sunsets |
| `render_architecture_blueprint` | `preset, theme (archival\|instrument), format (svg\|json), provider, currency, lang` | Render any of 1812 charts (8 samples on Sandbox; full Pro+ unlock) |
| `search_catalog_records` | `q, vertical, category, provider, severity, status, unit, ecosystem, only_kev, sort, order, limit, offset, currency, lang` | Search and filter all catalog verticals across AI models, cloud SKUs, CVEs, and EOLs |
| `get_record_detail` | `record_id, query, currency, lang` | Inspect full multi-currency pricing, benchmarks, diffs, and links for one record |
| `plan_runtime_eol_migrations` | `q, provider, category, within_days, include_expired, limit, currency, lang` | Generate countdown-sorted runtime EOL upgrade windows and targets |
| `compare_cloud_infrastructure_tco` | `resource_category, provider, q, instances, monthly_hours, storage_tb, egress_tb, limit, currency, lang` | Compare normalized monthly GPU, VM, DB, and storage+egress TCO |
| `compare_ai_models_head_to_head` | `models (req, 2-6), input_millions, output_millions, task, currency, lang` | Compare 2 to 6 AI models side-by-side on spend, scores, and baseline delta |
| `scan_dependency_manifest` | `filename (req), content (req), currency, lang` | In-memory PR Guard scan returning Risk Score, grade, SLA, and findings (Secret Guard protected) |
| `list_pr_guard_rules` | `category, scope, level, q, limit, offset` | Browse and filter active built-in and feed-compiled PR Guard checks |
| `list_chart_presets` | `group, q, provider, only_free_samples, limit, offset` | Discover all 1812 A3 chart presets and the 8 free sample slugs |
| `get_live_badge_and_feed_links` | `badge_id, include_svg, include_feed_preview, currency, lang` | Fetch localized Markdown/HTML snippets, SVGs, and Atom feed URLs for all 14 badges |
| `inspect_account_entitlements` | `currency, lang` | Inspect caller tier, RPM/daily quota, unlocked modules, and live poll stamp |
| `audit_cloud_tenant_manifest` | `provider, environment, resources, raw_text, currency` | Enterprise/Custom Cloud Tenant Cost & Risk Auditor across Azure, AWS, GCP, and OCI |

## MCP Resources (8 Static + 2 Templates) & Guided Prompts (6)

Protocol discovery is served dynamically at https://stackcaliper.ca/.well-known/mcp.json. Static resources include 6 public endpoints (meta/overview, meta/currencies, meta/languages, meta/openapi-summary, foundry/free-samples, feeds/public-preview) plus 2 Bearer-protected endpoints (intel/kev-active, guard/rule-categories), 2 SVG URI templates (badges/{badge_id}, foundry/samples/{preset}), and 6 workflow prompts (audit-repo-dependencies, optimize-llm-spend, plan-eol-migrations, triage-cisa-kev, compare-cloud-tco, audit-cloud-tenant). Also supports ping and notifications/cancelled.

---
[<- Previous: 05. Filtering, Currencies & i18n](05-Filtering-Currencies-and-12-Language-Localization)
<div align="right"><a href="07-AI-Model-Cost-vs-Benchmark-Methodology"><strong>Next Page: 07. AI Benchmark Methodology -&gt;</strong></a></div>
