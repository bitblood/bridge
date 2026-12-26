# bridge

Compile ordinary Blood libraries into native, typed Python, Node.js/TypeScript, and Go SDKs from a single `bridge` CLI and `bridge.toml` — with no edits to your Blood code.

> **Pre-alpha notice:** Blood (`0.0.23`) is pre-alpha software. Do not use Blood's crypto or TLS packages in production.

## Contents

- [Quickstart](#quickstart)
- [Configuration (`bridge.toml`)](#configuration-bridgetoml)
- [CLI commands](#cli-commands)
- [Supported targets](#supported-targets)
- [Key capabilities](#key-capabilities)
- [Architecture and docs](#architecture-and-docs)
- [Install and develop](#install-and-develop)
- [License](#license)

## Quickstart

Start with a normal Blood library package in a new folder, `greeter/`. It needs no dependency on `bridge` or `shape`.

`greeter/package.blood`:

```blood
Package {
    name: "greeter"
}
```

`greeter/greeter.blood`:

```blood
namespace greeter

pub struct User {
    pub id: u64
    pub name: str
    pub roles: Vec<str>
}

pub enum GreetError {
    EmptyName
}

pub fn greet(user: User) -> str fails { GreetError } {
    if user.name.trim().is_empty() {
        fail .EmptyName
    }
    "Hello, ${user.name} (#${user.id})!"
}
```

Inside `greeter/`, create a starter config with `bridge init`, or write `greeter/bridge.toml`:

```toml
exports = ["greeter.greet"]
targets = ["python", "node", "go"]
```

Check your host tools, preview generated signatures without compiling, then build and publish all configured SDKs into `./bridge-out`:

```sh
bridge doctor --target all
bridge preview --target python,node,go
bridge generate --target all --out ./bridge-out
```

Generated layout:

```text
bridge-out/
├── python/   # wheel (*.whl), pyproject.toml, README.md
├── node/     # package.json, dist/index.js, dist/index.d.ts, N-API .node addon
└── go/       # go.mod, greeter.go, internal/bridgeabi/ (cgo + libbridge.a)
```

Verify in CI that published SDKs still match your Blood sources:

```sh
bridge check --target all --out ./bridge-out --api-diff
```

### One change and one common failure

- **Change an export:** Add a new function to `greeter.blood` (or switch `exports = ["greeter.*"]`) and run `bridge preview`. All three targets pick up the new signature immediately.
- **Stale SDK error:** After editing `greeter.blood` without regenerating, `bridge check --out ./bridge-out --api-diff` exits with status `1`, prints `STALE` and the semantic API diff, and tells you to re-run `bridge generate` (`0` = up to date, `1` = stale, `2` = error).

## Configuration (`bridge.toml`)

Use concise `targets = [...]` when defaults are enough:

```toml
exports = ["greeter.greet"]
targets = ["python", "node", "go"]
```

Or use `[targets.<lang>]` tables to customize package names, model modes, renames, exclusions, formatters, or output directories (use either `targets = [...]` or `[targets.<lang>]`, not both):

```toml
exports = ["greeter.*"]

[targets.python]
package = "greeter"
models = "dataclass"

[targets.node]
package = "greeter-sdk"
models = "types"
errors = "throw"

[targets.go]
module = "example.com/greeter"
models = "struct"
```

Top-level keys: `exports`, `plain_enums`, `arrow`, and either `targets = [...]` or `[targets.python|node|go]`. Per-target keys: `package`, `module`, `models`, `types`, `errors` (Node), `formatter`, `renames`, `exclude`, `initialisms` (Go), `arrow`, and `out`.

## CLI commands

| Command | Purpose |
| --- | --- |
| `bridge init` | Inspect the current Blood package and write a starter `bridge.toml` (refuses to overwrite an existing file) |
| `bridge doctor` | Check required build/test tools and optional formatters without writing output |
| `bridge preview` | Inspect generated signatures, files, and deferred validation rules without compiling |
| `bridge preview --explain <origin>` | Explain one operation's wire encoding, host type conversions, and direct-call tier (alias: `--op`) |
| `bridge generate` | Compile native libraries and publish typed host SDKs |
| `bridge check` | Verify published SDKs match current sources (`0` = ok, `1` = stale, `2` = error); add `--api-diff` to classify API changes by consumer impact |
| `bridge test --cases <file>` | Run opt-in authored JSON consumer test cases against generated Python, Node, and Go SDKs |
| `bridge docs` | Generate deterministic Markdown reference docs per target (`--out <dir>`) |
| `bridge package` | Stage verified distribution packages with SHA-256 inventories (`--sdk-dir <dir>`, `--out <dir>`) |
| `bridge dist` | Rehearse multi-host distribution from staged inventories as a dry-run (`--stage-dir <dir>`, `--out <dir\|file.json>`, `--strict-platforms`) |
| `bridge targets` | List supported host targets, model modes, library kinds, and formatters |
| `bridge --help` / `bridge --version` | Show CLI usage or Bridge and Blood versions |

Common options: `-t, --target <python|node|go|all>`, `-p, --package <name>`, `-o, --out <path>`, `--json` (deterministic machine-readable output), and `-v, --verbose`.

## Supported targets

| Target | Default models (`models = "native"`) | Validated models (`models = "validated"`) | Native artifact & host binding | Optional formatter |
| --- | --- | --- | --- | --- |
| **Python** (`python`) | `dataclass` | `pydantic` (Pydantic v2 `BaseModel` + `Field(...)`) | Shared library packaged in `.whl`, loaded via GIL-releasing `ctypes.CDLL` | `ruff` |
| **Node.js / TypeScript** (`node` or `typescript`) | `types` (plain TS interfaces) | `zod` (Zod schemas + inferred types) | Static library linked into a prebuilt N-API `.node` addon + ESM `dist/index.js` & `.d.ts` | `prettier` |
| **Go** (`go`) | `struct` (plain Go structs) | `validate` (`validate:"..."` struct tags + zero-dep `Validate() error`) | Relocatable Go module with cgo bindings linked against `libbridge.a` | `gofmt` |

Every target also supports `formatter = "auto" | "none" | "<tool>"`, `types = "native" | "exact"`, `renames = { ... }`, `exclude = [...]`, and per-target `out = "..."`. Node also supports `errors = "throw" | "result"`, and Go supports `initialisms = [...]`.

> **Host toolchain note:** Python 3, Node.js, and Go consumer execution are verified end-to-end in `bridge-testkit` with `blood` removed from `PATH`. `mise install` pins matching host runtimes automatically.

## Key capabilities

### Ordinary Blood types work standalone

Export any public Blood function (`exports = ["pkg.fn"]` or `exports = ["pkg.*"]`) using plain structs, enums, `Option<T>`, `Vec<T>`, `Vec<u8>`, `Map<str, T>`, `std.time.Timestamp`, `std.time.Duration`, `Result<T, E>`, and `fails { ... }` error rows. Author packages need zero dependency on `bridge_core` or `shape`.

### Optional Shape integration

When an exported Blood struct or enum implements `shape.Describe`, `bridge` automatically discovers it and enriches generated models—still without requiring `bridge_core` in your package. In validated model mode (`pydantic`, `zod`, or `validate`), Shape bounds (`min`, `max`, `gt`, `lt`, `range`, length, prefix/suffix, patterns) narrow primitive integer ranges and emit host-side validators. Any custom rule that cannot be faithfully mirrored in the host language stays authoritative in Blood and is listed under deferred rules in `bridge preview` and the generated SDK `README.md`.

### Optional Apache Arrow C Data Interface

Use `bridge_core.ArrowBatch` to transfer columnar data across the native boundary without copying through the wire encoder:

- **Python:** `ArrowBatch` implements the Arrow PyCapsule Interface (`__arrow_c_array__`) for zero-copy handoff to PyArrow, Polars, DuckDB, and pandas.
- **Node.js:** `ArrowBatch.takeCData()` returns `{ schemaPtr, arrayPtr }` (plus `close()` and `[Symbol.dispose]()`).
- **Go:** `(*ArrowBatch).TakeCData(schemaPtr, arrayPtr uintptr) error` (compatible with `apache/arrow-go/arrow/cdata`) and `Close() error`.

When no exported API uses `ArrowBatch` (and `arrow = true` is not set), zero Arrow headers, runtime glue, or symbols are emitted.

### Advanced `@derive(bridge_core.Api)` APIs

For stateful or streaming libraries, depend on `bridge_core` and annotate services or enums with `@derive(bridge_core.Api)`:

- **Stateful clients:** `@bridge_core.Api(open: "pkg.open", layer: "pkg.Layer", close: "pkg.close")`
- **Bidirectional callbacks:** `@bridge_core.Api(callback: true)` and `@bridge_core.Call(callbacks: "pkg.Listener")`
- **Backpressured live streams:** `@bridge_core.Stream(sink: "pkg.Sink")` returning `()` with `fails { bridge_core.StreamStopped }`
- **Cursor pagination:** `@bridge_core.Pages(after: "after", limit: "limit", size: 500)`
- **Plain-value enums:** `@bridge_core.Api(plain: true)` (or `plain_enums = ["pkg.Value"]` in `bridge.toml`) for single-field union enums rendered directly as host primitives

### Native performance

Generated SDKs call directly into compiled in-process shared or static native libraries through a single stripped C ABI entry symbol with fixed 96-byte request (`bridge_request_v1`) and 64-byte reply (`bridge_reply_v1`) layouts verified by `_Static_assert`. Consumers never need `blood` installed at runtime.

## Architecture and docs

| Package | Role |
| --- | --- |
| [`pkg/bridge-core`](pkg/bridge-core/package.blood) | Zero-capability IR (`Description`, `Interface`, `Rendered`), `@derive(bridge_core.Api)` / `QuickApi` macros, `ArrowBatch`, wire protocol, and shared Target SDK helpers |
| [`pkg/bridge-build`](pkg/bridge-build/package.blood) | Pure-Blood TOML parser, `bridge.toml` & CLI settings, workspace inspection & `shape.Describe` probing, native C ABI emitter/compiler, atomic output publish/check, and local package staging / distribution rehearsal |
| [`pkg/bridge-langs`](pkg/bridge-langs/package.blood) | Central target registry (`registry.blood`), shared helpers, and language backends under `python/`, `node/`, and `go/` |
| [`pkg/bridge-testkit`](pkg/bridge-testkit/package.blood) | Cross-language contract assertions, synthetic IR fixtures, shared consumer test cases, benchmarks, and native compile + Python/Node/Go E2E tests |
| [`pkg/bridge`](pkg/bridge/package.blood) | Unified `bridge` CLI binary (`bridge.main`; capabilities: `Fs`, `Process`, `Env`, `Clock`, `Stdio`) |

Design and contributor docs:

- [Adding a language target](docs/adding-a-language.md) — how to implement and register a new host backend
- [Native ABI v1 contract](docs/native-abi-v1.md) — stable C11 ABI layouts, status codes, handle ownership, and compatibility policy
- [Typed C11 consumer & C/C++/Rust evaluation](docs/c-backend-evaluation.md) — feasibility study and next-backend recommendation

## Install and develop

Prebuilt binaries are published on the [latest release](https://github.com/bitblood/bridge/releases/latest) once tagged. To build and run from source, you need Git, [mise](https://mise.jdx.dev/), and Clang 16+. `mise install` pins Blood `0.0.23`, Bandage `0.1.0`, Go `1.26.12`, Node `24.21.0`, and Python `3.12.15` from [`mise.toml`](mise.toml).

```sh
mise trust
mise install              # install pinned Blood, Bandage, Go 1.26, Node 24, Python 3.12
mise run setup            # download dependencies, Blood skill, and pre-commit hook
mise run gate             # layout, check, lint, bandage, all tests, and release binary build
mise run dev -- --help    # run the CLI directly from source
mise run build            # build dist/bridge
```

To use the local build from other directories, symlink it once onto your `PATH`:

```sh
ln -s "$PWD/dist/bridge" ~/.local/bin/bridge
```

## License

[Apache License 2.0](LICENSE)
