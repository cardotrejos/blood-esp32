# ESP32-S3 static libraries

This experimental port targets the Xtensa LX7 in the ESP32-S3.
The [Tinta example](https://github.com/cardotrejos/tinta/tree/main/Examples/Uptime) builds a
small library for the ESP timer without requiring a board.

Put Espressif’s `clang` and `llvm-ar` on `PATH` for the Xtensa build. We tested
[Espressif Clang 22.1.4](https://github.com/espressif/llvm-project/releases/tag/esp-22.1.4_20260825).
Set `BLOOD_CC` only for that build. Start from a Blood package with a declared
`ffi.symbols` list and scalar or byte-slice `@export` functions.

The target has its own `std.os.Os.BareMetal` value (raw tag 4) and
`@target(os: "baremetal")` mask. A Wasm-only import stays unavailable.
The `std.os.Os` type is an exhaustive enum. Add an explicit `.BareMetal` case
to exhaustive matches when updating packages from the four-variant release.

## Build the compiler

The v0.0.23 release compiler checks the exact shape of `std.os.Os`. Build an
intermediate compiler with the five-variant validator and target attribute
reader against the original standard library. Then build this fork and seal its standard library.
Use each compiler with its matching standard library. The [Tinta build script](https://github.com/cardotrejos/tinta/blob/main/scripts/native.sh)
performs the same steps on Apple Silicon. For a manual build, start in a full
checkout of the `feat/xtensa-esp32s3` branch with a v0.0.23 seed on your path.

```sh
set -e
work="$(mktemp -d)"
seed="$(command -v blood)"
mkdir -p "$work/bootstrap"
git archive 8627426a8a0cd46dd0b583fb7ea297da7ea0eb06 | tar -xf - -C "$work/bootstrap"
unset BLOOD_CC BLOOD_CPU
export BLOOD_STD_STORE=0
(cd "$work/bootstrap" && "$seed" build --dev blood.drive.main -o "$work/bridge")
"$work/bridge" build --dev blood.drive.main -o "$work/blood"
"$work/blood" build --std-store "$work/sysroot"
export PATH="$work:$PATH" BLOOD_STD_STORE="$work/sysroot"
```

## Build a firmware library

Change to a package such as [Tinta Engine](https://github.com/cardotrejos/tinta/tree/main/Engine)
and set `ESP_CLANG_ROOT` to the directory containing Espressif LLVM's `bin/`.
Create the output directory with `mkdir -p build`.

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
Run `readelf` from an activated ESP-IDF environment.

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
