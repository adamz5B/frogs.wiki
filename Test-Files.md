# `*.test.json` Files

`api/datasources/endpoints/<path>/endpoint.<method>.test.json` — mock-substitution test cases, sibling to the endpoint file they test. Never auto-created; write them by hand, or generate a starting case with `frogs test record <path> <method>`.

## What this framework does and doesn't test

It tests **the engine's own wiring** — response mapping, formatting, error handling (registry lookup, `debugMode`, `exposeDetail`), array assembly, security-verifier logic — by substituting what each source *returns* rather than executing it for real. It does **not** test whether your SQL is correct or whether a real upstream API actually behaves the way a mock says it does — those need a real database and a real (or contract-tested) upstream, different tools entirely.

## File shape

```json
{
  "cases": [
    {
      "name": "happy path",
      "request": { "path": { "vin": "1HGCM82633A004352" } },
      "mocks": {
        "car": { "vin": "1HGCM82633A004352", "maker": "Honda" },
        "pricing": { "amount": 24500, "currency": "USD" }
      },
      "expect": { "status": 200, "body": { "maker": "Honda", "price": 24500 } }
    }
  ]
}
```

### `request`

```json
{
  "path": { "vin": "1HGCM82633A004352" },
  "query": { "limit": "10" },
  "headers": { "X-Api-Key": "test-key" },
  "body": { "maker": "Honda" }
}
```

`path`/`query`/`headers` are all plain string maps (matching how they'd actually arrive over HTTP). `headers` matters specifically for testing a protected endpoint whose verifier isn't mocked — a verifier only ever reads `header.*`, so this is the only way to supply a credential to a real (unmocked) verifier check in a test.

### `mocks`

Keyed by source name (must match a name in the endpoint file's own `sources`), or the reserved name `"verifier"` for the security check. **A mock swaps *execution*, not *definition*** — the source's real `type`/`connection`/`parameters` are untouched; the runner just skips actually calling SQL/HTTP and substitutes the given value as if that's what came back. Every other part of the pipeline — mapping, formatting, error envelope — runs for real, unmodified.

Two mock shapes:
- **A literal value**: `{ "amount": 24500 }` — substitutes as a successful result.
- **`{ "fail": "<code>" }`**: injects a real error-registry code as if the source failed with it, so you can test `onError`/`optional` degradation/`exposeDetail`/`debugMode` against the *actual* error-handling logic, not a re-implementation.

**A source with no entry in `mocks` runs for real** — against your real database/HTTP endpoint. `mocks` can cover all sources, some, or none in the same file format: all mocked is a pure unit test of mapping/formatting; some mocked is a hybrid (real DB, mocked upstream, or vice versa); none mocked is a full integration test.

### `expect`

```json
{ "status": 200, "body": { "maker": "Honda", "price": 24500 } }
```

Both fields optional. **`body` matching is partial (subset), not exact equality** — only keys you list are checked; extra fields the real response has that you didn't mention are never a mismatch. A case declares what it cares about, nothing more.

**Matcher tokens**, valid only as the *entire* value of a field (not inside a larger string):
- `"$any"` — present, value not checked at all (matches even `null`).
- `"$type:string"` / `"$type:number"` / `"$type:boolean"` / `"$type:object"` / `"$type:array"` / `"$type:null"` — checked by JSON type only. **An unrecognized `$type:X` never matches anything** (fails loud, doesn't silently pass).
- Anything else is an ordinary literal value comparison.

A field present in `expect` but missing from the real response is reported distinctly from a field that's present but `null` — "missing" and "null" are different mismatches.

### Nested objects work the same way, recursively

`{ "body": { "car": { "maker": "Honda" } } }` only checks `car.maker`, ignoring any other keys `car` might have.

## Sequencing and `{{memory.X}}`

Cases in one file always run **in order, never in parallel** — this is what makes carrying a value from one case into a later one well-defined at all. `memory` is reset fresh at the start of every file (never shared across files or across separate `frogs test` runs).

```json
{
  "name": "create car",
  "request": { "body": { "maker": "Honda" } },
  "mocks": { "car": { "id": 42 } },
  "expect": { "status": 201 },
  "save": { "carId": "response.body.id" }
}
```

A later case references it anywhere a value is expected — `request`, `mocks`, or `expect` alike — as `{{memory.carId}}`.

**A placeholder that is *exactly* one `{{memory.X}}` and nothing else** substitutes the real, structurally-typed value (a saved number stays a JSON number, not a quoted string). Any other placement — surrounded by other text — does a textual splice instead (the value's display form spliced into the string). An unresolvable `{{memory.X}}` (never saved, or a typo) is left exactly as written, so it shows up visibly wrong in a failed assertion rather than being silently blanked.

## `save` — where the value comes from, and optional transforms

```json
"save": {
  "carId": "response.body.id",
  "nextPosition": { "from": "response.body.queuePosition", "transform": "add:1" }
}
```

`from` is `response.status` (the numeric status), `response.body` (the whole body), or `response.body.<dotted path>` (a field within it) — resolved against the response the case *actually just got*, not the mock. A `from` that doesn't resolve is skipped with a console warning, not a failure — the case's own `expect` already passed or failed on its own merits by the time `save` runs.

**Fixed transform vocabulary — exactly these, nothing else:**

| Transform | Effect |
|---|---|
| `add:N` | Adds integer `N` to a numeric value. Non-numeric input passes through unchanged. |
| `subtract:N` | Subtracts `N`. |
| `concat:STR` | Appends the literal string `STR` (which may itself contain colons — only the first `concat:` prefix is stripped). |
| `uppercase` / `lowercase` | String case conversion; non-string input passes through unchanged. |
| `now` | Ignores the resolved value entirely, stores the current UTC time as an RFC 3339 string. |

An unrecognized transform is skipped with a warning (the same as an unresolvable `from`), not a hard failure.

## Record mode

`frogs test record <path> <method>` runs one real request against real infrastructure (real DB, real upstreams — nothing mocked), captures what each source *actually* returned, and appends a new case with those real values as its `mocks` block, plus a starting `expect` computed from the real response. This generates the `mocks`, not the assertions — you still need to give the case a meaningful `name` and trim `expect` down to what actually matters before it's a useful regression test.

If any non-optional source fails during recording, nothing is written — there's no real response to capture. An `optional` source that fails during recording still lets the run succeed, but prints a warning that no mock was captured for it (you'd add one by hand, e.g. `{"fail": "<code>"}`, if that degraded path is worth a dedicated case).
