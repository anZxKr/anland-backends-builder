# Hyprland Anland GPU-staging patch

Local patch for the Hyprland/Aquamarine Anland producer. It is applied on top of
`hyprland-live-target.patch` by `fedora45-build.yml` when the dispatch target is
`hyprland-gpu-staging`.

```text
hyprland-anland-gpu-staging.patch sha256: 5001304538cf49863ca47c324d91ad90347d1ec59c6aaf5b00508c60d7ec84d9
baseline: NEURAX-FX/anland legacy @ d0e2769f4ba2f3f6b382de0b9ee6cde60c2e678b
```

## What it changes

- Opts into the GPU-staging transport only when `ANLAND_PANVK_ICD` is an absolute
  path to the PanVK ICD already loaded by Zink and that ICD exposes
  `panvk_kbase_scoped_gpu_uncached_import` via `RTLD_NOLOAD`.
- Consumes the consumer's release `SYNC_FD` before drawing. `fd == -1` means the
  first `SLOT_READY` had no dependency; `fd == -2` refuses the frame. The fd is
  imported with `EGL_SYNC_NATIVE_FENCE_FD_ANDROID` (0x3145) and queued with
  `eglWaitSync()`, not polled on the CPU.
- Keeps the PanVK GPU-uncached import scope active across the EGLImage creation
  in `beginRender()` so Zink does not fall back to CPU blits.
- Restores native fence export for the commit's `acquire_fence_fd`. The previous
  `fence = -1` no-force workaround is removed.
- Adds `ANLAND_PANVK_ICD` and `PANVK_KBASE_DRM_NODE` to the Fedora 44/45 startup
  recipe, which is inherited by the Fedora 45 build.

`Fedora44_v5/sources.json` carries the refreshed `hyprland.patch` checksum.

## Verification performed

- `git apply --check` against the clean baseline and against
  `hyprland-live-target.patch` applied first: pass.
- `git diff --check`: pass.
- `fedora45-build.yml` parses as YAML with the new dispatch target.

No CI run has been dispatched for this patch.
