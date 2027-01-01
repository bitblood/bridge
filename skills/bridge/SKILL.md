---
name: bridge
description: Generate native Python, Node.js/TypeScript, Go, Rust, and Java 22+ SDKs from any Blood library using Bridge. Use when a project has a bridge.toml, exports Blood functions, methods, stateful sessions, handles, or streams to host languages, uses bridge_core annotations or ArrowBatch, or verifies and packages generated SDKs.
---

# Use bridge

Declare what to export in `bridge.toml` next to your Blood library (no edits to your Blood code and no `bridge_core` dependency needed) and run `bridge generate`:

```toml
exports = ["greeter.*"]
targets = ["python", "node", "go"]
```

```sh
bridge doctor
bridge preview
bridge generate
```

Generated SDKs land in `./.bridge-out/<target>` with ready-to-install native artifacts (`.whl`, `.tgz`, Go module, or Cargo crate). Downstream users who install those packages do not need Blood.

## Look it up, do not guess

- **Full documentation:** check `bridge --version` and read the matching README (`https://raw.githubusercontent.com/bitblood/bridge/main/README.md`, or replace `main` with the installed tag such as `v0.2.3`).
- **Inspect without compiling:** run `bridge preview`, `bridge preview --explain <pkg.fn>`, `bridge targets`, and `bridge doctor`.
- **Blood symbols:** run `blood map --sig '<pkg>.*'` before writing `bridge.toml` so exported paths, receiver types, and provider layer names are exact.
- **Permissions and `bridge_core`:** plain Blood libraries need **no** dependency on Bridge. Add `bridge_core` (zero capabilities) only when you need `bridge_core.ArrowBatch`, `@bridge_core.Api(...)` source attributes, host callbacks, or cursor pagination:
  ```sh
  blood pkg add github:bitblood/bridge@v0.2.3 --name bridge_core --path pkg/bridge-core
  ```

## Configure `bridge.toml`

- **Single package (inside member dir or workspace root):** set `package = "my_api"` at the workspace root to pick the default package without passing `-p`.
- **Cohesive multi-package SDK:** combine workspace packages into one SDK with shared, deduplicated types and errors:
  ```toml
  name = "storage_sdk"
  packages = ["storage", "storage.local", "storage.memory"]
  exports = ["storage.*", "storage.Bucket.read_text", "storage.parse<storage.Meta>"]
  ```
- **Targets:** use either concise `targets = ["python", "node", "go", "rust"]` OR `[targets.<lang>]` tables — never both:
  ```toml
  [targets.python]
  package = "my_sdk"
  models = "pydantic"        # "dataclass" (default) or "pydantic"

  [targets.node]
  package = "my-sdk"
  models = "zod"             # "types" (default) or "zod"
  errors = "result"          # "throw" (default) or "result"

  [targets.go]
  module = "example.com/my-sdk"
  models = "validate"        # "struct" (default) or "validate"

  [targets.rust]
  package = "my-sdk"
  models = "validate"        # "struct" (default) or "validate"

  [targets.java]
  package = "com.example.my_sdk"
  models = "validate"        # "record" (default) or "validate"
  ```
  Shared target keys: `package`, `module` (Go/Python), `models`, `types` (`"native"` or `"exact"` for exact 64-bit ints), `errors` (Node), `formatter` (`"auto"`, `"none"`, or tool name), `renames`, `exclude`, `initialisms` (Go), `arrow`, `out`.
- **Service providers (`needs { ... }`):** configure layers or public Blood `bundle`s in `[defaults]` or per-operation `[bindings."<origin>"]` (any `[bindings."..."]` key is exported automatically):
  ```toml
  [defaults]
  providers = ["std.sys.Host", "net.Cloud", "db.Postgres"]

  [bindings."store.search"]
  providers = ["db.SearchIndex"]
  ```
  Resolution order: `[bindings."<origin>"].providers` -> `[defaults].providers` -> Blood `default` provider -> unique compatible `pub layer`. Unused members of host bundles (such as `std.sys.Host`) are pruned automatically so generated bindings never escalate package capabilities.

## Sessions, handles, and streaming I/O

Expose stateful `provide { ... }` sessions, child handles, opaque private-field tokens, and streaming readers/writers declaratively:

```toml
# Scope-hosted session (supports parameterized layers like "net.Transport(cfg)")
[clients.LocalStore]
open = "storage.local.store"
providers = ["std.sys.SystemFs", "storage.local.Store"]

# Child handle returned by session methods (auto-pinned to parent session lifetime)
[handles."storage.Bucket"]
name = "Bucket"

# Streaming Reader / Writer adapters:
#   Python: iterable read()/read_chunk() & context-managed writer (auto-abort)
#   Node:   AsyncIterable / ReadableStream & WritableStream / AsyncDisposable
#   Go:     io.ReadCloser & io.WriteCloser
#   Rust:   std::io::Read & std::io::Write (Drop aborts unfinished writes)
[handles."storage.Reader"]
name = "Reader"
stream_read = "storage.Reader.read_into"
close = "storage.Reader.close"

[handles."storage.Writer"]
name = "Writer"
stream_write = "storage.Writer.write"
stream_finish = "storage.Writer.finish"
stream_abort = "storage.Writer.abort"
close = "storage.Writer.close"
```

- **Legacy layer-backed clients:** `[clients."pkg.Service"]` with `open`, `layer`, optional `close`.
- **Live item streams:** `[bindings."pkg.Service.watch"]` with `stream = true` and `batch = 64` (range `1..=65536`).
- **Concurrency and queue limits (`[limits]`):** defaults to `32` concurrent calls, `10,000` queued calls, `256 MiB` queued bytes, and `8` live streams. Override in `[limits]` (`max_concurrent_calls = "auto"` for runtime `clamp(cpus * 4, 32, 256)` or `1..=4096`, `max_waiting_calls`, `max_waiting_bytes`, `max_live_streams`). Sessions auto-scale workers on demand up to the concurrency limit when the package declares `caps: [.Scheduler]` and uses only shareable services; otherwise a session runs one call at a time.
- **Opaque tokens:** structs with private fields returned by session/handle methods automatically become immutable opaque handles validated against their owning session.
- **Direct methods, generics, and defaults:** export struct methods (`"pkg.Type.method"`, preserving `read`/`mut`/`move` receivers), explicit generic instantiations (`"pkg.parse<pkg.User>"`), and up to 6 defaulted parameters per operation directly from `bridge.toml`.

## Shape validation and Arrow

- **Shape (`0.4.2+`):** structs using `@derive(shape.Schema)` (including numeric/decimal constraints such as `@shape.num` and `@shape.dec`) are auto-discovered without importing `bridge_core`. Turn on host-side validators with `models = "pydantic"` (Python), `"zod"` (Node), or `"validate"` (Go/Rust/Java). Rules the host cannot represent stay enforced in Blood and are listed as deferred in `bridge preview`.
- **Apache Arrow:** return or stream `bridge_core.ArrowBatch` for zero-copy columnar transfer (`__arrow_c_array__` in Python, `takeCData()` in Node, `TakeCData` in Go, `take_c_data()` in Rust). When unused, no Arrow code or headers are emitted.

## Verify and ship

```sh
bridge check --api-diff                          # 0 = fresh, 1 = stale, 2 = error
bridge test --cases bridge.cases.json            # run shared JSON cases across targets
bridge package --target all --verify             # stage checksums + test with blood off PATH
bridge dist --stage-dir ./dist/packages --strict-platforms
```

`bridge check` ignores runtime-generated caches (`__pycache__/`, `*.pyc`, `.pytest_cache/`, `node_modules/`, `target/`, `Cargo.lock`) while still flagging edited or unexpected source files.

- **Supported platforms (all targets):** macOS 15+ Apple Silicon (`darwin-arm64`), glibc Linux `x86_64`, and glibc Linux `arm64`. Bridge compiles natively for the host OS/CPU (no cross-compilation) — build on each target platform in CI to ship multi-platform artifacts (Python emits `macosx_15_0_arm64` / `manylinux_*` wheels; Node bundles `native/<target>/addon.node`; Go `#cgo` selects `native/<target>/libbridge.a` and requires `CGO_ENABLED=1`; Rust emits a single-target crate; Java 22+ emits a self-contained `.jar` using FFM with `META-INF/native/<target>/libbridge.<ext>`).
- **Not supported today:** Alpine / musl Linux, Windows, Intel macOS (`x86_64`), and macOS < 15.0. In Docker, use glibc images (`python:3.12-slim`, `node:24-slim`, `eclipse-temurin:25-jre-noble`, `debian:bookworm-slim`) rather than `alpine` or `scratch`, and build Linux releases on an older glibc base for broader distro compatibility.

## Mistakes that are easy to get wrong

- **Do not mix conflicting config forms:** pick either `targets = [...]` OR `[targets.<lang>]`, and either top-level `stream_batch` OR `[defaults] batch` — combining them fails validation.
- **Keep target output folders disjoint and dot-prefixed:** never nest one target's `out` folder inside another's, and keep generated SDKs under a dot-prefixed folder like `./.bridge-out` so `blood check` ignores them.
- **Capabilities are never escalated silently:** if a wrapper package exports code calling a dependency that requires `.Fs`, `.Net`, or `.Scheduler`, grant those capabilities explicitly in `package.blood` (`Dep { name: "...", caps: [...] }`) and `workspace.blood`.
- **When a thin Blood wrapper is still required:** parameterized layers whose config struct has private fields, unbounded generic functions without concrete `<...>` instantiations, and higher-order closure parameters other than streaming `emit` sinks cannot be exported directly.
- **Rust target limits:** `--target rust` is opt-in (excluded from `--target all`), accepts at most one declared failure type per operation, and rejects `FieldPatch`, empty enums, recursive inline types, and refined parameters. Use `exclude` under `[targets.rust]` for unsupported exports.
- **Do not rely on `bridge preview` alone:** `preview` skips native compilation and host-runtime checks. Run `bridge generate` plus `bridge test` (or `bridge package --verify`) before shipping.
