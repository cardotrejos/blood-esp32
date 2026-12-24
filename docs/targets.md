# Build targets

Pass a short name or an LLVM triple to `--target` on `blood build`, `blood run` or `blood profile`.
The compiler reads every target from `TARGET_PROFILES` in
[`compiler/codegen/target_profile.blood`](../compiler/codegen/target_profile.blood).

## Supported targets

| Short name | Canonical LLVM triple | Outputs (`--emit`) | Status |
| --- | --- | --- | --- |
| `macos-arm64` | `aarch64-apple-darwin` | `exe`, `cdylib`, `staticlib`, `dylib`, `ir` | Tested in CI (macOS 15.0 floor); release binary |
| `macos-x64` | `x86_64-apple-darwin` | `exe`, `cdylib`, `dylib`, `ir` | Cross-compile only (15.0 floor; no `staticlib`, no CI) |
| `linux-x64` | `x86_64-unknown-linux-gnu` | `exe`, `cdylib`, `staticlib`, `dylib`, `ir` | Tested in CI (Ubuntu 24.04); release binary |
| `linux-arm64` | `aarch64-unknown-linux-gnu` | `exe`, `cdylib`, `staticlib`, `dylib`, `ir` | Release CI (cross-built and QEMU-smoked) |
| *(triple only)* | `x86_64-unknown-linux-musl` | `exe`, `staticlib`, `ir` | Cross-compile (needs `musl-dev` or `BLOOD_MUSL_SYSROOT`) |
| *(triple only)* | `aarch64-unknown-linux-musl` | `exe`, `staticlib`, `ir` | Cross-compile (needs `musl-dev` or `BLOOD_MUSL_SYSROOT`) |
| `windows-x64` | `x86_64-pc-windows-msvc` | `exe`, `cdylib`, `dylib`, `ir` | Experimental; tested in CI (`windows.yml`) |
| `windows-arm64` | `aarch64-pc-windows-msvc` | `exe`, `cdylib`, `dylib`, `ir` | Experimental, cross-compile only (ABI checks only) |
| `wasm32-unknown` | `wasm32-unknown-unknown` | `exe`, `cdylib`, `ir` | Tested in CI (`ui-preview`); needs `wasm-ld` |
| `wasm32-wasi` | `wasm32-wasip1` | `exe`, `cdylib`, `ir` | Cross-compile (no syscalls linked); needs `wasm-ld` |
| `ios-arm64` | `arm64-apple-ios17.4` | `staticlib`, `ir` | Cross-compile on macOS (Xcode SDK) |
| `ios-sim-arm64` | `arm64-apple-ios17.4-simulator` | `staticlib`, `ir` | Cross-compile on macOS (Xcode SDK) |
| `maccatalyst-arm64` | `arm64-apple-ios17.4-macabi` | `staticlib`, `ir` | Cross-compile on macOS (Xcode SDK) |
| `tvos-arm64` | `arm64-apple-tvos17.4` | `staticlib`, `ir` | Cross-compile on macOS (Xcode SDK) |
| `tvos-sim-arm64` | `arm64-apple-tvos17.4-simulator` | `staticlib`, `ir` | Cross-compile on macOS (Xcode SDK) |
| `visionos-arm64` | `arm64-apple-xros1.1` | `staticlib`, `ir` | Cross-compile on macOS (Xcode SDK) |
| `visionos-sim-arm64` | `arm64-apple-xros1.1-simulator` | `staticlib`, `ir` | Cross-compile on macOS (Xcode SDK) |
| `watchos-arm64` | `arm64-apple-watchos26.0` | `staticlib`, `ir` | Cross-compile on macOS (Xcode SDK; 26.0+ only) |
| `watchos-sim-arm64` | `arm64-apple-watchos10.4-simulator` | `staticlib`, `ir` | Cross-compile on macOS (Xcode SDK) |
| `esp32s3` | `xtensa-esp-unknown-elf` | `staticlib` | Experimental ESP-IDF component using Espressif Clang |
| `android-arm64` | `aarch64-unknown-linux-android28` | `exe`, `cdylib`, `dylib`, `ir` | Cross-compile (Android NDK API 28+, no `staticlib`) |

## ESP32-S3 static libraries

This experimental port targets the Xtensa LX7 in the ESP32-S3. Use a matching Espressif
LLVM toolchain with its `clang` and `llvm-ar` on `PATH`. The tested compiler is
[Espressif Clang 22.1.4](https://github.com/espressif/llvm-project/releases/tag/esp-22.1.4_20260825).
Set `BLOOD_CC` for the cross-build only. Start from a Blood package with a declared
`ffi.symbols` list and scalar or byte-slice `@export` functions.

```sh
BLOOD_CC="$ESP_CLANG_ROOT/bin/clang" PATH="$ESP_CLANG_ROOT/bin:$PATH" \
  blood build paper --target esp32s3 --emit staticlib \
    --emit-header build/TintaPaper.h -o build/libTintaPaper.a
xtensa-esp32s3-elf-readelf -h build/libTintaPaper.a
```

The archive contains little-endian ELF32 Xtensa objects. The generated C header uses
a pointer and a 32-bit `size_t` for a slice. Include it from an ESP-IDF component,
add the archive to `target_link_libraries` after `idf_component_register`, and let
ESP-IDF provide startup, the windowed ABI, TLS, libc, the linker script and the image.
The example assumes an existing `build` directory and an activated ESP-IDF toolchain.

ESP-IDF reserves the ELF thread-local data in **each** task's stack. Check the
`TLS` row of `xtensa-esp32s3-elf-readelf -lW firmware.elf` after linking. The
reference application adds 516 bytes before alignment. Stock 1280-byte IPC tasks
overflowed at boot on ESP-IDF 5.5.5. The reference sets `CONFIG_ESP_IPC_TASK_STACK_SIZE=3072`,
reserves extra space for idle and timer tasks, and checks IPC stack margins under
load. Size your tasks for your own image. The Xtensa backend also suppresses
frame pointers because the windowed ABI passes its sixth word in A7, which
Espressif LLVM 22.1.4 may overwrite in a non-leaf prologue.

Use one Blood library per firmware. Checked traps terminate through the processor's
exception path. There are no desktop trap-recovery hooks. The port does not support
standalone executables, dynamic libraries, by-value C aggregates or a host OS service
layer. The driver rejects sanitizer, LTO and PGO builds on this target. It does not
select a chip for other members of the ESP32 family.

## Other accepted spellings

- **WebAssembly aliases:** `wasm32` maps to `wasm32-unknown-unknown`; `wasi` and `wasip1` map to `wasm32-wasip1`.
- **Linux triples:** Distro vendor tokens from `clang -dumpmachine` (e.g. `x86_64-redhat-linux-gnu`, `x86_64-alpine-linux-musl`), `amd64` and `arm64` are accepted.
- **Apple triples:** Omitted or newer versions normalize to the floor (macOS 15.0 / `darwin24`); lower `macos`/`macosx`, `darwin<N>` and Apple app versions are refused. Override macOS with `MACOSX_DEPLOYMENT_TARGET` ([defaults](blood-defaults.md#macos-version)). `arm64_32`, `arm64e` and 32-bit Apple targets are unsupported.
- **Android triples:** `android` defaults to API 28; `android<N>` is accepted for `N >= 28`. Set `ANDROID_NDK_HOME`, `ANDROID_HOME` or `BLOOD_CC` when linking.

## Notes

- `staticlib` works for arm64 Apple, Linux ELF (glibc/musl) and ESP32-S3 targets.
- Linux musl builds isolate `c_sources` via `-nostdlibinc -isystem` (`musl-dev`, native musl, or `BLOOD_MUSL_SYSROOT`); `--emit ir` stays host-free.
- Apple app targets (iOS, Mac Catalyst, tvOS, visionOS, watchOS) link only `--emit staticlib` (`--emit ir` also works).
- `dylib` is a hot-reload image paired with a native host built with `--export-rt`.
- WebAssembly objects and linking (`--emit exe`, `cdylib`; not `ir`) need Clang with `wasm32` and `wasm-ld`; on macOS, Apple CLT lacks `wasm32`, so install Homebrew LLVM/LLD (`brew install llvm lld`) or set `BLOOD_CC` and `BLOOD_WASM_LD`.
- See [`guide/ffi.md`](guide/ffi.md) for C library, Apple SDK and WebAssembly details, and [`windows-bootstrap.md`](windows-bootstrap.md) for building on Windows.
