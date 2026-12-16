# 03. SARIF 2.1.0 & GitHub Code Scanning

When you run `output-format: "sarif"`, StackCaliper emits a compliant SARIF 2.1.0 document containing exact file paths, start line numbers, rule descriptors, and copy-paste remediations.

## Upload Annotations Directly Into Pull Requests

Add the runnable workflow in [`examples/github_workflow_sarif.yml`](https://github.com/slader123456/stackcaliper/blob/main/examples/github_workflow_sarif.yml):

```yaml
name: StackCaliper SARIF Scan
on:
  pull_request:
  push:
    branches: ["main"]

permissions:
  contents: read
  security-events: write

jobs:
  sarif:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1

      - name: Generate SARIF report
        uses: slader123456/stackcaliper@v1
        id: guard
        with:
          target-path: "."
          output-format: "sarif"
          sarif-file: "stackcaliper.sarif"
          fail-on-findings: "false"

      - name: Enforce Risk Score threshold
        if: steps.guard.outputs.findings-count != '0'
        run: |
          echo "SARIF report saved to: ${{ steps.guard.outputs.sarif-file }}"
          echo "PR Risk Score: ${{ steps.guard.outputs.risk-score }}/100 (${{ steps.guard.outputs.risk-grade }})"
          echo "SLA: ${{ steps.guard.outputs.remediation-sla }}"
```

GitHub displays SARIF findings inline on the exact diff lines inside Pull Requests and tracks resolution status over time in **Security -> Code scanning alerts**.

---
[<- Previous: 02. Local CLI & Risk Scores](02-Local-CLI-Installation-and-Risk-Scores)
<div align="right"><a href="04-REST-API-Complete-Endpoint-Reference"><strong>Next Page: 04. Complete REST API Reference -&gt;</strong></a></div>
