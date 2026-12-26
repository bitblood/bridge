# Adding a Language Target to Bridge

Bridge isolates language-specific rendering and packaging from Blood inspection, Shape discovery, and native C ABI compilation. Adding a new host language (such as Rust, Java, C#, Swift, or Kotlin) follows five small steps and automatically plugs into the CLI and cross-language contract test suite.

## 1. Register the target ID and config alias

1. Add a new variant to `bridge_core.TargetId` in [`pkg/bridge-core/target_sdk.blood`](../pkg/bridge-core/target_sdk.blood):
   - Update `TargetId`, `TargetId.from_str`, `TargetId.as_str`, and `TargetId.all`.
   - `TargetId.default_subdir` automatically uses `TargetId.as_str(t)`.
2. Wire config and CLI parsing in [`pkg/bridge-build/settings.blood`](../pkg/bridge-build/settings.blood):
   - Add `TargetConfig { target: .<Lang> }` to `Config.empty()`.
   - Accept the section name in `parse_config`, `parse_target_section_name`, and `add_cli_targets`.
   - Reuse existing `TargetConfig` fields (`common`, `module_path`, `errors`, `initialisms`, `out_dir`) whenever possible before adding a new language-specific field.

## 2. Reuse `bridge_core` Target SDK and `bridge_langs/common.blood`

Do not re-implement IR traversal, casing, Shape bound math, README formatting, or external formatter execution. Reuse the shared primitives:

- **In [`pkg/bridge-core/target_sdk.blood`](../pkg/bridge-core/target_sdk.blood):**
  - Casing & naming: `to_snake_case`, `to_camel_case`, `to_pascal_case`, `to_pascal_case_initialisms`, `default_failure_type_name`, `lookup_rename`.
  - IR queries: `find_value`, `find_source`, `find_client_facts`, `find_callback_decl`, `visible_params`, `trailing_defaulted_record`, `is_plain_enum`, `is_plain_value_enum`, `collect_failure_types`, `collect_callback_ops`.
  - Shape & Arrow helpers: `effective_int_bounds_all`, `collect_deferred_rules`, `uses_arrow`.
- **In [`pkg/bridge-langs/common.blood`](../pkg/bridge-langs/common.blood):**
  - `build_readme_shell(ReadmeSpec)` for consistent installation, usage, deferred-rule, capability, and runtime-limit documentation.
  - `apply_optional_formatter(...)` for `FormatterMode.Auto` / `.None` / `.Explicit` staging and invocation.
  - `field_offset(layout, name)` and `field_width(layout, name)` for exact C ABI struct offsets (`bridge_request_v1` / `bridge_reply_v1`).
  - `validations_for(d, owner_origin, field_name)`, `doc_of(...)`, `settings_surface_digest(...)`, and `langs_error(...)`.

## 3. Implement `pkg/bridge-langs/<lang>/`

Create a subfolder `pkg/bridge-langs/<lang>/` in `namespace bridge_langs` (following the layout of `python/`, `node/`, and `go/`). Keep every file under 1,500 lines and every function under 150 lines by splitting responsibilities across focused files:

| File | Responsibility |
| --- | --- |
| `<lang>_settings.blood` | Resolve defaults from `bridge_build.TargetConfig`, check reserved keywords and host naming collisions, validate exclusions/renames via `bridge_build.validate_target_config`, and return `bridge_core.Selection` (`<lang>_validate`). |
| `<lang>_models.blood` | Render data types, enums, error types, and operation signatures for both `ModelStyle.Native` and `ModelStyle.Validated` (applying Shape rules from `validations_for` and `effective_int_bounds_all`). |
| `<lang>_runtime.blood` | Emit native FFI loader/binding glue, binary wire codec, client/callback/stream runtime helpers, and optional Arrow C Data Interface bindings (only when `bridge_core.uses_arrow(selected)` is true). |
| `<lang>_pack.blood` | Assemble `bridge_core.Rendered` (`<lang>_render`), run `apply_optional_formatter`, bundle the compiled native library (`Shared` or `Static`) into `bridge_build.Generation` (`<lang>_pack`), and build the compile-free check baseline (`<lang>_pack_check`). |

Split client/callback/stream or ABI emitters into sibling files (for example `<lang>_clients.blood` or `<lang>_abi.blood`) if a file grows large. Add unit tests alongside the backend in `pkg/bridge-langs/<lang>_tests.blood`.

## 4. Wire the target in `pkg/bridge-langs/registry.blood`

Connect the new backend in a single dispatch file, [`pkg/bridge-langs/registry.blood`](../pkg/bridge-langs/registry.blood):

1. Add a `TargetInfo` entry in `target_info(id)`:

```blood
.Rust => TargetInfo {
    id: .Rust,
    display_name: "Rust",
    default_subdir: "rust",
    library_kind: .Static, // .Shared for dynamic loader, .Static for archive linking
    default_models: "struct",
    validated_models: "validator",
    formatter_tool: "rustfmt",
    install_hint: "cargo add --path ./bridge-out/rust",
}
```

2. Add one match arm in each registry entrypoint:
   - `validate_target` -> `<lang>_validate(d, config)?`
   - `render_target` -> `<lang>_render(d, config, abi)?`
   - `pack_target` -> `<lang>_pack(p, d, config, built)?`
   - `pack_target_check` -> `<lang>_pack_check(p, d, config, abi)?`

`bridge targets`, `bridge preview`, `bridge generate`, and `bridge check` in [`pkg/bridge/cli.blood`](../pkg/bridge/cli.blood) automatically discover and execute the new target via `bridge_langs.available_targets()` and the registry functions.

## 5. Inherit the contract suite and add E2E checks

Because [`pkg/bridge-testkit/contract.blood`](../pkg/bridge-testkit/contract.blood) loops over `bridge_langs.available_targets()`, your target immediately runs through:

- `assert_all_targets_render` — valid relative paths, required manifest files, non-empty signatures, and byte-for-byte determinism.
- `assert_shape_models_all_targets` — validated model generation, narrowed integer bounds, and deferred validation reporting.
- `assert_arrow_isolation_all_targets` — strict zero-overhead isolation when Arrow is unused, and full Arrow bindings when `ArrowBatch` is exported.
- `assert_renames_and_excludes_all_targets` — symbol exclusion, host renaming, and rejection of dangling renames.

Update the four per-target match arms in `contract.blood`:
- `assert_expected_target_files` — assert your language's required manifest/entrypoint files exist.
- `assert_validated_target_output` — assert Shape bounds and validator annotations appear in validated mode.
- `assert_has_arrow_markers` — assert your Arrow C Data Interface entrypoints appear only when `ArrowBatch` is active.
- `target_rename_spelling` — provide a valid idiomatic identifier for the target's rename test.

Then add a real host-runtime execution test in [`pkg/bridge-testkit/e2e_tests.blood`](../pkg/bridge-testkit/e2e_tests.blood) using `consumer_env_without_blood` to prove the generated SDK builds/runs in the host runtime with `blood` removed from `PATH`.

## Upgrading an existing language backend

When extending Python, Node.js/TypeScript, or Go (for example, adding a new model feature, ABI capability, or packaging option):

1. **Preserve determinism:** Sort emitted collections and hash any new config option into `settings_surface_digest(...)` so `bridge check` detects configuration drift reliably.
2. **Preserve Arrow isolation:** Guard every Arrow header, class, or command branch behind `bridge_core.uses_arrow(selected)` and verify with `assert_arrow_isolation_all_targets`.
3. **Keep Shape authoritative in Blood:** Emit host validators for constraints that map cleanly (`effective_int_bounds_all`, `validations_for`), and surface unmapped rules via `collect_deferred_rules` in `Rendered.deferred` and `build_readme_shell`.
4. **Verify everything:** Run `mise run gate` to confirm `layout`, `blood check`, `blood lint`, `bandage` complexity limits (`< 50` complexity, `< 150` lines/fn, `< 1,500` lines/file), all unit/contract/E2E tests, and the `dist/bridge` release build pass.
