# `config/services.json` — Service Registry

Optional. Only read at all when `config/server.json`'s `features.serviceRegistry` is `true` — if the feature is off, this file is ignored even if it exists on disk. Not scaffolded by `frogs generate`; create it by hand if you need it.

```json
{ "pricing": "https://pricing.internal.example.com" }
```

A flat map: logical name → base URL string. Nothing more — no per-service auth, timeout, or other settings here (those still live on the individual [HTTP source file](HTTP-Source-Files) that uses the service).

## Using it

Reference an entry from any HTTP source's `url` (or `body`) as `{{services.<name>}}`:

```json
{ "url": "{{services.pricing}}/api/v1/vehicles/{{vin}}/price" }
```

Resolved through the same `{{param}}` templating every other value uses, with one difference: unlike an ordinary parameter, `{{services.<name>}}` is **not percent-encoded** when substituted into a URL. It's treated as trusted, server-operator-authored configuration, not caller-controlled input — encoding it would break its own `://` and `:<port>`.

## Why this exists instead of hardcoding the URL

Purely a convenience/indirection layer — a monolith can use it too (e.g. to call a third-party partner API by logical name instead of a literal URL baked into every datasource file that needs it). Enabling it doesn't imply anything about your deployment shape; it just means this project happens to call some things by name.

## What it doesn't do

- No health checking, load balancing, or service discovery — it's a static, hand-maintained lookup table, re-read from disk once at process startup (restart-only, like all other config).
- No default/fallback value if a referenced name isn't in the map — an unresolved `{{services.x}}` just substitutes an empty string, same as any other unresolvable placeholder, silently producing a broken URL rather than an error.
