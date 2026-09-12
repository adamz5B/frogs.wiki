# Request Validation

`features.requestValidation` in [server.json](Server-Json) (default `true`) checks an incoming request against `openapi.yaml`'s own declared shape — before any source runs, so a malformed request never reaches a datasource call. There's nothing to configure beyond the toggle itself: every rule below comes straight from the spec's own `parameters`/`requestBody` declarations, not from anything in `endpoint.<method>.json`.

## What gets checked

- **Path/query/header parameters**: a parameter marked `required: true` must be present; if it declares a `schema.type`, the raw value must parse as that type.
- **The JSON request body**: if the operation declares a `requestBody`, its `required` flag is checked (a `required: true` body with no body sent fails), and the body is checked recursively against its schema — every `required` property present, every declared `type` matching, all the way through nested objects and arrays (not just the top level).

## Ordering: after security, before sources

Validation runs **after** the endpoint's own security check (if it has one) and **before** any `sources` entry runs. A request that fails both security and validation always gets the security failure — an unauthorized caller never learns anything about what shape their request was supposed to be. A `frogs test` case exercises this exact same order (it calls the same internal function a real request does), so a case can legitimately assert on a `400` from a deliberately malformed request.

## Failure shape

Exactly two codes, both `400` by default (see [Error Registry](Error-Registry)):

| Code | When |
|---|---|
| `validation.missing_parameter` | A required path/query/header parameter is absent, the whole body is required and absent, or a required body property (at any nesting depth) is missing. |
| `validation.invalid_type` | A present value doesn't match its declared type. |

**Only the *first* problem found is reported** — same as every other failure in this project (a source failure, a verifier failure), this doesn't batch multiple problems into one response. Parameters are checked in the order `openapi.yaml` declares them; the body (if any) is checked after all parameters pass.

## Exact type-checking rules

**Parameters** (path/query/header) are always raw strings on the wire, so only a few declared types are actually checked:

| `schema.type` | Checked how |
|---|---|
| `integer` | Parses as a whole number. |
| `number` | Parses as a decimal. |
| `boolean` | Is exactly `"true"` or `"false"`. |
| `string`, absent, or anything else (`array`/`object`) | **Never fails the type check** — `array`/`object`-typed parameters aren't type-checked at all (this project doesn't model OpenAPI's `style`/`explode` parameter serialization), only their presence. |

**Body values** are real JSON, so the check is against the actual JSON type: `object` (must be a JSON object), `array` (must be a JSON array), `string`, `integer` (a JSON number with no fractional part — `2020.0` passes, `2020.5` doesn't), `number` (any JSON number), `boolean`. A schema with no `type` keyword at all — or one this validator doesn't model — is **never checked**, not rejected.

## What's deliberately not checked

Matches the original design's own "type/required-field validation... deeper JSON Schema validation explicitly deferred" scope — this is not a full JSON Schema validator:

- **`oneOf`/`anyOf`** are never deeply validated — a body that matches neither declared variant still passes, since there's no single `type` keyword to check against.
- **`pattern`, `minLength`/`maxLength`, `minimum`/`maximum`, `format`**, and every other JSON Schema keyword beyond `type`/`required`/`properties`/`items` — none of these are enforced.
- **`nullable` isn't modeled.** An explicit JSON `null` value always passes its type check, regardless of the declared type — there's no way to require a field be non-null.
- **`cookie` parameters** are parsed from the spec but never checked (this project doesn't bind cookies as a request source at all — see [Endpoint Mapping Files](Endpoint-Mapping-Files)).
- **`$ref` cycles don't hang** — a component that (directly or transitively) refs itself is treated as valid once the cycle is detected, the same cycle-safety `openapi::schema_walk` gives response-schema generation.

## Degrading gracefully, not failing closed

Unlike an endpoint's security scheme (which refuses to register the route at all if misconfigured), a route whose operation can't be matched in `openapi.yaml` just skips validation for that route with a startup warning — it doesn't block the server from starting. Same posture if `openapi.yaml` itself fails to load with the feature on: a warning, and validation is disabled for the whole run rather than refusing to start.
