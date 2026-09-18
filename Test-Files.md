# `*.test.json` Files

`api/datasources/endpoints/<path>/endpoint.<method>.test.json` — mock-server case files, sibling to the endpoint file they mock. Never auto-created; write them by hand, or generate a starting case with `frogs test record <path> <method>`.

## What `frogs test` actually is

`frogs test` boots a real HTTP server — the same router `frogs run` builds, on the same `config/server.json` port/TLS settings — except every request is answered from a case in the route's sibling `.test.json` file instead of a real database or upstream. This makes it two things at once:

- **A mock backend** an external client (a frontend under development, a Postman/Insomnia collection, a QA team, a contract test suite) can point at and get real, well-formed HTTP responses from, with no infrastructure running.
- **A regression suite**, via each case's `expect` block and a `--report`, that you can wire into CI as a pass/fail gate.

**Nothing is ever contacted for real while it's serving.** Before a request is resolved, every source the picked case didn't mock — and the security verifier, if the endpoint declares one — is force-failed rather than run for real. This is enforced structurally (the resolver only ever dials a driver/upstream/verifier when there's *no* mock entry for it at all, and the mock server fills every entry in), not just by convention, so a source with no `mocks` coverage doesn't silently fall through to your real database — see [Coverage is now mandatory](#coverage-is-now-mandatory) below. This is a deliberate change from earlier versions of this tool, which ran as an in-process batch assertion runner and let sources fall through to real infrastructure when unmocked.

**What this framework does and doesn't test.** It tests **the engine's own wiring** — response mapping, formatting, error handling (registry lookup, `debugMode`, `exposeDetail`), array assembly, security-verifier logic — by substituting what each source *returns* rather than executing it for real. It does **not** test whether your SQL is correct or whether a real upstream API actually behaves the way a mock says it does — those need a real database and a real (or contract-tested) upstream, different tools entirely.

## File shape

```json
{
  "cases": [
    {
      "name": "happy path",
      "scenario": null,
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

`scenario` is optional and normally omitted entirely (as it is from anything `frogs test record` writes) — see [Scenarios](#scenarios-multiple-responses-for-the-same-request) below.

### `request` — also how an inbound request picks this case

```json
{
  "path": { "vin": "1HGCM82633A004352" },
  "query": { "limit": "10" },
  "headers": { "X-Api-Key": "test-key" },
  "body": { "maker": "Honda" }
}
```

`path`/`query`/`headers` are plain string maps (matching how they'd actually arrive over HTTP); `body` is arbitrary JSON. Every field here does double duty: it's still the "what would a client send" documentation it always was, but under a running mock server it's also the **match rule** an inbound request has to satisfy for this case to be eligible to answer it. See [Case selection](#case-selection-which-case-answers-a-request) for the matching and specificity rules.

`headers` matters in particular for a protected endpoint — see [Security and the verifier](#security-and-the-verifier) below.

### `mocks`

Keyed by source name (must match a name in the endpoint file's own `sources`), or the reserved name `"verifier"` for the security check. **A mock swaps *execution*, not *definition*** — the source's real `type`/`connection`/`parameters` are untouched; the mock server just skips actually calling SQL/HTTP and substitutes the given value as if that's what came back. Every other part of the pipeline — mapping, formatting, error envelope — runs for real, unmodified.

Two mock shapes:
- **A literal value**: `{ "amount": 24500 }` — substitutes as a successful result.
- **`{ "fail": "<code>" }`**: injects a real error-registry code as if the source failed with it, so you can test `onError`/`optional` degradation/`exposeDetail`/`debugMode` against the *actual* error-handling logic, not a re-implementation. **This shape is recognized only when `fail` is the object's one and only key, with a string value.** Add any other field, or give `fail` a non-string value (`{ "fail": "code", "note": "why" }`, `{ "fail": 42 }`), and it's no longer recognized as a failure injection at all — it's silently treated as an ordinary literal-value mock instead, with no error telling you the shape was wrong.

#### Coverage is now mandatory

**A source (or `verifier`) with no entry in `mocks` no longer runs for real.** Under the running mock server, every unmocked source in the endpoint's `sources` — and `verifier`, if the endpoint declares `security` — is filled in with a forced failure before the request is resolved:

- A **non-optional** source (or an unmocked `verifier`) fails the request outright, with a `501 test.source_not_mocked` error whose detail names the source, the case, and the test file — not a 200 from your real database.
- An **`optional`** source degrades exactly as it would for a genuine failure — the field comes back `null` (or whatever the mapping's fallback says) and the case can still fully pass.

So there's no longer a "some mocked, real DB for the rest" hybrid mode, and no "none mocked, full integration test" mode — every case that should serve a `200` needs every non-optional source (and the verifier, if any) mocked. This is the trade for the "nothing real is ever touched" guarantee: a case is either fully self-contained, or it deliberately exercises the 501/degradation path.

### Security and the verifier

An endpoint with a `security` scheme reads its credential from `header.*`, so `request.headers` is how a case documents what a real client would send. But because the verifier itself is force-failed like any other unmocked source, a case for a protected route needs one of:

- `"mocks": { "verifier": { "active": true, ... } }` — the shape your `validIf` expression checks, substituted as if the verifier had run and approved it, or
- `"mocks": { "verifier": { "fail": "<code>" } }` — to exercise the rejected-credential path deliberately.

The one place the *real* verifier still runs is `frogs test record` (see [Record mode](#record-mode) below) — which is exactly why `request.headers` still matters there too, to supply a real credential for that one real request.

### `expect`

```json
{ "status": 200, "body": { "maker": "Honda", "price": 24500 } }
```

Both fields optional. It's still a pure assertion: the response actually served is always whatever the real mapping/formatting code produced from the mocks, and `expect` never changes it — it's evaluated afterwards and recorded as a verdict in the [report](#reading-the-report). **`body` matching is partial (subset), not exact equality** — only keys you list are checked; extra fields the real response has that you didn't mention are never a mismatch. A case declares what it cares about, nothing more.

**Matcher tokens**, valid only as the *entire* value of a field (not inside a larger string):
- `"$any"` — present, value not checked at all (matches even `null`).
- `"$type:string"` / `"$type:number"` / `"$type:boolean"` / `"$type:object"` / `"$type:array"` / `"$type:null"` — checked by JSON type only. **An unrecognized `$type:X` never matches anything** (fails loud, doesn't silently pass).
- Anything else is an ordinary literal value comparison.

A field present in `expect` but missing from the real response is reported distinctly from a field that's present but `null` — "missing" and "null" are different mismatches.

**Nested objects work the same way, recursively** — `{ "body": { "car": { "maker": "Honda" } } }` only checks `car.maker`, ignoring any other keys `car` might have.

**Arrays are the one exception — exact equality, no matchers.** Everything above (partial matching, matcher tokens) applies to objects, not arrays. **An array anywhere in `expect` is compared for full, exact equality against the real array** — every element, in order, no subset matching. A matcher token placed inside an array element (e.g. `"items": ["$any"]`) is **not** evaluated as a matcher — it's compared as the literal string `"$any"`, which will fail unless the real array actually contains that exact string. If you need to assert something about an array's contents, either list every element exactly, or narrow `expect` to a scalar field instead (e.g. `"itemCount": "$type:number"`).

## Case selection: which case answers a request

A route with a `.test.json` file can declare several cases. For each inbound request, the mock server:

1. **Filters by scenario.** A case is eligible if its `scenario` is absent, or equals the currently active scenario (see [Scenarios](#scenarios-multiple-responses-for-the-same-request)). A case tagged for a *different* scenario is out entirely, even as a baseline fallback.
2. **Matches the request.** An eligible case matches if every constraint its `request` block actually declares holds: `path`/`query` values compare exactly, `headers` compare with case-insensitive names and exact values, and `body` (if declared) is a partial/subset match using the same `$any`/`$type:<name>` rules as `expect.body`. **Undeclared keys are unconstrained** — a case with no `request.query` at all matches any query string. Case-side values are `{{memory.X}}`-substituted before comparing (see [Memory](#memory-and-placeholder-substitution)).
3. **Picks the most specific match.** Among matching cases, the one tagged for the active scenario beats an untagged one outright, regardless of how many constraints either declares; among cases tied on that, the one declaring more constraints (one point each for `path`, `query`, `headers`, and `body`) wins; a tie after that goes to whichever case appears earlier in the file.

An **empty `request` block is a rank-0 catch-all** — exactly what `frogs test record` writes for you, which is why a freshly recorded single-case file already serves every request to its route with no edits. No separate "default case" concept exists; an empty `request` already is one.

**No eligible case matches** → the request gets a real error envelope, `404 test.no_matching_case`, whose detail names the route, the active scenario, and how many cases were considered.

**A route with no `.test.json` file at all is not automatically a 404.** It still goes through the same enforcement as any other route: sources present but nothing mocked → `501 test.source_not_mocked`; no sources and no security (a static stub response) → served normally.

## Scenarios: multiple responses for the same request

Tag a case with `scenario` to make it answer only when that scenario is the active one:

```json
{
  "name": "pricing service down",
  "scenario": "pricing-down",
  "request": { "path": { "vin": "1HGCM82633A004352" } },
  "mocks": { "car": { "vin": "1HGCM82633A004352", "maker": "Honda" }, "pricing": { "fail": "pricing.unavailable" } },
  "expect": { "status": 200, "body": { "price": null } }
}
```

Scenario names are global across every `.test.json` file in the project, not scoped per file. An empty-string `scenario` is treated as untagged and produces a startup warning — omit the field instead of setting it to `""`.

**Which scenario is active is resolved per request**, in this precedence order:

1. An `X-Frogs-Scenario: <name>` request header (highest priority — lets one client request opt into a scenario without affecting anyone else hitting the same server).
2. A process-wide override set via the [scenario control plane](#the-scenario-control-plane).
3. The `--scenario <name>` flag the server was started with.
4. No scenario at all (the untagged baseline) if none of the above apply.

An `X-Frogs-Scenario` header naming an unknown scenario is a `400 test.unknown_scenario` on that one request. `--scenario <name>` naming an unknown scenario is refused at startup (exit 1, listing the known names) — it can't silently do nothing for the whole run.

### The scenario control plane

`frogs test` mounts three extra routes, **only while it's serving mocks** — `frogs run` never constructs them at all, header included, even against a project with tagged `.test.json` files:

| Route | Effect |
|---|---|
| `GET /_frogs/scenario` | `{"scenario": <name or null>, "source": "header"\|"control-plane"\|"flag"\|"baseline", "known": [...]}` — reports the process-wide setting (never a per-request header). |
| `POST /_frogs/scenario` | Body `{"name": "<scenario>"}` (`Content-Type: application/json` required — anything else is rejected) sets the process-wide override; `{"name": null}` clears it; an unrecognized name is a `400`. |
| `DELETE /_frogs/scenario` | Clears the override, same as `POST {"name": null}`. |

This is meant for a test harness or a manual QA session to flip "what does the backend look like right now" without restarting the process — e.g. switch every client hitting the mock server into `pricing-down` for one test, then switch back. It's **unauthenticated by design**, which is exactly why `frogs test` binds `127.0.0.1` by default: see [Binding and exposure](#binding-and-exposure).

## Memory and placeholder substitution

Unlike the old per-file batch runner, **`frogs test`'s memory is a single store shared by the whole server process**, not reset between files and not reset between requests — only a process restart clears it. This is what lets a value saved by whichever case actually answers a `POST` show up in a later, completely separate request to a different route:

```json
{
  "name": "create car",
  "request": { "body": { "maker": "Honda" } },
  "mocks": { "car": { "id": 42 } },
  "expect": { "status": 201 },
  "save": { "carId": "response.body.id" }
}
```

A later case references it anywhere a value is expected — `request` (including for *matching* an inbound request, per [Case selection](#case-selection-which-case-answers-a-request)), a mock's literal success value, or `expect` alike — as `{{memory.carId}}`. **One exception: a mock's `{ "fail": "..." }` code string is never substituted** — `{ "fail": "{{memory.someCode}}" }` is passed through completely literally, not resolved, so don't rely on memory values inside a fail-injection code.

**A placeholder that is *exactly* one `{{memory.X}}` and nothing else** substitutes the real, structurally-typed value (a saved number stays a JSON number, not a quoted string). Any other placement — surrounded by other text — does a textual splice instead (the value's display form spliced into the string). An unresolvable `{{memory.X}}` (never saved, or a typo) is left exactly as written, so it shows up visibly wrong in a failed assertion (or simply never matches an inbound request) rather than being silently blanked.

Because memory is process-global, **two concurrent clients driving the same running mock server will see each other's saves** — there's no per-session isolation. For a solo dev loop or a single CI job this is invisible; for concurrent test runs against one shared mock server it's a real caveat.

## `save` — where the value comes from, and optional transforms

```json
"save": {
  "carId": "response.body.id",
  "nextPosition": { "from": "response.body.queuePosition", "transform": "add:1" }
}
```

`from` is `response.status` (the numeric status), `response.body` (the whole body), or `response.body.<dotted path>` (a field within it) — resolved against the response the case *actually just served*, not the mock. A `from` that doesn't resolve is skipped with a console warning, not a failure — the case's own `expect` already passed or failed on its own merits by the time `save` runs.

**Fixed transform vocabulary — exactly these, nothing else:**

| Transform | Effect |
|---|---|
| `add:N` | Adds integer `N` to an integer-valued number. Anything else — a non-numeric value, **or a JSON float like `5.5`** — passes through unchanged; only whole numbers are actually transformed. |
| `subtract:N` | Subtracts `N`. Same integer-only caveat as `add:N`. |
| `concat:STR` | Appends the literal string `STR` (which may itself contain colons — only the first `concat:` prefix is stripped). |
| `uppercase` / `lowercase` | String case conversion; non-string input passes through unchanged. |
| `now` | Ignores the resolved value entirely, stores the current UTC time as an RFC 3339 string. |

An unrecognized transform is skipped with a warning (the same as an unresolvable `from`), not a hard failure.

## Record mode

`frogs test record <path> <method>` runs one real request against real infrastructure (real DB, real upstreams, the real verifier — nothing mocked), captures what each source *actually* returned, and appends a new case with those real values as its `mocks` block, plus a starting `expect` computed from the real response. **This is the one place `frogs test` still touches real infrastructure** — it always calls the same connection setup `frogs run` does, on purpose, since there's nothing else to capture a mock from. The recorded case never gets a `scenario` key, so its file is byte-identical to what earlier versions of this tool wrote.

This generates the `mocks`, not the assertions — you still need to give the case a meaningful `name` and trim `expect` down to what actually matters before it's a useful regression case, and, per [Coverage is now mandatory](#coverage-is-now-mandatory), make sure every non-optional source (and the verifier, if any) actually ended up with a mock before relying on it under a running mock server.

If any non-optional source fails during recording, nothing is written — there's no real response to capture. An `optional` source that fails during recording still lets the run succeed, but prints a warning that no mock was captured for it (you'd add one by hand, e.g. `{"fail": "<code>"}`, if that degraded path is worth a dedicated case).

**Recording a protected endpoint needs care.** Record mode runs the real verifier check, so it needs a real credential — the recorded case also never gets a `headers` block written automatically (there's no CLI flag to pass one to `frogs test record`), so add a `request.headers` entry with a real test credential to the request you're recording. **The recorded case will not include a `verifier` mock either** — per [Security and the verifier](#security-and-the-verifier), add one by hand (or a `request.headers` entry that only matters for [selection](#case-selection-which-case-answers-a-request), not for the verifier itself) before the case is useful under a running mock server, or it will 501 on every request.

## Configuring and running the mock server

```sh
frogs test [--port <n>] [--bind <ip>] [--scenario <name>] [--report <text|json|junit>] [--report-file <path>]
```

| Flag | Default | Effect |
|---|---|---|
| `--port <n>` | `config/server.json`'s `port` | Overrides the port for this process only — doesn't touch the config file. |
| `--bind <ip>` | `127.0.0.1` | Interface to listen on. See [Binding and exposure](#binding-and-exposure) before changing this. |
| `--scenario <name>` | none (untagged baseline) | Fixes the process-wide starting scenario — see [Scenarios](#scenarios-multiple-responses-for-the-same-request). An unknown name is refused at startup. A header or the control plane can still override it per request/session. |
| `--report <text\|json\|junit>` | `text` | See [Reading the report](#reading-the-report). |
| `--report-file <path>` | none | **Required** for `--report json` or `--report junit`; optional for `text`, which then also appends its streamed lines there. |

`frogs test record <path> <method>` (see [Record mode](#record-mode)) ignores all of the above — it makes one real request and exits, it doesn't serve.

### What happens at startup

1. Refuses to start if the project has no `openapi.yaml` (a web-only project has nothing for `frogs test` to serve).
2. If the project is [registered as a service](Services-Json) and that service is currently *running*, refuses outright — the two would fight over the same PID file. If it's registered but stopped, prints a note that `frogs stop` targets the service, not this process (stop the mock server with Ctrl+C).
3. Loads every `*.test.json` file under `api/datasources/endpoints/` — a malformed one is a startup error, not a skipped file.
4. Prints startup warnings for anything that looks like a mistake in the corpus, without refusing to start: a mock naming a source the endpoint doesn't have; a `verifier` mock on an endpoint with no `security` scheme; a `request.path` key that isn't a `{param}` in the route; a `.test.json` file with no sibling endpoint file, or for a non-routable HTTP method; two cases under the same scenario with an identical `request` block (the later one can never be picked — it's shadowed); a route with real `sources` and no `.test.json` file at all (every request to it will 501); an empty-string `scenario`.
5. Checks the [`--scenario`](#scenarios-multiple-responses-for-the-same-request) flag against the known scenario names.
6. Writes `.frogs/run.json`, the same PID file `frogs run` uses and `frogs stop` reads — **`frogs test` and `frogs run` are mutually exclusive on one project**: whichever is already running, the other refuses to start. Nothing else is written into the project — no `runtime-logs/`, no config changes — beyond the PID file and whatever `--report-file` you asked for.

### Binding and exposure

`frogs test` binds `127.0.0.1` by default — deliberately different from `frogs run`'s all-interfaces default — because the [scenario control plane](#the-scenario-control-plane) is unauthenticated state mutation: anyone who can reach it can flip what every client of the mock server sees. Passing `--bind 0.0.0.0` (or any non-loopback address, e.g. to let a container or another machine on your network reach it) prints a startup warning saying exactly that; no authentication was added to the control plane itself, so treat a non-loopback bind as "this network can see and change my mock server's active scenario."

### Reading the report

The response served is never influenced by `expect` — it's the real mapping/formatting output from the mocks, always. Once it's built, the matched case's `expect` (if any) is evaluated against it and recorded as one of five verdicts:

| Verdict | Meaning |
|---|---|
| `PASS` | The matched case had an `expect` and it held. |
| `FAIL` | The matched case had an `expect` and it didn't (mismatches listed). |
| `UNMATCHED` | No eligible case matched the request, or it named an unknown scenario. |
| `NOT MOCKED` | A required source or the verifier had no mock and was force-failed — this outranks `FAIL`, since a case can't meaningfully assert on a response one of its own required sources never actually produced. |
| `SERVED` | The response went out fine but the matched case declared no `expect` (including a route with no `.test.json` file at all). |

`--report text` (the default) streams one line per request to stdout as it's served, e.g.:

```
#0003 12:00:01.456 GET /cars/{vin} [scenario: pricing-down (control-plane)] case "pricing service down" -> 200 PASS
```

with the scenario's source (`header`/`control-plane`/`flag`/`baseline`) always shown, and a mismatch/unmocked-source reason on the line for anything other than `PASS`/`SERVED`. `--report json`/`--report junit` instead write a full report — one entry per request with its scenario, matched case, verdict, and (for json/junit) the served response body — to `--report-file`, rewritten after every request so the file is always valid even if the process is killed mid-run; a summary line and exit code are still printed to stdout at shutdown either way.

**The process exits `1` if any request came back `FAIL`, `UNMATCHED`, or `NOT MOCKED`, and `0` otherwise** — safe to wire into CI: start `frogs test --scenario <name> --report junit --report-file report.xml`, drive your real client/test suite at it, stop it (Ctrl+C or SIGTERM — the report is finalized either way; on Windows, `frogs stop` uses a forceful kill with no chance to finalize, so prefer Ctrl+C for a report you need complete), and check the exit code / parse the JUnit file.

### A typical session

```sh
cd examples/cars-demo
frogs test --scenario pricing-down --report json --report-file mock-report.json
# in another terminal:
curl http://127.0.0.1:8080/cars/1HGCM82633A004352
curl -X POST http://127.0.0.1:8080/_frogs/scenario -H 'Content-Type: application/json' -d '{"name": null}'
curl -H 'X-Frogs-Scenario: pricing-down' http://127.0.0.1:8080/cars/1HGCM82633A004352
# Ctrl+C to stop; mock-report.json now has one entry per request above
```
