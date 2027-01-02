![Bridge — Turn any Blood library into native SDKs](assets/banner.jpg)

# Bridge

Turn any Blood library into native, typed Python, Node.js/TypeScript, Go, Rust, or Java 22+ packages. Declare what to export in one `bridge.toml` file and run `bridge generate` — no FFI boilerplate and no edits to your Blood code.

> **Pre-alpha notice:** Blood (`0.0.30`) is pre-alpha software. Do not use Blood's crypto or TLS packages in production.

## Contents

- [Install](#install)
- [Quickstart](#quickstart)
- [Configure `bridge.toml`](#configure-bridgetoml)
- [Supported targets](#supported-targets)
- [Common tasks](#common-tasks)
- [CLI reference](#cli-reference)
- [Limits and defaults](#limits-and-defaults)
- [Build from source](#build-from-source)
- [License](#license)

## Install

Install the prebuilt binary (Linux x86_64/arm64 and macOS 15+ Apple Silicon):

```sh
curl -fsSL https://github.com/bitblood/bridge/releases/latest/download/install.sh | sh
```

You need **Blood (`0.0.30`)** and **Clang 16+** (upstream Clang 18+ or Apple Clang 17+ on Linux/macOS arm64) on the machine that builds SDKs, plus whichever target runtime you want to test (Python 3, Node.js, Go, Rust 1.77+, or JDK 22+). People who install your generated SDKs do **not** need Blood.

Check that your tools are ready:

```sh
bridge doctor
```

### Use it with a coding agent

Claude Code, Codex, Cursor and others can learn Bridge from [our skill](skills/bridge/SKILL.md). Run this in your project:

```sh
npx skills add bitblood/bridge --skill bridge
```

Then ask, for example: "Generate Python and Go SDKs for this Blood package with bridge."

## Quickstart

Create a new folder called `greeter/` with a plain Blood library. It needs no dependency on `bridge`.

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

Inside `greeter/`, create `greeter/bridge.toml` (or run `bridge init` to generate a starter file):

```toml
exports = ["greeter.greet"]
targets = ["python", "node", "go"]
```

Generate all three SDKs from inside `greeter/`:

```sh
bridge generate
```

Output:

```text
Generated SDKs for package 'greeter':
  [python] .../.bridge-out/python
    files: 5 source, 1 native (6 total, shared)
    install: python3 -m pip install ./.bridge-out/python/*.whl
  [node] .../.bridge-out/node
    files: 4 source, 2 native (6 total, static)
    install: npm install --ignore-scripts ./.bridge-out/node/*.tgz
  [go] .../.bridge-out/go
    files: 6 source, 1 native (7 total, static)
    install: go mod edit -replace=greeter=./.bridge-out/go && go mod tidy
```

### Call the generated SDK

In Python (from `greeter/`):

```sh
python3 -m venv .venv
.venv/bin/python -m pip install ./.bridge-out/python/*.whl
.venv/bin/python -c 'import greeter; print(greeter.greet(greeter.User(id=1, name="Ada", roles=[])))'
```

Output:

```text
Hello, Ada (#1)!
```

The same function works in Node.js and Go after installing their artifacts from `.bridge-out/node` or `.bridge-out/go`:

```js
// Node.js (ESM)
import { greet } from "greeter";
console.log(await greet({ id: 1n, name: "Ada", roles: [] }));
```

```go
// Go
out, err := greeter.Greet(greeter.User{ID: 1, Name: "Ada"})
```

### One change and one common failure

- **Try a declared error:** Passing a blank name raises `greeter.GreetEmptyNameError` (a subclass of `greeter.GreetError`) in Python, and throws or returns an error in Node and Go:
  ```sh
  .venv/bin/python -c 'import greeter; greeter.greet(greeter.User(id=1, name="  ", roles=[]))'
  ```
- **Add another function:** Add a `pub fn` to `greeter.blood`, switch to `exports = ["greeter.*"]` in `bridge.toml`, and run `bridge preview` to see the updated signatures without compiling.
- **Stale SDK error:** If you edit `greeter.blood` without regenerating, `bridge check --api-diff` exits with code `1` and reports what changed:
  ```sh
  bridge check --api-diff
  ```
  ```text
  [python] STALE  .../.bridge-out/python
    --out [stale_output] The generated SDK differs from the selected inputs, sources or target. Run generate for ... and repeat check.
    API diff: 1 additive
    Additive (1):
      - [operation_added] greeter.ping: Added exported operation 'greeter.ping'
  ```
  Re-run `bridge generate` to bring the SDKs back in sync.

## Configure `bridge.toml`

Use `targets = [...]` when defaults are enough, or `[targets.<lang>]` tables to customize package names, validation models, renames, exclusions, or output folders (use one style or the other, not both):

```toml
exports = ["greeter.*"]

[targets.python]
package = "greeter"
models = "dataclass"      # or "pydantic"

[targets.node]
package = "greeter-sdk"
models = "types"          # or "zod"
errors = "throw"          # or "result"

[targets.go]
module = "example.com/greeter"
models = "struct"         # or "validate"
```

Common per-target keys: `package`, `module` (Go/Python), `models`, `types` (`"native"` or `"exact"` for exact 64-bit integer types), `errors` (Node), `formatter` (`"auto"`, `"none"`, or a tool name), `renames`, `exclude`, `initialisms` (Go), `arrow`, and `out`.

### Multi-package workspaces

- **One SDK from a single package:** Put a single `bridge.toml` at the workspace root and set `package = "<member>"` to choose which workspace package is exported by default. Then `bridge generate`, `bridge check`, and `bridge test` work from the repo root with no `-p` flag (and `-p <other>` or running inside another member folder still overrides it):
  ```toml
  package = "my_api"
  exports = ["my_api.*"]
  targets = ["python", "node", "go"]
  ```
- **One cohesive SDK across multiple workspace packages:** Set `packages = [...]` and an independent `name = "..."` to combine selected packages into one SDK with shared, deduplicated types and errors:
  ```toml
  name = "storage_sdk"
  packages = ["storage", "storage.local", "storage.memory"]
  targets = ["python", "node", "go", "rust"]
  ```
- **Multiple independent SDKs:** Put a `bridge.toml` inside each exported member folder (`pkg/billing/bridge.toml`, `pkg/auth/bridge.toml`) and select it with `bridge generate -p billing` (or run from inside `pkg/billing/`).

### Service providers (`needs { ... }`)

If an exported Blood function declares `needs { ... }`, Bridge automatically wires a unique compatible `pub layer` for it. When multiple layers exist — or one function needs a different layer — pick layers or public `bundle`s (including delegating layer stacks) in `bridge.toml` (every `[bindings."<origin>"]` entry is exported automatically):

```toml
exports = ["store.*"]
targets = ["python", "go"]

[defaults]
providers = ["std.sys.Host", "net.Cloud", "database.Postgres"]

[bindings."store.search"]
providers = ["database.SearchIndex"]
```

Providers resolve in order: `[bindings."<origin>"].providers` → `[defaults].providers` → Blood's `default` provider → a unique compatible `pub layer`. Unused members of host bundles (such as `std.sys.Host`) are pruned so generated bindings never escalate package capabilities.

### Stateful clients, sessions, handles and streaming I/O

Expose stateful Blood services, scope-hosted `provide { ... }` sessions, child handles, opaque tokens, and streaming readers/writers purely from `bridge.toml` — no `bridge_core` import needed:

```toml
# Scope-hosted session keeping `provide { ... }` state alive across SDK calls
[clients.LocalStore]
open = "storage.local.store"
providers = ["std.sys.SystemFs", "storage.local.Store"]

# Managed child handle returned by session methods (auto-pinned to parent session)
[handles."storage.Bucket"]
name = "Bucket"

# Streaming Reader / Writer adapters:
#   Python: iterable read()/read_chunk() & context-managed writer with auto-abort
#   Node:   AsyncIterable / ReadableStream & WritableStream / AsyncDisposable
#   Go:     io.ReadCloser & io.WriteCloser
#   Rust:   std::io::Read & std::io::Write with Drop abort cleanup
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

Legacy layer-backed clients (`[clients."pkg.Service"]` with `open`, `layer`, optional `close`) and live item streams (`[bindings."pkg.Service.watch"]` with `stream = true`, `batch = N`) continue to work alongside scope-hosted sessions. Structs with private fields (such as version or revision tokens) returned by session/handle operations are exposed automatically as immutable opaque handles validated against their owning session.

Additional declarative exports supported directly from `bridge.toml`:
- **Defaulted function and method parameters:** up to 6 defaulted parameters per operation (omitted arguments evaluate Blood's native default expression; exposed as optional parameters in Python/Node/Go/Rust).
- **Parameterized session layers:** include `pub layer MyLayer(cfg: MyConfig)` (or `"pkg.MyLayer(custom_name)"`) in `[clients.<Name>].providers`; its constructor arguments are prepended to `<Client>.open(...)` and wired before entering `provide { ... }`.
- **Explicit generic instantiations:** list concrete monomorphizations in `exports` or `[bindings."..."]`, e.g. `exports = ["pkg.parse<pkg.User>", "pkg.identity<i64>"]` (auto-named `parse_user` / `identity_i64` or customized via `renames`).

> **When thin Blood wrappers are still needed:** parameterized layers whose config struct has private fields (opaque handles), unbounded generic functions without concrete `<...>` instantiations, and higher-order closure parameters other than streaming `emit` sinks require a small Blood wrapper or concrete layer.

Runtime-generated caches inside published SDK folders (`__pycache__/`, `*.pyc`, `.pytest_cache/`, `node_modules/`, `target/`, `Cargo.lock`) are ignored by `bridge check`, while unexpected source edits or extra files are still caught.

## Supported targets

| Target | Default models | Validated models | Native binding | Optional formatter |
| --- | --- | --- | --- | --- |
| **Python** (`python`) | `dataclass` | `pydantic` (Pydantic v2) | Wheel (`.whl`) with `abi3` C extension (`ctypes` fallback) | `ruff` |
| **Node.js / TypeScript** (`node`) | `types` (TS interfaces) | `zod` (Zod schemas) | Tarball (`.tgz`) with prebuilt N-API `.node` addon + ESM | `prettier` |
| **Go** (`go`) | `struct` | `validate` (zero-dep `Validate() error`) | Relocatable Go module with cgo + `libbridge.a` | `gofmt` |
| **Rust** (`rust`, opt-in) | `struct` and enums | `validate` (zero-dep `validate(&self)`) | Self-contained Cargo crate + static archive | `rustfmt` |
| **Java** (`java`, opt-in) | `record` and sealed enums | `validate` (zero-dep `validate()`) | Self-contained `.jar` with Java 22+ FFM + bundled shared library | `google-java-format` |

### Supported platforms and distribution

Bridge compiles your Blood code into native machine code for the **host OS and CPU where you run `bridge generate`** (no cross-compilation). A wheel, addon, or JAR built on macOS will not run on Linux, and an `arm64` build will not run on `x86_64`.

All five targets share the same native platform matrix:

- **Supported:** **macOS 15+ Apple Silicon (`darwin-arm64`)**, **glibc Linux `x86_64`**, and **glibc Linux `arm64` (`aarch64`)**. Native builds pin `BLOOD_CPU=generic` (`apple-m1` / `x86-64` / `armv8-a`) so binaries stay portable across CPUs of the same architecture.
- **Not supported today:** **Alpine / musl Linux**, **Windows**, **Intel macOS (`x86_64`)**, and macOS older than 15.0.

How each target packages and ships across platforms:

- **Python (`python`):** Emits one platform wheel per host (`py3-none-macosx_15_0_arm64.whl`, `py3-none-manylinux_<glibc>_x86_64.whl`, `py3-none-manylinux_<glibc>_aarch64.whl`) covering Python 3.11–3.15 (`abi3` C extension with `ctypes` fallback, including free-threaded builds; no compiler required on install). Build on each target host and upload all three wheels so `pip` / `uv` selects the matching wheel automatically.
- **Node.js / TypeScript (`node`):** Bundles a prebuilt N-API binary at `native/<target>/addon.node` inside the `.tgz` for Node.js 24+ (no `node-gyp` or compiler required on install). Build on each target host for per-platform packages, or combine the `native/<target>/` folders across builds.
- **Go (`go`):** Bundles `internal/bridgeabi/native/<target>/libbridge.a` with `#cgo` rules for `darwin,arm64`, `linux,arm64`, and `linux,amd64`. Merging all three `libbridge.a` archives into one module lets a single Go module build on all three platforms. Consumers need Go 1.26+, `CGO_ENABLED=1`, and a C compiler (`CGO_ENABLED=0` static binaries are not supported).
- **Rust (`rust`):** Emits a single-target crate per host (`libbridge.a` plus `build.rs` verifying the matching OS and CPU architecture; requires Rust 1.77+ and Cargo).
- **Java (`java`):** Emits a self-contained deterministic `.jar` (plus `src/main/java/...` and `pom.xml`) targeting Java 22+ (including Java 25 LTS) using the standard Foreign Function & Memory API (`java.lang.foreign`) — no JNI C shim, no `java.library.path`, and no Maven/Gradle required. The native shared library is bundled at `META-INF/native/<os>-<arch>/libbridge.<dylib|so>` and extracted automatically at runtime (merging all three `META-INF/native/<target>/` entries produces a multi-platform JAR). Pass `--enable-native-access=ALL-UNNAMED` on JDK 24+ to silence native-access warnings.

**Docker and Linux compatibility:** Use **glibc-based** base images (such as `python:3.12-slim`, `node:24-slim`, `eclipse-temurin:25-jre-noble`, or `debian:bookworm-slim`) rather than `alpine` (musl) or `scratch`. Because Linux artifacts record the build host's glibc floor, build Linux releases in a container with the oldest glibc version you want to support (for example a `manylinux_2_28` or Debian 11/12 container rather than a newer Ubuntu release).

### Using the Java 22+ target

Java is opt-in: select it with `--target java` or add `"java"` to `targets` in `bridge.toml` (`--target all` selects Python, Node, and Go). You need JDK 22+ (`javac` and `java`, e.g. OpenJDK 25) on the build host.

From [examples/greeter](examples/greeter):

```sh
bridge doctor --target java
bridge generate --target java
bridge test --target java --cases bridge.cases.json
```

Drop the generated `.jar` directly onto your classpath (or in Gradle via `implementation(files("path/to/greeter-*.jar"))`):

```java
import greeter.*;
import java.util.List;

public final class Main {
    public static void main(String[] args) {
        String out = Greeter.greet(new User(1L, "Ada", List.of()));
        System.out.println(out); // Hello, Ada (#1)!
    }
}
```

```sh
javac --release 22 -cp ./.bridge-out/java/greeter-*.jar Main.java
java --enable-native-access=ALL-UNNAMED -cp "./.bridge-out/java/greeter-*.jar:." Main
```

Declared Blood errors throw unchecked `RuntimeException` subclasses extending `BridgeException` (with sealed group base classes such as `GreetError` → `GreetEmptyNameError`). Java supports functions, records, plain and sealed enums, `Patch` / `Result`, defaulted-parameter overloads, `models = "validate"`, scope-hosted sessions & child handles (`AutoCloseable`), streaming `Reader`/`Writer` (`InputStream`/`OutputStream`), FFM `upcallStub` callbacks, `PageIterator`, `StreamIterator`, and zero-copy `ArrowBatch` (`takeCData()`).

### Using the Rust target

Rust is opt-in: select it with `--target rust` or add `"rust"` to `targets` in `bridge.toml` (`--target all` selects Python, Node, and Go). You need Cargo and Rust 1.77+ on the build host.

From [examples/greeter](examples/greeter):

```sh
bridge doctor --target rust
bridge generate --target rust
bridge test --target rust --cases bridge.cases.json
```

Still inside `examples/greeter/`, create a small Rust consumer and point it at the generated crate:

```sh
cargo new --vcs none hello
```

Add `greeter` to `examples/greeter/hello/Cargo.toml`:

```toml
[dependencies]
greeter = { path = "../.bridge-out/rust" }
```

Replace `examples/greeter/hello/src/main.rs`:

```rust
use greeter::{greet, User};

fn main() {
    let user = User { id: 1, name: String::from("Ada"), roles: vec![] };
    assert_eq!(greet(user).unwrap(), "Hello, Ada (#1)!");
}
```

Run it from `examples/greeter/hello/`:

```sh
cargo run --offline
```

Match `Err(greeter::Error::Declared(err))` to handle declared Blood errors. Rust supports functions, stateful clients (`close` / `Drop`), callbacks (`Error::HostError`), validated models (`models = "validate"`), pagination (`PageIter`), live streams (`StreamIter`), and `ArrowBatch`.

## Common tasks

### Preview changes without compiling

Inspect generated signatures, file lists, and deferred validation rules before compiling native code:

```sh
bridge preview
bridge preview --explain greeter.greet
```

### Run shared tests across every target

Write one JSON file of input/output test cases (see [examples/greeter/bridge.cases.json](examples/greeter/bridge.cases.json)) and run it against all generated SDKs:

```sh
bridge test --cases bridge.cases.json
```

### Generate Markdown reference docs

```sh
bridge docs --out ./docs/api
```

### Add input validation with Shape (`0.4.2+`)

If your Blood structs use `@derive(shape.Schema)` (Shape `0.4.2` or newer, including numeric and decimal constraints such as `@shape.num` and `@shape.dec`), Bridge automatically discovers those constraints — still without requiring `bridge_core` in your package.

Set `models = "pydantic"` (Python), `models = "zod"` (Node), or `models = "validate"` (Go/Rust/Java) to generate host-side validators. Any rule that cannot be expressed natively in the host language is still enforced in Blood and listed under deferred rules in `bridge preview` and the generated `README.md`.

### Pass columnar data with Apache Arrow

For large tables or numeric arrays, add `bridge_core` (zero capabilities) to your Blood package:

```sh
blood pkg add github:bitblood/bridge@v0.2.5 --name bridge_core --path pkg/bridge-core
```

Then return or stream `bridge_core.ArrowBatch` to transfer data zero-copy through the Arrow C Data Interface:

- **Python:** `__arrow_c_array__` PyCapsule handoff to PyArrow, Polars, DuckDB, and pandas.
- **Node.js:** `batch.takeCData()` (`{ schemaPtr, arrayPtr }`, `close()`, `[Symbol.dispose]()`).
- **Go:** `batch.TakeCData(schemaPtr, arrayPtr)` and `batch.Close()`.
- **Rust:** `batch.take_c_data()` (`(ArrowSchema, ArrowArray)`, `close()`, `Drop`).
- **Java:** `batch.takeCData()` (`ArrowCData(schemaAddress, arrayAddress, schema, array)` via FFM `MemorySegment`, plus `close()`).

If none of your exports use `ArrowBatch`, no Arrow code or headers are generated.

### Advanced annotations (`@derive(bridge_core.Api)`)

If you prefer attributes in Blood source over `bridge.toml`, depend on `bridge_core` to annotate:

- **Stateful clients:** `@bridge_core.Api(open: "pkg.open", layer: "pkg.Layer", close: "pkg.close")`
- **Callbacks:** `@bridge_core.Api(callback: true)` and `@bridge_core.Call(callbacks: "pkg.Listener")`
- **Streams:** `@bridge_core.Stream(batch: 64)`
- **Cursor pagination:** `@bridge_core.Pages(after: "after", limit: "limit", size: 500)`
- **Plain-value enums:** `@bridge_core.Api(plain: true)` (or `plain_enums = ["pkg.Value"]` in `bridge.toml`)

### Stage and verify release artifacts

Stage platform artifacts with SHA-256 checksums and run isolated consumer checks (with `blood` removed from `PATH`):

```sh
bridge package --target all --sdk-dir ./.bridge-out --out ./dist/packages --verify
bridge dist --stage-dir ./dist/packages
```

In multi-platform CI, collect each OS/CPU's staged folder under `./dist/packages/<platform>/<target>/` and verify the full matrix:

```sh
bridge dist --stage-dir ./dist/packages --strict-platforms
```

## CLI reference

| Command | What it does |
| --- | --- |
| `bridge init` | Write a starter `bridge.toml` for the current Blood package |
| `bridge doctor` | Check required compilers, host runtimes, and optional formatters |
| `bridge preview` | Show generated signatures and files without compiling (`--explain <fn>` for one operation) |
| `bridge generate` | Compile native libraries and publish host SDKs (default: `./.bridge-out`) |
| `bridge check` | Check if published SDKs match Blood sources (`0` = ok, `1` = stale, `2` = error; add `--api-diff`) |
| `bridge test --cases <file>` | Run authored JSON test cases against generated SDKs |
| `bridge docs` | Generate Markdown API docs per target (`--out <dir>`) |
| `bridge package` | Stage artifacts with checksums (`--verify` runs isolated consumer checks) |
| `bridge dist` | Rehearse a multi-platform release from staged packages (`--strict-platforms` for CI) |
| `bridge targets` | List supported targets, model modes, and formatters |
| `bridge --help` / `--version` | Show CLI usage or Bridge and Blood versions |

Common flags: `-t, --target <python|node|go|rust|java|all>`, `-p, --package <name>`, `-o, --out <path>`, `--json`, and `-v, --verbose`.

## Limits and defaults

- **Default output folder:** `./.bridge-out` (dot-prefixed so `blood check` skips generated files). Output folders for different targets must not overlap or nest inside each other.
- **Concurrency and queue limits (`[limits]`):** defaults to `32` concurrent calls (`max_concurrent_calls`), `10,000` queued calls (`max_waiting_calls`), `256 MiB` queued bytes (`max_waiting_bytes`), and `8` live streams (`max_live_streams`). Override any of them under `[limits]` in `bridge.toml` (or set `max_concurrent_calls = "auto"` to scale at runtime on the host machine to `clamp(cpus * 4, 32, 256)`). Sessions auto-scale workers on demand up to `max_concurrent_calls` when the package declares `caps: [.Scheduler]` and uses only shareable services; without `.Scheduler` (or with non-shareable services such as `Env`, `Process`, or `Stdio`), a session runs one call at a time.
- **Stream batching:** `stream_batch` defaults to `1` and accepts `1..=65536`.
- **Shape support:** Requires Shape `0.4.2` or newer.
- **Rust target preview:** Accepts one declared failure type per operation and does not yet support `FieldPatch`, empty enums, recursive inline types, or refined parameters (use `exclude` under `[targets.rust]` to skip unsupported exports).
- **C FFI inputs:** When your Blood package calls local C code, Bridge tracks and stages `ffi` `c_sources`, `include_dirs`, and local quoted `#include "..."` files.
- **Permissions:** The `bridge` CLI requires `Fs`, `Process`, `Env`, `Clock`, and `Stdio` capabilities. `bridge_core` requests zero capabilities.

## Build from source

Requires Git, [mise](https://mise.jdx.dev/), and Clang 16+:

```sh
mise trust
mise install
mise run build
mkdir -p ~/.local/bin
ln -sf "$PWD/dist/bridge" ~/.local/bin/bridge
```

Contributor guides: [Adding a language target](docs/adding-a-language.md) · [Native ABI v1 contract](docs/native-abi-v1.md).

## License

[Apache License 2.0](LICENSE)
