# Next-Backend Evaluation: Typed C11 Consumer & C / C++ / Rust Feasibility

**Status:** Rust is available by explicit selection. See the [implementation findings](#7-rust-implementation-findings).
**ABI baseline:** Bridge Native ABI v1 ([`docs/native-abi-v1.md`](native-abi-v1.md))  
**Executable experiment:** [`pkg/bridge-testkit/c_wrapper_eval_tests.blood`](../pkg/bridge-testkit/c_wrapper_eval_tests.blood) (`mise run test -k 'c_wrapper_eval' -x`)

This document records the findings from building and executing a typed C11 wrapper directly over the existing Bridge v1 native entry point (`b<build>_invoke`), comparing its results against the canonical T01 `shared_cases()` dataset, and estimating the effort required to support C, C++, or Rust as the next Bridge backend.

---

## 1. Experiment Summary

We compiled a standalone `calc` Blood package into a native shared library (`bridge_build.build_library(..., .Shared)`) and wrote a minimal typed C11 wrapper (`calc_c_api.h` + `calc_c_api.c`) directly on top of `bridge.h` and `b<build>_invoke`:

| Category | Operation | Cases Verified (T01 `shared_cases()`) | Notes |
| --- | --- | --- | --- |
| Scalar | `calc.add` | `add_basic` (`19 + 23 = 42`), `add_i64_exact` (`9007199254740992 + 5 = 9007199254740997`) | Exact 64-bit two's-complement `int64_t` with zero precision loss |
| Record + list + Unicode + optional | `calc.make_user` | `make_user_record` (`id = 9007199254740995`, `"Ada Lovelace"`, `email = None`, `roles = ["admin", "dev", "日本語"]`) | Length-prefixed UTF-8 strings + NUL termination, explicit `calc_user_free` |
| Declared failure | `calc.safe_div` | `safe_div_ok` (`5`), `safe_div_by_zero` (`DivideByZero`), `safe_div_negative` (`NegativeInput { value: -9007199254740993 }`) | Decodes `[u32 variant][payload]` from `ST_DECLARED_FAILURE` (single-failure wire format) |
| Ownership & overflow | `make_user` (>4 KiB), `safe_div` (4B cap) | >4 KiB record overflow `TAKE`, 4B-cap failure overflow `TAKE` & `DISCARD`, idempotent double `calc_user_free` | Tracked allocator confirms `live_allocs == 0`; `SEL_SIZE` after `SEL_DISCARD` returns `ST_INVALID_HANDLE (15)` |

- **Build flags:** `-std=c11 -Wall -Wextra -Werror -O2` (zero warnings).
- **Runtime isolation:** The compiled C binary executes with `blood` removed from `PATH` and matches all 6 tested T01 `shared_cases()` entries with zero mismatches via `bridge_testkit.compare_shared_case`.

---

## 2. Caller Code Required

### Consumer-side call sites (what an application author writes)

A typed C11 wrapper hides `bridge_request_v1`, `bridge_reply_v1`, 4-tier identity strings, wire encoding, and `FRAME` overflow handling behind a plain C header (`calc_c_api.h`):

```c
// 1. Scalar (zero heap allocation)
int64_t sum = 0;
calc_error_t err;
if (calc_add(9007199254740992LL, 5LL, &sum, &err) != CALC_OK) { /* handle */ }

// 2. Declared failure (discriminated status + typed error struct)
int64_t quot = 0;
calc_status_t st = calc_safe_div(-9007199254740993LL, 2LL, &quot, &err);
if (st == CALC_ERR_NEGATIVE_INPUT) {
    // err.negative_value == -9007199254740993LL
}

// 3. Record with owned strings/lists (explicit cleanup required)
const char *roles[] = { "admin", "dev", "日本語" };
const size_t role_lens[] = { 5, 3, 9 };
calc_user_t user;
if (calc_make_user(9007199254740995ULL, "Ada Lovelace", 12, 36,
                   roles, role_lens, 3, &user, &err) == CALC_OK) {
    // use user.id, user.name, user.has_email, user.roles[i] ...
    calc_user_free(&user); // mandatory to avoid leaks
}
```

### Generated wrapper footprint

For the 3 operations (`add`, `safe_div`, `make_user`) and 2 compound types (`User`, `CalcError`):

- **Public header (`calc_c_api.h`):** ~55 LOC (status enum, error struct, `calc_user_t`, `calc_user_free`, operation prototypes).
- **Shared runtime/codec (`calc_c_api.c`):** ~175 LOC (bounded wire reader/writer, `make_req`, `dispatch_bytes` with inline buffer + `KIND_FRAME` `TAKE`/`DISCARD` fallback).
- **Per-type & per-operation generated code:** ~140 LOC (~30–50 LOC per operation, ~35 LOC per record decoder + destructor).

Because Bridge v1 already exposes a single C11 entrypoint (`b<build>_invoke`), **zero C ABI changes** are needed to support C, C++, or Rust.

---

## 3. Ownership Ergonomics

### C11
- **ABI handles are cleanly encapsulated:** The wrapper absorbs inline-vs-overflow `KIND_FRAME` branching and guarantees `SEL_DISCARD` on allocation or `SEL_TAKE` failure, so callers never touch `bridge_reply_v1` or `FRAME` handles.
- **Decoded value ownership is manual and error-prone:** Every record containing strings, bytes, lists, maps, or optional strings requires:
  - A dedicated `<type>_free(T *)` destructor that recursively frees nested buffers and zeroes the struct for idempotency.
  - Careful `memset(out, 0, sizeof *out)` + `goto fail` unwinding inside generated decoders so partial allocations never leak on truncated/corrupt frames or OOM.
  - Explicit `(const char *, size_t)` pairs for binary-safe UTF-8 strings (since Blood `str` may contain embedded NUL bytes; the wrapper appends a trailing `'\0'` for C ergonomics while preserving exact `*_len`).
- **Error propagation is verbose:** Callers must check `calc_status_t` and inspect an out-parameter `calc_error_t` on every call. Operations with multiple declared failure types require a tagged union error struct and its own destructor if any failure carries owned strings/lists.
- **Stateful clients/streams:** Would require opaque `calc_client_t *` / `calc_stream_t *` handles with explicit `calc_client_close` / `calc_stream_release` calls.

### C++20
- **High ergonomics over the same v1 ABI:** Returning `std::expected<T, E>` (or throwing typed exceptions) with `std::string`, `std::vector<T>`, `std::optional<T>`, and RAII move-only `Client`/`Stream`/`ArrowBatch` wrappers eliminates all manual `*_free` calls and partial-decode leak hazards.
- **Header-only wrapper over C11 or direct `bridge.h`:** A C++ backend can call `b<build>_invoke` directly without an intermediate C11 wrapper, avoiding double-copying decoded strings/vectors.

### Rust
- **Best 1:1 semantic match with Blood:** Blood's `Option<T>`, `Vec<T>`, `str`, algebraic `enum` failures, and linear handles map directly to Rust's `Option<T>`, `Vec<T>`, `String`, `Result<T, E>`, and `Drop`-managed handle wrappers (`Client`, `Stream`, `ArrowBatch`).
- **Zero-copy ABI binding:** `#[repr(C)]` definitions of `BridgeRequestV1` (96B) and `BridgeReplyV1` (64B) call `extern "C" { fn b<build>_invoke(...); }` directly with `std::mem::size_of` / `offset_of!` compile-time assertions matching `docs/native-abi-v1.md`.
- **No leak footguns:** `Drop` automatically invokes `SEL_DISCARD`, `SEL_CLOSE`, `SEL_STREAM_RELEASE`, and `SEL_ARROW_RELEASE` on early returns and panics.

---

## 4. Portability Limits

1. **64-bit pointer & little-endian assumptions:** `bridge_request_v1` (96 bytes, 8-byte aligned) and `bridge_reply_v1` (64 bytes, 8-byte aligned) assume 64-bit pointers (`sizeof(void *) == 8`) and little-endian wire layout. This matches all current Blood native targets (macOS arm64, Linux x86-64-v3, Linux arm64, Windows x86-64), but precludes 32-bit or big-endian hosts without a new ABI version.
2. **Per-build symbol coupling (`b<build>_invoke`):** Because the exported symbol encodes the build hash, generated C/C++/Rust glue must be shipped strictly paired with its compiled library (`.dylib`/`.so`/`.dll` or `.a`). Mismatches fail fast at link time (missing symbol) or runtime (`ST_WRONG_LIBRARY = 9`), but preclude drop-in ABI-stable shared-library replacement across rebuilds without a stable shim.
3. **Dynamic loader & linker portability (C/C++):**
   - macOS uses `-Wl,-rpath,@loader_path` / `install_name_tool`; Linux uses `-Wl,-rpath,$ORIGIN`; Windows requires `.dll` + `.lib` import libraries and `PATH`/side-by-side DLL lookup.
   - Static linking (`.a`) avoids runtime loader paths but requires propagating platform system link libraries (`-lpthread`, `-lm`, `-ldl`, or macOS frameworks / Windows libs) to downstream CMake/pkg-config/Cargo builds.
4. **C11 compiler variance (MSVC):** Standard C11 compiles cleanly under Clang and GCC (`-std=c11 -Wall -Wextra -Werror`), but MSVC requires `/std:c11` (VS 2019 16.8+) and has quirks around `<stdalign.h>` / `_Static_assert` and symbol visibility (`__declspec(dllimport)`).
5. **Allocator boundary:** Decoded C values are allocated on the host C heap (`malloc`/`free`). A production C backend should either guarantee pairing with `<pkg>_free` (required on Windows where CRT heaps can differ across DLL boundaries) or accept an optional custom allocator struct.
6. **Concurrency & async:** Synchronous `SEL_DISPATCH` / `SEL_QUICK` works out of the box on any thread (the v1 ABI requires no thread-registration hooks). However, C11 has no standard async runtime; supporting `SEL_ADMIT` / `SEL_COMPLETE`, callbacks, and streams in C requires either blocking wrappers or callback-based polling APIs, whereas Rust (`Future`/`Stream` or blocking + `tokio` optional) and C++20 (blocking or coroutine adapters) have cleaner idioms.

---

## 5. Estimated Effort: C vs. C++ vs. Rust Backend

Following [`docs/adding-a-language.md`](adding-a-language.md), any new backend plugs into `bridge_core.TargetId`, `bridge_build/settings.blood`, `pkg/bridge-langs/<lang>/`, `pkg/bridge-langs/registry.blood`, and `pkg/bridge-testkit/contract.blood`.

| Dimension | C11 Backend (`c`) | C++20 Backend (`cpp`) | Rust Backend (`rust`) |
| --- | --- | --- | --- |
| **Native library kind** | `.Shared` or `.Static` | `.Shared` or `.Static` | `.Static` (linked via `build.rs`) |
| **Estimated backend LOC** | ~1,400–2,000 LOC (4–5 files) | ~1,600–2,200 LOC (4–5 files) | ~1,600–2,300 LOC (4–5 files) |
| **Estimated effort (MVP: sync + records + errors + Shape + packaging)** | 1.5–2 weeks | 2–2.5 weeks | 1.5–2 weeks |
| **Full parity (clients, callbacks, paging, streams, Arrow C Data)** | +2–3 weeks (complex manual ownership & callback C APIs) | +2 weeks (RAII handles, `std::function` callbacks) | +1.5–2 weeks (`Drop`, traits/closures, `arrow-array` FFI) |
| **Packaging & distribution** | High friction (CMake `Config.cmake` + `pkg-config` + rpath/DLL differences) | High friction (CMake + C++ standard/ABI/exception-mode matrix) | Low friction (self-contained Cargo crate with `build.rs` + bundled `lib*.a`) |
| **Shape validated models** | Manual `*_validate()` functions returning issue arrays | Constructor/factory validation returning `std::expected` | Newtypes / `TryFrom` / `validate()` returning typed errors |
| **Consumer safety & ergonomics** | Low (manual `*_free`, no RAII, easy leaks) | High (RAII, `std::optional`/`std::vector`, exceptions or `expected`) | Very high (borrow checker, `Result`/`Option`, `Drop` guarantees) |
| **Recommended priority** | Build only if raw C embedding is explicitly requested | Consider as header-only layer over C ABI if C++ users demand it | **Recommended next backend** |

---

## 6. Recommendation & Registry Policy

1. **Prioritize Rust as the next full Bridge backend.** It maps 1:1 to Blood's type, error, and ownership model, compiles directly against Bridge's `.Static` archive via a generated Cargo crate (`build.rs` + `#[repr(C)]` v1 bindings), avoids cross-OS dynamic-loader (`rpath`/DLL) distribution pain, and integrates cleanly with the Apache Arrow C Data Interface (`arrow-array::ffi`).
2. **Keep C11/C++ as a secondary option.** The v1 native ABI (`b<build>_invoke` + `bridge.h`) already allows C/C++ integrators to write thin handwritten wrappers (~175 LOC shared runtime + ~40 LOC/op) without any ABI changes. A full generated C/C++ backend should wait until there is concrete demand for CMake/pkg-config distribution.
3. **Keep experimental targets out of the default registry.** The default list in `bridge_langs.available_targets()` remains `python`, `node`, `go`. The CLI accepts `rust` by name. Any future backend must remain out of the default registry until its own contract tests, host-runtime E2E tests (with `blood` removed from `PATH`), and local packaging/staging verification pass.

## 7. Rust implementation findings

The [Rust backend](../pkg/bridge-langs/rust) generates a Cargo path dependency with a static archive and a build script. The runtime generates request and reply layouts from the supplied ABI, checks sizes and offsets at compile time, and uses `Drop` to discard untaken overflow frames. It needed no native ABI changes.

| Decision | Evidence from the fourth backend |
| --- | --- |
| Distinguish discoverable targets from defaults | Explicit Rust selection works in CLI and TOML. The default three languages keep their existing contract, including Arrow and validated models. |
| Share source module packaging | Cargo and cgo need the same archive checks, staging of sources and host files, and relocation into a clean consumer directory. Their archive destinations and manifest validation differ. |
| Share Cargo execution | Authored tests and staged verification both run a separate offline project. An isolated Cargo home prevents host compiler wrappers from changing these checks. |
| Keep typed dispatch and host codecs | Preview, generation, freshness checks and distribution already reuse the existing pipeline. Rust ownership, error variants and wire decoding need language-specific code. A plugin loader or universal template engine would still need these decisions. |

The [consumer test](../pkg/bridge-testkit/rust_e2e_tests.blood) removes the producer before building the staged crate. With Cargo on PATH it checks exact integers, declared failures with and without payloads, a record containing Unicode and embedded NULs, and oversized replies. The [runtime tests](../pkg/bridge-langs/rust/rust_runtime_tests.blood) use a synthetic peer to exercise failed transfers. Promotion into the default set still requires support for the shared feature contracts and verification on the other release hosts.
