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

Two fields the generator writes into a fresh stub that are **not read by the server at all** and safe to delete once you've filled the file in: `_generated` (bool) and `_todo` (string, a note-to-self).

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
- **`cardinality: "many"` is not supported for `"type": "http"` at all.** Declaring it is a config error at request time (`datasource.http` sources only ever resolve one JSON body). If you need a list from an HTTP API, that API's own response is already whatever shape it is — map it as `"one"` and let `responsePath` point at the array if needed... but see the response-mapping section below for why an HTTP `"many"` array still can't currently be turned into a `cardinality: "many"`-style array response the same way a SQL source can.
- **Nested fan-out is not supported.** The design doc describes an opt-in `allowNestedMany`/`maxConcurrency` mechanism for a `"many"` source depending on another `"many"` source's rows (e.g. one HTTP pricing call per SQL row). This was never implemented. There is no way today to make N outbound calls, one per row of an earlier source.

### `onError` (optional integer)

Overrides the HTTP status returned when this **non-optional** source fails, regardless of what the error registry would otherwise pick for the classified code. Omit it to let the registry's `httpStatus` for that code decide (e.g. a not-found row naturally returns `404` if `config/errors/` classifies `datasource.sql.not_found` that way).

### `optional` (boolean, default `false`)

If `true`, a failure of this source doesn't fail the request — every `response` field reading from it becomes `null` instead. `onError` is meaningless when `optional: true` (there's no error response to apply a status to).

### `parameters`

A list of `{ "name": "...", "from": "...", "type": "scalar" | "array" }` (`type` defaults to `"scalar"`).

**Valid `from` prefixes** — this is the complete list, nothing else works:

| Prefix | Reads | Nested paths? |
|---|---|---|
| `path.<name>` | A path parameter, e.g. `path.vin`. Always a string. | n/a — path segments are flat |
| `query.<name>` | A query parameter. Always a string. | n/a |
| `body.<field>` | A field in the JSON request body. | **Yes** — `body.owner.name` walks arbitrarily deep. |
| `body` (bare, no dot) | The whole request body. | — |
| `context.transactionId` | One UUID generated per incoming request (reusing the correlation-ID mechanism), shared by every source in that request. | — |

**What's *not* valid**, even though you might expect it from the examples elsewhere in this project's own `docs/` folder:

- **`header.<name>` does not work here.** Only security verifiers can read caller headers (`security/verifiers/*.json`'s own `parameters`) — an ordinary endpoint source has no way to bind a request header.
- **`sources.<name>.<field>` does not work here.** You cannot chain one source's resolved output into another source's own parameters (e.g. "look up a VIN, then use it to call a pricing API"), even though this is a real, documented capability in the original design and appears in the shipped `cars-demo` example itself. **This is a live bug in that example** — `cars-demo`'s `/cars` (search by maker/model) endpoint has a `pricing` source with `"from": "sources.car.vin"`, which silently resolves to `null` on every real request; pricing degrades to `null` every single time because that source is `optional: true`. If you need a value from one source as input to another, the only working option today is binding both from the *original request* (`path.*`/`query.*`/`body.*`) when the value is already available there — there is no way to route it through another source's result.

`type: "array"` marks a parameter as array-shaped. It doesn't change how the value is *resolved* — it changes how it's *consumed* by the SQL/HTTP layer once bound. See [SQL Source Scripts](SQL-Source-Scripts) and [HTTP Source Files](HTTP-Source-Files) for exactly what happens with each.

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

**The dot-path grammar is `sources.<sourceName>.<fieldName>` — exactly three segments, no deeper.** Given `"sources.car.owner.name"`, the engine reads `sourceName = "car"`, `fieldName = "owner"`, and **silently stops there** — it does not continue into `.name`. If `car`'s resolved value has an `owner` field that's itself an object, you'll get the *whole* `owner` object in the response, not `owner.name`. This is asymmetric with `parameters[].from: "body.*"`, which *does* support arbitrary nesting — worth knowing so you don't lose time debugging why a nested field mapping "isn't working." If you need one field out of a nested object, either flatten it in the SQL script/HTTP response yourself, or map the whole nested object and let the client pick the field out.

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

- **`source` is the source's whole name path — `"sources.cars"`, exactly two segments.** Not `"sources.cars[].vin"` (bracket-array syntax from the original design doc was never implemented) — that shape simply isn't recognized.
- **`items`' own field paths are bare column/field names — `"vin"`, not `"sources.cars.vin"` or `"cars.vin"`.** `source` already establishes which row-shaped value each field is read from; `items` is evaluated once per row.
- An `items` field can itself be a detailed object (`{ "from": "...", "format": "..." }`) with the exact same formatting rules as above — `from` here is just the bare column name, though.
- **A nested array inside `items` (many-depends-on-many, fan-out within a row) is not supported** — it always resolves to `null`.
- If `source` doesn't resolve to a real array at all (the named source doesn't exist, is `cardinality: "one"`, or is `optional` and failed), the result is an **empty array**, not an error or `null`.
- **Pagination is not a built-in concept.** `limit`/`offset`/`cursor` are ordinary parameters you forward into your own SQL `LIMIT`/`OFFSET` via `parameters[].from: "query.limit"` — there's no clamping/`default`/`min`/`max` support on parameter definitions (that was designed, never built), so an unbounded `limit` from a caller reaches your SQL script exactly as sent unless the script itself guards it.

## What's designed but doesn't exist

To be explicit about the gap between the original design doc and what's actually here, since it's easy to read the doc and assume these work:

- No `errorOverrides` field (per-endpoint error registry overrides).
- No per-endpoint `debugMode` override.
- No enforcement that a `_generated: true` stub refuses to serve traffic — the design doc describes a `501` for this; nothing in the current server checks for it. A half-filled stub with `sources: {}` will just return an empty/null response, not an explicit "not configured yet" error.
- No plugin source type.
