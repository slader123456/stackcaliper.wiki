# 02. Local CLI Installation, Rules & Risk Scores

Developers can run `stackcaliper-guard` locally in under 20 milliseconds with zero network calls and zero third-party crate dependencies.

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

# Emit machine-readable JSON with Risk Score, Grade & SLA
./rust-guard/target/release/stackcaliper-guard /path/to/your-project --format json

# Also emit a Markdown table for PR comments
./rust-guard/target/release/stackcaliper-guard /path/to/your-project --format text --summary-markdown report.md
```

## All 10 Built-In Rules

| Rule ID | Severity | What It Catches |
| :--- | :--- | :--- |
| `SC-SEC-001` | `error` | Embedded API keys (`AKIA...`, `ghp_...`, `sk-proj-...`, RSA headers) |
| `SC-CVE-001` | `error` | Exploited dependency pins (`urllib3`, `aiohttp`, `cryptography`, `next`, `react-server-dom-webpack`, `langchain`) |
| `SC-PAY-001` | `error` | Sunsetting payment dependencies retiring in 2027 |
| `SC-AI-001` | `error` | Retired high-cost AI model identifiers (`gpt-3.5-turbo`, `claude-2.0`, `text-davinci-003`) |
| `SC-CF-002` | `error`/`warning` | Malformed `wrangler.jsonc` or missing observability traces / `limits.cpu_ms` caps |
| `SC-CF-001` | `warning` | Legacy `wrangler.toml` edge configs |
| `SC-CI-001` | `error`/`warning` | Retired runner images (`ubuntu-20.04`) and legacy Node-12/16 actions |
| `SC-CI-002` | `warning` | Deprecated Node-20 workflow action tags (`@v3`, `@v4`, `setup-python@v5`) |
| `SC-PY-001` | `warning` | End-of-Life Python `<3.10` floors in workflows and manifests |
| `SC-NODE-001` | `warning` | End-of-Life Node.js (`14`, `16`, `18`, `21`) targets |

## Risk Score & SLA Calculation

- Each `error` adds `+25` points; each `warning` adds `+10` points (capped at `100`).
- **Grades:** `0` = `A`, `1-19` = `B`, `20-44` = `C`, `45-69` = `D`, `70-100` = `F`.
- **SLA:** `SC-SEC-001` or `SC-CVE-001` -> `Immediate (24h)`; any other error -> `Urgent (7d)`; warnings only -> `Planned (30d)`.

---
[<- Previous: 01. 5-Minute GitHub Action](01-Quickstart-5-Minute-GitHub-Action)
<div align="right"><a href="03-SARIF-and-GitHub-Code-Scanning"><strong>Next Page: 03. SARIF &amp; GitHub Code Scanning -&gt;</strong></a></div>
