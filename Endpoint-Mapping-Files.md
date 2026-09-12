# Endpoint Mapping Files — Full Reference

`api/datasources/endpoints/<path>/endpoint.<method>.json` — the file you actually edit. This page is the complete reference for every field it supports, exactly as implemented today. For a beginner walkthrough, see [Filling In Generated Files](Filling-In-Generated-Files); this page goes deeper, and calls out real limitations the walkthrough doesn't.

> **A note on scope.** The project's original design doc describes some capabilities that were never built, or that shipped differently than first planned. This page documents **only what actually works**, verified against the current source. Where the design doc says something different, it's called out explicitly so you don't go looking for a feature that doesn't exist.

## Top-level shape

```json
{
  "operationId": "getCarByVin",
  "security": "apiKeyAuth",
  "successStatus": 200,
  "sources": { "...": "..." },
  "response": { "...": "..." }
}
```

| Field | Type | Required | Notes |
|---|---|---|---|
| `operationId` | string | yes | For logging/traceability only. Path + method (not this) is the real identity. |
| `security` | string or absent | no | One scheme name from `security/schemes.json`. Absent = public. **Exactly one scheme** — not OpenAPI's full array-of-alternatives grammar. |
| `successStatus` | integer or absent | no | HTTP status for a successful response. Absent defaults to `200`. Validated at `frogs generate` time against the operation's own declared response codes in `openapi.yaml` — a mismatch is a startup-time error message, not silently accepted. |
| `sources` | object | no (defaults to `{}`) | Named datasource calls — see below. |
| `response` | object or array-shape | yes | Field mapping — see below. |
| `errorOverrides` | object or absent | no (defaults to `{}`) | Per-endpoint `httpStatus`/`exposeDetail` overrides, keyed by error-registry code. See [Error Registry](Error-Registry)'s "Overrides" section for the full behavior and precedence rules. |
| `debugMode` | boolean or absent | no | Overrides [server.json](Server-Json)'s global `debugMode` for just this endpoint — wins over the server-wide setting either way (`true` or `false`), for both `detail`-exposure and discovered-error recording. Absent means "use the server-wide setting." |
| `rateLimit` | object or absent | no | `{ "requestsPerSecond": ..., "burst": ... }` — this endpoint's own **additional** token bucket, on top of (never instead of) [server.json](Server-Json)'s global one. A request to this route must clear both. Either field alone falls back to the same defaults as the global `rateLimit` (`requestsPerSecond: 20`, `burst: 40`). Applies regardless of whether `features.rateLimiting` (the global bucket's own on/off switch) is enabled at all. |

Two fields the generator writes into a fresh stub: `_generated` (bool) and `_todo` (string, a note-to-self). **Unlike ordinary generated bookkeeping, these two are actually read at request time** — see "The `_generated: true` gate" below. Delete both once you've filled the file in (or just flip `_generated` to `false`).

## The `_generated: true` gate

While `_generated` is `true`, the server refuses to serve any real traffic for that endpoint — every request gets a `501` with `_todo`'s own text as `detail`, before security, request validation, or any source ever runs:

```json
{ "code": 501, "name": "endpoint.not_configured", "detail": "See endpoint.get.reference.json for available request/response fields. Fill in sources and map each response field to a source path." }
```

This runs *before* the security check, deliberately — a stub that's still mid-edit (a security scheme not wired up correctly yet, say) shouldn't produce a confusing auth error while you're actively filling it in. `detail` always shows, regardless of `debugMode`/`exposeDetail` — the whole point is telling you what to do next. The route itself is still registered and reachable (not a 404) — you get a clear, specific message instead of silence. Delete `_generated` (or set it to `false`) once the file is actually filled in; `frogs generate` never touches a hand-edited stub again, so nothing does this for you automatically.

A fresh stub's `response` is either an object of per-field `null`s (the operation has a response schema, none of its fields are mapped yet) or a bare top-level `null` (the operation has *no* response schema at all, e.g. a `200` with no `content`) — both parse cleanly and both reach the `501` gate above like any other stub.

## `sources`

A map of arbitrary names to a datasource call. The name is yours to choose — it's what you'll reference from `response` as `sources.<name>.<field>`.

```json
"sources": {
  "car": {
    "type": "sql",
    "connection": "vehicles_db",
    "script": "get_car_by_vin.sql",
    "cardinality": "one",
    "onError": 500,
    "optional": false,
    "parameters": [
      { "name": "vin", "from": "path.vin" }
    ]
  }
}
```

### `type`

Either `"sql"` (see [SQL Source Scripts](SQL-Source-Scripts)) or `"http"` (see [HTTP Source Files](HTTP-Source-Files)). No other source type exists — a plugin system (a hypothetical third `type`) was designed but never built.

### `connection` / `script` (sql) or `request` (http)

- `sql`: `connection` names an entry in `connections.json`; `script` is a filename under `api/datasources/sql/<connection>/`.
- `http`: `request` is a filename under `api/datasources/http/`.

### `cardinality`

`"one"` (default) or `"many"`.

- `"one"`: the source resolves to a single object (SQL: the first row; HTTP: the response body, possibly unwrapped via `responsePath`). Zero SQL rows classifies as `datasource.sql.not_found`.
- `"many"`: the source resolves to an array. For SQL, zero rows is a valid empty array, **not** a not-found error — that distinction (`"one"` = "no such single row" vs `"many"` = "empty list is fine") is deliberate.
- **`cardinality: "many"` works for `"type": "http"` too.** The (already `responsePath`-unwrapped, same as `"one"`) response body must actually be a JSON array — if it isn't, that's a clear `datasource.http.upstream_error` failure, not a silent empty list or a guess. No separate config knob for "where the array lives in the response": if it's the whole body, omit `responsePath`; if it's nested in an envelope (`{"data": {"items": [...]}}`), point `responsePath` at it, exactly like `"one"` already does for unwrapping an object.
- **Nested fan-out is supported as an opt-in mechanism** — a source can make one call per row of another `"many"` source (e.g. one HTTP pricing call per SQL row) via `allowNestedMany`. See "Nested fan-out" below for the full field reference.

### `onError` (optional integer)

Overrides the HTTP status returned when this **non-optional** source fails, regardless of what the error registry would otherwise pick for the classified code. Omit it to let the registry's `httpStatus` for that code decide (e.g. a not-found row naturally returns `404` if `config/errors/` classifies `datasource.sql.not_found` that way).

### `optional` (boolean, default `false`)

If `true`, a failure of this source doesn't fail the request — every `response` field reading from it becomes `null` instead. `onError` is meaningless when `optional: true` (there's no error response to apply a status to).

### Nested fan-out: `allowNestedMany` / `maxConcurrency` / `maxRows` / `rowTimeoutMs`

A source can make **one call per row** of another `"many"`-cardinality source — e.g. one HTTP pricing call per row of a SQL `cars` query — instead of one call total. Opt in per source:

```json
"sources": {
  "cars": {
    "type": "sql",
    "connection": "vehicles_db",
    "script": "list_cars.sql",
    "cardinality": "many"
  },
  "pricing": {
    "type": "http",
    "request": "get_price.json",
    "allowNestedMany": true,
    "maxConcurrency": 3,
    "maxRows": 200,
    "rowTimeoutMs": 15000,
    "parameters": [
      { "name": "vin", "from": "sources.cars[].vin" }
    ]
  }
}
```

- **The parent is identified implicitly** — whichever `"many"` source a nested-many source's own `parameters` reference via the bracket form `sources.<parent>[].<field>` (not the ordinary dot-path form). Exactly one distinct parent is allowed; the parent must itself be `cardinality: "many"` and must **not** itself be nested-many — one level of fan-out only, no chains.
- **`sources.<parent>[].<field>` is legal only inside a nested-many source's own `parameters`.** It binds the *current row* being processed, not the parent's whole array — a config-time rejection, not a silent `null`, if used anywhere else (a response field, an ordinary source's parameters, or on a source that isn't itself `allowNestedMany: true`). This is a different position for the same bracket syntax the "Array-of-one-field shorthand" section above uses on the `response` side — same `[]` marker, opposite side of the resolve/respond boundary.
- **`maxRows` is a hard, required ceiling on the parent's row count**, checked *before any per-row call is made*. If the parent resolves to more rows than `maxRows`, the nested-many source fails closed with `datasource.nested_many.row_limit_exceeded` — `optional: true` turns that into every row's field being `null` with **zero calls issued**; `optional: false` (default) fails the whole request. There is no truncate-to-first-N behavior — a partial fan-out is never silently returned as if it were complete.
- **`maxConcurrency` is a hard, required ceiling on in-flight per-row calls at once** (not total volume — that's what `maxRows` is for). For a SQL-backed nested-many source it's additionally capped relative to that connection's real pool size (small — e.g. 3 at this project's default pool size of 5), since the pool is shared server-wide across every route using that connection, not owned by one endpoint.
- **`rowTimeoutMs`** (optional, default `30000`, capped at `300000`) bounds how long a single row's own call may run — a timeout classifies as `datasource.nested_many.row_timed_out` and is handled exactly like any other per-row failure (see below), so one slow row can't hold a `maxConcurrency` slot (or a SQL pool connection) indefinitely.
- **Per-row failures reuse the source's own `optional`/`onError`, scoped to that row**: `optional: true` ⇒ that row's field is `null`, other rows still proceed; `optional: false` ⇒ the first row to fail (not necessarily the first row in array order, since rows run concurrently) fails the whole request.
- **The result merges into the parent's own rows**, under this source's own name, read like any ordinary bare `items` field — e.g. `pricing` above merges each car row into `{ "vin": "...", "pricing": { "amount": ... } }`, mapped in `response.items` as `"price": "pricing.amount"` with no special syntax at all. The nested-many source itself never gets its own top-level `sources.<name>` entry — only the parent's entry is rewritten.
- **A `*.test.json` mock for a nested-many source applies identically to every row** — there's no per-row mock addressing. The `maxRows` rejection can still be tested by mocking only the *parent* with more rows than `maxRows` allows. `frogs test record` captures row `0`'s own real result as the mock (an approximation, not a guarantee of matching live concurrent behavior).

### `parameters`

A list of `{ "name": "...", "from": "...", "type": "scalar" | "array", "default": ..., "min": ..., "max": ... }` (`type` defaults to `"scalar"`; `default`/`min`/`max` are all optional integers, off by default — see "Numeric clamping" below).

**Valid `from` prefixes** — this is the complete list, nothing else works:

| Prefix | Reads | Nested paths? |
|---|---|---|
| `path.<name>` | A path parameter, e.g. `path.vin`. Always a string. | n/a — path segments are flat |
| `query.<name>` | A query parameter. Always a string. | n/a |
| `body.<field>` | A field in the JSON request body. | **Yes** — `body.owner.name` walks arbitrarily deep. |
| `body` (bare, no dot) | The whole request body. | — |
| `context.transactionId` | One UUID generated per incoming request (reusing the correlation-ID mechanism), shared by every source in that request. | — |
| `header.<name>` | The caller's own request header, matched case-insensitively. Absent header → `null`, not an error. | n/a |

**`sources.<name>` / `sources.<name>.<field...>`** chains one source's already-resolved output into another source's own parameter — e.g. "look up a car by maker/model, then use its VIN to call a pricing API," exactly `cars-demo`'s real `/cars` endpoint. Same as a `response` field's own dot-path (see below), a chained parameter supports arbitrary nesting: `sources.pricing.seller.name` walks as deep as the resolved JSON actually goes.

**`sources.<name>[].<field...>`** (bracket form) is a distinct, separate case reserved for a nested-many source's own parameters — it binds the *current row* of a `"many"` parent, one call per row, instead of the parent's whole resolved value. See "Nested fan-out" above; this bracket form is a config-time error anywhere else.

- **Dependency order is automatic.** A source referencing another via `sources.*` has that dependency resolved first, regardless of which order they're declared in `sources` — you don't need to list them in dependency order.
- **A cycle (two sources depending on each other, directly or transitively) is a clear config-time failure**, not a hang — the request fails outright rather than looping or silently picking an order.
- **Chaining off an `optional` source that failed** resolves to `null`, the same as any other unresolvable `from` — it doesn't fail the dependent source, it just hands it a null parameter.
- **Chaining off a *non-optional* source that failed** never actually happens — a non-optional failure already fails the whole request before any dependent source gets a chance to run.
- **A mocked dependency still counts as resolved** — in a `*.test.json` case, a source chaining off a mocked value receives the mock's substituted value, not a real one.

`type: "array"` marks a parameter as array-shaped. It doesn't change how the value is *resolved* — it changes how it's *consumed* by the SQL/HTTP layer once bound. See [SQL Source Scripts](SQL-Source-Scripts) and [HTTP Source Files](HTTP-Source-Files) for exactly what happens with each.

#### Numeric clamping: `default`/`min`/`max`

General-purpose, not pagination-specific, but the obvious use is a caller-supplied `limit`/`offset`:

```json
{ "name": "limit", "from": "query.limit", "default": 20, "min": 0, "max": 100 }
```

Declaring **any one** of the three switches this parameter into numeric mode: the resolved value (normally raw text for a `path.`/`query.` parameter) is parsed as an integer — `default` fills in for a missing or unparseable value — then clamped into `[min, max]`, and binds as a real `SqlValue` integer, not text, sidestepping the usual "path/query params always bind as text" gotcha for this one parameter. Leave all three off and a parameter is completely unaffected, resolved exactly as it always was.

## `response`

Two possible top-level shapes.

### Plain object (the common case)

A map of output field name → mapping. Each mapping is either a plain string (a dot-path) or a detailed object with formatting options.

```json
"response": {
  "vin": "sources.car.vin",
  "year": { "from": "sources.car.year", "format": "integer" }
}
```

**The dot-path grammar is `sources.<sourceName>.<fieldName...>`** — `sourceName` is always the first segment after `sources.`, and everything after it walks as deep as the resolved value actually goes: `"sources.car.owner.name"` reads `car`'s own `owner` field, then `owner`'s own `name` field, same as `parameters[].from: "body.*"` already does for request-side binding. A path partway through a value that isn't an object (or a field that doesn't exist at all) resolves to `null`, not an error — same "absent, not a crash" posture as everywhere else in this format.

### Detailed field object

```json
{ "from": "sources.pricing.amount", "format": "decimal", "precision": 2 }
```

| Field | Type | Applies to | Behavior |
|---|---|---|---|
| `from` | string | all | The `sources.<name>.<field>` dot-path (see limitation above). |
| `format` | `"integer"` \| `"decimal"` \| `"boolean"` \| `"date-time"` \| `"date"` \| `"string"` | — | See the exact coercion rules below. |
| `precision` | integer | `"decimal"` only | Decimal places to round to. Defaults to `2` if omitted. |
| `sourceFormat` | `"unix-seconds"` \| `"unix-millis"` \| `"rfc3339"` | `"date-time"`/`"date"` only | How to interpret the *raw* value before normalizing. Defaults to `"rfc3339"` (parses the value as an RFC 3339 string) if omitted. |
| `trim` / `uppercase` / `lowercase` | boolean | any string result | Applied *after* `format`, in that order if more than one is set. Silently does nothing to a non-string value. |

Any field is optional except `from`. Unrecognized keys are silently ignored — this is a small, fixed vocabulary, not extensible.

**`null` always passes straight through `format` untouched**, regardless of what `format` says — there's nothing to coerce.

**Exact coercion behavior per `format` value:**

- **`"integer"`**: a JSON number truncates toward zero if it has a fractional part (`2003.7` → `2003`, not rounded). A string is parsed as an integer (`"42"` → `42`); a non-numeric string becomes `null`. A boolean becomes `0`/`1`.
- **`"decimal"`**: rounds a number (or a numeric string) to `precision` decimal places using standard rounding. A non-numeric value becomes `null`.
- **`"boolean"`**: a real boolean passes through. A number is truthy unless exactly `0`. A string matches (case-insensitively, trimmed) `"true"`, `"1"`, or `"yes"` → `true`, anything else → `false`. Anything else passes through unchanged.
- **`"date-time"`** / **`"date"`**: interprets the raw value per `sourceFormat`, then normalizes to RFC 3339 (`"date-time"`) or just the date part, `YYYY-MM-DD` (`"date"`). `"unix-seconds"`/`"unix-millis"` expect a number (epoch seconds/milliseconds); `"rfc3339"` (the default) expects a string already in an RFC 3339-compatible form (exactly what a SQL `TIMESTAMP`/`TIMESTAMPTZ` column already decodes to — see [SQL Source Scripts](SQL-Source-Scripts)). A value that doesn't parse under the given interpretation becomes `null`, not an error.
- **`"string"`**: a no-op passthrough — behaves identically to omitting `format` entirely. Its only purpose is letting you write an explicit, self-documenting `format` value alongside `trim`/`uppercase`/`lowercase` rather than leaving `format` off.
- **No `format` at all**: the resolved value passes through as-is, whatever JSON type the source produced it as.

**Explicitly not supported: locale-aware formatting.** Formatters normalize (ISO 8601 dates, plain decimal numbers) — they never localize. Locale/currency/date-display formatting is left entirely to the frontend.

### Array output — `cardinality: "many"` sources

Either the *whole* response, or *one field within it*, can be an array built from a `"many"` source's rows:

```json
"response": {
  "type": "array",
  "source": "sources.cars",
  "items": {
    "vin": "vin",
    "model": "model",
    "year": { "from": "year", "format": "integer" }
  }
}
```

or nested as one field among others (a `{ items, total }`-style envelope):

```json
"response": {
  "items": {
    "type": "array",
    "source": "sources.cars",
    "items": { "vin": "vin", "model": "model" }
  },
  "total": "sources.carsCount.total"
}
```

Key rules, verified against the actual resolver:

- **`source` is the source's whole name path — `"sources.cars"`, exactly two segments.** `array.source` itself doesn't take a bracket suffix — see "Array-of-one-field shorthand" below for the bracket form's actual position.
- **`items`' own field paths are bare column/field names — `"vin"`, not `"sources.cars.vin"` or `"cars.vin"`.** `source` already establishes which row-shaped value each field is read from; `items` is evaluated once per row.
- An `items` field can itself be a detailed object (`{ "from": "...", "format": "..." }`) with the exact same formatting rules as above — `from` here is just the bare column name, though.
- **A nested array inside `items` (many-depends-on-many, fan-out within a row) is not supported** — it always resolves to `null`.
- If `source` doesn't resolve to a real array at all (the named source doesn't exist, is `cardinality: "one"`, or is `optional` and failed), the result is an **empty array**, not an error or `null`.
- **Pagination is not a built-in concept.** `limit`/`offset`/`cursor` are ordinary parameters you forward into your own SQL `LIMIT`/`OFFSET` via `parameters[].from: "query.limit"` — no cursor encoding, page tokens, or `Link`/`X-Total-Count` header conventions. `default`/`min`/`max` clamping (see `parameters` above) is the one general-purpose safety net provided, so an unbounded `limit` doesn't have to reach your SQL script unguarded.

### Array-of-one-field shorthand: `sources.<name>[].<field>`

The original design doc's own bracket syntax — a distinct capability from `array.source` + `items` above, not just alternate syntax for it. Instead of building an array of *objects* (one per row), this builds an array of just *one field*, usable as an ordinary response field's value — a plain string, or the `from` of a detailed object:

```json
"response": {
  "vins": "sources.cars[].vin",
  "years": { "from": "sources.cars[].year", "format": "integer" }
}
```

Given a `cars` `cardinality: "many"` source with two rows, `vins` comes back as `["1HGCM82633A004352", "5YJ3E1EA..."]` — not `[{"vin": "..."}, {"vin": "..."}]`. Rules:

- **`<field>` can itself be nested** — `sources.cars[].owner.name` walks each row's own `owner.name`, same arbitrary-depth support the ordinary `sources.<name>.<field>` dot-path has.
- **`format`/`trim`/`uppercase`/`lowercase` (via the detailed object form) apply per-element**, not to the array as a whole — each row's own value is formatted independently.
- **If the named source isn't actually an array** (doesn't exist, is `cardinality: "one"`, or is `optional` and failed), the result is an **empty array**, the same degrade-gracefully posture `array.source` has.
- This only works as an ordinary response field's value (top-level, or nested inside an object response) — not inside `items` (whose own field paths are bare row-relative names, a different namespace entirely) and not as `array.source`'s own value.

## What's designed but doesn't exist

To be explicit about the gap between the original design doc and what's actually here, since it's easy to read the doc and assume these work:

- No plugin source type.
