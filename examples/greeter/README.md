# greeter

Standalone Blood library compiled into typed Python, Node.js, and Go SDKs with `bridge`.

By default, `bridge` writes generated SDKs to `./.bridge-out` (dot-prefixed so `blood check` ignores generated packages and symlinks).

```sh
bridge preview --target all
bridge generate --target all --out ./.bridge-out
bridge check --target all --out ./.bridge-out
bridge test --target all --cases ./bridge.cases.json
```
