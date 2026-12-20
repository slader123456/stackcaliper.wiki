# 01. Quickstart: 5-Minute GitHub Action

StackCaliper audits every Pull Request automatically before dangerous runtime EOLs, Node-20 CI sunsetting actions, exploited package pins, retired AI model SKUs, or hardcoded credentials ever reach main.

> **GitHub Marketplace Action: **[StackCaliper PR Cost, CVE & EOL Guard](https://github.com/marketplace/actions/stackcaliper-pr-cost-cve-eol-guard)

## Step 1: Add the Workflow File

Create .github/workflows/stackcaliper-guard.yml in any repository:

```yaml
name: "StackCaliper PR Guard"
on:
  pull_request:
  push:
    branches: ["main"]

permissions:
  contents: read
  security-events: write

jobs:
  guard:
    runs-on: ubuntu-24.04
    steps:
      - name: Fetch current repo code before running the check
        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false

      - name: StackCaliper PR Cost, CVE & EOL Guard
        id: guard
        uses: slader123456/stackcaliper@latest
        with:
          target-path: "."
          output-format: "sarif"
          sarif-file: "stackcaliper.sarif"
          fail-on-findings: "true"

      - name: Upload SARIF report to GitHub Code Scanning
        if: always() && hashFiles('stackcaliper.sarif') != ''
        uses: github/codeql-action/upload-sarif@536ab0cf61cdc964bbc218ac93b5274e7c297b2c # v4
        with:
          sarif_file: "stackcaliper.sarif"
```

## Step 2: Action Inputs & Outputs

| Input | Default | Options | Purpose |
| :--- | :--- | :--- | :--- |
| `target-path` | `.` | Relative path or file | Folder or file to scan |
| `output-format` | `text` | text, json, or sarif | Output format written to stdout |
| `sarif-file` | `""` | Relative .sarif path | Optional SARIF 2.1.0 report file path |
| `fail-on-findings` | `true` | true or false | Exit non-zero when any error or warning exists |

| Output | Example Value | Purpose |
| :--- | :--- | :--- |
| `findings-count` | `3` | Total count of findings detected |
| `risk-score` | `45` | 0-100 risk score across vulnerabilities, sunsets, and spend drift |
| `raw-risk-score` | `45` | Uncapped sum of per-finding risk points before 100 ceiling |
| `risk-grade` | `D` | Risk letter grade (A clean through F critical) |
| `remediation-sla` | `Immediate (24h)` | Recommended remediation SLA window |
| `active-rules-checked` | `866` | Total built-in and live feed-compiled rules evaluated |
| `sarif-file` | `stackcaliper.sarif` | Written SARIF file path when sarif-file input is set |

Use slader123456/stackcaliper@latest, @v1, or @main for automatic rule and scanner updates without editing workflow files, or pin an immutable version tag or full commit SHA.

Every workflow run appends a Category Breakdown and per-finding Points table directly to the GitHub Actions Job Summary tab.

## Step 3: Verify Baseline & Full-Spectrum Action Triggers Locally

```bash
# 1. Verify clean baseline exits 0 (Risk Score 0/100)
bash stackcaliper/examples/action_test_clean_baseline.sh

# 2. Verify full-spectrum CVE, EOL, Docker & AI cost triggers + SARIF 2.1.0
bash stackcaliper/examples/action_test_full_spectrum_triggers.sh

# 3. Optional: copy ready-made CI self-test workflow into any repository
cp stackcaliper/examples/test_stackcaliper_action.yml .github/workflows/test-stackcaliper-action.yml
```

---
[<- Back: Wiki Home](Home)
<div align="right"><a href="02-Local-CLI-Installation-and-Risk-Scores"><strong>Next Page: 02. Local CLI &amp; Risk Scores -&gt;</strong></a></div>
