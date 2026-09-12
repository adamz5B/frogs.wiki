# `config/server.json`

`api/config/server.json` — global settings for an API-role project. Every field is optional in the file itself; a missing file gets these exact defaults. `frogs generate` writes it with defaults on first run.

```json
{
  "debugMode": false,
  "features": {
    "metrics": true,
    "readyzCheck": true,
    "requestCorrelation": true,
    "rateLimiting": false,
    "serviceRegistry": false,
    "requestValidation": true,
    "cors": false
  },
  "autoMigrateEndpoints": true,
  "discoveredErrorsWarnThreshold": 20,
  "rateLimit": { "requestsPerSecond": 20, "burst": 40 },
  "cors": { "allowedOrigins": [] },
  "docsUi": { "mode": "off" },
  "tls": { "mode": "off", "manual": { "certPath": "config/cert.pem", "keyPath": "config/key.pem" } },
  "port": 8080,
  "apiRoot": ""
}
```

## `debugMode` (boolean, default `false`)

- `false` (production posture): error responses show only what the matching `config/errors/` entry's `exposeDetail` allows.
- `true`: the response `detail` field always shows the real underlying message, regardless of `exposeDetail`. Also the trigger for observe-react error discovery — see [Error Registry](Error-Registry).

This is the server-wide default — an individual `endpoint.<method>.json` can override it with its own top-level `"debugMode": true`/`false` (see [Endpoint Mapping Files](Endpoint-Mapping-Files)), which wins for every request that endpoint handles regardless of what this file says. Governs both the `detail`-exposure behavior above and discovered-error recording (an unclassified code is only recorded when the *effective* `debugMode` — this endpoint's own override if it set one, otherwise this file's value — is on). No `stackTrace` field in the response either way — `debugMode` adds `detail`, not a full stack trace.

## `features`

Independently toggleable; none imply a deployment "mode."

| Feature | Default | What it does when on |
|---|---|---|
| `metrics` | `true` | Registers `/metrics` (Prometheus text format — request counts by status code, a latency histogram). |
| `readyzCheck` | `true` | Registers `/readyz`, which pings every configured SQL connection and reports unready if any can't be reached. |
| `requestCorrelation` | `true` | Every request gets an `X-Request-Id` (reused if the caller sent one, otherwise a fresh UUID), echoed back in the response and tagging every log line for that request via a tracing span. Setting this `false` genuinely disables it — no header, no span, and `context.transactionId` (see [Endpoint Mapping Files](Endpoint-Mapping-Files)) falls back to an empty string for every source in that request instead of a shared per-request ID. |
| `rateLimiting` | `false` | Applies the token-bucket limiter described by `rateLimit` below. |
| `serviceRegistry` | `false` | Reads `config/services.json` at all. Off means the file is never even loaded, regardless of whether it exists on disk. |
| `requestValidation` | `true` | Checks every incoming request's path/query/header parameters and JSON body against `openapi.yaml`'s own declared shape — required parameters present, values parsing as their declared type, and the body's required properties present with matching types (recursively through nested objects and arrays). Runs **after** the security check (an unauthorized caller never learns anything about a request's shape) and **before** any source runs. A failure returns `400` with `validation.missing_parameter` or `validation.invalid_type`. See [Request Validation](Request-Validation) for the full behavior and its real limits. |
| `cors` | `false` | Adds CORS response headers per the `cors` block below, and answers `OPTIONS` preflight requests directly instead of routing them. Off by default — unlike the other on-by-default features, opening up cross-origin access is a real decision an operator should make explicitly, not something that starts working the moment a project is generated. |

`/healthz` is **not** gated by any feature flag — it's always on.

## `autoMigrateEndpoints` (boolean, default `true`)

Controls whether `frogs generate` automatically structurally-merges an existing hand-edited stub's `response` mapping when the OpenAPI schema drifts, versus only warning and leaving the stub untouched. See [Filling In Generated Files](Filling-In-Generated-Files).

## `discoveredErrorsWarnThreshold` (integer, default `20`)

How many entries in `config/errors.discovered.json` trigger a startup warning log line. Only relevant with `debugMode: true` (that's the only way the file grows at all). See [Error Registry](Error-Registry).

## `rateLimit`

Only read when `features.rateLimiting` is `true`.

| Field | Default | Meaning |
|---|---|---|
| `requestsPerSecond` | `20` | Token-bucket refill rate. |
| `burst` | `40` | Starting/maximum tokens — how much of a sudden spike the bucket absorbs before throttling kicks in. |

**This is one global bucket for the whole process, shared by every request — still not per-client.** Fair per-client throttling needs real client-IP plumbing, which nothing in the server does today. Exceeding it returns `429` with a `Retry-After` header (seconds until at least one token is available again).

An individual endpoint can layer its **own, additional** bucket on top with a top-level `"rateLimit": { "requestsPerSecond": ..., "burst": ... }` in its `endpoint.<method>.json` (see [Endpoint Mapping Files](Endpoint-Mapping-Files)) — a request to that route must clear **both** the global bucket above and its own, not one or the other. There's no way for a per-endpoint override to *replace* or opt an endpoint out of the global bucket; it can only add a second, independent one.

## `cors`

Only read when `features.cors` is `true`.

| Field | Default | Meaning |
|---|---|---|
| `allowedOrigins` | `[]` | Exact origins allowed to make cross-origin requests (e.g. `"https://app.example.com"`). A literal `"*"` entry means "any origin" instead of an exact list. |

Every response the allowlist matches gets `Access-Control-Allow-Origin` echoing that origin back (or `*` for the wildcard case); `Access-Control-Allow-Methods`/`Access-Control-Allow-Headers` mirror whatever the request itself asked for, since the server doesn't know an individual endpoint's exact method/header shape in advance. `OPTIONS` preflight requests carrying `Access-Control-Request-Method` are answered directly by this layer and never reach routing at all. This is the *outermost* of every optional middleware layer — a request rejected by rate limiting or a request-validation/security failure still gets CORS headers on its error response, since a browser hides a response from calling JS entirely when they're missing, regardless of status code.

`features.cors: true` with an empty `allowedOrigins` (the default) is a valid but inert combination — the feature is on, but no origin matches anything, so no response ever gets a CORS header. `frogs run` logs a warning in that case, since it's more likely a forgotten config step than an intentional choice.

There's no credentialed-CORS support (`Access-Control-Allow-Credentials`) — frogs' security schemes are all header-based (API key, bearer token, basic auth), never cookies, so nothing in the design needs it.

## `docsUi`

Not a `features` toggle like the others above — modeled as its own mode, the same shape as `tls.mode`, since "off" is already one of the three possible values.

| Field | Default | Meaning |
|---|---|---|
| `mode` | `"off"` | `"off"` — the console's routes aren't even registered, not just hidden. `"localhost"` — registered, but only requests from the real loopback TCP peer are admitted (everyone else gets `403`). `"public"` — registered with no gating at all. |
| `path` | `"docs"` | The path segment the console mounts under — `"docs"` by default (`/docs`), but renameable (e.g. `"internal-api-docs"`). Leading/trailing slashes and a blank value are tolerated the same lenient way `apiRoot` is; a blank value falls back to `"docs"` rather than mounting at the API root itself. |

`"localhost"` checks the actual connecting socket's address, not any client-controlled header (`X-Forwarded-For`, `Host`, etc. can't spoof it) — but for exactly that reason, it's **not proxy-aware**: behind a reverse proxy, every request's peer is the proxy itself, so `localhost` mode would only ever admit the proxy, never the real remote client. Same limitation `rateLimit`'s global (not per-client) bucket already has, for the same underlying reason — no `X-Forwarded-For` plumbing exists in this server today.

`/<path>` serves the real console — a single embedded HTML/CSS/vanilla-JS page (no framework, no CDN, nothing loaded from anywhere but the compiled binary): a sidebar listing every operation from `openapi.yaml`, and a detail pane per operation with input fields for its path/query/header parameters, a JSON-editable request body (pre-filled with a best-effort example generated from the schema), a credential field when the operation is protected and its verifier reads from a header, a **"Try it out"** button that fires a real request at the running server and renders the response inline, and — when a matching endpoint file exists — a **Configuration** panel showing that endpoint's own sanitized `sources`/response mapping. The page derives both the API's own `apiRoot` prefix *and* its own `path` purely from its current URL (strip the page's own last path segment for the former, use the page's own full path for the latter) rather than needing anything templated in by the server, so the file is a byte-for-byte constant regardless of either setting.

**`/<path>/operations.json`** (gated identically to the page itself): a structural summary of every `openapi.yaml` operation — method, path, `operationId`, parameters (name/location/required/type), request body schema, declared success status codes, and, for a protected operation, which security scheme guards it and (when derivable) which *header name* a caller must set to authenticate.

```json
{
  "operations": [
    {
      "method": "GET",
      "path": "/cars/{id}",
      "operationId": "getCar",
      "parameters": [{ "name": "id", "in": "path", "required": true, "type": "string" }],
      "requestBody": { "required": true, "schema": { "type": "object", "properties": { "note": { "type": "string" } } } },
      "successStatusCodes": [200],
      "security": { "scheme": "apiKeyAuth", "header": "X-Api-Key" }
    }
  ],
  "componentSchemas": {}
}
```

`security.header` is only ever a header *name* — resolved from the guarding verifier's own `parameters` (whichever one reads `header.<name>`, the same lookup [Security Files](Security-Files) verifiers themselves use) — never a value. This is safe by construction, not just by omission: neither `security/schemes.json` nor a verifier file nor an HTTP source's `HttpAuth` ever stores a real secret anywhere in project config, only env-var *names* the process resolves at request time, so there's nothing sensitive in this payload to redact. `security` is `null` when an operation has no `security:` requirement; `security.header` is `null` when the scheme's verifier doesn't read from a header at all (e.g. checks a body field, or `context.transactionId`) — the console then just shows "protected (scheme name)" with no specific field to render. `componentSchemas` is the raw `components/schemas` object (`$ref`s included, unresolved) alongside the operations, so a client can resolve them itself.

**`/<path>/endpoints.json`** (gated identically): every discovered endpoint file's own sanitized `sources`/response mapping — the frogs-specific detail no generic OpenAPI viewer could show. Built through an explicit allowlist (`endpoint::docs_summary`), not a raw dump of the parsed file:

```json
{
  "endpoints": [
    {
      "method": "GET",
      "path": "/cars/{id}",
      "operationId": "getCar",
      "generated": false,
      "sources": {
        "car": {
          "type": "sql",
          "connection": "vehicles_db",
          "script": "SELECT * FROM cars WHERE id = :id",
          "cardinality": "one",
          "onError": null,
          "optional": false,
          "parameters": [{ "name": "id", "from": "path.id", "type": "scalar", "default": null, "min": null, "max": null }]
        }
      },
      "response": {
        "kind": "fields",
        "fields": {
          "vin": { "from": "sources.car.vin" },
          "make": { "from": "sources.car.make", "format": null, "precision": null, "sourceFormat": null, "trim": false, "uppercase": true, "lowercase": false }
        }
      }
    }
  ]
}
```

A SQL source's `connection`/`script` are shown in full (query text, not a credential — this project's schema never stores a real secret *value* anywhere, only env-var *names*, per `security.header` above); an HTTP source shows only its `request` filename — the referenced `datasources/http/<file>.json` is deliberately **not** resolved and inlined here, keeping this pass's file I/O to exactly the endpoint files themselves. `generated: true` flags an unedited `frogs generate` stub (the console shows a "stub — not yet implemented" badge for these). An endpoint file that fails to parse is silently skipped from this list, same graceful-degradation posture as route registration itself.

## `tls`

Only meaningful for `run`/`run_both` (API-role projects) — see [Filling In Generated Files](Filling-In-Generated-Files)'s Gotchas, or the root [`llms.txt`](https://github.com/adamz5B/frogs/blob/main/llms.txt), for the full field reference. Short version: `mode: "off"` (default) is unchanged plain HTTP; `mode: "manual"` serves real HTTPS from a `certPath`/`keyPath` PEM pair (relative to `api/`) via `rustls`. `mode: "acme"` is designed but not implemented — setting it is a config parse error, not a silent fallback.

## `port` (integer, default `8080`)

Which port `frogs run` binds. If this project also serves static content (`webserve.json` present too), this port wins over `webserve.json`'s own `port` field — one process, one listener.

## `apiRoot` (string, default `""`)

A URL prefix the whole API mounts under (e.g. `/api`) via a real router-level nest. Empty means unprefixed. Matters most when a project serves both an API and static content from one process, so the two sides don't collide on the same paths.
