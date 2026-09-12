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

`"postgres"`, `"mysql"`, `"mssql"`, `"oracle"`, or `"sqlite"` — the five drivers that exist today. Which ones are actually usable depends on which Cargo features the binary was compiled with (`frogs drivers list` tells you); a `connections.json` entry naming a driver the binary wasn't built with **fails at startup with a clear message**, before any request is ever served — not a confusing failure on the first query.

## Postgres fields

| Field | Type | Default if omitted |
|---|---|---|
| `host` | string | `"localhost"` |
| `port` | integer | `5432` |
| `database` | string | **required** — connection fails immediately if missing |
| `user` | string | `"postgres"` |
| `passwordEnv` | string (env var name) | none → empty password |

## MySQL/MariaDB fields

Same shape as Postgres — a network database with `host`/`port`/`database`/`user`/`passwordEnv` — just different defaults:

| Field | Type | Default if omitted |
|---|---|---|
| `host` | string | `"localhost"` |
| `port` | integer | `3306` |
| `database` | string | **required** — connection fails immediately if missing |
| `user` | string | `"root"` — MySQL's own conventional default admin account, not Postgres's `"postgres"` |
| `passwordEnv` | string (env var name) | none → empty password |

```json
{
  "vehicles_db": {
    "driver": "mysql",
    "host": "localhost",
    "port": 3306,
    "database": "vehicles",
    "user": "app",
    "passwordEnv": "VEHICLES_DB_PASSWORD"
  }
}
```

One driver named `"mysql"` covers both MySQL and MariaDB — they speak the same wire protocol as far as frogs' underlying SQL library is concerned, so there's no separate `"mariadb"` driver name to choose between.

## Microsoft SQL Server fields

Architecturally different under the hood from the other three (it doesn't go through the same underlying SQL library at all — see [Building](Building)), but the `connections.json` shape is the same host/port/database/user/passwordEnv pattern, just with its own defaults:

| Field | Type | Default if omitted |
|---|---|---|
| `host` | string | `"localhost"` |
| `port` | integer | `1433` |
| `database` | string | `"master"` — **not required.** Unlike Postgres/MySQL, an omitted database doesn't fail the connection; SQL Server's own `master` database is a real, usable default (e.g. for a `frogs validate` connectivity check). Name your own database explicitly for anything real. |
| `user` | string | `"sa"` — SQL Server's own conventional admin login |
| `passwordEnv` | string (env var name) | none → empty password |

```json
{
  "vehicles_db": {
    "driver": "mssql",
    "host": "localhost",
    "port": 1433,
    "database": "vehicles",
    "user": "app",
    "passwordEnv": "VEHICLES_DB_PASSWORD"
  }
}
```

**TLS note**: frogs connects to SQL Server with encryption on (SQL Server requires this by default) but does **not** validate the server's certificate against a CA — it trusts whatever certificate the server presents. This keeps the connection encrypted-in-transit without requiring you to set up a real CA chain (most self-signed/dev SQL Server instances have none), matching — not weakening — the same no-CA-verification-by-default posture Postgres and MySQL/MariaDB connections already have in frogs. There's currently no config option to require a real CA chain instead.

**Not supported (first pass)**: Windows-integrated/Active Directory authentication (`user`/`passwordEnv` — real SQL Server login credentials — is the only auth method), and a raw ADO/JDBC connection-string shortcut. Use the discrete fields above.

## Oracle fields

Architecturally different under the hood, same as MSSQL (see [Building](Building)) — but unlike every other driver's `host`/`port`/`database`/`user`/`passwordEnv` shape, Oracle has **two hard-required fields with no safe default**:

| Field | Type | Default if omitted |
|---|---|---|
| `host` | string | `"localhost"` |
| `port` | integer | `1521` |
| `serviceName` | string (camelCase) | **required** — connection fails immediately if missing. There's no safe default Oracle service name/SID to guess. |
| `user` | string | **required** — connection fails immediately if missing. Unlike `mssql`'s own `"sa"` default, there's no universally-safe Oracle admin account to fall back to (Oracle's own `SYS`/`SYSTEM` accounts carry elevated privileges that shouldn't be silently assumed). |
| `passwordEnv` | string (env var name) | none → empty password |

```json
{
  "vehicles_db": {
    "driver": "oracle",
    "host": "localhost",
    "port": 1521,
    "serviceName": "FREEPDB1",
    "user": "app",
    "passwordEnv": "VEHICLES_DB_PASSWORD"
  }
}
```

**TLS note — Oracle connects in plaintext by default, and this is a real, documented limitation rather than an oversight.** The underlying driver crate exposes what looks like an "encrypt without verifying the certificate" mode, but that flag is silently never honored internally — enabling TLS actually always requires full CA-chain verification, which fails against the self-signed/internal-CA instances a dev or on-prem deployment normally has. Since there's no working encrypted-but-unverified mode to fall back to, and wallet/CA-cert configuration is out of scope for now, this connection is plaintext. There's currently no config option to change this.

**Not supported (first pass)**: Windows-integrated/Active Directory authentication, wallet-based/mTLS TLS, and a raw TNS connect-string/`tnsnames.ora` shortcut. Use the discrete fields above.

## SQLite fields

| Field | Type | Notes |
|---|---|---|
| `database` | string | **required.** Either a file path (created automatically if it doesn't exist) or the literal string `:memory:` for an ephemeral, no-setup database. |

That's the only field SQLite uses — no host/port/user/password, since it's a local file, not a network service.

**A `:memory:` database is limited to exactly one pooled connection.** Each new connection to `:memory:` gets its own separate, otherwise-empty database — pooling it the normal way (multiple connections) would silently scatter queries across unrelated databases that don't share data. Frogs pins the pool to size 1 for `:memory:` specifically to avoid this; a real file-backed SQLite database gets a normal pool.

## Secrets

Never inline a real password. `passwordEnv` names an **environment variable**; the actual value is read from the process environment at connection time, so `connections.json` itself stays safe to commit to version control.

## Column type support

Which column types can actually be returned by a query is a property of the *driver*, not this file — see [SQL Source Scripts](SQL-Source-Scripts) for the exact supported-type table per driver (notably: Postgres `NUMERIC`/`UUID`/`JSON`/arrays are **not** supported and will fail a query — cast them in the SQL itself; MySQL/MariaDB, Microsoft SQL Server, and Oracle all have the same kind of gap, e.g. no `DECIMAL`/`NUMERIC`/`JSON`/binary support today, and Oracle additionally has no `CLOB`/`BLOB` support).
