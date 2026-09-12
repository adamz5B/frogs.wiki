# Building

## Building with specific SQL drivers

Drivers are selected at compile time via Cargo features, not bundled by default:

```sh
cargo build --release --features postgres        # default
cargo build --release --features mysql
cargo build --release --features mssql
cargo build --release --features oracle
cargo build --release --features sqlite
cargo build --release --all-features             # every driver in one binary
cargo build --release --no-default-features --features sqlite  # sqlite only, no postgres/mysql/mssql/oracle/TLS at all
```

SQLite is always compiled in regardless of `--features`/`--no-default-features` (it's a base dependency, not optional) — Postgres, MySQL/MariaDB, Microsoft SQL Server, and Oracle are the four opt-in drivers on top of that baseline. One `"mysql"` driver covers both MySQL and MariaDB.

MSSQL and Oracle are both architecturally different from Postgres/MySQL/SQLite under the hood: those three all go through the same underlying SQL library (just a different backend each), but there's no such backend for SQL Server or Oracle — `mssql` and `oracle` each pull in their own separate, dedicated pair of crates (a pure-Rust wire-protocol client plus its own connection pooler) instead. This is invisible from `connections.json`'s side (same overall host/port/user/passwordEnv shape as Postgres/MySQL — see [connections.json](Connections-Json)), but it does mean `mssql`/`oracle` each add more to a binary's dependency tree than `mysql` does.

**Oracle connects in plaintext by default.** Unlike every other driver here, there's currently no working "encrypted but unverified" TLS mode for Oracle in the crate this driver is built on — enabling encryption would require a real, CA-verified certificate (or an Oracle wallet), which is out of scope for now. See [connections.json](Connections-Json)'s Oracle section for what this means in practice.

A project's `connections.json` fails fast at startup — not on the first query — if it names a driver the binary wasn't built with. See [Features](Features) for `frogs drivers list`, which prints which drivers a given binary was actually compiled with.

## Building a standalone binary

```sh
cargo build-standalone
```

The default `cargo build --release` links the MSVC C runtime dynamically, so it depends on `VCRUNTIME140.dll` and a handful of `api-ms-win-crt-*.dll` forwarders being present on the target machine (normally satisfied by the Visual C++ Redistributable, which is very commonly already installed). `cargo build-standalone` statically links the CRT instead (`-C target-feature=+crt-static`), producing a `frogs.exe` with no such dependency — copy it to a bare machine and it runs. The trade-off: the binary is a little larger, and if you're running many instances on one host, they lose the memory-sharing benefit a system-wide CRT DLL would otherwise give them — so this is opt-in, not the default.

It builds to `target/standalone/release/frogs.exe`, a separate tree from `target/release/frogs.exe`, so both variants can exist side by side. The alias is defined in `.cargo/config.toml`.
