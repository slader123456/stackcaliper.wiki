# 02. Local CLI Installation, Rules & Risk Scores

Run `stackcaliper-guard` locally with zero network calls and zero third-party crate dependencies across 800+ built-in and live feed-compiled rules.

## Step 1: Clone & Compile from Source

Ensure Git and Cargo are installed (`curl https://sh.rustup.rs -sSf | sh` if Cargo is not yet present), then clone and build:

```bash
git clone https://github.com/slader123456/stackcaliper.git
cd stackcaliper
cargo build --release --manifest-path rust-guard/Cargo.toml
```

Check version and help:

```bash
./rust-guard/target/release/stackcaliper-guard --version
./rust-guard/target/release/stackcaliper-guard --help
```

## Step 2: Run Against Any Project Directory or File

```bash
# Scan another local repository and exit 1 on findings
./rust-guard/target/release/stackcaliper-guard /path/to/your-project --strict

# Emit machine-readable JSON with Risk Score, Raw Points, Category Breakdown & SLA
./rust-guard/target/release/stackcaliper-guard /path/to/your-project --format json

# Also emit a detailed Markdown report with per-finding Points for PR comments
./rust-guard/target/release/stackcaliper-guard /path/to/your-project --format text --summary-markdown report.md
```

## Built-In & Feed-Compiled Rule Families (800+ Active Rules)

Each feed sync automatically compiles fresh ecosystem-scoped rules (`SC-ADV-*`, `SC-EOL-*`, `SC-MODEL-*`, `SC-CRED-*`, `SC-IAC-*`) alongside core checks so PR reviews keep pace with new CVEs, package deprecations, secret prefixes, and cloud misconfigurations without manual edits.

| Rule / Family | Category | Severity | What It Catches |
| :--- | :--- | :--- | :--- |
| `SC-SEC-001` / `SC-CRED-*` | `secrets_credentials` | `error` | Committed API keys, tokens, webhook URLs, and private keys (`+25` pts) |
| `SC-CVE-001` / `SC-ADV-*` | `advisories` | `error`/`warning` | Exploited package/image pins across PyPI, npm, Go, Rust, Maven, K8s, Docker |
| `SC-PAY-001` / `SC-PY-001` / `SC-NODE-001` / `SC-EOL-*` | `eol_sunsets` | `error`/`warning` | Sunsetting payment rails, EOL Python/Node/OS/DB containers, and framework tags |
| `SC-AI-001` / `SC-MODEL-*` | `ai_cost_drift` | `error`/`warning` | Retired and high-spend hardcoded LLM identifiers (`gpt-3.5-turbo`, `claude-2.0`, `text-davinci-003`) |
| `SC-CF-001` / `SC-CF-002` / `SC-CI-001` / `SC-CI-002` / `SC-IAC-*` | `iac_ci_security` | `error`/`warning` | Malformed edge configs, privileged K8s/Terraform/Docker settings, and deprecated CI actions |

## Risk Score & SLA Calculation

- **Formula:** `min(100, errors * 25 + warnings * 10 + info * 3)`. Both `risk_score` (bounded `0..100`) and `raw_score` (uncapped sum) are emitted cleanly.
- **Category Breakdown:** JSON and Markdown outputs list `rules_checked`, `findings`, and `points` per category (`advisories`, `ai_cost_drift`, `eol_sunsets`, `iac_ci_security`, `secrets_credentials`).
- **Grades:** `0` = `A`, `1-19` = `B`, `20-44` = `C`, `45-69` = `D`, `70-100` = `F`.
- **SLA:** Any `SC-SEC-*`, `SC-CRED-*`, `SC-CVE-*`, or error-level `SC-ADV-*` finding triggers `Immediate (24h)`; other errors trigger `Urgent (7d)`; warnings trigger `Planned (30d)`.

---
[<- Previous: 01. 5-Minute GitHub Action](01-Quickstart-5-Minute-GitHub-Action)
<div align="right"><a href="03-SARIF-and-GitHub-Code-Scanning"><strong>Next Page: 03. SARIF &amp; GitHub Code Scanning -&gt;</strong></a></div>
