# HTTP Source Files

`api/datasources/http/<name>.json` — one file per source that declares `"type": "http"`. Never auto-created; you write these.

## Full field reference

```json
{
  "method": "GET",
  "url": "https://pricing.example.com/api/v1/vehicles/{{vin}}/price",
  "body": { "vin": "{{vin}}" },
  "auth": { "type": "bearer", "tokenEnv": "PRICING_API_KEY" },
  "timeoutMs": 3000,
  "responsePath": "data"
}
```

| Field | Type | Required | Default |
|---|---|---|---|
| `method` | string | yes | — |
| `url` | string | yes | — |
| `body` | any JSON value, or absent | no | absent |
| `auth` | object, or absent | no | absent (no auth applied) |
| `timeoutMs` | integer | no | `5000` |
| `responsePath` | string, or absent | no | absent (whole response body used as-is) |

## Templating: `{{param}}`

Any `{{name}}` in `url` or `body` substitutes the resolved value of a parameter named `name` in this source's own `parameters` list. This is plain text substitution — not JSON-aware — so it works the same whether the surrounding template is a URL string or a value inside a JSON body object.

**Encoding differs by context, and this matters for correctness:**

- **In `url`**, every substituted value is **percent-encoded** — `&`, `=`, `#`, `/`, `?` and anything else outside the URL-safe unreserved set gets escaped. This is a real security property, not incidental: it's what stops a caller-controlled value (say, a header bound into a verifier's introspection URL) from injecting an extra `&admin=true` query parameter into the outbound request. You cannot opt out of this for an ordinary parameter.
- **The one exception**: a `{{services.<name>}}` placeholder (see below) is passed through **unencoded**, since it's a trusted, server-operator-authored base URL, not caller input — encoding it would mangle its own `://` and `:<port>`.
- **In `body`**, substituted values are inserted verbatim (no encoding) — they're going into a JSON value, not a URL component, so percent-encoding would corrupt rather than protect them.

An unresolvable `{{name}}` (a parameter that failed to bind, or a typo) silently substitutes an empty string — not an error.

## Service registry references

If `config/services.json` is populated and `features.serviceRegistry` is on, `{{services.<name>}}` resolves to that entry's base URL, usable anywhere an ordinary `{{param}}` is:

```json
{ "url": "{{services.pricing}}/api/v1/vehicles/{{vin}}/price" }
```

See the [Server Config](Server-Json) page for the registry itself.

## `body`

- **Omit it entirely** for a `GET`-style read call — no `Content-Type` header is added, no body is sent.
- **A JSON object/array template**: every string leaf is templated the same way `url` is (verbatim substitution, see above). `Content-Type: application/json` is set automatically whenever `body` is present.
- **A bare string, `"body": "{{items}}"`** (the *whole* body is exactly one parameter's value): if — and only if — that parameter was declared `"type": "array"` in the endpoint file's `parameters` list, the target receives the **real JSON array/object structure**, not a quoted string of it. This is the mechanism for passing an array-shaped request-body field straight through to an upstream API. If the named parameter isn't actually array-typed, this form is skipped and the string is templated normally instead (producing a JSON string value, not a real array). **If the parameter *is* array-typed but its resolved value doesn't actually parse as JSON** (e.g. it came from `path.*`/`query.*`, which are always plain strings), this silently falls back to sending it as a plain JSON string too — not an error. Only give a parameter `"type": "array"` when its actual resolved value is already array/object-shaped (typically from `body.*`).

## `auth`

Four types, `"type"` field selects which:

| `type` | Fields | Behavior |
|---|---|---|
| `"bearer"` | `tokenEnv` | Sends `Authorization: Bearer <value of that env var>`. |
| `"apiKey"` | `headerName`, `valueEnv` | Sends a header named `headerName` with the value of `valueEnv`. |
| `"basic"` | `userEnv`, `passwordEnv` | Standard HTTP Basic auth using those two env vars. |
| `"forward"` | `header` | Passes the *caller's own* request header through unchanged, under the same name, to the upstream call. See below. |

Every credential except `"forward"` is referenced by **environment variable name**, never inlined — this is what keeps datasource files safe to commit. If a named env var isn't set at request time, the request fails before it's ever sent (a clear auth error, not a request sent with an empty credential).

`"forward"` is a proxy-style "call the upstream as the same caller who hit us" pattern rather than a service credential lookup — `header` names the inbound header to read (e.g. `"Authorization"`), matched case-insensitively, and it's sent to the upstream under that exact same header name. **If the caller didn't send that header at all, the request fails with a clear auth error before it's ever sent** — same posture as a missing env var for the other three auth types, not a request silently sent with no auth.

## `responsePath`

Unwraps a nested envelope before your `response` mapping sees it:

```json
{ "responsePath": "data" }
```

For a response body `{"data": {"amount": 100}}`, sources downstream see `{"amount": 100}` directly. A `responsePath` that doesn't actually exist in the real response is an error (`datasource.http.upstream_error`-classified), not a silent `null`.

## Failure classification

An HTTP source's failures classify into a small fixed set of codes (configurable in `config/errors/`, see [Error Registry](Error-Registry)) — this is the *complete* mapping, not an example subset:

| What happened | Code |
|---|---|
| The request itself couldn't complete — DNS failure, connection refused, timed out, etc. (despite the code's name, this covers every network-level failure, not just a slow response) | `datasource.http.timeout` |
| The upstream responded with `404` | `datasource.http.not_found` |
| The upstream responded with any other non-2xx status | `datasource.http.upstream_error` |
| The response body wasn't valid JSON | `datasource.http.upstream_error` |
| `responsePath` didn't resolve in the real response | `datasource.http.upstream_error` |
| An invalid `method` string, or an `auth` failure (missing env var, or `"forward"` with no matching caller header) | `datasource.http.upstream_error` |

None of this needs configuring per source — it's the same classification logic every HTTP source shares.
