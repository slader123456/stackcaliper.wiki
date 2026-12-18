# 09. Account Plans, Multi-Key Vault & Password Security

Compare cumulative bundles at **[https://stackcaliper.ca/plans/](https://stackcaliper.ca/plans/)** (plus complete specs at **[https://stackcaliper.ca/plans/details/](https://stackcaliper.ca/plans/details/)**) and manage keys or webhook alerts inside **[https://stackcaliper.ca/account/](https://stackcaliper.ca/account/)**.

## Cumulative Plan Tiers (Default Display Currency: `CAD`)

Each paid tier automatically includes every capability from the tiers below it:

| Plan | Monthly (`USD` / approx `CAD`) | Rate Limit | Team Seats | Keys per Account | Cumulative Capabilities |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `sandbox` (`free`) | `$0` / `CA$0` | `30` Requests/Min | `1` seat | `1` key | 15-row sample preview, calculator, 8 sample charts & StackCaliper PR Guard CLI/Action |
| `standard` | `$19` / `~CA$27/mo` | `300` Requests/Min | `3` seats | `3` keys | Everything in Sandbox + 100% of AI pricing, benchmarks & cloud CSV/JSON + Email digests |
| `pro` | `$39` / `~CA$55/mo` | `600` Requests/Min | `5` seats | `5` keys | Everything in Standard + all 1812 A3 Charts (3,624 SVGs + JSON Workflow API), Remote MCP & Slack/Discord webhooks |
| `enterprise` | `$99` / `~CA$140/mo` | `1,800` Requests/Min | `15` seats | `10` keys | Everything in Pro + full CISA KEV CVEs, official fix links, Org PR Guard rulesets & filtered webhooks |
| `custom` | Tailored Quote | `3,000+` Requests/Min | `25+` configurable | Configurable | Everything in Enterprise + custom seat limits, volume agreements, bespoke feeds & direct CAD invoicing |

## Shared Team Workspace & Member Invites

Owners on `standard` (`3` seats), `pro` (`5` seats), `enterprise` (`15` seats), or `custom` (`25+` configurable seats) can invite teammates from `https://stackcaliper.ca/account/`:

1. Owner creates a 7-day single-use invite via **Shared Team Workspace & Member Invites** (`POST /api/v1/account/team/invite`) and receives both an invite email (`alerts@stackcaliper.ca`) and copyable `/account/?invite_token=...` link.
2. Teammate signs in with their personal email and accepts (`POST /api/v1/account/team/accept`). Their session and `sc_live_*` keys immediately inherit the workspace plan entitlements.
3. Removing a teammate (`POST /api/v1/account/team/remove`) or leaving (`POST /api/v1/account/team/leave`) reverts inherited privileges immediately.

## Multi-Key Vault

Paid subscribers (`standard`, `pro`, `enterprise`, `custom`) can generate separate labeled `sc_live_*` keys for CI runners, local IDE MCP clients, staging monitoring, and cron workers:

- **Create Key:** `POST /api/v1/account/keys/create` with `{"label": "github-ci-runner"}` -> displays secret once.
- **Revoke Single Key:** `POST /api/v1/account/keys/revoke` with `{"key_id": "..."}` -> invalidates that key immediately (`401`) without disrupting your other integrations.
- **Primary Key Rotation:** `POST /api/v1/account/keys/rotate` swaps your primary key immediately in one click.

## Account Security Standards & 1-Hour Session Expiry

- **1-Hour Automatic Sign-Out:** Browser sessions expire strictly after **1 hour (`3600` seconds)**; active tabs automatically refresh and clear local credentials with an on-screen expiry notification.
- **Password Policy:** Minimum 12 characters requiring uppercase, lowercase, digit, and symbol characters, blocking common sequences.
- **Password Reuse Protection:** Changing or resetting a password blocks reuse of any of your **last 5 passwords** (`HTTP 400 password_recently_used`).
- **Session Isolation:** Browser sessions use `HttpOnly; Secure; SameSite=Strict` cookies plus same-origin POST verification.

## Two-Factor Authentication (Authenticator App TOTP + Recovery Codes)

All StackCaliper accounts support standard 6-digit authenticator app 2FA (`Google Authenticator`, `1Password`, `Bitwarden`, `Authy`) with 8 single-use backup recovery codes:

1. **Generate Setup Secret & QR:** Authenticate on `https://stackcaliper.ca/account/` and call `POST /api/v1/account/2fa/setup` (or click **Generate Authenticator QR & Secret**) to retrieve your `secret`, `otpauth_uri`, and QR SVG.
2. **Confirm & Enable:** Enter the live 6-digit TOTP code into `POST /api/v1/account/2fa/enable` (`{"totp_code": "123456"}`). The response returns your **8 single-use `XXXX-XXXX` backup recovery codes** (`recovery_codes`); save them offline immediately.
3. **Challenge Login Flow:** Subsequent `POST /api/v1/auth/login` calls return `{"mfa_required": true}` until you include `totp_code` (or `mfa_code`) set to either your live 6-digit TOTP code or one of your single-use `XXXX-XXXX` backup recovery codes.
4. **Disable:** Submit your `password` and either a valid TOTP code or backup recovery code in `totp_code` to `POST /api/v1/account/2fa/disable` (or contact [`support@stackcaliper.ca`](mailto:support@stackcaliper.ca) if locked out).

---
[<- Previous: 08. CVE, KEV & Sunset Tracking](08-CVE-CISA-KEV-and-Runtime-Sunset-Tracking)
<div align="right"><a href="10-Filtered-Discord-Slack-and-Email-Webhooks"><strong>Next Page: 10. Filtered Discord, Slack &amp; Email Webhooks -&gt;</strong></a></div>
