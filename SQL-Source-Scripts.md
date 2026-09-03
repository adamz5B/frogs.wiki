# SQL Source Scripts

`api/datasources/sql/<connection>/<script>.sql` — plain SQL files, one per source that declares `"type": "sql"`. Never auto-created; you write these. The folder name must match a key in `connections.json` exactly.

## Named parameters

Use `:name` placeholders matching a source's `parameters[].name`:

```sql
SELECT vin, maker, model, year, listed_at FROM cars WHERE vin = :vin LIMIT 1;
```

Frogs rewrites `:name` into whatever your actual driver needs before running the query — Postgres gets positional `$1, $2, ...` (a repeated `:name` reuses the same `$N`), SQLite gets positional `?` (a repeated `:name` gets its own `?` each time it appears — the two drivers differ here, but you never have to think about it either way since you always just write `:name`). Postgres's own `::type` cast syntax (`amount::numeric`) is recognized and left alone — it's never mistaken for a parameter named `type`.

This is a plain textual scan, not a real SQL parser — script files are treated as trusted, hand-authored config, not sanitized/interpreted deeply.

## Cardinality: what the script's own job is

- `cardinality: "one"` — the first row is used; the SQL itself is responsible for making sure that's the *right* row (a `LIMIT 1` after an appropriate `WHERE`, or a naturally unique key). Zero rows classifies as `datasource.sql.not_found`.
- `cardinality: "many"` — all returned rows are used, becoming the array a `response`'s array-shape (see [Endpoint Mapping Files](Endpoint-Mapping-Files)) or a security verifier never applies to. Zero rows is a valid, non-error empty result.

There is no pagination clamping built in — if a `LIMIT`/`OFFSET` comes from a caller-supplied parameter, guard it in the SQL itself (or in the stored procedure) if you don't want an unbounded `LIMIT` reaching the database.

## Data types — what a column can actually be

Every returned column is decoded into one of a small, fixed set of internal value types. **A column type outside this list fails the whole query with a clear error** (`datasource.sql.query_failed`), not a silent `null` or a best-effort string conversion.

### Postgres

| Postgres type | Decodes to |
|---|---|
| `BOOL` | boolean |
| `INT2`, `INT4`, `INT8` | integer (all three collapse to the same internal 64-bit integer type) |
| `FLOAT4`, `FLOAT8` | floating-point |
| `TEXT`, `VARCHAR`, `BPCHAR`, `NAME` | string |
| `TIMESTAMP`, `TIMESTAMPTZ` | timestamp (decodes as RFC 3339 — this is what `sourceFormat: "rfc3339"`, the default, expects on the response-mapping side) |
| Anything else — **`NUMERIC`/`DECIMAL`, `UUID`, `JSON`/`JSONB`, arrays, `DATE` alone (without a full timestamp), enums, etc.** | **Not supported. The query fails.** |

This is a real, easy-to-hit limitation: a `price NUMERIC(10,2)` column, extremely common in real schemas, will fail. Cast it to something in the supported list in the SQL itself — `price::float8` or `price::text` — rather than relying on frogs to handle the native type.

### SQLite

| SQLite declared type | Decodes to |
|---|---|
| `BOOLEAN` | boolean |
| `INTEGER` | integer |
| `REAL` | floating-point |
| `TEXT` | string |
| `DATETIME` | timestamp |
| Anything else | **Not supported. The query fails.** |

One SQLite-specific wrinkle worth knowing if you're writing a quick literal `SELECT` with no backing table (e.g. as a zero-setup mock for a test): SQLite reports a column's *declared* type as `"NULL"` when there's no real table column behind it, regardless of the value's actual type. Frogs handles this correctly by falling back to the value's own runtime storage class in that case — so `SELECT 42 AS x` still decodes as an integer, not `null` — but it only applies to genuinely column-less literal selects, not to a real typed table column.

## Write operations

A SQL write source is **just a function or stored procedure call that returns a result set** — there's no separate "write" contract. The engine treats it identically to a `SELECT`:

```sql
-- create_car.sql
SELECT * FROM insert_car(:maker, :model, :year);
```

where `insert_car` is a Postgres function doing the real `INSERT ... RETURNING` internally. Same `cardinality`, same `response` mapping, same error handling as any read. This is a deliberate, hard constraint, not just a convention — the engine has exactly one data-shape contract for SQL, not two.

## Array-typed parameters

**On the SQL side, `"type": "array"` in the endpoint file's `parameters` list has no effect at all.** Every parameter is bound the same way regardless of that flag: if the resolved value is a JSON array/object (e.g. from `body.*`), it's JSON-encoded as a single string value and handed to the script as-is — `"type": "array"` doesn't change this, and omitting it doesn't either. The flag only matters on the [HTTP](HTTP-Source-Files) side, where it controls whether a `body` template receives the real array structure or a templated string. For SQL, it's purely documentary today — write it if it helps a reader, but don't rely on it changing behavior.

It's entirely up to the script to do something with the JSON-encoded string (`json_array_elements(...)` in Postgres, a loop inside a stored procedure, whatever fits) — frogs doesn't interpret the array's contents or do any fan-out/looping on your behalf; the mapping layer's job stops at handing the script one bound value.

## Multi-source write coordination

No distributed-transaction or rollback logic across sources — if you need two sources in one request to share an identifier for their own auditing (e.g. an `INSERT`'s audit column, or correlating a write with a follow-up notification), bind `context.transactionId` as a parameter:

```json
{ "name": "txId", "from": "context.transactionId" }
```

It's one UUID generated per incoming request (the same value used for request-correlation logging), shared by every source in that request — but frogs itself never attempts to roll one source back if another fails. If a SQL write commits and a subsequent HTTP call fails, that's on you to reconcile.
