# Midge Android ARM64 NEON port

## Scope

This port targets **Midge only** (`midge/`), not the separate MayFly GPU/Python engine in the repository.
The existing UCI, search, move generation, evaluation format, and network dimensions remain unchanged.

## Shared ARM64 implementation

`src/nnue.h` enables the NEON implementation when the compiler targets AArch64/ARM64 or defines ARM NEON.
The same source path is used by Android ARM64 and Apple Silicon:

- NEON add/subtract for NNUE feature-row accumulator updates.
- NEON fused quiet-move and ordinary-capture accumulator updates.
- NEON squared-clipped-ReLU output projection, with 32-bit lane accumulation and a 64-bit final sum.
- Existing AVX2 code remains selected on x86-64 AVX2 builds.
- Existing scalar code remains the fallback on other targets.

No DotProd/SDOT path is enabled. The NNUE output operation is signed 16-bit multiply/accumulate; the baseline NEON sequence preserves the existing integer arithmetic directly. It does not re-encode the network or alter its weights.

## Android build

Workflow: `.github/workflows/android.yml`

- NDK r27c (`27.2.12479018`), Android API 24, `arm64-v8a`.
- Target ISA: ARMv8-A NEON (`-march=armv8-a+simd`).
- CPU tuning: Cortex-A76.
- PIE executable, 16 KiB ELF `PT_LOAD` alignment.
- Static C++ runtime; Android system libraries remain dynamically linked.
- The engine binary embeds the network; the uploaded artifact is the engine executable only.

The CI downloads the official Midge 0.2 `midge_net.bin` release asset and verifies SHA-256 before use:

`8ae3fe5caf4f4faa9518e7af5f21f71e724702e4cd71ac8ea8915e0afc581921`

It also checks the network header and exact dimensions (`H=512`, `KB=1`, `NB=8`, `QA=255`, `QB=64`).

## Apple Silicon

The NEON kernels are not Android-specific. On an Apple Silicon Mac, use the same `ARCH=armv8-a+simd`
build setting with the platform's `clang++`. `build.sh` no longer requests static libc on macOS, and the embedded
network assembly uses Mach-O section and symbol naming on Apple targets.

Example from `midge/` after obtaining the matching `midge_net.bin`:

```sh
NET=path/to/midge_net.bin H=512 KB=1 VERSION=0.2 ARCH=armv8-a+simd CXX=clang++ sh ./build.sh
```

## CI checks

- Validate the pinned network's SHA-256, header, dimensions, and file length.
- Build a host reference and check the documented `bench 12` count (`723006`).
- Run the six standard perft vectors and a UCI/network-loading smoke test on the host build.
- Cross-compile the Android binary and verify AArch64 PIE, `/system/bin/linker64`, 16 KiB load alignment,
  absence of a shared C++ runtime, embedded network symbols, and NEON instructions in disassembly.

A successful workflow run verifies cross-compilation and static binary properties. It does not by itself
establish performance or runtime behavior on a physical Android device.
