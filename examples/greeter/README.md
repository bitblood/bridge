# greeter

Standalone Blood library compiled into typed Python, Node.js, and Go SDKs with `bridge`.

By default, `bridge` writes generated SDKs to `./.bridge-out` (dot-prefixed so `blood check` ignores generated packages and symlinks).

```sh
bridge preview
bridge generate
bridge check
bridge test --cases ./bridge.cases.json
```
