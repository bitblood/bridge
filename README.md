# bridge

`bridge Ada` prints `Hello, Ada!`.

## Install

See the [latest release](https://github.com/bitblood/bridge/releases/latest).

## Develop

You need Git, [mise](https://mise.jdx.dev/) and Clang 16+. mise installs Blood and Bandage.

```sh
mise trust
mise run setup   # get dependencies, the official Blood skill and the pre-commit hook
mise run gate    # check and test all packages
mise run dev Ada # run the current code without a build
```

The CLI entry `bridge.main` is declared in `pkg/bridge/package.blood` and defined in `pkg/bridge/main.blood`. The gate also builds `dist/bridge`. To try it from other folders, link it once: `ln -s "$PWD/dist/bridge" ~/.local/bin/`. Then `mise run build` updates it.

Add packages with `mise exec -- blood new pkg/my-tool` or `mise exec -- blood new --lib pkg/text-tools`. Run an additional CLI by its entry point with `mise exec -- blood run my_tool.main`.

Add your own commands to `mise.toml`. Shared tasks live in `.mise/config.toml`. Coding agents start from [AGENTS.md](AGENTS.md).

## License

[Apache License 2.0](LICENSE)
