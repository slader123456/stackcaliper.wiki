# 06. MCP Server Setup (Cursor, Claude Desktop, Windsurf & VS Code)

StackCaliper hosts a public Streamable HTTP **Model Context Protocol (MCP)** endpoint at:

```text
https://stackcaliper.ca/mcp
```

It speaks standard JSON-RPC 2.0 (`initialize`, `tools/list`, `tools/call`) with zero local daemon required. Passing an active `Authorization: Bearer sc_live_...` header is required on every `tools/call` invocation (unauthenticated `tools/call` requests return JSON-RPC `-32001`), and upgrading unlocks all 2,100+ records, 600+ Requests Per Minute, and official vendor remediation links inside agent replies.

## Cursor (`.cursor/mcp.json`)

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

## VS Code Copilot (`.vscode/mcp.json`)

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

## Windsurf (`~/.codeium/windsurf/mcp_config.json`) & Claude Desktop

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

## All 5 Available MCP Tools

1. `query_sku_diffs`: Filter price changes, sunsets, and exploited CVEs by `q`, `category`, `provider`, `severity`, `task_focus`, `only_kev`, `currency`, `lang`, `limit`.
2. `estimate_workload_cost`: Compute exact monthly token cost across providers in `CAD`, `USD`, `EUR`, `GBP`, `AUD`, or `JPY` (`input_millions`, `output_millions`, `sku`).
3. `recommend_model_for_task`: Rank frontier LLMs for `coding`, `writing`, or `reasoning` by Pareto Value Score and compute savings vs. a `current_sku` (e.g., `gpt-4o` or `claude-opus-4-6`).
4. `audit_cve_and_eol`: Query actively exploited CVEs (`only_kev=true`, `q="netscaler"`, `severity="critical"`) and upcoming runtime sunsets with official remediation URLs.
5. `render_architecture_blueprint`: Fetch any of the 1812 A3 technical charts (`3,624` light & dark SVGs; Pro+ unlocks non-sample charts, `&format=json` workflow series, and `&provider=` filtering) (`preset`, `theme=archival|instrument`, `format=svg|json`, `provider`, `currency`, `lang`).

Verify via curl or Node anytime: see [`examples/node_mcp_and_rest.mjs`](https://github.com/slader123456/stackcaliper/blob/main/examples/node_mcp_and_rest.mjs).

---
[<- Previous: 05. Filtering, Currencies & 12 Languages](05-Filtering-Currencies-and-12-Language-Localization)
<div align="right"><a href="07-AI-Model-Cost-vs-Benchmark-Methodology"><strong>Next Page: 07. AI Model Cost vs. Benchmark Methodology -&gt;</strong></a></div>
