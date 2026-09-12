# SQL Source Scripts

`api/datasources/sql/<connection>/<script>.sql` — plain SQL files, one per source that declares `"type": "sql"`. Never auto-created; you write these. The folder name must match a key in `connections.json` exactly.

## Named parameters

Use `:name` placeholders matching a source's `parameters[].name`:

```sql
SELECT vin, maker, model, year, listed_at FROM cars WHERE vin = :vin LIMIT 1;
```

Frogs rewrites `:name` into whatever your actual driver needs before running the query — Postgres and Microsoft SQL Server both get positional, *reusable* placeholders (`$1, $2, ...` for Postgres, `@P1, @P2, ...` for SQL Server — a repeated `:name` reuses the same slot on either); SQLite and MySQL/MariaDB both get positional `?` (a repeated `:name` gets its own `?` each time it appears — MySQL's `?` binding can't be reused by number, same limitation SQLite has). You never have to think about which of these applies, either way — you always just write `:name`. Postgres's own `::type` cast syntax (`amount::numeric`) is recognized and left alone — it's never mistaken for a parameter named `type` — and that same recognition is kept (harmlessly) in the SQLite/MySQL/Oracle translators too, so a script copy-pasted from a Postgres connection behaves the same either way. T-SQL has no such cast operator, so the SQL Server translator doesn't carry that leniency at all — there's nothing for it to misread in the first place.

**Oracle is a special case worth knowing about if you write a script with the same `:name` repeated more than once.** Oracle's own driver requires a bound value for *every textual occurrence* of a placeholder, not one value per unique name the way Postgres/SQL Server allow — so `WHERE maker = :maker AND (:maker IS NOT NULL)` needs `maker` supplied twice internally, even though you still only declare it once in `parameters`. This is handled for you automatically; it's mentioned here only because if you ever see Oracle-specific error output mentioning bind counts, this is why.

This is a plain textual scan, not a real SQL parser — script files are treated as trusted, hand-authored config, not sanitized/interpreted deeply.

## Cardinality: what the script's own job is

- `cardinality: "one"` — the first row is used; the SQL itself is responsible for making sure that's the *right* row (a `LIMIT 1` after an appropriate `WHERE`, or a naturally unique key). Zero rows classifies as `datasource.sql.not_found`.
- `cardinality: "many"` — all returned rows are used, becoming the array a `response`'s array-shape (see [Endpoint Mapping Files](Endpoint-Mapping-Files)) or a security verifier never applies to. Zero rows is a valid, non-error empty result.

If a `LIMIT`/`OFFSET` comes from a caller-supplied parameter, declare `default`/`min`/`max` on it (see [Endpoint Mapping Files](Endpoint-Mapping-Files)'s "Numeric clamping" section) rather than trusting the script itself to guard against an unbounded value — a clamped parameter arrives already bounded, as a real integer.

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

### MySQL/MariaDB

| MySQL/MariaDB type | Decodes to |
|---|---|
| `BOOLEAN` (i.e. a `TINYINT(1)` column — MySQL's own boolean convention) | boolean |
| `TINYINT`, `SMALLINT`, `INT`/`INTEGER`, `BIGINT` | integer (all collapse to the same internal 64-bit integer type) |
| `FLOAT`, `DOUBLE` | floating-point |
| `VARCHAR`, `CHAR`, `TEXT` | string |
| `DATETIME`, `TIMESTAMP` | timestamp |
| Anything else — **`DECIMAL`/`NUMERIC`, `JSON`, `BLOB`, `DATE` alone, enums, etc.** | **Not supported. The query fails.** |

Same real-world gotcha as Postgres's `NUMERIC`: a `price DECIMAL(10,2)` column will fail the query. Cast it in the SQL itself (`CAST(price AS DOUBLE)`, or to a string) rather than relying on frogs to handle the native type.

### Microsoft SQL Server

| SQL Server type | Decodes to |
|---|---|
| `bit` | boolean |
| `tinyint`, `smallint`, `int`, `bigint` | integer (all collapse to the same internal 64-bit integer type) |
| `real`, `float` | floating-point |
| `varchar`, `char`, `nvarchar`, `nchar`, `text`, `ntext` | string |
| `smalldatetime`, `datetime`, `datetime2` | timestamp |
| Anything else — **`decimal`/`numeric`, `date` alone, `uniqueidentifier`, `varbinary`/binary, `json` (SQL Server 2025+), etc.** | **Not supported. The query fails.** |

Same real-world gotcha as Postgres's `NUMERIC`/MySQL's `DECIMAL`: a `price DECIMAL(10,2)` column will fail the query. Cast it in the SQL itself (`CAST(price AS FLOAT)`, or to a string) rather than relying on frogs to handle the native type.

### Oracle

| Oracle type | Decodes to |
|---|---|
| `VARCHAR2`, `CHAR`, `LONG` | string |
| `NUMBER`, `BINARY_INTEGER` | integer when the value is a whole number that fits a 64-bit integer, otherwise floating-point |
| `DATE`, `TIMESTAMP` | timestamp (timezone-naive — assumed UTC) |
| Anything else — **`CLOB`/`BLOB`, `TIMESTAMP WITH (LOCAL) TIME ZONE`, `RAW`, `JSON`, `VECTOR`, etc.** | **Not supported. The query fails.** |

Two Oracle-specific gotchas worth knowing, beyond the usual "cast it in the SQL" advice that applies to every driver's own unsupported-type list:

- **`CLOB`/`BLOB` are unsupported, not just "cast them."** Unlike Postgres's `NUMERIC` (fixable with a cast), a `CLOB`/`BLOB` column comes back from the query path this driver uses as an out-of-band locator, not inlined content — there's no cast that turns it into plain text. If you need CLOB/BLOB content in a response, don't route it through a plain `SELECT`; this isn't supported today.
- **`NUMBER` never loses precision silently, but it's a wide type**: a `NUMBER` column that's a whole value fitting in 64 bits comes back as a real integer; anything wider or with a fractional part comes back as a 64-bit float, which — same as every other driver's own numeric type in frogs — can lose precision for a very large or very precise value. Cast to text in the SQL itself if you need the exact value preserved.

**A known limitation, not a frogs bug**: a genuine `UNIQUE`-column violation on Oracle currently classifies as the generic `datasource.sql.query_failed` rather than `datasource.sql.constraint_violation` (see [Error Registry](Error-Registry)). The underlying Oracle driver crate loses the real ORA-00001 error code internally before it ever reaches frogs for this specific case (confirmed: the connection itself stays healthy — a follow-up query succeeds immediately — only the error code is lost). This is expected to resolve itself if a future version of that crate fixes the underlying issue; no workaround exists today beyond checking for the violation yourself before inserting, if you need a distinct `409`.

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

A JSON array value (from `body.*`, or chained via `sources.<name>.<field>`) binds as a real array parameter where the driver supports one — **on the SQL side, `"type": "array"` in the endpoint file's `parameters` list doesn't actually change this**: an array-*shaped* value binds the same way whether or not the flag is set. (The flag itself only matters on the [HTTP](HTTP-Source-Files) side, where it controls whether a `body` template receives the real array structure or a templated string — declare it there for documentation's sake either way.)

**Postgres**: a *homogeneous* array — every element the same scalar kind (all integers, all numbers, all booleans, or all strings) — binds as a real native Postgres array (`int8[]`/`float8[]`/`bool[]`/`text[]`), usable with `= ANY(:ids)`, `unnest(:ids)`, or any other array-aware SQL directly — no `json_array_elements()` unpacking needed:

```sql
SELECT * FROM cars WHERE vin = ANY(:vins);
```

An empty array binds as `text[]` (nothing to infer a type from). A **mixed-type** array (or one containing something this doesn't model as a scalar — a nested array, an array of objects) falls back to a single JSON-encoded text value, exactly like before native array binding existed — cast it yourself and unpack with `jsonb_array_elements(:mixed::jsonb)` or similar.

**SQLite**, **MySQL/MariaDB**, **Microsoft SQL Server**, and **Oracle** all have no native array parameter type at all — every array, homogeneous or not, always binds as JSON-encoded text on any of the four. SQLite's own `json_each(:ids)`/`json_extract` table-valued functions can query it directly without you needing to parse it by hand:

```sql
SELECT * FROM cars WHERE vin IN (SELECT value FROM json_each(:vins));
```

MySQL/MariaDB has no `json_each`-style table-valued expansion built the same way — use its own JSON functions instead, e.g. `JSON_LENGTH(:vins)` to count elements, or `JSON_CONTAINS(:vins, JSON_QUOTE(vin))` to test membership. SQL Server has `OPENJSON`, its own table-valued JSON expansion function, closer in spirit to SQLite's `json_each`:

```sql
SELECT * FROM cars WHERE vin IN (SELECT value FROM OPENJSON(:vins));
```

Oracle has `JSON_TABLE`, its own equivalent:

```sql
SELECT * FROM cars WHERE vin IN (SELECT value FROM JSON_TABLE(:vins, '$[*]' COLUMNS (value VARCHAR2(64) PATH '$')));
```

Frogs never interprets the array's contents itself or does any fan-out/looping on your behalf — the mapping layer's job stops at handing the script one bound value, native array or JSON text.

## Multi-source write coordination

No distributed-transaction or rollback logic across sources — if you need two sources in one request to share an identifier for their own auditing (e.g. an `INSERT`'s audit column, or correlating a write with a follow-up notification), bind `context.transactionId` as a parameter:

```json
{ "name": "txId", "from": "context.transactionId" }
```

It's one UUID generated per incoming request (the same value used for request-correlation logging), shared by every source in that request — but frogs itself never attempts to roll one source back if another fails. If a SQL write commits and a subsequent HTTP call fails, that's on you to reconcile.
