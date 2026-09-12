# Filling In Generated Files

`frogs generate` scaffolds files from your `openapi.yaml` — but it deliberately can't write the parts that require real knowledge only you have: which database holds the data, which query answers a given endpoint, which fields map to which columns. This page walks through what's actually generated and how to fill each piece in, using a real example.

This is the beginner-friendly walkthrough. For the complete field-by-field reference of every config file — data types, limitations, exactly how source mappings resolve — see the **Config file reference** section in the sidebar, starting with [Endpoint Mapping Files](Endpoint-Mapping-Files).

## What `frogs generate` creates, and what it leaves for you

Running it for the first time prints exactly what it wrote:

```
wrote config/server.json
wrote config/errors/core.json
wrote config/connections.json (empty — add your SQL connections here)
wrote security/schemes.json (empty — add security schemes + verifiers here, or leave empty if this API needs none)
resolved 1 component(s) into datasources/components/: Book
found 1 operation(s) in openapi.yaml:
  GET /books/{id} -> getBook
endpoints: 0 unchanged (skipped), 1 newly generated, 0 migrated, 0 drifted but left alone
```

| File | Ready to use as-is? |
|---|---|
| `api/config/server.json` | Yes — working defaults. |
| `api/config/errors/core.json` | Yes — the standard error-code vocabulary with sensible HTTP statuses. |
| `api/config/connections.json` | **No — starts as `{}`.** You add your real connections. |
| `api/security/schemes.json` | **No — starts as `{}`.** Only needed if an endpoint is protected. |
| `api/datasources/components/*.json` | Server-generated, never hand-edit. |
| `api/datasources/endpoints/<path>/endpoint.<method>.json` | **No — the main thing you fill in.** See below. |
| `api/datasources/endpoints/<path>/endpoint.<method>.reference.json` | Server-generated, never hand-edit — but **read it**, it tells you exactly what's available. |
| `api/datasources/sql/<connection>/*.sql`, `api/datasources/http/*.json` | **Not created at all.** You write these — they're what a source's `script`/`request` field points at. |

## Worked example

Given this in `openapi.yaml`:

```yaml
paths:
  /books/{id}:
    get:
      operationId: getBook
      parameters:
        - name: id
          in: path
          required: true
          schema: { type: integer }
      responses:
        '200':
          content:
            application/json:
              schema: { $ref: '#/components/schemas/Book' }
components:
  schemas:
    Book:
      type: object
      properties:
        id: { type: integer }
        title: { type: string }
        author: { type: string }
        publishedYear: { type: integer }
```

`frogs generate` writes `endpoint.get.json` — the file you edit — exactly like this:

```json
{
  "operationId": "getBook",
  "_generated": true,
  "_todo": "See endpoint.get.reference.json for available request/response fields. Fill in sources and map each response field to a source path.",
  "sources": {},
  "response": {
    "id": null,
    "title": null,
    "author": null,
    "publishedYear": null
  }
}
```

Every response field the schema declared is already there as a key — you're filling in *values*, not inventing structure. `sources` is empty; every response field is `null` until a source provides it.

Alongside it, `endpoint.get.reference.json` (never edit this one — it's regenerated every time `openapi.yaml` changes):

```json
{
  "operationId": "getBook",
  "_hash": "d9c37e6c0cb9eba1",
  "security": null,
  "request": { "query": [], "path": ["id"], "header": [], "body": null },
  "response": { "$component": "Book", "id": "integer", "title": "string", "author": "string", "publishedYear": "integer" },
  "availableParameterSources": ["path.id"]
}
```

`availableParameterSources` is the exact list of `from` values you're allowed to bind a source's parameters to — for this endpoint, only `path.id` exists (no query/header/body params were declared). `response` shows each field's declared type, so you know `publishedYear` should end up as an `integer`, not a string.

### Step 1 — add a connection

`api/config/connections.json` started as `{}`. Add the database this endpoint reads from:

```json
{
  "library_db": {
    "driver": "sqlite",
    "database": "api/library.db"
  }
}
```

(For Postgres: `"driver": "postgres"`; for MySQL/MariaDB: `"driver": "mysql"`; for Microsoft SQL Server: `"driver": "mssql"`; for Oracle: `"driver": "oracle"` — the first three take `host`/`port`/`database`/`user`/`passwordEnv`, just with different defaults; Oracle takes `host`/`port`/`serviceName`/`user`/`passwordEnv` instead, with `serviceName`/`user` both required (no safe default exists for either) — see [connections.json](Connections-Json). See the root [`llms.txt`](https://github.com/adamz5B/frogs/blob/main/llms.txt) for the full field reference. Never put a real password directly in this file — `passwordEnv` names an environment variable instead.)

### Step 2 — write the SQL script

Create `api/datasources/sql/library_db/get_book.sql` (the folder name matches the connection name):

```sql
SELECT id, title, author, published_year FROM books WHERE id = :id LIMIT 1;
```

`:id` is a named placeholder — frogs translates it to whatever your driver's real placeholder syntax is ($1 for Postgres, @P1 for Microsoft SQL Server, :1 for Oracle, ? for SQLite and MySQL/MariaDB).

### Step 3 — declare the source in the stub

```json
{
  "operationId": "getBook",
  "sources": {
    "book": {
      "type": "sql",
      "connection": "library_db",
      "script": "get_book.sql",
      "cardinality": "one",
      "onError": 500,
      "parameters": [
        { "name": "id", "from": "path.id" }
      ]
    }
  },
  "response": {
    "id": null,
    "title": null,
    "author": null,
    "publishedYear": null
  }
}
```

`"from": "path.id"` — straight out of `availableParameterSources` in the reference file. The source is named `"book"` here; that name is arbitrary, but it's what you'll reference in `response` next.

### Step 4 — map the response fields

Replace every `null` with a dot-path into the source you just named:

```json
"response": {
  "id": "sources.book.id",
  "title": "sources.book.title",
  "author": "sources.book.author",
  "publishedYear": { "from": "sources.book.published_year", "format": "integer" }
}
```

A plain string is enough when the source's column already comes back as the right type. `publishedYear` uses the object form here because the SQL column is `published_year` (snake_case) but the response field is `publishedYear` — `from` handles the rename; `format` is optional and only needed when you want type coercion frogs wouldn't otherwise apply.

**Delete `_generated`/`_todo` now, not later.** Unlike other generator bookkeeping, `_generated: true` isn't just a note-to-self — while it's still `true`, the server refuses to serve this endpoint at all: every request gets a `501` with `_todo`'s own text as the error detail, before your new `sources`/`response` mapping ever runs. Delete both fields (or just set `_generated` to `false`) once you're done filling the file in — see [Endpoint Mapping Files](Endpoint-Mapping-Files)'s "The `_generated: true` gate" for the exact behavior.

### Step 5 — check it, then run it

```sh
frogs validate    # config, the SQL connection, every endpoint file — no port bound
frogs run
curl http://localhost:8080/books/1
```

`frogs validate` catches most mistakes (a bad connection, a malformed endpoint file, a security scheme with no matching verifier) before you ever start the server.

## Adding security (only if the endpoint needs it)

If `openapi.yaml` declares a `security:` requirement on an operation, `frogs generate` already writes `"security": "schemeName"` into the fresh stub for you — but `security/schemes.json` and the verifier it points at both still need filling in:

`api/security/schemes.json`:
```json
{ "apiKeyAuth": { "verifier": "apiKeyVerifier.json" } }
```

`api/security/verifiers/apiKeyVerifier.json`:
```json
{
  "type": "sql",
  "connection": "library_db",
  "script": "verify_api_key.sql",
  "parameters": [{ "name": "key", "from": "header.X-Api-Key" }],
  "validIf": "row.active = true"
}
```

Same `sql`/`http` shape as an ordinary source, checked with a `validIf` equality expression. See the root `llms.txt` for the full verifier/`validIf` reference.

## Rules of thumb

- **If a file's name ends in `.reference.json`, you never edit it.** It's regenerated on every `frogs generate` run and tells you what's *possible* — the plain `.json` file next to it is where you write what's *real*.
- **A hand-edited stub is never overwritten**, even after `openapi.yaml` changes — only its `.reference.json` sibling updates. If a response field looks stale after a spec change, diff against the reference file, then hand-edit the stub yourself.
- **A source's own `parameters` can chain off another source's already-resolved output** via `"from": "sources.<name>.<field>"` — dependency order is figured out automatically, and a cycle fails clearly at request time rather than hanging. See [Endpoint Mapping Files](Endpoint-Mapping-Files) for the full behavior.
- Nothing under `datasources/sql/` or `datasources/http/` is ever auto-created — those are entirely yours to write.
