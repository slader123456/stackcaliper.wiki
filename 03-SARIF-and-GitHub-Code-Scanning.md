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
        uses: actions/checkout@main

      - name: Run StackCaliper Guard Action
        id: guard
        uses: slader123456/stackcaliper@latest
        with:
          target-path: "."
          output-format: "sarif"
          sarif-file: "stackcaliper.sarif"
          fail-on-findings: "true"

      - name: Upload SARIF report to GitHub Code Scanning
        if: always() && hashFiles('stackcaliper.sarif') != ''
        uses: github/codeql-action/upload-sarif@v4
        with:
          sarif_file: "stackcaliper.sarif"

      - name: Print Risk Score & SLA
        if: always()
        run: |
          echo "Count: ${{ steps.guard.outputs.findings-count }}"
          echo "Risk Score: ${{ steps.guard.outputs.risk-score }}/100 (${{ steps.guard.outputs.risk-grade }})"
          echo "Remediation SLA: ${{ steps.guard.outputs.remediation-sla }}"
```

GitHub displays SARIF findings inline on the exact diff lines inside Pull Requests and tracks resolution status over time under Security -> Code scanning alerts.

---
[<- Previous: 02. Local CLI & Risk Scores](02-Local-CLI-Installation-and-Risk-Scores)
<div align="right"><a href="04-REST-API-Complete-Endpoint-Reference"><strong>Next Page: 04. REST API &amp; Tenant Audit -&gt;</strong></a></div>
