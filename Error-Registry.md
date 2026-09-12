# Error Registry (`config/errors/`)

A **directory**, not a single file — every `*.json` file directly inside `api/config/errors/` is read at startup and merged into one flat code → definition map. `frogs generate` scaffolds `core.json` with a full set of working defaults; you can edit it, or add more files alongside it.

Loosely inspired by [RFC 7807](https://www.rfc-editor.org/rfc/rfc7807) and the Stripe/Google/GitHub two-tier pattern: HTTP status is the coarse, transport-level category; a stable namespaced string code is what a client actually branches on.

```json
{
  "datasource.sql.not_found": { "httpStatus": 404, "exposeDetail": true },
  "auth.invalid_credentials": { "httpStatus": 401, "exposeDetail": true }
}
```

## Fields

| Field | Type | Meaning |
|---|---|---|
| `httpStatus` | integer | The HTTP status returned when this code is the classified failure. |
| `exposeDetail` | boolean | Whether the real underlying message is shown to the caller (`detail` field) even when `debugMode` is off. |

These two are the only recognized fields. The response's `name` field is always the classification code itself (e.g. `"unexpected.error"`) — there's no separate flag to swap in a more granular exception-type identifier. (An older project's `core.json` may still have a leftover `includeExceptionName` key from before this was settled — it's harmless, silently ignored on load, not a startup error.)

## The response envelope

```json
{ "code": 404, "name": "datasource.sql.not_found", "detail": "query returned no rows" }
```

`code` is the real, looked-up HTTP status. `name` is the stable string code — safe to branch on in client code, never the HTTP reason phrase. `detail` is present only when `exposeDetail: true` for that code, **or** whenever `debugMode` is on (which always shows it, overriding `exposeDetail`).

## The fixed code vocabulary

A source/verifier failure or a request-validation problem only ever classifies into one of these — you cannot invent new classification codes for a real failure (only for what you name in a discovered-error freeze, see below, or a mocked test failure):

| Code | Triggered by |
|---|---|
| `datasource.sql.connection_failed` | Can't connect to the database at all. |
| `datasource.sql.query_failed` | The query itself failed for any reason *other* than a constraint violation — bad SQL, an unsupported column type (see [SQL Source Scripts](SQL-Source-Scripts)), etc. |
| `datasource.sql.constraint_violation` | A unique/foreign-key/not-null/check constraint violation specifically — detected via the driver's own error classification (not by guessing from the message text), the same on Postgres, MySQL/MariaDB, Microsoft SQL Server, Oracle, and SQLite alike. Postgres/MySQL/SQLite share one portable classification scheme; SQL Server and Oracle have no such shared mechanism to lean on, so each is classified by hand-mapping its own numeric error codes (SQL Server: unique/index violation, FK-or-CHECK violation, NOT NULL violation; Oracle: ORA-00001/02291/02292/01400/02290) — same end result for you either way. **One known Oracle-specific gap**: a real unique-constraint violation currently falls back to the generic `datasource.sql.query_failed` instead, due to a bug in the underlying Oracle driver crate that loses the real error code before frogs ever sees it (see [SQL Source Scripts](SQL-Source-Scripts) — this is expected to be fixed once that crate does). |
| `datasource.sql.not_found` | `cardinality: "one"`, zero rows returned. |
| `datasource.http.timeout` | The HTTP request itself couldn't complete (DNS, connection refused, actually timed out — anything network-level). |
| `datasource.http.not_found` | The upstream responded `404` specifically. |
| `datasource.http.upstream_error` | Any other non-2xx upstream status, a non-JSON body, a `responsePath` that didn't resolve, or an HTTP source config/auth problem. |
| `auth.invalid_credentials` | A security verifier ran successfully but the credential was wrong/missing/inactive (`validIf` evaluated `false`, or zero rows for a SQL verifier). |
| `auth.verifier_unavailable` | The verifier's *own* datasource is broken (not the caller's fault). |
| `validation.missing_parameter` | [Request validation](Request-Validation): a required parameter or body property is absent. |
| `validation.invalid_type` | [Request validation](Request-Validation): a present value doesn't match its declared type. |
| `unexpected.error` | Everything else — always present in the merged registry even with an empty `config/errors/` directory; this is the true catch-all fallback. |


## Conflict rule

Two files in `config/errors/` defining the **same code with different values** is a **startup error** — the server refuses to start and names both files and the conflicting key. An identical duplicate (same code, same values, in two files) is allowed, just logged as a harmless warning. Merging is never silently last-file-wins.

## Overrides

Two levels:

- **Global**: edit the code's definition directly, or add a new file to `config/errors/` (subject to the same conflict rule above). Applies to every endpoint.
- **Per-endpoint**: an `errorOverrides` field directly in `endpoint.<method>.json`, scoped to just that one endpoint:

```json
{
  "operationId": "getCarInfo",
  "sources": { "...": "..." },
  "response": { "...": "..." },
  "errorOverrides": {
    "datasource.sql.connection_failed": { "httpStatus": 503, "exposeDetail": true }
  }
}
```

Either field can be set alone — `{ "httpStatus": 503 }` with no `exposeDetail` leaves whatever the registry (or a discovered entry) already says for `exposeDetail` untouched, not reset to a default. Applies to *any* code this endpoint's requests can produce — a source failure, a security-verifier failure, a request-validation failure — not just datasource codes.

**Precedence, most specific wins:** a source's own `onError` (see [Endpoint Mapping Files](Endpoint-Mapping-Files)) is more specific than `errorOverrides` and wins for `httpStatus` when both apply to the same failure. `exposeDetail` has no source-level equivalent, so `errorOverrides` is the only lever for it. Both sit on top of the registry's own 3-tier lookup (canonical → discovered → `unexpected.error`, below) as the final layer.

## Discovering unlisted errors (`debugMode` only)

In `debugMode`, an error code with **no matching entry in this canonical registry** is logged at `WARN` and appended to a separate, auto-managed scratch file — see [The Discovered-Errors File](Discovered-Errors-File) for what that file is and [Filling In Generated Files](Filling-In-Generated-Files) for the `frogs errors freeze` workflow that promotes entries out of it.

This isn't just a write-only log: a code with no entry here falls back to that scratch file's own matching entry (if one exists) for its `httpStatus`/`exposeDetail` *before* finally falling back to `unexpected.error` — the full 3-tier lookup canonical registry → discovered entry → `unexpected.error`. Recording into the scratch file still only ever happens in `debugMode` (as above) and only when the code is missing from *this* canonical registry — a discovered entry existing already doesn't change that, it just means the same entry's `occurrences` count keeps incrementing instead of a new one being created.

**In this codebase specifically, "unlisted" almost always means "you deleted or never added one of the fixed codes above," not a truly novel exception type** — the classification vocabulary is small and fixed, unlike the design doc's original framing (which imagined per-exception-type discovery like `datasource.sql.unknown:PoolTimedOut`). A code is either one of the ones listed above, or it's `unexpected.error` — there's no dynamic third category a real request can produce.
