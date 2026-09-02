# Building

## Building with specific SQL drivers

Drivers are selected at compile time via Cargo features, not bundled by default:

```sh
cargo build --release --features postgres        # default
cargo build --release --features sqlite
cargo build --release --features postgres,sqlite  # both in one binary
cargo build --release --no-default-features --features sqlite  # sqlite only, no postgres/TLS at all
```

A project's `connections.json` fails fast at startup — not on the first query — if it names a driver the binary wasn't built with. See [Features](Features) for `frogs drivers list`, which prints which drivers a given binary was actually compiled with.

## Building a standalone binary

```sh
cargo build-standalone
```

The default `cargo build --release` links the MSVC C runtime dynamically, so it depends on `VCRUNTIME140.dll` and a handful of `api-ms-win-crt-*.dll` forwarders being present on the target machine (normally satisfied by the Visual C++ Redistributable, which is very commonly already installed). `cargo build-standalone` statically links the CRT instead (`-C target-feature=+crt-static`), producing a `frogs.exe` with no such dependency — copy it to a bare machine and it runs. The trade-off: the binary is a little larger, and if you're running many instances on one host, they lose the memory-sharing benefit a system-wide CRT DLL would otherwise give them — so this is opt-in, not the default.

It builds to `target/standalone/release/frogs.exe`, a separate tree from `target/release/frogs.exe`, so both variants can exist side by side. The alias is defined in `.cargo/config.toml`.
