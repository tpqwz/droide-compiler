# Droide compiler

Version 0.1.0-alpha.1. This is the headless compiler, split out of the Droide studio so it can be built and changed on its own. It has no window. `droide build` writes a signed APK. Signing uses a debug key in `~/.local/share/droide/` and does not call another program.

The license is [MIT](LICENSE).

```sh
cargo build --release --locked
cargo test --locked

./target/release/droide build examples/Hello
./target/release/droide run examples/Hello
./target/release/droide analyze examples/Hello
./target/release/droide new apps/Demo --name Demo --package com.example.demo
./target/release/droide --version
```

`run` installs with `adb` and starts the main activity. If nothing is in the `device` state, it boots the first emulator image and waits until Android is up.

The toolchain is Rust 1.99.1, recorded in `rust-toolchain.toml`. `droide --version` prints the version in `Cargo.toml`.

A push to `main` builds that executable on Linux, macOS, and Windows. Each run uploads one zip, `droide-compiler-<version>-<os>-<arch>.zip`, containing `droide`. A tag `v<version>` that matches `VERSION` publishes those zips on the Releases page.

## Project

```
project.json
forms/<Name>.form.json
forms/<Name>.droid
units/<Name>.droid
native/<Name>.nc
native/<Name>.c
native/<Name>.cc
build/app.apk
```

`examples/` holds the sample projects this compiler builds. One test also reads `../tlnotes-android` when that tree sits beside this repo, and skips when it does not.

## What the APK contains

`AndroidManifest.xml` (binary XML, no `resources.arsc`), `classes.dex` (DEX 035), `libdroide.so` when a `.nc` file has functions, and `libdroide_ndk.so` when a C or C++ file exports a function. Both ABIs are `arm64-v8a` and `x86_64`. Signing is APK Signature Scheme v2 with a debug key in `~/.local/share/droide/`. Minimum SDK 24, target SDK 28.

`.nc` code is `i32` arithmetic: no pointers, no libc, no heap. A routine has a 16-register window. A `DROIDE_EXPORT` function in `native/*.c` or `native/*.cc` may use pointers and the C library. NDK clang compiles that body.

## License

The compiler is [MIT](LICENSE) licensed. An application you build with it keeps its own license.
