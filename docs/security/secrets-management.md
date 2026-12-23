# Secrets management: what the logger redacts

Scope: this page covers secrets in **log output**. How secrets are stored and rotated
elsewhere is covered in [token-storage.md](./token-storage.md),
[password-storage.md](./password-storage.md) and
[stellar-key-management.md](./stellar-key-management.md).

Implementation: `packages/observability/infrastructure/redaction-paths.ts`, applied by
`createContextualLogger` in `packages/observability/infrastructure/logger.ts`.

## Why the list grew with request context

The contextual logger attaches a correlation ID, trace ID, actor and route to every line. Those
identifiers are safe and are meant to be searched. But a per-request context is also the obvious
place for someone to stash "just this one header" or "the token we need downstream", and logging
the context then logs the secret. Every extension to what gets logged automatically needs a
redaction review in the same change; this list is where that review lands.

## What is redacted

Each field name is matched at the top level and at one and two levels of nesting, so
`{ token }`, `{ context: { token } }` and `{ req: { body: { token } } }` are all caught.

| Kind                | Names                                                                                                                                                                                     |
| ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Fields              | `password`, `newPassword`, `currentPassword`, `token`, `accessToken`, `refreshToken`, `idToken`, `csrfToken`, `secret`, `clientSecret`, `apiKey`, `privateKey`, `authorization`, `cookie` |
| Headers (any depth) | `authorization`, `proxy-authorization`, `cookie`, `set-cookie`, `x-api-key`, `x-auth-token`, `x-csrf-token`                                                                               |

Header names are matched under `headers`, and under `req`, `res`, `request`, `response` and
`context` followed by `headers`, each also one level down.

**Deliberately not redacted:** `correlationId`, `traceId`, `actorId`, `route`. They are
identifiers, not credentials, and redacting them would defeat their purpose.

## Judgement calls

- **Over-redact rather than under-redact.** An unneeded `[REDACTED]` costs one confusing log
  line. A missed secret costs a leak that is replicated into backups and search indices.
- **A list cannot name what nobody thought of.** Redaction is a safety net. Do not log whole
  request or user objects on the theory that the list will catch it.
- **Rejected: redact by value pattern** (scanning for things that look like JWTs). It is slower on
  every log line, produces false positives on IDs, and still misses opaque tokens.

## Adding a secret

Add the field name to `SENSITIVE_FIELDS` (or the header to `SENSITIVE_HEADERS`) in
`redaction-paths.ts`, and add a case to `redaction-paths.spec.ts`. The spec logs through a real
logger and asserts on the serialized line, not on a fixture, because the failure that matters is
the secret appearing in output. For a one-off, pass `redact` to the logger instead.
