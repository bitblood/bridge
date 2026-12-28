# Bridge Native ABI v1 Contract & Compatibility Decision

**Status:** Accepted (validated by external C11 consumer contract tests)  
**Protocol version:** `1` (`bridge_core.protocol().version`)  
**Source of truth:** [`pkg/bridge-core/protocol.blood`](../pkg/bridge-core/protocol.blood), [`pkg/bridge-build/native_abi.blood`](../pkg/bridge-build/native_abi.blood)  
**Contract test:** [`pkg/bridge-build/native_contract_tests.blood`](../pkg/bridge-build/native_contract_tests.blood) (`mise run test -k 'native abi' -x`)

This document records which parts of the Bridge v1 native C ABI are **promised to SDK consumers** and which parts are **internal implementation details** that may change without bumping the ABI version.

## 1. Promised to SDK Consumers (Stable v1 Contract)

Generated SDKs (Python, Node.js, Go, and any future host binding) may rely on the following observable contract:

### Single exported entrypoint and C11 header
- Each compiled native library exports exactly one public C symbol: `b<build>_invoke`, with signature:
  ```c
  uint32_t b<build>_invoke(const bridge_request_v1 *request, bridge_reply_v1 *reply);
  ```
- The generated C11 header defines `bridge_request_v1`, `bridge_reply_v1`, `bridge_callback_v1`, and the `b<build>_invoke` prototype.
- Apache Arrow C Data Interface structs (`struct ArrowSchema`, `struct ArrowArray`) are emitted **only** when the library's description enables the `arrow` feature.

### Fixed C11 record layouts
Consumers may rely on exact sizes, alignments, field widths, and byte offsets:

- **`bridge_request_v1`** — `96` bytes, `8`-byte aligned:
  - `version` (`uint32_t`, offset `0`), `selector` (`uint32_t`, offset `4`), `operation` (`uint32_t`, offset `8`), `kind` (`uint32_t`, offset `12`)
  - `owner` (`uint64_t`, offset `16`), `handle` (`uint64_t`, offset `24`)
  - `input` (`const uint8_t *`, offset `32`), `input_size` (`uint32_t`, offset `40`), `capacity` (`uint32_t`, offset `44`), `destination` (`uint8_t *`, offset `48`)
  - `target` (`const char *`, offset `56`), `api` (`const char *`, offset `64`), `implementation` (`const char *`, offset `72`), `build` (`const char *`, offset `80`)
  - `callback` (`bridge_callback_v1`, offset `88`)
- **`bridge_reply_v1`** — `64` bytes, `8`-byte aligned:
  - `version` (`uint32_t`, offset `0`), `kind` (`uint32_t`, offset `4`), `size` (`uint32_t`, offset `8`), `trap_code` (`uint32_t`, offset `12`)
  - `owner` (`uint64_t`, offset `16`), `handle` (`uint64_t`, offset `24`)
  - `target` (`const char *`, offset `32`), `api` (`const char *`, offset `40`), `implementation` (`const char *`, offset `48`), `build` (`const char *`, offset `56`)

### Version and 4-tier library identity enforcement
- Every request must supply `version == 1` and all four NUL-terminated identity strings (`target`, `api`, `implementation`, `build`).
- Passing a null `request` or null `reply` returns `PROTOCOL_ERROR` (`11`).
- Any version mismatch, identity string mismatch, or null identity pointer returns `WRONG_LIBRARY` (`9`) before entering author code, while still populating `reply` with the loaded library's actual identity pointers.

### Independent numeric code spaces
Numeric codes never depend on host or Blood enum ordinals:
- **Selectors:** `1..22` for standard commands (`Identity = 1` through `StreamRelease = 22`), plus `23` (`ArrowTake`) and `24` (`ArrowRelease`) only when the `arrow` feature is active. Unknown or disabled selectors return `UNSUPPORTED` (`14`).
- **Statuses:** `0..23` (`Trap = 0`, `Success = 1`, `DeclaredFailure = 2`, `ValidationFailure = 3`, `ArgumentError = 4`, `Cancelled = 5`, `Closed = 6`, `Busy = 7`, `TooLarge = 8`, `WrongLibrary = 9`, `Crashed = 10`, `ProtocolError = 11`, `Reentrant = 12`, `HostError = 13`, `Unsupported = 14`, `InvalidHandle = 15`, `ShortBuffer = 16`, `AllocationFailed = 17`, `Queued = 18`, `Admitted = 19`, `Pending = 20`, `StreamItem = 21`, `StreamEnd = 22`, `StreamStopped = 23`).
- **Handle kinds:** `1..7` (`Client = 1`, `Call = 2`, `Stream = 3`, `Callback = 4`, `Frame = 5`, `HostError = 6`, `ArrowBatch = 7`).

### Reply delivery, overflow, and handle ownership
- **Inline reply buffer:** When a call supplies both `destination != NULL` and `capacity > 0` and the encoded reply fits (`size <= capacity`), the library writes the reply bytes directly into `destination` and returns `reply.kind == 0`, `reply.handle == 0`, `reply.size == total`. Supplying only one of `destination` or `capacity` returns `PROTOCOL_ERROR` (`11`).
- **Heap overflow fallback:** When the encoded reply exceeds `capacity` (or when `destination == NULL && capacity == 0`), the library allocates a frame and returns `reply.kind == FRAME (5)`, non-zero `reply.owner` and `reply.handle`, and `reply.size == total`.
- **Frame lifecycle:** Every acquired `FRAME` handle — including frames returned on `DECLARED_FAILURE` (`2`) or `VALIDATION_FAILURE` (`3`) — must be consumed once by a successful `TAKE` (`5`) or released by `DISCARD` (`6`). `SIZE` (`4`) and a short `TAKE` (`SHORT_BUFFER = 16`) report `reply.size` and keep the frame handle live. Operating on a consumed, discarded, or mismatched handle returns `INVALID_HANDLE` (`15`).
- **Call and Client lifecycle under errors:** `ADMIT` (`8`) returns a `CALL` handle that `COMPLETE` (`9`) releases on resolution (whether `SUCCESS` or failure). `OPEN` (`7`) returns a `CLIENT` handle that `CLOSE` (`11`) cleanly drains and closes even after prior operation errors. To keep memory bounded, the native client table retains tombstones for the most recently closed 64 client handles: while a closed handle remains in the bounded tombstone window, subsequent operations return `CLOSED` (`6`) (or `CRASHED` (`10`) if retired by a trap) and repeated `CLOSE` calls replay the shared terminal outcome; once evicted past the 64-entry bound, subsequent operations return `INVALID_HANDLE` (`15`) and repeated `CLOSE` calls return `SUCCESS` (`1`). Generated host SDKs preserve closed state on live client objects so callers consistently observe `ClosedError` / `ErrClosed` across any number of closed clients.

### Wire format and thread rules
- Frame payloads follow the published `bridge_core.protocol().wire` encoding (little-endian, two's-complement integers, IEEE-754 floats, 4-byte length-prefixed UTF-8 strings, declaration-order struct fields, UTF-8-sorted map keys) and published limits (such as the 16 MiB frame limit).
- `invoke` enters and leaves the Blood runtime on the calling thread; no explicit thread-registration hooks are required. Consumers must keep the loaded image mapped through thread exit and read `trap_code` from the same reply.

## 2. Internal Implementation Details (Not Promised)

SDK consumers must **not** depend on any of the following; Bridge may change them in any v1 build:

- **Hidden internal symbols:** Private FFI symbols between `binding.c` and the Blood static archive (`b<build>_run`, `b<build>_scalar`, `b<build>_text`, `b<build>_frame`, `b<build>_open_client`, `b<build>_close_client`, `b<build>_arrow_*`, runtime thread hooks, etc.). Symbol narrowing strips these from the exported ABI surface.
- **Internal C runtime data structures and scheduling internals:** Struct definitions (`frame`, `reply_sink_t`, `bridge_client`, `bridge_call`, `bridge_callback`, `bridge_stream`), hash bucket counts (`BUCKETS = 256`), `OPS` / `OPS_INDEX` dispatch table layouts, atomic `pool_state` bitpacking, and the lock-free `OP_PLAIN` fast path.
- **Opaque handle and owner encoding:** The numeric values of `owner` and `handle` are opaque `uint64_t` tokens. Consumers must echo them back unchanged and never interpret them as pointers, indices, or monotonic counters.
- **Identity comparison optimization:** Pointer-equality short-circuiting for cached identity pointers returned by `IDENTITY` is an optimization; callers may pass either cached pointers or distinct NUL-terminated buffers with equal contents.
- **Build staging and link pipeline:** Private binding package layout, runtime symbol prefix length, intermediate object filenames (`blood.a`, `binding.o`, `combined.o`), and heap allocation strategy for overflow frames or queued input snapshots.

## 3. Compatibility & Evolution Policy

- **Compatible extensions within v1:** Changes that preserve all v1 struct layouts, existing numeric codes, wire rules, and handle ownership guarantees (for example, adding a new feature-gated command that remains `UNSUPPORTED` when disabled) may be made within v1 only alongside external C consumer contract tests.
- **Incompatible changes require a separate versioned proposal:** Any breaking change — including changing `bridge_request_v1` or `bridge_reply_v1` size, alignment, or field offsets; renumbering existing selectors, statuses, or handle kinds; altering wire encoding rules; or changing handle ownership/cleanup semantics — must be proposed separately as a new ABI version (for example, `version = 2` with `bridge_request_v2` / `bridge_reply_v2`) so v1 consumers fail cleanly with `WRONG_LIBRARY` rather than misinterpreting memory.
