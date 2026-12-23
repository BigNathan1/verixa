# Secrets Management Policy

How Verixa loads, validates, redacts, and rotates secrets — and why each
safeguard is enforced at startup rather than left as an engineering convention.

Implementation:

- `packages/config/secrets.ts` — typed secret loader (`loadSecrets`),
  placeholder detection (`isPlaceholderSecret`), and `redactConfigForLogging`.
- `packages/config/schema.ts` — rejects placeholder
  `SESSION_ACCESS_TOKEN_SECRET` values in `loadConfig`.
- `packages/config/signing-keys.ts` — validates asymmetric JWT key sets
  (`TOKEN_SIGNING_KEYS`).
- `packages/observability/infrastructure/logger.ts` — Pino `DEFAULT_REDACT_PATHS`
  baseline extended with secret-bearing config keys.

## Why fail-fast startup validation

A misconfigured secret caught at deploy time is an aborted rollout; the same
mistake caught in production is an incident.

Checking only that a variable is _present_ or meets a minimum _length_ is not
enough. Engineers routinely copy `.env.example` or a development fallback
string that happens to be 32+ characters long (for example,
`verixa-development-secret-key-at-least-32-chars-long`). `isPlaceholderSecret`
checks exact known placeholders, common template patterns (`<...>`, `YOUR_...`,
`CHANGE_ME...`, `TODO...`), and — when `NODE_ENV === "production"` —
repeated-character strings such as `"a".repeat(32)`.

`loadSecrets` also refuses the local default `DATABASE_URL` and `REDIS_URL` in
production, and collects every problem into a single `ConfigError` so an
operator fixes all missing or placeholder variables in one pass instead of
play-whack-a-mole across restarts.

### Error messages name the variable, never the value

When validation fails, the error reports `SESSION_ACCESS_TOKEN_SECRET: matches
a known placeholder`, never the offending string itself. A value that failed a
heuristic check may still be close to a real credential or accidentally pasted
from another environment.

### Rejected alternative: silent development fallbacks

An alternative is falling back to a hardcoded secret when an environment variable
is unset. We reject that because a missing variable in production would then
boot quietly with a key that lives in source control — turning a loud deploy
failure into a silent forgery vulnerability.

## Keeping secrets out of logs

Verixa applies two layers so neither a developer mistake nor a third-party
object dump writes credentials into structured logs:

1. **Before logging:** `redactConfigForLogging(config)` replaces all keys in
   `SECRET_CONFIG_KEYS` with `"[REDACTED]"`.
2. **At the logger boundary:** `DEFAULT_REDACT_PATHS` in
   `packages/observability/infrastructure/logger.ts` redacts both generic
   credential fields (`password`, `token`, `secret`, `privateKey`,
   `clientSecret`, `apiKey`, `authorization`, cookies) and config variable names
   (`SESSION_ACCESS_TOKEN_SECRET`, `TOKEN_SIGNING_KEYS`, `DATABASE_URL`,
   `REDIS_URL`, `STELLAR_ANCHOR_SECRET_KEY`, `OTEL_EXPORTER_OTLP_HEADERS`) at
   top level and one level nested.

Relying solely on code review to prevent logging secrets fails the first time
someone logs `request` or `config` while debugging an outage. Redaction in the
shared logger catches those cases automatically and is tested in
`packages/observability/infrastructure/logger.spec.ts`.

## No secrets in source control

- Real `.env` files are gitignored.
- `.env.example` holds only obvious placeholder strings (which `loadSecrets`
  refuses to accept at runtime).
- CI runs secret scanning and dependency/malware checks on pull requests.
- Production secrets come from a dedicated secret manager (AWS Secrets Manager,
  GCP Secret Manager, HashiCorp Vault, or Doppler) injected via the runtime
  environment or a `SecretsSource` adapter — never committed to manifests.

## Secret classes and rotation procedures

Every secret class has a planned zero-downtime rotation path. Planned rotation
should never force an outage.

### 1. Database credentials (`DATABASE_URL`)

**Cadence:** Every 90 days (or immediately on suspected exposure).

1. Create a second Postgres role (`verixa_app_<date>`) with the same least-privilege
   grants as the active role (no superuser, no DDL in production).
2. Store the new `DATABASE_URL` in the secret manager.
3. Roll the API instances one by one so new pods connect with the new role
   while in-flight transactions on old pods complete.
4. Confirm in Postgres (`pg_stat_activity`) that zero active connections remain
   for the old role.
5. Revoke login (`ALTER ROLE <old> NOLOGIN`) and wait one full connection-timeout
   window before dropping the old role.

**Rejected alternative:** Updating the password of a single shared role in place.
Any pod that restarts slightly before the secret update fails to connect, and
existing pool reconnects immediately drop live traffic.

### 2. Asymmetric JWT signing keys (`TOKEN_SIGNING_KEYS`)

**Cadence:** Every 90 days (or immediately on suspected key compromise).

`loadSigningKeys` enforces the invariant that **exactly one** key in the set is
marked `current: true` and carries a `privateKey`; retired keys keep only their
`publicKey` so they can verify already-issued tokens without being able to mint
new ones.

1. Generate a new asymmetric key pair (for example `EdDSA` or `ES256`) with a
   unique `kid`.
2. Add the new key to `TOKEN_SIGNING_KEYS` with `current: true` and its
   `privateKey`, and **demote** the previous key to `current: false` while
   **removing** its `privateKey` (keeping only `publicKey`).
3. Deploy the updated key set across all API instances. New tokens are signed
   with the new key; existing tokens continue verifying against the old public
   key.
4. Wait until `max(accessTokenTTL)` has elapsed so no valid token signed by the
   retired key remains in circulation.
5. Remove the retired entry from `TOKEN_SIGNING_KEYS` and redeploy.

### 3. Session HMAC secret (`SESSION_ACCESS_TOKEN_SECRET`)

**Cadence:** Every 90–180 days (or immediately on suspected exposure).

Generate with `openssl rand -base64 48` (minimum 32 characters). Because a
symmetric HMAC secret has no `kid`-indexed key ring on its own:

- For **planned rotation** without invalidating active users, prefer migrating
  to `TOKEN_SIGNING_KEYS` (asymmetric, multi-key) above.
- If rotating the HMAC secret directly, update the secret manager and perform a
  rolling deploy. All previously signed access tokens fail verification immediately
  and clients transparently refresh (or re-authenticate if the secret exposure
  requires invalidating refresh tokens too via "log out everywhere").

### 4. API keys (machine clients)

**Cadence:** Every 90–180 days, or per customer/integration policy.

API keys are stored only as salted hashes at rest (never plaintext; see
`docs/security/api-key-authentication.md`).

1. Provision a new API key scoped to the same organization and permissions.
2. Update the machine client's secret store to send the new key and verify live
   traffic succeeds.
3. Monitor last-used timestamps to confirm the old key is idle.
4. Revoke the old key so it is immediately rejected.

### 5. Stellar anchor signing key (`STELLAR_ANCHOR_SECRET_KEY`)

Use `STELLAR_SIGNING_BACKEND=kms` in production so the signing key never enters
process memory. See `docs/security/stellar-key-management.md` for full KMS and
multisig rotation steps.

## Emergency compromise checklist

If a secret is suspected leaked (committed to git, logged, or exposed externally):

1. **Rotate immediately** — do not wait for the next release window. Removing a
   secret from git history does not un-leak it; assume any pushed commit was
   scraped.
2. **Revoke active trust** — revoke compromised API keys, remove compromised
   JWT public keys from `TOKEN_SIGNING_KEYS` (skip the normal grace period),
   rotate `DATABASE_URL` and immediately `ALTER ROLE ... NOLOGIN` + terminate
   existing sessions.
3. **Audit exposure** — search structured logs and audit events around the leak
   window for anomalous access.
4. **Prevent recurrence** — add the offending pattern to secret scanning or
   redaction paths if a gap allowed it through.
