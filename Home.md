# frogs

**F**ree **R**ust **O**penAPI **G**enerated **S**erver — a config-driven API server. Give it an OpenAPI spec plus per-endpoint mapping files (SQL/HTTP "sources" mapped onto response fields), and it serves real traffic without hand-written handler code.

> **Status: early development.** This is a from-scratch, work-in-progress implementation — useful as a look at where the project is, not yet something to run in production. See [Roadmap Status](Roadmap-Status) for exactly what works today.

## Quickstart

```sh
cargo build --release
```

Try it against the bundled example (a small "cars" API backed by SQLite + a chained HTTP pricing lookup):

```sh
cd examples/cars-demo
../../target/release/frogs run
```

Or start a project of your own from scratch:

```sh
mkdir my-api && cd my-api
# ... write your own openapi.yaml here, then ...
frogs generate              # scaffolds api/config/, api/security/, and a stub per operation
# ... fill in each stub's sources/response mapping under api/datasources/endpoints/ ...
frogs run
frogs stop                  # from another terminal
```

Run `frogs help` any time for the current command list and project status.

## Wiki pages

### About this project

- **[Features](Features)** — what frogs actually does today, feature by feature.
- **[Building](Building)** — compiling with specific SQL drivers, and building a standalone (no-`VCRUNTIME140.dll`) binary.
- **[Project Layout](Project-Layout)** — the source tree, module by module.
- **[Roadmap Status](Roadmap-Status)** — phase-by-phase build status against the original design.
- **[Testing](Testing)** — how this project verifies its own features, and how `frogs test`'s mock server lets a project built *with* frogs do the same.

### Building a project with frogs

- **[Filling In Generated Files](Filling-In-Generated-Files)** — start here: a walkthrough of what `frogs generate` creates and how to turn a fresh stub into a working endpoint, step by step.

**Editable config files — full reference for each:**
- [Endpoint Mapping Files](Endpoint-Mapping-Files) — `sources` + `response`, the core mapping format
- [SQL Source Scripts](SQL-Source-Scripts)
- [HTTP Source Files](HTTP-Source-Files)
- [connections.json](Connections-Json)
- [server.json](Server-Json)
- [Request Validation](Request-Validation) — `features.requestValidation`
- [Error Registry](Error-Registry) (`config/errors/`)
- [services.json](Services-Json)
- [Security Files](Security-Files) (`schemes.json` + verifiers)
- [Test Files](Test-Files) (`*.test.json`)
- [webserve.json](Webserve-Json)

**Generated files — explanation only, never hand-edit these:**
- [.reference.json Files](Reference-Files)
- [Generated Components](Generated-Components) (`datasources/components/`)
- [\_backups/](Backups)
- [Orphaned (\_-prefixed) Files](Orphaned-Files)
- [The Discovered-Errors File](Discovered-Errors-File)

## Contributing

Contributions are welcome — see [CONTRIBUTING.md](https://github.com/adamz5B/frogs/blob/main/CONTRIBUTING.md) for the build/test/clippy/fmt checks a PR is expected to pass and this codebase's style conventions. Community interactions are covered by the [Code of Conduct](https://github.com/adamz5B/frogs/blob/main/CODE_OF_CONDUCT.md); report security vulnerabilities privately per [SECURITY.md](https://github.com/adamz5B/frogs/blob/main/SECURITY.md) rather than opening a public issue.

## License

Licensed under either of [Apache License, Version 2.0](https://github.com/adamz5B/frogs/blob/main/LICENSE-APACHE) or [MIT license](https://github.com/adamz5B/frogs/blob/main/LICENSE-MIT) at your option.
