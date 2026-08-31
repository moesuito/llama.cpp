# moesuito TurboQuant Vulkan release line

This document describes the Windows/Vulkan build line maintained in
`moesuito/llama.cpp`. It is an experimental fork of `ggml-org/llama.cpp`, not
an upstream llama.cpp release.

## Provenance

- TurboQuant base: `df7f5472949ce37cdc6a2155ef6b8836a8c10bac` from
  `baramofme/llama-cpp-turboquant` (`feature/turboquant-kv-cache`). That fork
  ultimately derives from `ggml-org/llama.cpp`.
- Product branch: `feature/turboquant-vulkan-prefix-cache`.
- The initial release adds the local hybrid/recurrent prompt-cache restore,
  Windows x64 build presets, and a Vulkan MoE-cache default that leaves the
  automatic cache disabled unless explicitly requested.
- Code and donor are MIT licensed. Models, model heads, private prompts,
  benchmark logs, and local Codex configuration are intentionally excluded.

## Windows build recipe

The published `win64-vulkan` asset is built with MSVC, Ninja, Release mode,
Vulkan, OpenMP, dynamic CPU backend variants, and portable x64 dispatch:

```powershell
cmake -S . -B build-vulkan-prefix-cache -G Ninja `
  -DCMAKE_BUILD_TYPE=Release `
  -DGGML_VULKAN=ON -DGGML_OPENMP=ON `
  -DGGML_BACKEND_DL=ON -DGGML_CPU_ALL_VARIANTS=ON `
  -DGGML_NATIVE=OFF -DLLAMA_BUILD_SERVER=ON
cmake --build build-vulkan-prefix-cache --target llama-server --parallel 4
```

`GGML_NATIVE=OFF` is deliberate: the asset ships dispatchable CPU variants
instead of being tied to the builder's processor.

## Scope and validation

The release is a single-GPU Windows Vulkan runtime validated locally on an AMD
RX 9060 XT. It contains the `llama-server.exe` runtime and required DLLs only;
users need a Vulkan-capable driver and their own GGUF files.

The hybrid prompt-cache path is restricted to `--parallel 1` and a nonzero
`--cache-ram` budget. It performs exact serialized prefix restoration for
hybrid/recurrent models; arbitrary chunk shifting via `--cache-reuse` remains
disabled for those architectures.

Run a safe installation smoke test before loading a model:

```powershell
.\llama-server.exe --version
.\llama-server.exe --help
```

Performance depends on model quantization, context size, KV cache type, GPU,
driver, host RAM, and WDDM memory pressure. The release must not be treated as
a universal performance claim or as a replacement for upstream validation.
