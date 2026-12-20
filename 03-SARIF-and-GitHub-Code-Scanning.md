# 03. SARIF 2.1.0 & GitHub Code Scanning

Running sarif output emits a compliant SARIF 2.1.0 report with file paths, start line numbers, rule descriptors, and remediation guidance.

## Upload Annotations Directly Into Pull Requests

Example workflow link: [examples/github_workflow_sarif.yml](https://github.com/slader123456/stackcaliper/blob/main/examples/github_workflow_sarif.yml)

```yaml
name: "StackCaliper PR Security & Cost Gate"

on:
  pull_request:
  push:
    branches: ["main"]

permissions:
  contents: read
  security-events: write

jobs:
  stackcaliper-guard:
    runs-on: ubuntu-24.04
    steps:
      - name: Check out repository
        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false

      - name: Run StackCaliper Guard Action
        id: guard
        uses: slader123456/stackcaliper@8d0a2486ab8325b63137d28ddd73e126a5ac3efe # v1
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

      - name: Print Risk Score & SLA
        if: always()
        env:
          FINDINGS_COUNT: ${{ steps.guard.outputs.findings-count }}
          RISK_SCORE: ${{ steps.guard.outputs.risk-score }}
          RISK_GRADE: ${{ steps.guard.outputs.risk-grade }}
          REMEDIATION_SLA: ${{ steps.guard.outputs.remediation-sla }}
        run: |
          echo "Count: ${FINDINGS_COUNT}"
          echo "Risk Score: ${RISK_SCORE}/100 (${RISK_GRADE})"
          echo "Remediation SLA: ${REMEDIATION_SLA}"
```

GitHub displays SARIF findings inline on the exact diff lines inside Pull Requests and tracks resolution status over time under Security -> Code scanning alerts.

---
[<- Previous: 02. Local CLI & Risk Scores](02-Local-CLI-Installation-and-Risk-Scores)
<div align="right"><a href="04-REST-API-Complete-Endpoint-Reference"><strong>Next Page: 04. REST API &amp; Tenant Audit -&gt;</strong></a></div>
