---
name: 1password-cli-vault-operator-skill
description: Use 1Password CLI fast and non-interactively through OP_SERVICE_ACCOUNT_TOKEN for vault/item search, read, test, create, update, consolidation, archive, and safe provider API credential fallback when a UI is signed out or a shell token is absent.
---

# 1Password CLI Vault Operator

> **Browser fallback and never-stop sign-in (owner, 10 Oct 2026, global):** if the in-app Browser is unavailable or fails, continue the same workflow automatically — sign-in, codes, forms, uploads, submission — in the shared authenticated Chrome at `http://127.0.0.1:9222` (CDP/agent-browser/chrome-devtools allowed for this). This overrides any line below that forbids Chrome, CDP or another browser controller. Resolve logins and OTPs with the NEVER STOP AT SIGN-IN ladder in `~/.codex/AGENTS.md`; never stop or ask Sami for a sign-in step that an agent can do.


Use this when the user asks to work with 1Password from the terminal and wants no browser, biometric, or repeated sign-in prompts.

## Skill-local private environment

The installed private copy keeps its live 1Password CLI configuration beside this
file at:

```text
/Users/samihalawa/.agents/skills/1password-cli-vault-operator-skill/.env
```

It contains `OP_SERVICE_ACCOUNT_TOKEN` and `OP_VAULT`. Load it before every
1Password CLI workflow instead of relying on the caller's working directory:

```bash
set -a
source /Users/samihalawa/.agents/skills/1password-cli-vault-operator-skill/.env
set +a
```

The real `.env` is the only local credential file for this skill. Keep it private,
untracked, owner-readable, and never print or commit it. Recreate or refresh the
installed `.env` after any reinstall because installers may replace the skill
directory. Do not create an `.env.example` file.

## 1Password Connect — default route for all vault work (proven 13–15 October 2026)

Self-hosted Connect at `https://1password.megawebs.com` (Coolify service `kjh3654j4r3yqe7qygn1ro9g`, project AgentsAI, images pinned 1.8.3; Connect server `YI4JQIDKHFGW7OKQI3OVRATEO4`) has full read/write to Master Vault and Shared with Grok Bot and no rate limits. `op` is the op-connect-shim (private repo `samihalawa/op-connect-shim`; `~/.local/bin/op` on Sami's Mac, `~/.op-connect/bin/op` elsewhere via `install.sh`, python3 only): `whoami`, `vault list/get`, `item list` (`--vault --categories --tags --long --format json`, 5-min cache in `$TMPDIR/op-connect-cache`), `item get` (JSON, `--fields label=/type=`, `--otp`, `--reveal`, plain; vault optional, Master Vault then Shared with Grok Bot), `item create/edit` (`--category --title --vault --url --tags --generate-password`, `[section.]field[type]=value`, `[delete]`), `item delete` (no `--archive`), `read`, `inject`, `run`, `document get` all use Connect REST. Real CLI fallback only for Personal vault, `--archive`, signin/users/groups/sharing/file uploads (service-account limits apply there). Call `op` normally; `OP_NO_CONNECT=1` bypasses, `OP_CONNECT_ONLY=1` forbids fallback. Save every new or changed credential immediately with `op item create/edit`. Raw REST: `GET /v1/vaults`, `GET/POST /v1/vaults/{id}/items` (`?filter=title eq "x"`), `GET/PUT/PATCH/DELETE /v1/vaults/{id}/items/{itemId}`; OTP fields carry a computed `totp`. Token + base64 credentials: Master item `p276xgipowaav67uyeoyw5tkk4`. Rebuild: PATCH the Coolify service env `OP_SESSION` with that base64 and restart.

## Workflow

Use the exact account’s saved 1Password credential. Do not intentionally launch/select the generic phone/tablet or USB-security-key passkey chooser. First establish that the current browser exposes a native 1Password authenticator. Cancel an unexpected generic chooser through supported native controls, preserve the portal, and use the saved 1Password password plus a provider-supported available second factor when that browser cannot invoke 1Password passkeys. Do not start Bluetooth/QR/new-device enrollment or repeatedly reopen the unsupported chooser without a new explicit user request.

1. Load the skill-local private environment first:
   ```bash
   set -a
   source /Users/samihalawa/.agents/skills/1password-cli-vault-operator-skill/.env
   set +a
   export OP_VAULT="${OP_VAULT:-Master Vault}"
   op vault list --format=json
   ```
2. If auth fails, inspect the exact error and recover the failing route before declaring a blocker. Apply the owner's standing `AUTH_POLICY` and invoke `credentials-and-captchas-agent` for unresolved credential, vault-scope, passkey, or second-factor failures. Existing-session reuse and account-matched 1Password lookup are pre-authorized for in-scope work; do not ask again. Check the installed binary and CLI identity:
   ```bash
   env | grep '^OP_SERVICE_ACCOUNT_TOKEN=' | sed 's/=.*/=SET/'
   op --version
   op vault list --format=json 2>&1
   ```
   Probe `op whoami --format=json` and `op service-account ratelimit --format=json`. Preserve a working process token; otherwise use the existing skill-local environment or `~/.config/op/sa-token`, inspecting its format before loading. Fill only missing required variables from authorized configuration. A service-account token's Master Vault scope is not the native account's full scope. Inspect authorized owner-account CLI authentication and enumerate all available vaults before declaring credentials absent. A rate limit or closed transport limits that route; test supported owner-account CLI authentication and existing provider sessions. Keep inventories in memory, use one ordinary item-list read, and avoid repeated `--long` inventories or incidental cache/export files.
3. Read before changing:
   ```bash
   op item list --vault "$OP_VAULT" --format=json
   op item get "$ITEM_ID" --vault "$OP_VAULT" --format=json
   ```
4. Classify items before cleanup:
   - keep separate account logins, recovery codes, unrelated services, and ambiguous records
   - consolidate API tokens/OAuth secrets only when provenance and all useful values are preserved
   - archive duplicate junk with `op item delete --archive`; do not permanently delete unless explicitly asked
   - search root-domain aliases and exact account identity together, then inspect every relevant candidate; title/domain matches alone do not prove duplication
   - consolidate redundant same-account records encountered during the authorized lookup, preserving all useful fields, URLs, notes, tags, old values, and recoverable source histories; do not make cleanup a prerequisite for an urgent login
   - keep the passkey-bearing item as survivor and preserve it if op cannot safely edit it; CLI JSON can omit passkeys, and JSON/template rewrites can destroy them
   - serialize edits, refresh exact versions after conflicts, verify the survivor's password/passkeys and merged material before archiving exact source IDs, then read back each archive
   - EU Login: `Europa` item `hviv75wxg4de75ozvmet3xsr4u` is the canonical `sami@samihalawa.com` account; `Europa — OLD ACCOUNT`, `yunizvxupv7klysrnk4uxgxnuq`, belongs to `haoyunzhu888@gmail.com` and must remain separate; inspect current records before acting
5. Test credentials through low-risk identity endpoints when possible. Never use destructive provider actions as a test.
6. Create or update confirmed passkey-free canonical items with supported field assignments, preserving literal content with proper shell quoting. Keep notes inline/in memory; do not create incidental files:
   ```bash
   op item create --vault "$OP_VAULT" --category secure-note --title "$TITLE" notesPlain="$NOTES"
   op item edit "$ITEM_ID" --vault "$OP_VAULT" notesPlain="$NOTES"
   ```
   Read back the exact item. For authentication, report credential discovery, password acceptance, second-factor acceptance, and authenticated target-site access separately. An accepted password followed by a second-factor prompt is not an incorrect or missing password. Read the native passkey control before declaring the passkey absent or unusable.

## Provider Audit Fallback

When a provider UI is signed out or a shell credential is absent:

1. search item metadata by title/category without revealing fields;
2. inspect field labels and types, not field values;
3. reveal only the required field into a short-lived scoped shell variable and
   pass it directly to the provider command without `echo` or a disk file;
4. test a read-only identity, project-list, or resource-list endpoint first;
5. record only the resource identity and whether the credential worked.

This is a valid recovery path for providers such as Coolify and PostHog. For a
PostHog project audit, compare the provider-returned public `api_token` with the
deployed source token without printing either value. A logged-out UI alone is
not proof that the provider is inaccessible.

## Safety

- Never print full secrets in the final response.
- Keep the skill-local `.env` at mode `600` and never create an `.env.example`.
- Use short prefixes/suffixes only when identifying secrets.
- Preserve source item title, source item ID, field label, usage context, and test status when consolidating.
- Archive only after the canonical target has been read back and verified.
- Keep distinct human/service identities separate even if they share a domain.
- Avoid broad item JSON in logs. Prefer item titles, IDs, categories, and field
  labels until the one required secret is consumed directly by its command.
- Do not use verbose process listings, environment-dumping process flags, or
  full command-line inspection around credential-bearing tools. Process argv
  and MCP launch arguments can contain secrets. When process proof is needed,
  read only the PID, executable basename, and working directory.

## Final Format

Report:
- auth status
- vault used
- items found, changed, archived, and left alone
- credential test status with prefixes only
- canonical item title and ID
- exact blockers, if any

## Owner override — 9 October 2026: CLI only

Use `op` exclusively for vault and credential operations. Target-site authentication prefers the actual in-app Browser 1Password integration under the latest owner preference below. Never use Computer Use or native desktop controls for vault or credential work. This supersedes earlier native-UI directions here. Preserve passkey-bearing items when CLI cannot safely modify them; do not rewrite their JSON. Execute authorized supported operations directly; isolate an unsupported operation without claiming credentials or all vault access are absent. The canonical credentials-and-captchas-agent contains the authorized inline bootstrap.


CLI owner-account recovery proven 9 October 2026
Service-account scope is Master Vault only, not all available vaults. Recover the exact owner account from Master item rvvhxormsrckklpz52ytvx5idq (1Password account, samihalawaster@gmail.com), inspect exact username/password/Secret Key fields through op in memory, then run in a narrow subprocess: unset OP_SERVICE_ACCOUNT_TOKEN and OP_SESSION; set OP_SECRET_KEY to that exact saved Secret Key; capture printf '%s\n' "$password" | op account add --address my.1password.com --email samihalawaster@gmail.com --signin --raw; capture session=$(printf '%s\n' "$password" | op signin --account my --raw). Set OP_SESSION_my="$session" for owner op commands. Do not print raw signin sessions or create cache/export files. Verify op whoami reports HUMAN and op vault list enumerates current scope. This route proved Master Vault, Personal and Shared with Grok Bot accessible through CLI alone. Reuse a working owner CLI session before service bootstrap; never overwrite it with a scoped service token. No Computer Use, native desktop, biometric dialog or vault UI recovery.


Latest owner preference — 9 October 2026: 1Password inside the in-app Browser
For target-site authentication, always prefer the in-app Browser's actual 1Password extension/integration when it is installed, enabled, and visibly available for the exact account. This is the authentication exception to the op-only vault policy. Keep credential inventory, lookup, creation, editing, recovery of vault scope, and deduplication on op; never use Computer Use or native desktop control for 1Password. Use the supported Browser controls to inspect/enable the integration when exposed. A Codex 1Password connector, a service token, and an extension in Chrome do not establish a 1Password authenticator in the in-app Browser. If its integration is unavailable, continue the target login in the in-app Browser using the exact saved password retrieved with op and an available account-matched second factor; if the in-app Browser itself is unavailable, do the same automatically in the shared Chrome at http://127.0.0.1:9222 and never stop for a sign-in step (NEVER STOP AT SIGN-IN in ~/.codex/AGENTS.md). Do not initiate a passkey without a visible 1Password provider or substitute phone/tablet/USB/Bluetooth/QR. Cancel an unexpected generic chooser once through supported Browser controls. Do not claim the integration was installed or a passkey used without current Browser proof. Reload this canonical policy before continuing an affected authentication flow.


## Sign-in recovery — owner correction 10 October 2026
Follow the current global NEVER STOP AT SIGN-IN ladder and canonical credentials-and-captchas-agent. For blocked popups or sign-in recovery, reuse the exact live account in shared Chrome at http://127.0.0.1:9222; attach, never launch another profile. Retrieve passwords with op and enter them through the authorized browser. Read fresh provider/account-matched email, accessible forwarded SMS, stored TOTP, or unused backup codes yourself through supported routes and verify acceptance. Do not hand ordinary accessible credential/code entry to Sami, wait for an assumed Mac 1Password approval, or ask for go on already-authorized work. A consumer Claude chat does not automatically load local CLI instructions. If one route fails, immediately pivot to shared Chrome CDP, `op`, or `imaplib` while independent work continues. This latest recovery rule overrides earlier in-app-only wording; all vault operations remain op-only and no Computer Use for 1Password is permitted.

Autonomous tool execution — owner clarification 10 October 2026
Use the tools actually available in the current session to execute authentication, not merely recommend it. Inspect authorized inbox connectors and account access; retrieve the provider's current email code yourself. Keep target-site authentication in the in-app Browser by default and prefer its visible account-matched 1Password integration. If that integration is absent, retrieve the exact saved password with op, enter it, retrieve an available account-matched email/SMS/TOTP/backup code and finish authentication. A missing extension is not a reason to stop. On a Browser error reopen/reset and retry once, then use the established shared Chrome automatically if the error persists; for an existing shared session or blocked OAuth popup follow the current global recovery ladder. Never infer missing credentials, missing inbox access, or a required Mac approval from one failed tool or untested assumption. Probe the current route and realistic alternatives, preserve one portal controller, verify target access, and continue the parent's authorized task without a new go/confirmation request. Read NO EARLY RETURN together with NEVER STOP AT SIGN-IN from the current global policy.

## Flexible execution — latest owner clarification, 10 October 2026
These instructions serve the user's current outcome. Apply them proportionately; do not turn recovery guidance into a rigid checklist, repeated ceremony, or an excuse to expand scope. This clarification overrides earlier requirements to try every route or continue retrying indefinitely.
- Start with the relevant proven route when readily available, then choose the shortest currently supported route that can perform and verify the requested action. Stop authentication recovery immediately once the exact target is authenticated; do not test unused methods just to exhaust a ladder.
- Attempt only applicable, provider-supported methods for the exact account. Skip unavailable, irrelevant, already-disproved or duplicate routes. Retry only when a changed state or a realistic corrective action can produce new evidence; do not loop on the same error, repeatedly send codes, consume backup codes unnecessarily, or risk provider lockout.
- Preserve live sessions, entered forms, account identities, passkeys and current work. Do not reset passwords, enroll devices, create accounts, merge identities or alter provider settings merely to satisfy a procedural rule. Account creation and same-account consolidation still require the existing exact-target checks and the user's authorized scope.
- Use accessible passwords and verification codes autonomously, without repeated permission questions. Continue independent authorized work when one target cannot advance, and report exact tool/provider errors only after exhausting all realistic supported routes.
- Keep context lookup, delegation, reviews and proof checks bounded to their purpose. Reuse relevant findings, avoid duplicate agents/controllers, and do not reverify an already-proven result without a named new uncertainty. Required reviews still apply to the actual deliverable, not recursively to private diagnostics.
- Record a successful route only through a supported change that preserves the exact item and its passkeys. If op cannot safely preserve a passkey-bearing item, leave it intact; use an existing appropriate skill proven-routes section when a durable update is warranted. Do not create incidental files or update memory without the user's explicit request.
The completion criterion is the requested verified outcome, not the number of methods attempted. Retain the owner's op-only vault policy and preference for the working in-app Browser/1Password integration, with the established shared Chrome fallback when needed.

## Execute and verify the workflow

When a user authorizes an operation, carry it out through the native provider or executable workflow and verify the resulting state. A vault entry, guide, checklist, or task record is not proof that authentication, Autofill, signing, or submission worked. Use 1Password for actual credentials and their Autofill metadata. Keep reusable execution instructions in the owning skill or agent, and do not create a Secure Note as a substitute for executing the task.

For Autofill, keep the exact account on one Login item with the provider URL and native username/password fields. For multi-field forms, capture missing form fields on that existing item using the supported extension workflow, then verify from a fresh form that the suggestion reaches the signed-in provider. Keep signing keys, encryption secrets, and unrelated authentication methods in their appropriate existing records. Verify a deduplication with the native CLI's archive-inclusive item list and explicit ARCHIVED state; an exact-ID get can still resolve an archived item.

On the configured Mac, the Chrome extension AutoFirma FNMT for Procurement handles compatible RTVE and SiREC browser requests. For a portal that accepts a signed PDF, run `~/.local/bin/autofirma-fnmt original.pdf firmado.pdf` and verify the result before any authorized upload. Treat PSCP acceptance as pending until the portal accepts the exact signed summary. Use the platform's own signing workflow for Java, Idazki, AOC Signador, SILEX, or a different signing client. Keep the Xcode signing identities in place.
