# 01. Quickstart: 5-Minute GitHub Action

StackCaliper audits every Pull Request automatically before dangerous runtime EOLs, Node-20 CI sunsetting actions, exploited package pins, retired AI model SKUs, or hardcoded credentials ever reach `main`.

## Step 1: Add the Workflow File

Create `.github/workflows/stackcaliper.yml` in your repository:

```yaml
name: StackCaliper PR Guard
on:
  pull_request:
  push:
    branches: ["main"]

permissions:
  contents: read

jobs:
  stackcaliper:
    runs-on: ubuntu-24.04
    steps:
      - name: Check out repository
        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1

      - name: Run StackCaliper Guard
        id: guard
        uses: slader123456/stackcaliper@v1
        with:
          target-path: "."
          output-format: "text"
          fail-on-findings: "true"

      - name: Show Risk Outputs
        if: always()
        run: |
          echo "Findings: ${{ steps.guard.outputs.findings-count }}"
          echo "Score: ${{ steps.guard.outputs.risk-score }}/100 (${{ steps.guard.outputs.risk-grade }})"
          echo "SLA: ${{ steps.guard.outputs.remediation-sla }}"
```

## Step 2: Action Inputs & Outputs

| Input | Default | Options | Purpose |
| :--- | :--- | :--- | :--- |
| `target-path` | `.` | Relative path or file | Folder or file to scan |
| `output-format` | `text` | `text`, `json`, `sarif` | Output format written to stdout |
| `fail-on-findings` | `true` | `true`, `false` | Exit 1 when any finding exists |

| Output | Example Value | Purpose |
| :--- | :--- | :--- |
| `findings-count` | `3` | Total findings detected |
| `risk-score` | `45` | Bounded `0..100` PR risk score |
| `raw-risk-score` | `45` | Uncapped sum of per-finding risk points |
| `risk-grade` | `D` | Letter grade `A` (clean) to `F` (critical) |
| `remediation-sla` | `Immediate (24h)` | Recommended fix window |
| `active-rules-checked` | `824` | Total built-in and feed-compiled rules evaluated |

Use `slader123456/stackcaliper@v1` or `slader123456/stackcaliper@latest` for automatic release updates without changing workflows, or `@main` for active development.

Every workflow run also appends a Category Breakdown and per-finding Points table directly to the GitHub Actions Job Summary tab.

---
[<- Back: Wiki Home](Home)
<div align="right"><a href="02-Local-CLI-Installation-and-Risk-Scores"><strong>Next Page: 02. Local CLI Installation &amp; Risk Scores -&gt;</strong></a></div>
