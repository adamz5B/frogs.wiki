# Security: `schemes.json` + Verifiers

Two files work together to protect an endpoint. `frogs generate` scaffolds `api/security/schemes.json` as `{}`; verifier files under `api/security/verifiers/` are never auto-created.

## `security/schemes.json`

Maps an OpenAPI security scheme name to the verifier file that actually checks it:

```json
{ "apiKeyAuth": { "verifier": "apiKeyVerifier.json" } }
```

An endpoint file's own `"security": "apiKeyAuth"` field (see [Endpoint Mapping Files](Endpoint-Mapping-Files)) references this scheme name — never the verifier filename directly.

**A route whose declared scheme has no matching entry here is refused registration entirely at startup** — it fails closed with a warning, rather than accidentally serving the endpoint unprotected. This is checked once, at boot, not per-request.

## `security/verifiers/<name>.json`

A similar, but reduced, `sql`/`http` shape compared to an ordinary endpoint [source](Endpoint-Mapping-Files) — a verifier really is just a datasource whose result is checked with `validIf` instead of mapped into a response. **It's not identical, though**: a verifier has no `cardinality`, `onError`, or `optional` field — those don't apply to a pass/fail check. If you copy a source definition and leave one of those fields in, it isn't rejected (there's no `deny_unknown_fields` check) — it's just silently ignored, with no warning that it doesn't apply here.

```json
{
  "type": "sql",
  "connection": "vehicles_db",
  "script": "verify_api_key.sql",
  "parameters": [{ "name": "key", "from": "header.X-Api-Key" }],
  "validIf": "row.active = true",
  "cacheTtlSeconds": 30
}
```

### The one real difference from an ordinary source: `parameters[].from`

**A verifier's parameters can only bind from `header.<name>`** — nothing else. Not `path.`, `query.`, `body.`, not `sources.*`. An ordinary endpoint [source](Endpoint-Mapping-Files) can *also* read `header.<name>` today, but only *in addition to* `path.`/`query.`/`body.`/`sources.*` — a verifier is the more restrictive one, limited to headers only, since it exists specifically to check something about the caller's own credentials (an API key, a bearer token).

**This restriction is not enforced or validated — it fails silently, not loudly.** Nothing checks a verifier's `from` values at load time. Write `"from": "query.key"` or typo `"Header.X-Api-Key"` and the server starts up without a warning; at request time that parameter simply resolves to `null` on every single call, which then fails `validIf` (or returns zero rows) every time — permanently locking out every caller with no error pointing at the real cause. If a verifier is rejecting every request, check the `from` values first.

### `validIf`

A single equality check, and *only* equality — this is the complete grammar:

```
<label>.<field> = <value>
```

- The leading `<label>` (`row` for a SQL verifier, `response` for an HTTP one, by convention) is **purely for readability** — it's parsed and then dropped, never actually matched against anything. `row.active = true` and `whatever.active = true` behave identically.
- `<field>` can be a dot-path for a nested HTTP response (`response.data.active = true`).
- `<value>` can be `true`/`false`, a bare number, a quoted string, or an unquoted string (treated as a string literal either way).
- **No `contains`, no boolean combinators (`and`/`or`), no comparison operators (`>`, `<`, `!=`) — equality only.** This rules out, for example, checking that a `memberOf` array contains a specific group — that kind of check genuinely cannot be expressed today.
- A field path that doesn't exist at all in the verifier's resolved result evaluates to `false` — fails closed, not an error.

### `cacheTtlSeconds` (optional integer)

Caches the pass/fail *result* (not the raw datasource response) per scheme + exact credential value, so repeated requests with the same credential don't pay a verification round-trip every time. **Omit it entirely and every request re-runs the verifier for real** — there's no cache by default. Only a genuine answer (valid or invalid) is ever cached; a datasource failure (`auth.verifier_unavailable`) is never cached, so a transient outage doesn't freeze every caller out (or in) until the TTL expires.

## Failure classification

Exactly two codes, distinguishing "your fault" from "our fault":

| Situation | Code |
|---|---|
| The verifier's own datasource is broken (bad connection, missing script/request file, a real SQL/HTTP failure) | `auth.verifier_unavailable` |
| The datasource ran fine but the credential is wrong: zero matching rows, `validIf` evaluated `false`, or the header was simply missing from the request | `auth.invalid_credentials` |

A missing/absent header is treated as an ordinary invalid credential, not a special case — it resolves to a null value, which then fails whatever the SQL/HTTP lookup or `validIf` check was doing with it.

## What's not implemented

- **A plugin verifier type** (`"type": "plugin"`, for logic more complex than equality — HMAC signature checks, custom token schemes) was designed, never built.
- **LDAP/Active Directory-backed verifiers** are roadmapped but not built.
- **mTLS** (client-certificate-based verification) is deliberately deferred.
