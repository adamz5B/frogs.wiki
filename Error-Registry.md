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
| `includeExceptionName` | boolean, optional | **Currently dead — has no effect.** The response's `name` field always shows the classification code itself (e.g. `"unexpected.error"`); nothing in the response-building logic reads this flag to swap in a real exception type name. Setting it `true` or `false` changes nothing today. Defaults to `false`. |

## The response envelope

```json
{ "code": 404, "name": "datasource.sql.not_found", "detail": "query returned no rows" }
```

`code` is the real, looked-up HTTP status. `name` is the stable string code — safe to branch on in client code, never the HTTP reason phrase. `detail` is present only when `exposeDetail: true` for that code, **or** whenever `debugMode` is on (which always shows it, overriding `exposeDetail`).

## The fixed code vocabulary

A source/verifier failure only ever classifies into one of these — you cannot invent new classification codes for a real failure (only for what you name in a discovered-error freeze, see below, or a mocked test failure):

| Code | Triggered by |
|---|---|
| `datasource.sql.connection_failed` | Can't connect to the database at all. |
| `datasource.sql.query_failed` | The query itself failed — bad SQL, an unsupported column type (see [SQL Source Scripts](SQL-Source-Scripts)), a constraint violation, etc. |
| `datasource.sql.not_found` | `cardinality: "one"`, zero rows returned. |
| `datasource.http.timeout` | The HTTP request itself couldn't complete (DNS, connection refused, actually timed out — anything network-level). |
| `datasource.http.not_found` | The upstream responded `404` specifically. |
| `datasource.http.upstream_error` | Any other non-2xx upstream status, a non-JSON body, a `responsePath` that didn't resolve, or an HTTP source config/auth problem. |
| `auth.invalid_credentials` | A security verifier ran successfully but the credential was wrong/missing/inactive (`validIf` evaluated `false`, or zero rows for a SQL verifier). |
| `auth.verifier_unavailable` | The verifier's *own* datasource is broken (not the caller's fault). |
| `unexpected.error` | Everything else — always present in the merged registry even with an empty `config/errors/` directory; this is the true catch-all fallback. |

There is no `validation.missing_parameter`/`validation.invalid_type` in practice — those were planned alongside request validation, which isn't wired into request handling (see [Server Config](Server-Json)).

**`datasource.sql.constraint_violation` is another one to watch for**: `frogs generate` scaffolds it into every fresh `core.json` (`{ "httpStatus": 409, "exposeDetail": true }`), but nothing in the actual classifier ever produces it — a real constraint violation classifies as the same `datasource.sql.query_failed` as any other bad query. It's scaffolded but unreachable; don't expect a `409` from a unique-key violation unless you add classification logic yourself.

## Conflict rule

Two files in `config/errors/` defining the **same code with different values** is a **startup error** — the server refuses to start and names both files and the conflicting key. An identical duplicate (same code, same values, in two files) is allowed, just logged as a harmless warning. Merging is never silently last-file-wins.

## Overrides

Only a **global** override exists: edit the code's definition directly, or add a new file to `config/errors/` (subject to the same conflict rule above). **There is no per-endpoint `errorOverrides` field** — the design doc describes one; it was never implemented. If you want a specific endpoint's failures to behave differently, use that source's own `onError` (see [Endpoint Mapping Files](Endpoint-Mapping-Files)) to override just the HTTP status, not the whole classification.

## Discovering unlisted errors (`debugMode` only)

In `debugMode`, an error code with **no matching entry anywhere in the merged registry** is logged at `WARN` and appended to a separate, auto-managed scratch file — see [The Discovered-Errors File](Discovered-Errors-File) for what that file is and [Filling In Generated Files](Filling-In-Generated-Files) for the `frogs errors freeze` workflow that promotes entries out of it.

**In this codebase specifically, "unlisted" almost always means "you deleted or never added one of the fixed codes above," not a truly novel exception type** — the classification vocabulary is small and fixed, unlike the design doc's original framing (which imagined per-exception-type discovery like `datasource.sql.unknown:PoolTimedOut`). A code is either one of the ones listed above, or it's `unexpected.error` — there's no dynamic third category a real request can produce.
