# `datasources/components/*.json` — Explanation

`api/datasources/components/<ComponentName>.json` — **never hand-edit.** Regenerated on every `frogs generate` run from `openapi.yaml`'s `components/schemas`.

## What it is

Before walking any individual endpoint's response schema, `frogs generate` resolves every named, reusable component in `openapi.yaml`'s `components/schemas` **once**, up front, into its own file here — rather than re-walking the same shared `Car`/`Owner`/etc. schema separately for every endpoint that happens to reference it. Each endpoint's own `.reference.json` then just points at the cached component (via a `$component` annotation) instead of re-deriving its shape.

```json
{ "name": "string", "since": "string (date-time)" }
```

This is purely a type-shape cache for reference-file generation — it doesn't affect how any endpoint actually maps its response. Two endpoints that both return a `Car` can still source it completely differently (a SQL join, a cached HTTP call, a partial-fields view) — mapping stays entirely per-endpoint, always.

## Why it exists as a separate step

Two practical benefits fall out of resolving components first: generation is faster as the number of endpoints referencing a shared component grows (resolve once, look up many times), and schema-drift detection can be targeted — when a component's own resolved shape changes, `frogs generate` knows exactly which endpoints reference it and only re-checks those, instead of deep-diffing every endpoint's full response tree on every startup.
