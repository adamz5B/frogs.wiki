# `webserve.json`

At the **project root** (not under `api/`) — the marker that tells `frogs run` this project (or part of it) serves static content. `frogs generate --role web` (or auto-detected if the project has no `openapi.yaml`) scaffolds it.

```json
{
  "startPage": "index.html",
  "port": 8080,
  "notFoundPage": "404.html",
  "tls": { "mode": "off" }
}
```

| Field | Type | Required | Default |
|---|---|---|---|
| `startPage` | string | yes | — |
| `port` | integer | no | `8080` |
| `notFoundPage` | string, or absent | no | absent (falls back to a generic built-in 404 page) |
| `tls` | object | no | `{ "mode": "off" }` |

## `startPage`

The file served for `/`. Not otherwise special beyond that — every other file under the project root is served at the path matching its own filename.

## `port` and `tls` — authority when a project serves both roles

If this project *also* has an `openapi.yaml` (both an API and static content, served from one process), `config/server.json`'s own `port` and `tls` **win** — this file's `port`/`tls` are ignored, and `frogs run` prints a note saying so at startup. They only matter for a standalone, web-only project.

`tls` uses the same shape as `config/server.json`'s (see [Server Config](Server-Json)) — `mode: "off"` or `mode: "manual"` with `certPath`/`keyPath`. The one difference: **here, `certPath`/`keyPath` resolve relative to the project root itself**, not `api/` — there's no `api/` subfolder in a pure static-content project to nest them under.

## `notFoundPage`

A file (relative to the project root) served with a real `404` status when a request doesn't resolve to a real file. Omit it for a plain built-in 404 body instead.

## Safe path resolution — not configurable, always on

Every request path is percent-decoded, then checked: a literal `..` segment is rejected outright, and the final resolved path is canonicalized and checked to still be *inside* the project root (catching a symlink that points somewhere outside it). None of this needs any configuration — it's unconditional.

`webserve.json` itself is **never served**, no matter what request path would otherwise resolve to it.

## Caching

Automatic, not configurable: a weak `ETag` and `Last-Modified` are derived from each file's own metadata, and a request with a matching `If-None-Match`/`If-Modified-Since` gets a real `304 Not Modified` (honoring `If-None-Match` first per RFC 7232 precedence when a client sends both).

## MIME types

A small built-in table covering the common web asset extensions (`.html`, `.css`, `.js`, `.json`, images, fonts, etc.) — not user-extensible today.
