---
name: 1password-cli-vault-operator-skill
description: Use 1Password CLI fast and non-interactively through OP_SERVICE_ACCOUNT_TOKEN for vault/item search, read, test, create, update, consolidation, archive, and safe provider API credential fallback when a UI is signed out or a shell token is absent.
---

# 1Password CLI Vault Operator

Use this skill for any 1Password work from the terminal: no browser, biometric or repeated sign-in prompts. Prefer `op` for vault operations. Use a supported exact-account native route when the CLI or Connect cannot perform the authorized action.

## Environment

The skill's private `.env` sits beside this file:

```text
/Users/samihalawa/.agents/skills/1password-cli-vault-operator-skill/.env
```

It holds only `OP_SERVICE_ACCOUNT_TOKEN` and `OP_VAULT`. Keep it mode `600`, untracked, never printed or committed, and never add other secrets to it; those live in 1Password. Preserve its exact bytes and mode through reinstall using the skill lifecycle's private-sidecar procedure. Do not create an `.env.example`.

```bash
set -a
source /Users/samihalawa/.agents/skills/1password-cli-vault-operator-skill/.env
set +a
export OP_VAULT="${OP_VAULT:-Master Vault}"
```

## 1Password Connect (default route)

Self-hosted Connect at `https://1password.megawebs.com` (Coolify service `kjh3654j4r3yqe7qygn1ro9g`, project AgentsAI, images pinned 1.8.3; Connect server `YI4JQIDKHFGW7OKQI3OVRATEO4`) has full read/write to Master Vault and Shared with Grok Bot, with no rate limits.

`op` is the op-connect-shim (private repo `samihalawa/op-connect-shim`; `~/.local/bin/op` on Sami's Mac, `~/.op-connect/bin/op` elsewhere via `install.sh`, python3 only). Through Connect REST it supports:

- `whoami`, `vault list/get`
- `item list` (`--vault --categories --tags --long --format json`, 5-minute cache in `$TMPDIR/op-connect-cache`)
- `item get` (JSON, `--fields label=/type=`, `--otp`, `--reveal`, plain; vault optional, searches Master Vault then Shared with Grok Bot)
- `item create/edit` (`--category --title --vault --url --tags --generate-password`, `[section.]field[type]=value`, `[delete]`)
- `item delete` (no `--archive`), `read`, `inject`, `run`, `document get`

The real 1Password CLI is used only for the Personal vault, `--archive`, signin/users/groups/sharing and file uploads. `OP_NO_CONNECT=1` bypasses Connect; `OP_CONNECT_ONLY=1` forbids the fallback.

Raw REST: `GET /v1/vaults`, `GET/POST /v1/vaults/{id}/items` (`?filter=title eq "x"`), `GET/PUT/PATCH/DELETE /v1/vaults/{id}/items/{itemId}`; OTP fields carry a computed `totp`. Connect token and base64 credentials: Master item `p276xgipowaav67uyeoyw5tkk4`. To rebuild, PATCH the Coolify service env `OP_SESSION` with that base64 and restart.

Save every new or changed credential immediately with `op item create/edit` when the current request covers that change. Require the owner request to cover the exact item and action before removing a credential field, revoking or rotating a token, replacing a password, or merging, archiving or deleting a record. A login, lookup, cleanup recommendation or diagnostic does not authorize an item change.

## Owner account (all vaults)

The service account sees Master Vault only. For Personal and other vaults, sign in as the owner in a narrow subprocess:

1. Read Master item `rvvhxormsrckklpz52ytvx5idq` (1Password account, samihalawaster@gmail.com) for username, password and Secret Key, in memory only.
2. `unset OP_SERVICE_ACCOUNT_TOKEN OP_SESSION`; set `OP_SECRET_KEY` to the saved Secret Key.
3. `printf '%s\n' "$password" | op account add --address my.1password.com --email samihalawaster@gmail.com --signin --raw`
4. `session=$(printf '%s\n' "$password" | op signin --account my --raw)`; export `OP_SESSION_my="$session"`.
5. Verify `op whoami` reports HUMAN and `op vault list` shows Master Vault, Personal and Shared with Grok Bot.

Reuse a working owner session before falling back to the service token; never overwrite it with the scoped token. Never print session values or write cache/export files.

## Workflow

1. Load the environment and run `op vault list --format=json`.
2. If auth fails, read the exact error and fix that layer: check `op --version`, `op whoami --format=json`, `op service-account ratelimit --format=json`, the `.env`, and `~/.config/op/sa-token`. A rate limit or Master-only scope limits one route, not access as a whole; try the owner account before declaring a credential absent. Use `credentials-and-captchas-agent` for unresolved vault, passkey or second-factor failures.
3. Read before changing:
   ```bash
   op item list --vault "$OP_VAULT" --format=json
   op item get "$ITEM_ID" --vault "$OP_VAULT" --format=json
   ```
4. Classify items before cleanup:
   - keep separate account logins, recovery codes, unrelated services and ambiguous records
   - consolidate API tokens and OAuth secrets only when provenance and all useful values are preserved
   - search root-domain aliases and exact account identity together; a title or domain match alone does not prove a duplicate
   - the passkey-bearing item is always the survivor; CLI JSON can omit passkeys and JSON rewrites can destroy them, so leave it intact if `op` cannot edit it safely
   - serialize edits, refresh versions after conflicts, verify the survivor before archiving each source ID, then read back the archive
   - in an authorized consolidation, merge verified same-account duplicates into the survivor keeping every field, URL, note, tag and old value; keep sign-in moving independently
   - archive duplicates with `op item delete --archive`; delete permanently only when asked; confirm with the archive-inclusive item list and its explicit ARCHIVED state, because an exact-ID get still resolves an archived item
   - EU Login: `Europa` (`hviv75wxg4de75ozvmet3xsr4u`) is the `sami@samihalawa.com` account; `Europa — OLD ACCOUNT` (`yunizvxupv7klysrnk4uxgxnuq`) belongs to `haoyunzhu888@gmail.com` and stays separate
5. Test credentials against low-risk identity endpoints; never use a destructive action as a test.
6. Create or update passkey-free items with field assignments, quoting values literally:
   ```bash
   op item create --vault "$OP_VAULT" --category secure-note --title "$TITLE" notesPlain="$NOTES"
   op item edit "$ITEM_ID" --vault "$OP_VAULT" notesPlain="$NOTES"
   ```
   Read back the exact item.

## Signing in to websites

- Prefer the browser's own 1Password extension when it is visibly available for the exact account.
- Otherwise fetch the saved password with `op`, enter it, and complete the second factor yourself: stored TOTP (`op item get <id> --otp`), the provider's email code, forwarded SMS, or an unused backup code.
- If the in-app Browser is unavailable or errors twice, continue the same flow in the shared Chrome at `http://127.0.0.1:9222` (attach, never launch another profile).
- Never open the generic phone/tablet, USB key, Bluetooth or QR passkey chooser; if one appears, cancel it once and use password plus second factor.
- Never stop to hand Sami a sign-in step an agent can do. Stop retrying as soon as the target is authenticated; do not loop on the same error, resend codes repeatedly or burn backup codes.
- Do not reset passwords, enroll devices or change provider settings just to get in.
- Report separately: credential found, password accepted, second factor accepted, target reached. A second-factor prompt after a password means the password worked. Read the native passkey control before calling a passkey absent or unusable.
- A Codex 1Password connector, a service token or an extension in a different browser does not make 1Password available in the in-app Browser.
- Autofill: keep each account on one Login item with the provider URL and native username/password fields. For multi-field forms, add the missing fields to that item through the extension's own capture flow, then confirm from a fresh form that the suggestion reaches the signed-in provider.

## Provider credential fallback

When a provider UI is signed out or a shell token is missing:

1. search item titles and categories without revealing fields;
2. inspect field labels and types, not values;
3. reveal only the needed field into a short-lived shell variable passed straight to the command (no `echo`, no file);
4. test a read-only identity or list endpoint first;
5. record only the resource identity and whether the credential worked.

This works for providers such as Coolify and PostHog. A signed-out UI is not proof the provider is inaccessible.

## Signing documents

On Sami's Mac the Chrome extension AutoFirma FNMT for Procurement handles RTVE and SiREC signing requests. For a portal that accepts a signed PDF, run `~/.local/bin/autofirma-fnmt original.pdf firmado.pdf` and verify the result before uploading. PSCP acceptance is pending until the portal accepts the signed summary. Java, Idazki, AOC Signador and SILEX use their own signing clients. Keep the Xcode signing identities in place.

## Safety

- In routine reports identify the item by title or ID. For an explicitly requested exact-value read or authorized private destination, use the authorized credential workflow and preserve the complete value.
- Avoid broad item JSON in logs; prefer titles, IDs, categories and field labels.
- Do not dump process environments or full command lines around credential tools; argv can carry secrets. When process proof is needed, read only PID, executable name and working directory.
- Keep distinct human and service identities separate even when they share a domain.
- A vault entry or note is not proof that a login, autofill, signature or submission worked; verify the real result. Never create a Secure Note in place of doing the task; reusable instructions belong in the owning skill or agent.

## Final report

- auth status and vault used
- items found, changed, archived and left alone
- credential test status by item ID
- canonical item title and ID
- exact blockers, if any
