# Hyprland Anland patches (`patches/hyprland/`)

Local patches for the Hyprland/Aquamarine Anland producer, applied sequentially by
`.github/workflows/hyprland-anland-fedora45.yml` on top of
`NEURAX-FX/anland` `legacy @ d0e2769f4ba2f3f6b382de0b9ee6cde60c2e678b`:

1. `patches/hyprland/hyprland-live-target.patch` (`sha256: 8c7738bfa15266536c8c0da7fa1bce7bd888bf782927d2c3df1b2adf43e2e1c8`)
   - Refreshes the writable target live in `CAnlandAllocator::nextBuffer()` / `CAnlandOutput::refreshTarget()` and adds `AQ_LOG_ERROR` commit-rejection diagnostics (without per-frame `AQ_LOG_DEBUG` frame/commit logging).
   - Keeps upstream `exportFence()` / explicit-fence handling intact (the `fence = -1` no-force override was removed).
2. `patches/hyprland/hyprland-anland-gpu-staging.patch` (`sha256: 470f0a187bf6419f4ac9085a81ffa044a7c411911cd88cef0a73af4995936dfc`)
   - Rebased cleanly on top of `hyprland-live-target.patch`.
   - Opts into GPU staging via `ANLAND_PANVK_ICD` (`RTLD_NOLOAD` + `panvk_kbase_scoped_gpu_uncached_import`) before session connect/reconnect in `AnlandSession.cpp`.
   - Resolves `eglCreateSyncKHR` / `eglDestroySyncKHR` via `eglGetProcAddress` in `AnlandGpuStaging.hpp` (fixing the direct-symbol compile failure from CI run `46635216050`) and takes explicit `fd >= 0` ownership so failed waits never double-close `fd`.
   - Guards `Anland::CStagingFrame` to `RENDER_MODE_NORMAL`, treats busy/unreleased slots (`fd == -2` / target not ready) as a clean frame skip via `noteStagingBusy()` instead of tearing down the session, keeps `panvk_kbase_scoped_gpu_uncached_import` active across `initRenderBuffer()`, and exports native `SYNC_FD` via `exportFence()` in `CAnlandOutput::commit()`.
   - Adds `ANLAND_PANVK_ICD` and `PANVK_KBASE_DRM_NODE` to `Fedora44_v5/startup.sh` (inherited by `Fedora45_v5`).

## Verification

- Sequential `git apply --check` / `git apply` + `git diff --check` against `NEURAX-FX/anland` `legacy @ d0e2769` + Fedora 45 Lua 5.5 `sources.json` step: pass.
- `g++ -std=gnu++23 -Wall -Wextra -Wpedantic` header compile check on `AnlandGpuStaging.hpp`: pass.
- Runtime hardware verification on Fedora 45 + Mali-G52 requires dispatching `.github/workflows/hyprland-anland-fedora45.yml`.
