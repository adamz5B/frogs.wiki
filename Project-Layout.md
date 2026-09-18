# Project Layout

frogs' own source tree (not the layout of a project *built with* frogs — see the root [`llms.txt`](https://github.com/adamz5B/frogs/blob/main/llms.txt) for that):

```
src/
├── commands/     # generate, run, stop, register, unregister, test, errors (freeze), drivers, validate, help — one file each
├── config/       # server.json / connections.json loading
├── errors/       # the directory-merged error registry + discovered-errors scratch file
├── endpoint/     # endpoint file parsing, source resolution, response formatting, error classification
├── http/         # outbound HTTP source execution
├── openapi/      # openapi.yaml parsing + the recursive schema walk generate builds stubs from
├── security/     # schemes/verifiers config, validIf parsing, verifier execution, TTL caching
├── sql/          # the SqlDriver trait + postgres/mysql/mssql/oracle/sqlite adapters
├── testing/      # *.test.json schema, mock server (case selection, scenarios, report), $any/$type matching, memory
├── webserve/     # webserve.json schema + static file serving (safe paths, MIME, caching)
├── server/       # the axum process skeleton (/healthz, /readyz, /metrics, rate limiting, TLS, PID file, service registration)
└── project.rs    # project-root discovery (openapi.yaml, or an .html file, as the marker)
examples/
├── cars-demo/         # an API project — openapi.yaml at root, everything else under api/
├── library-demo/      # both roles at once — a real SQLite-backed API plus a static front end, one process
└── static-site-demo/  # a static-content project — no api/ at all, just webserve.json + assets
```
