# 02. Local CLI Installation, Rules & Risk Scores

Run stackcaliper-guard locally with zero network calls across 2,000+ built-in and live feed-compiled rules.

## Step 1: Clone, Build & Verify Standalone CLI

Prerequisites: Git and Cargo toolchain installed locally before compiling the standalone binary.

```bash
# Clone and build the standalone local scanner binary (zero source uploads)
git clone https://github.com/slader123456/stackcaliper.git
cargo build --release --manifest-path stackcaliper/rust-guard/Cargo.toml
./stackcaliper/rust-guard/target/release/stackcaliper-guard --version
./stackcaliper/rust-guard/target/release/stackcaliper-guard ./your-repo --format text --strict
./stackcaliper/rust-guard/target/release/stackcaliper-guard ./your-repo --format json --summary-markdown report.md
./stackcaliper/rust-guard/target/release/stackcaliper-guard ./your-repo --format sarif > stackcaliper.sarif
```

Supported flags: --format text, --format json, --format sarif, --summary-markdown report.md, --strict, --version, --help.

## Built-In & Feed-Compiled Rule Families (2067 Active Rules)

Each feed sync automatically compiles fresh ecosystem-scoped rules alongside core checks so Pull Request reviews keep pace with newly disclosed CVEs, package deprecations, secret prefixes, and cloud configuration traps.

| Rule / Family | Category | Severity | What It Catches |
| :--- | :--- | :--- | :--- |
| `SC-SEC-001 / SC-CRED-*` | `secrets_credentials` | `error` | Committed API keys, tokens, webhook URLs, and private keys (+25 pts) |
| `SC-CVE-001 / SC-ADV-*` | `advisories` | `error / warning` | Exploited package and container pins across PyPI, npm, Go, Rust, Maven, Kubernetes, Docker |
| `SC-PAY-001 / SC-EOL-*` | `eol_sunsets` | `error / warning` | Sunsetting payment rails, EOL Python/Node/OS/database containers, and framework tags |
| `SC-AI-001 / SC-MODEL-*` | `ai_cost_drift` | `error / warning` | Retired and high-spend hardcoded LLM identifiers (gpt-3.5-turbo, claude-2.0, text-davinci-003) |
| `SC-CI-* / SC-IAC-* / SC-CWE-*` | `iac_ci_security` | `error / warning` | Multi-language CWE Top 25 & OWASP code/markup sinks, untrusted CI expressions, malformed edge configs, and IaC privilege flags |

## Risk Score & SLA Calculation

- **Formula: **min(100, errors * 25 + warnings * 10 + info * 3) (both capped risk_score and uncapped raw_score emitted).
- **Category Breakdown: **JSON and Markdown outputs report rules_checked, findings, and points per category.
- **Grades: **0 = A, 1-19 = B, 20-44 = C, 45-69 = D, 70-100 = F.
- **SLA Windows: **Credential and critical advisory findings trigger Immediate (24h); other errors trigger Urgent (7d); warnings trigger Planned (30d).

---
[<- Previous: 01. 5-Minute GitHub Action](01-Quickstart-5-Minute-GitHub-Action)
<div align="right"><a href="03-SARIF-and-GitHub-Code-Scanning"><strong>Next Page: 03. SARIF Code Scanning -&gt;</strong></a></div>
