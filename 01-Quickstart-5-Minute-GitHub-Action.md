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

jobs:
  guard:
    permissions:
      contents: read
      security-events: write
    runs-on: ubuntu-24.04
    timeout-minutes: 60
    steps:
      - name: Fetch current repo code before running the check
        uses: actions/checkout@main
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
        uses: github/codeql-action/upload-sarif@main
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
| `live-sync` | `true` | true or false | Pull verified 15m live delta rules (zero repo upload) |
| `require-live-sync` | `false` | true or false | Fail closed if live rules endpoint is unreachable |

| Output | Example Value | Purpose |
| :--- | :--- | :--- |
| `findings-count` | `3` | Total count of findings detected |
| `risk-score` | `45` | 0-100 risk score across vulnerabilities, sunsets, and spend drift |
| `raw-risk-score` | `45` | Uncapped sum of per-finding risk points before 100 ceiling |
| `risk-grade` | `D` | Risk letter grade (A clean through F critical) |
| `remediation-sla` | `Immediate (24h)` | Recommended remediation SLA window |
| `active-rules-checked` | `2067` | Total built-in and live feed-compiled rules evaluated |
| `sarif-file` | `stackcaliper.sarif` | Written SARIF file path when sarif-file input is set |
| `live-sync-status` | `verified_ml_dsa_87` | Status of 15m live rule sync or graceful fallback |
| `live-rules-loaded` | `0` | Verified live delta rules merged during this scan |

Use slader123456/stackcaliper@latest, @v1, or @main for automatic rule and scanner updates without editing workflow files, or pin an immutable version tag or full commit SHA.

Every workflow run appends a Category Breakdown and per-finding Points table directly to the GitHub Actions Job Summary tab.

When live-sync is enabled, PR Guard pulls signed 15-minute additive delta rules from GET /api/v1/guard/live-rules with zero repository code uploaded, validates SHA-256 integrity and FIPS 204 ML-DSA-87 signatures locally, and falls back cleanly on HTTP 404 or network timeouts unless require-live-sync is true. The website scanner (POST /api/v1/guard/scan) and MCP scan_dependency_manifest share the exact same 5-category rule catalog.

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
