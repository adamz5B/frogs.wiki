# `connections.json`

`api/config/connections.json` — named SQL connections. `frogs generate` scaffolds this as `{}`; you fill it in. A map of connection name → driver config:

```json
{
  "vehicles_db": {
    "driver": "postgres",
    "host": "localhost",
    "port": 5432,
    "database": "vehicles",
    "user": "app",
    "passwordEnv": "VEHICLES_DB_PASSWORD"
  }
}
```

The connection name (`vehicles_db` here) is what a source's `"connection"` field references, and what a folder under `api/datasources/sql/` must be named to hold that connection's scripts.

## `driver`

`"postgres"` or `"sqlite"` — the only two drivers that exist. Which ones are actually usable depends on which Cargo features the binary was compiled with (`frogs drivers list` tells you); a `connections.json` entry naming a driver the binary wasn't built with **fails at startup with a clear message**, before any request is ever served — not a confusing failure on the first query.

## Postgres fields

| Field | Type | Default if omitted |
|---|---|---|
| `host` | string | `"localhost"` |
| `port` | integer | `5432` |
| `database` | string | **required** — connection fails immediately if missing |
| `user` | string | `"postgres"` |
| `passwordEnv` | string (env var name) | none → empty password |

## SQLite fields

| Field | Type | Notes |
|---|---|---|
| `database` | string | **required.** Either a file path (created automatically if it doesn't exist) or the literal string `:memory:` for an ephemeral, no-setup database. |

That's the only field SQLite uses — no host/port/user/password, since it's a local file, not a network service.

**A `:memory:` database is limited to exactly one pooled connection.** Each new connection to `:memory:` gets its own separate, otherwise-empty database — pooling it the normal way (multiple connections) would silently scatter queries across unrelated databases that don't share data. Frogs pins the pool to size 1 for `:memory:` specifically to avoid this; a real file-backed SQLite database gets a normal pool.

## Secrets

Never inline a real password. `passwordEnv` names an **environment variable**; the actual value is read from the process environment at connection time, so `connections.json` itself stays safe to commit to version control.

## Column type support

Which column types can actually be returned by a query is a property of the *driver*, not this file — see [SQL Source Scripts](SQL-Source-Scripts) for the exact supported-type table per driver (notably: Postgres `NUMERIC`/`UUID`/`JSON`/arrays are **not** supported and will fail a query — cast them in the SQL itself).
