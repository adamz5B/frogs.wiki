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
    "requestValidation": true
  },
  "autoMigrateEndpoints": true,
  "discoveredErrorsWarnThreshold": 20,
  "rateLimit": { "requestsPerSecond": 20, "burst": 40 },
  "tls": { "mode": "off", "manual": { "certPath": "config/cert.pem", "keyPath": "config/key.pem" } },
  "port": 8080,
  "apiRoot": ""
}
```

## `debugMode` (boolean, default `false`)

- `false` (production posture): error responses show only what the matching `config/errors/` entry's `exposeDetail` allows.
- `true`: the response `detail` field always shows the real underlying message, regardless of `exposeDetail`. Also the trigger for observe-react error discovery — see [Error Registry](Error-Registry).

There is no per-endpoint `debugMode` override (the design doc describes one; it was never implemented) and no `stackTrace` field in the response — `debugMode` adds `detail`, not a full stack trace.

## `features`

Independently toggleable; none imply a deployment "mode."

| Feature | Default | What it does when on |
|---|---|---|
| `metrics` | `true` | Registers `/metrics` (Prometheus text format — request counts by status code, a latency histogram). |
| `readyzCheck` | `true` | Registers `/readyz`, which pings every configured SQL connection and reports unready if any can't be reached. |
| `requestCorrelation` | `true` | **Exists as a toggle but does nothing — it's currently always on regardless of this value.** The `X-Request-Id` correlation middleware is installed unconditionally; there's no code path anywhere that reads this flag to gate it. Every request gets an `X-Request-Id` (reused if the caller sent one) whether this is `true` or `false`. |
| `rateLimiting` | `false` | Applies the token-bucket limiter described by `rateLimit` below. |
| `serviceRegistry` | `false` | Reads `config/services.json` at all. Off means the file is never even loaded, regardless of whether it exists on disk. |
| `requestValidation` | `true` | **Exists as a toggle but does nothing yet.** No request-body/parameter validation against `openapi.yaml` is wired into request handling — this flag is reserved for a not-yet-built feature. |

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

**This is one global bucket for the whole process — not per-client, not per-endpoint.** The original design describes per-endpoint rate limiting; what actually shipped is a single shared limiter across every request the process handles, a deliberate simplification (fair per-client throttling needs real client-IP plumbing, which nothing in the server does today). Exceeding it returns `429` with a `Retry-After` header (seconds until at least one token is available again).

## `tls`

Only meaningful for `run`/`run_both` (API-role projects) — see [Filling In Generated Files](Filling-In-Generated-Files)'s Gotchas, or the root [`llms.txt`](https://github.com/adamz5B/frogs/blob/main/llms.txt), for the full field reference. Short version: `mode: "off"` (default) is unchanged plain HTTP; `mode: "manual"` serves real HTTPS from a `certPath`/`keyPath` PEM pair (relative to `api/`) via `rustls`. `mode: "acme"` is designed but not implemented — setting it is a config parse error, not a silent fallback.

## `port` (integer, default `8080`)

Which port `frogs run` binds. If this project also serves static content (`webserve.json` present too), this port wins over `webserve.json`'s own `port` field — one process, one listener.

## `apiRoot` (string, default `""`)

A URL prefix the whole API mounts under (e.g. `/api`) via a real router-level nest. Empty means unprefixed. Matters most when a project serves both an API and static content from one process, so the two sides don't collide on the same paths.
