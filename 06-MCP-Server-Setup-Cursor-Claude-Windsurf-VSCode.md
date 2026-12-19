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

## All 5 Available MCP Tools (Matched to tools/list Schema)

| Tool | Accepted Parameters | Purpose |
| :--- | :--- | :--- |
| `query_sku_diffs` | `vertical, category, provider, severity, field, min_cvss, min_epss, q, only_kev, lang` | Filter live pricing changes, sunsets, and exploited CVEs |
| `estimate_workload_cost` | `input_millions (req), output_millions (req), currency, lang` | Estimate monthly model spend in CAD or any supported currency |
| `recommend_model_for_task` | `task (coding\|writing\|reasoning\|value\|cheap), input_millions, output_millions, monthly_budget_usd, current_sku, currency, lang` | Rank top models by Pareto Value Score with baseline savings delta |
| `audit_cve_and_eol` | `ecosystem, severity, min_cvss, min_epss, q, query, only_kev, lang` | Inspect exploited KEVs, package advisories, and runtime sunsets |
| `render_architecture_blueprint` | `preset, theme (archival\|instrument), format (svg\|json), provider, currency, lang` | Render any of 1812 charts (8 samples on Sandbox; full Pro+ unlock) |

---
[<- Previous: 05. Filtering, Currencies & i18n](05-Filtering-Currencies-and-12-Language-Localization)
<div align="right"><a href="07-AI-Model-Cost-vs-Benchmark-Methodology"><strong>Next Page: 07. AI Benchmark Methodology -&gt;</strong></a></div>
