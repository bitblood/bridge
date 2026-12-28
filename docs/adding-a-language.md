# Adding a language target to Bridge

Bridge builds each target into the CLI. A backend describes the target, validates its settings, renders source files and packages native artifacts. The registry owns the shared steps for preview, generation and freshness checks.

## 1. Register the language and its names

Start with [`TargetId`](../pkg/bridge-core/target_sdk.blood). Add a variant, include it in `TargetId.catalog()` in the desired display order and return its `TargetSpec` from `TargetId.spec`. Supply a canonical lowercase name, an optional alias and the native and validated model names. Set `opt_in: true` to allow explicit selection while keeping it out of `TargetId.all()` and `--target all`. Use an empty validated model name when validation is unavailable and reject validated settings during preparation.

The canonical name is also the default output subdirectory. [Configuration and CLI parsing](../pkg/bridge-build/settings.blood) derive the target list, TOML section names, aliases, `--target all` and model labels from this catalog. For example, `bridge preview --target typescript` selects Node. Declaring both `node` and `typescript` in the TOML target list fails with `duplicate_target`. Distribution inventory lookup uses canonical names only.

Run `mise run test -k catalog -x` from the repository root as you work. An incomplete backend will produce compiler errors wherever a match still needs a case.

## 2. Implement the backend

Put the implementation in `pkg/bridge-langs/<lang>/` under `namespace bridge_langs`. Follow the existing [Python](../pkg/bridge-langs/python), [Node](../pkg/bridge-langs/node), [Go](../pkg/bridge-langs/go) or [Rust](../pkg/bridge-langs/rust) backend. Keep tests beside the code they exercise.

| File | Work owned by the backend |
| --- | --- |
| `<lang>_settings.blood` | Call `bridge_core.prepare_selection` and `resolve_styles`, validate names and renames, and return a `SelectionPlan` and typed settings from `<lang>_prepare`. Include all output-affecting settings in `<lang>_settings_surface`. |
| `<lang>_models.blood` | Emit host types, errors, signatures and validators. Reuse the casing and IR helpers in [target_sdk.blood](../pkg/bridge-core/target_sdk.blood). |
| `<lang>_runtime.blood` | Emit host bindings and codecs for the selected API. Use the supplied interface and `RuntimeNeeds` as described below. |
| `<lang>_pack.blood` | Return source files, examples and validation notes from `<lang>_render_with_settings`. Use `prepare_render_description`, `build_readme_shell` and `finalize_rendered` from [common.blood](../pkg/bridge-langs/common.blood). For a source module linking the archive directly, use `place_module_archive` in registry dispatch. Implement a separate packer for a wheel, addon or other host-specific format. |

### Runtime and validation

Read the ABI codes and limits from `abi.protocol`. [The protocol schema](../pkg/bridge-core/protocol.blood) owns the numeric values. [Native symbol helpers](../pkg/bridge-build/native_codes.blood) supply C spellings. [Host protocol helpers](../pkg/bridge-langs/protocol.blood) group commands and statuses, select handles and render C declarations. Follow the Go backend for selected declarations or Node for a complete C table. Read layout offsets using `field_offset`. For C declarations reuse [`push_c_record` and `arrow_c_header`](../pkg/bridge-build/native_abi.blood). Keep Arrow declarations and bindings behind `needs.has_arrow`.

[Native feature selection](../pkg/bridge-build/native_compile.blood) checks whether an operation actually uses Blood tasks before adding cancellation exports. An asynchronous host API alone does not require those symbols. If a capability needs new native exports, update `binding_symbols` so the generated Blood manifest and C names agree.

Review the supported rules in [validation_plan.blood](../pkg/bridge-core/validation_plan.blood), including field casing and constraints on containers. Emit only validators the host can enforce faithfully. Use `bridge_core.plan_validation` to identify deferred rules and surface them in preview, SDK documentation and the generated reference. Blood remains authoritative for deferred rules.

## 3. Connect the registry

In [registry.blood](../pkg/bridge-langs/registry.blood), add the following cases.

1. In `backend`, supply the display name, shared or static library kind, installation hint, formatter executable, arguments and optional configuration markers. `target_info` combines these with the core catalog for `bridge targets`.
2. Add the typed variant to `ResolvedSettings`. In `prepare_target_plan`, return the selection, renames, settings digest and resolved settings. The registry builds the common plan.
3. In `render_target_at`, apply any output override to the local settings and call the backend renderer. The original plan must remain reusable.
4. In `pack_target_plan`, attach the required native files to the artifact. In `target_install_hint`, produce the install command for the actual output directory. Reuse the same helper in the generated README where applicable.

Preview calls the renderer directly. Both generation and checking call `render_project` to resolve the install path, render and format the same source files. Checking uses an expected artifact and skips native compilation. Both paths use `assemble_generation`.

## 4. Finish the host integrations

| Surface | Required work |
| --- | --- |
| Starter TOML and tools | Set package or module naming in [init.blood](../pkg/bridge/init.blood) and runner requirements in [doctor.blood](../pkg/bridge/doctor.blood) via `host_tools`. Add checks for any special headers or tools. Static targets already probe `ar`. |
| Documentation | Supply host names and metadata in [docs_gen.blood](../pkg/bridge-langs/docs_gen.blood). Review error presentation in [explain.blood](../pkg/bridge/explain.blood). |
| Consumer tests | Add a runner such as [test_cmd_rust.blood](../pkg/bridge/test_cmd_rust.blood) and dispatch to it from `execute_target_tests` in [test_cmd.blood](../pkg/bridge/test_cmd.blood). |
| Distribution | Select the artifact collector in [package_stage.blood](../pkg/bridge-build/package_stage.blood) and share [module staging](../pkg/bridge-build/module_stage.blood) when shipping sources with a static archive. Implement the isolated consumer check in [package_verify.blood](../pkg/bridge/package_verify.blood). |

## 5. Verify behavior

Opt-in backends can call `assert_target_renders` and `assert_target_deterministic` directly. Cover unsupported features with explicit rejection tests as in [rust_e2e_tests.blood](../pkg/bridge-testkit/rust_e2e_tests.blood).

The [cross-language contracts](../pkg/bridge-testkit/contract.blood) iterate `available_targets()`. Add expectations for required files, validated models, Arrow presence and absence, and renamed symbols. Include an actual installed-package test with `testkit_env_without_blood` from [test_env.blood](../pkg/bridge-testkit/test_env.blood). Exercise a successful call and a declared error.

Verify the default directory and a custom `--out` path. Generate twice to check determinism, then use `bridge check --api-diff` and confirm no changes. Verify that a stale file fails the check. Run `mise run gate` and `mise run integration` from the repository root.

## Migrating an existing backend

Ordinary Blood libraries still only need `bridge.toml`. Authors who opt into advanced APIs can continue to use `bridge_core` for macros, services and Arrow batches. The following changes concern workspace-internal helpers used by backend maintainers.

| Previous helper | Replacement |
| --- | --- |
| `py_pack_plan`, `node_pack_plan`, `go_pack_plan` | Prepare a plan with `prepare_target_plan(id, description, config)` and pass it to `pack_target_plan(project, plan, built)`. |
| Per-language `*_settings_with_project_out` and `*_format_rendered` | Use `pack_target_plan` or `pack_target_plan_check(project, plan, abi)`. For an in-memory preview use `render_target_plan(plan, abi)`. |
| `C_ABI_CORE_STATUS_ENUM`, `C_ABI_FULL_ENUMS` and `PY_ACCEL_ARROW_DECLS_C` | Generate complete bindings with `go_render_abi`, `node_render_addon_c_for` or `py_render_accel_c`. The accelerator record helper fragment alone no longer includes protocol declarations. |
