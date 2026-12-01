# Hyprland Anland patches (`patches/hyprland/`)

Local patches for the Hyprland/Aquamarine Anland producer, applied sequentially by
`.github/workflows/hyprland-anland-fedora45.yml` on top of
`NEURAX-FX/anland` `legacy @ d0e2769f4ba2f3f6b382de0b9ee6cde60c2e678b`:

1. `patches/hyprland/hyprland-live-target.patch` (`sha256: ae8d935faf200041145ff568fff9a49da0b9c716fe9c92c446db50b1fc90f165`)
   - Refreshes the writable target live in `CAnlandAllocator::nextBuffer()` / `CAnlandOutput::refreshTarget()` and adds commit-rejection diagnostics.
   - Keeps upstream `exportFence()` / explicit-fence handling intact (the `fence = -1` no-force override was removed).
2. `patches/hyprland/hyprland-anland-gpu-staging.patch` (`sha256: bdf5f8ba2f492534b041a7a39e3639d81c8ef80234a7a39e62535e220841f93`)
   - Rebased cleanly on top of `hyprland-live-target.patch`.
   - Opts into GPU staging via `ANLAND_PANVK_ICD` (`RTLD_NOLOAD` + `panvk_kbase_scoped_gpu_uncached_import`) before session connect/reconnect in `AnlandSession.cpp`.
   - Resolves `eglCreateSyncKHR` / `eglDestroySyncKHR` via `eglGetProcAddress` in `AnlandGpuStaging.hpp` (fixing the direct-symbol compile failure from CI run `46635216050`) and takes explicit `fd >= 0` ownership so failed waits never double-close `fd`.
   - Guards `Anland::CStagingFrame` to `RENDER_MODE_NORMAL`, treats busy/unreleased slots (`fd == -2` / target not ready) as a clean frame skip via `noteStagingBusy()` instead of tearing down the session, keeps `panvk_kbase_scoped_gpu_uncached_import` active across `initRenderBuffer()`, and exports native `SYNC_FD` via `exportFence()` in `CAnlandOutput::commit()`.
   - Adds `ANLAND_PANVK_ICD` and `PANVK_KBASE_DRM_NODE` to `Fedora44_v5/startup.sh` (inherited by `Fedora45_v5`).

## Verification

- Sequential `git apply --check` / `git apply` + `git diff --check` against `NEURAX-FX/anland` `legacy @ d0e2769` + Fedora 45 Lua 5.5 `sources.json` step: pass.
- `g++ -std=gnu++23 -Wall -Wextra -Wpedantic` header compile check on `AnlandGpuStaging.hpp`: pass.
- Runtime hardware verification on Fedora 45 + Mali-G52 requires dispatching `.github/workflows/hyprland-anland-fedora45.yml`.
