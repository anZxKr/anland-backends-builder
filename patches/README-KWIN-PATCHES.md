# Anland KWin patch history

This file is the chronological record of the KWin patches tried for Mali-G52 Anland. It replaces the stale "KWin hardware compositing not successful yet" section in `/home/ubuntu/artifacts/G52-ANLAND-GPU-STACK.md`.

Claims below are tied to build IDs, commits, patch files, and raw runtime logs. No success claim is made from an assumption.

## Current working state

```text
Fedora 44 KWin build: 45646625561
fedora-builder commit: 1a97854 "Use desktop OpenGL contexts on Anland"
runtime marker: KWIN_LAUNCHER=v8
PanVK fence env on phone: PANVK_KBASE_JM_VGEM_FENCE=1
GL renderer: zink Vulkan 1.3(Mali-G52 MC1 (MESA_PANVK))
checkSupported: true
```

Raw evidence from `/home/ubuntu/fresh-run14.txt`:

```text
392 kwin_scene_opengl: Anland EGL using OpenGL API for config=0x0 renderable=0x"0" shared=0x0
393 kwin_scene_opengl: Anland EGL OpenGL context created with config=0x0 context=0x558c7da180
395 kwin_scene_opengl: Anland EGL makeCurrent succeeded context=0x558c7da180
396 kwin_scene_opengl: Anland EGL context info version=""4.2 (Compatibility Profile) Mesa 26.3.0-devel (git-5aaf9c3794, p0175, 2026-11-24)"" renderer=""zink Vulkan 1.3(Mali-G52 MC1 (MESA_PANVK))"" vendor=""Mesa"" glsl=""4.20""
397 kwin_scene_opengl: Anland EGL checkSupported parts 3d=true unpack=true bgra=true coreGl3=true
398 kwin_scene_opengl: Anland EGL checkSupported shader=true
399 kwin_scene_opengl: Anland EGL checkSupported=true
435 kwin_backend_anland: imported buffer 0 fd 73 QSize(540, 1204) fmt 34324241 mod 0
```

The fence variable is operator-confirmed as the current working-state switch:

```text
PANVK_KBASE_JM_VGEM_FENCE=1  -> KWin presentation works
unset                        -> black screen / hang in Anland
```

The logs do not print the variable value. The A/B evidence is run14 versus run15 and the operator's statement.

## Guardrails

- Raw logs only. Do not claim success or failure from assumptions.
- One diagnosis-driven change at a time. No blind rebuilds.
- No PanVK push or release without explicit approval.
- Keep `PANVK_KBASE_JM_VGEM_FENCE` env-gated/default off in PanVK. The working launcher must set it.
- No kernel, vgem, Android, or root-side changes without explicit go-ahead. The only approved kernel change remains `vgem: free fence id when signaled` / `idr_remove()`.
- Keep `ANLAND_SCENE_INFLIGHT_MAX 1`.
- KWin/Plasma packages stay Fedora 44 only. Do not mix Fedora 45 Plasma packages.
- Build KWin only from `fedora-builder`. Do not rebuild Xwayland. Skip the rootfs builder.
- Do not exclude debuginfo from builds. Keep ccache wired into Fedora 44 KWin builds.
- Use `/opt/panvk-anland` for the PanVK ICD. The system manifest is `/usr/share/vulkan/icd.d/99-panvk-g52.json`. Do not recheck ICD paths without new evidence.
- Launcher changes are local and get a version suffix. `KWIN_LAUNCHER=v8` is a launcher marker, not a KWin build version.
- Phone helper extraction must not use `tar`; use no-symlink zip or direct files.
- Keep backups in persistent home storage, not `/tmp`.

## Related stack state

```text
PanVK release: panvk-g52-vgem-worker-20261124
target commit: e801cb5d19c021f6e36d3e2d26eb9055602af982
release: https://github.com/anZxKr/panvk-kbase-android/releases/tag/panvk-g52-vgem-worker-20261124
asset SHA256: f95105aa7d4801913d25abfc40b3a490faabb30fff2a88224562fdcc7a72537b
ICD SHA256: 5720405dc5649e1724a1d36156cc42c1f28867f07483c6c8b0aaed7b49346aca
```

The VGEM fence bridge is part of the first working Anland presentation path. It is not a throughput fix by itself, but for current KWin it is the enabling switch.

## Patch inventory

### Current applied stack

Applied by `.github/workflows/kwin-anland-fedora44.yml`.

| Patch | SHA256 | Purpose |
| --- | --- | --- |
| `kwin-anland-surfaceless-display.patch` | `67f3614b3e8758190c7acf7a23a8ca47635e8bacb397789e15303f16276b892a` | Replace DRM/GBM `RenderDevice::open()` path with surfaceless EGL display creation. Logs display path and failures. |
| `kwin-anland-vulkan-selection.patch` | `0316dfbfb7f561b043af97cf38892f26dd770b05c7cf5630a5cef7e97f05a134` | Stop treating missing DRM as faux/software-only; allow PanVK hardware device selection without DRM properties. |
| `kwin-egl-context-instrumentation.patch` | `6d56dc18853a8604341255e3466b86476d62f9e4f7d83e3011ae241091c5fb80` | Log raw EGL context, makeCurrent, GL renderer/version, `checkSupported` parts and shader result. Create Anland contexts with OpenGL API consistently. Accept core desktop GL 3+ for `unpack`/`bgra` extension checks. |
| `kwin-anland-egl-config-fallback.patch` | `d05a3770c0f74a4c06746c3562073f82cc6e47db779e68d004c972bb452dc362` | Retry failed `EGL_NO_CONFIG_KHR` context with an enumerated surfaceless config. Logs all configs and chosen config. |
| `kwin-anland-fallback-instrumentation.patch` | `540b45a1227170a8aa0e427e1343d024f9d38d7bd7aef5ad97ecf42c8e366d5b` | Log Anland fallback reason/generation and producer `errno`, fds, fences, staging state. Applied to `anland`, not appended to `kwin.patch`. |
| `kwin-build-stable-topdir.patch` | `60a1c0c0da1b3ed4283f49772049e19f87ac2ab9e547d1fea4b39f1c1bebfc7e` | Stable RPM topdir for ccache reuse. Applied to `anland`, not appended to `kwin.patch`. |

Combined `kwin.patch` digest from build `45646625561`:

```text
94c65c19f0fdacca15f5cd6648b80d1df32068f47aa528238bd29cd68e888fc9
```

### GPU staging workflow

`.github/workflows/kwin-anland-gpu-staging-fedora44.yml` is copied from the Fedora 44 workflow above. It keeps every existing KWin patch step and adds `kwin-anland-gpu-staging.patch`.

```text
kwin-anland-gpu-staging.patch sha256: 41565453b177b7d2425043c9cf9a2dbc0fbd5370080ef6999a6193b87430565e
```

The patch opts into Anland GPU staging only when the PanVK ICD already loaded by Zink exports `panvk_kbase_scoped_gpu_uncached_import`. It uses native EGL SYNC_FD export for render-done and GPU-side import/wait for the consumer release fence. It does not include the retired niri `fd = -1` no-force workaround.

Diagnosis from `/home/ubuntu/fedora-builder/kwin1.log`:

```text
498 kwin_backend_anland: failed to queue GPU wait for consumer release fence
display_producer: enter_fallback errno=11 ... gpu_staging=1 gpu_started=1 gpu_expect_slot=0 slot_fence=90
frame commit dropped, reason 2
```

Two independent defects were fixed in this revision, plus one follow-on fallback-path fix:

- Release-fence import used `EGL_SYNC_NATIVE_FENCE_ANDROID` (the sync type, 0x3144) as the attribute key; Mesa requires `EGL_SYNC_NATIVE_FENCE_FD_ANDROID` (0x3145), so `eglCreateSyncKHR()` always failed and forced fallback.
- `AnlandOutput::onConsumerReady()` scheduled an unconditional repaint on every PRESENTED event. In the resulting damage-free cycle `renderLayers()` skipped `beginFrame()`, but `present()` still committed. The commit left `slot_fence >= 0` unconsumed and `trigger_refresh()` tore down the session. `present()` now commits only when the layer began a frame, damage-free cycles are not rescheduled, and a refused begin restores a full repaint for every rotation buffer so the collected damage is not lost.
- A release-fence import failure used `anland_device_force_fallback()`, which is transport-only and does not invoke the backend's fallback callback. It now goes through `handleBufferImportFailure()` so the session is dropped and the reconnect timer starts.

### Retired or superseded patches

| Patch | SHA256 | Result |
| --- | --- | --- |
| `/home/ubuntu/artifacts/kwin-6.8.3-renderdevice-fallback2.patch` | `4bcc24fbee04b0193563463988a0b720808fc13f264f4e8efc54942916daac3f` | Early EGL-device enumeration attempt. Same content as `kwin-anland-gbm-device-fallback-v2.patch`. |
| `/home/ubuntu/artifacts/kwin-anland-gbm-device-fallback-v2.patch` | `4bcc24fbee04b0193563463988a0b720808fc13f264f4e8efc54942916daac3f` | EGL device selection via `eglQueryDevicesEXT` / render-node matching. Superseded. |
| `kwin-anland-gbm-device-fallback.patch` | `6c610460db7639b245cf224e4848f7bf77d1c1de20fc035d078e7652ad18dcdb` | Committed GBM/EGL-device fallback. Abandoned after DRI2/GBM paths remained broken. |
| `kwin-anland-surfaceless-only.patch` | `695fde6d27b0e8afda05b994b93d2e1a69cb462a1367f9404a8e7b83ba41bbc9` | Surfaceless-only `RenderDevice::open()`. Failed with Zink pdev and DRI2 screen errors. Superseded by `kwin-anland-surfaceless-display.patch`. |

Do not reintroduce the old GLES restore path from `3de6ee5`. It unbound the current context and produced:

```text
kwin: ../src/dispatch_common.c:872: epoxy_get_proc_address: Assertion `0 && "Couldn't find current GLX or EGL context.\n"' failed.
```

Do not select ES2-only configs. Raw run10 showed 78 pbuffer configs and no ES2 config; ES2-only selection was the wrong constraint for this surfaceless display.

## Build chronology

| Date UTC | Commit | Build | Change |
| --- | --- | --- | --- |
| 2026-11-24 17:12 | `06f27a3` | [45445973025](https://github.com/anZxKr/fedora-builder/actions/runs/45445973025) | Initial Fedora 44 Anland KWin workflow, no KWin source patch yet. Build succeeded. |
| 2026-11-24 22:22 | `9144e29` | [45500380299](https://github.com/anZxKr/fedora-builder/actions/runs/45500380299) | Added EGL device fallback patch. Run cancelled. |
| 2026-11-24 22:26 | `8f932da` | [45501000079](https://github.com/anZxKr/fedora-builder/actions/runs/45501000079) | Hardware EGL device selection in fallback. Build succeeded. |
| 2026-11-24 23:04 | `942c6cc` | [45506845875](https://github.com/anZxKr/fedora-builder/actions/runs/45506845875) | Surfaceless EGL fallback plus ccache. Build failed on ccache trap quoting. |
| 2026-11-24 23:07 | `9cc2f86` | [45507153423](https://github.com/anZxKr/fedora-builder/actions/runs/45507153423) | Fixed ccache trap quoting. Build succeeded. |
| 2026-11-25 06:11 | `f0bf171` | [45558882919](https://github.com/anZxKr/fedora-builder/actions/runs/45558882919) | Surfaced-only `RenderDevice::open()` patch. Build succeeded. |
| 2026-11-25 07:03 | `d944787` | [45565214178](https://github.com/anZxKr/fedora-builder/actions/runs/45565214178) | EGL default display for surfaceless. Build succeeded. |
| 2026-11-25 09:05 | `df89be6` | [45582229176](https://github.com/anZxKr/fedora-builder/actions/runs/45582229176) | PanVK selection in KWin plus stable ccache topdir. Build succeeded. |
| 2026-11-25 10:11 | `d5de631` | [45604805215](https://github.com/anZxKr/fedora-builder/actions/runs/45604805215) | Anland fallback and EGL context instrumentation. Build succeeded. |
| 2026-11-25 13:29 | `f3bb8d1` | [45624102505](https://github.com/anZxKr/fedora-builder/actions/runs/45624102505) | First EGL context retry with chosen config. Build succeeded. |
| 2026-11-25 13:55 | `4b5aa8b` | [45628558102](https://github.com/anZxKr/fedora-builder/actions/runs/45628558102) | Prefer pbuffer config for fallback. Build succeeded. |
| 2026-11-25 14:13 | `811f4b8` | [45631801489](https://github.com/anZxKr/fedora-builder/actions/runs/45631801489) | Enumerate EGL configs when `chooseConfig` returns none. Build succeeded. |
| 2026-11-25 14:31 | `9e1952e` | [45635017535](https://github.com/anZxKr/fedora-builder/actions/runs/45635017535) | Try any surfaceless config and add OpenGL context fallback. Build succeeded. |
| 2026-11-25 14:47 | `a9837ae` | [45637978831](https://github.com/anZxKr/fedora-builder/actions/runs/45637978831) | Use OpenGL API consistently for GL-only configs. Build succeeded. |
| 2026-11-25 15:10 | `3de6ee5` | [45642259729](https://github.com/anZxKr/fedora-builder/actions/runs/45642259729) | EGL context finalization instrumentation with GLES restore attempt. Build succeeded; runtime crashed on restore. |
| 2026-11-25 15:34 | `1a97854` | [45646625561](https://github.com/anZxKr/fedora-builder/actions/runs/45646625561) | Uniform desktop OpenGL contexts on Anland. Current working build. Build succeeded. |

## Runtime log index

| Run | File | Lines | SHA256 | Result from raw lines |
| --- | --- | --- | --- | --- |
| run1 | `/home/ubuntu/fresh-run.txt` | 260 | `9211fed377e473880906c769b54a10fdeb9aca3189dbaa1f67d3f05835e29afd` | `KWIN_LAUNCHER=v6`; backend fallback then `The used windowing system requires compositing` and `We are going to quit KWin now as it is broken`. |
| run2 | `/home/ubuntu/fresh-run2.txt` | 26 | `52a9f3ab4dbe9d39985c24a1963049ba83274dd8e8b0fcabaa9c170d1731f86e` | `KWIN_LAUNCHER=v7`; short capture, no context success shown. |
| run3 | `/home/ubuntu/fresh-run3.txt` | 450 | `56150b745482c35ef229d83c426cc327b2bdad616b651334ae5fa6c1c60be216` | `v8`; `Could not initialize rendering context`, then self-quit. |
| run4 | `/home/ubuntu/fresh-run4.txt` | 415 | `56fc1970209733549107bf2c0c5d3459813dc91e7006e7255bd671bd1e6cb05e` | `v8`; same `Could not initialize rendering context` and self-quit. |
| run5 | `/home/ubuntu/fresh-run5.txt` | 415 | `2daee3e18eb781da2b6d6ad2912342b72fd19796724fff81a8760940891ae574` | `v8`; same failure pattern. |
| run6 | `/home/ubuntu/fresh-run6.txt` | 418 | `fd92289beebfb965121ba7c25c1839ca60e8c9ddbbdb8dae11eb9724740ee76c` | `v8`; same failure pattern. |
| run7 | `/home/ubuntu/fresh-run7.txt` | 506 | `d7dbc831600c3667ce1ca77b5f4c12704d0beacbfd04434d4904d137a2ac8f44` | Context candidates with `config=0x0` failed `EGL_BAD_ALLOC`. No usable context. |
| run8 | `/home/ubuntu/fresh-run8.txt` | 512 | `e792602344d19c9c67abe9ceb5fe95630bb0630176e5e79e62250be771f6d212` | Added config enumeration; `chooseConfig failed error="EGL_SUCCESS" count=0`. No usable context. |
| run9 | `/home/ubuntu/fresh-run9.txt` | 512 | `40fca55d4bff3fad46f6965520ef3ee3dccbf1f8f397b44b76e239b1c27cf733` | 78 configs, `chooseSurface=PBUFFER`, but no ES2 config. No usable context. |
| run10 | `/home/ubuntu/fresh-run10.txt` | 542 | `76a3b88fbc8f99c8cf4fa9ba51e0b761454555f9ed7531a54150f3c0b84f7708` | Full config enumeration: `total=78`, `es2=0`, `pbuffer=78`, `es2Pbuffer=0`. ES2-only selection is wrong here. |
| run11 | `/home/ubuntu/fresh-run11.txt` | 500 | `424f9ded36fda3dbf5f4fa83bcc4d786c387372d847f59ae1eb63545c4945a18` | First desktop GL context created with a real config, then `Couldn't bind EGL API!`; self-quit followed. |
| run12 | `/home/ubuntu/fresh-run12.txt` | 554 | `e780bfe8e1289569aa0ae4f98a46b8694adfcc9bf95f7ff722e888c743ef11d5` | OpenGL context created for GL-only config, then `Couldn't bind GLES EGL API error="EGL_BAD_PARAMETER"`. |
| run13 | `/home/ubuntu/fresh-run13.txt` | 435 | `1f00fe29f2fb71994a7e3d23075d5917e74e2d5bdd235c7e5160efe68d224b45` | Zink/PanVK GL context and `makeCurrent` succeeded, but `checkSupported=false`; GLES restore produced epoxy assertion crash. |
| run14 | `/home/ubuntu/fresh-run14.txt` | 439 | `40342dffd019bcd4635ba8703d6ffb99f8058dc429a8248efb327681c8620588` | Operator states fence=1. `checkSupported=true`, shader check true, buffer imported. One fallback generation then log ends. Working desktop reported by operator. |
| run15 | `/home/ubuntu/fresh-run15.txt` | 488 | `ed1ebc2de8a7c16ac2796d8b70b88c4cb85ff316149f5f8d5cadb193fb7b6c67` | Operator states fence unset. Same GL init, 10 fallback generations, ends at `failed to import consumer buffers; retrying session`. Black screen/hang reported by operator. |
| half-hour Plasma | `/home/ubuntu/half-hour-plasmarun.txt` | 537 | `4ea6bec5294ae13f915764febf40095894e081455a09e4eff483c9807d0ee9e7` | Full Plasma/KWin with fence=1 per operator. `checkSupported=true`; glmark2 reports `zink Vulkan 1.3(Mali-G52 MC1 (MESA_PANVK))`. Stopped by Ctrl-C, not self-quit. |

## Diagnostic turning points

### 1. GBM/DRM render device was the wrong path

Early attempts used `DrmDevice::openWithAuthentication()` and GBM. Raw failures from the older status record:

```text
kwin_core: Failed to create gbm device for "/dev/dri/renderD128"
MESA: error: ZINK: failed to choose pdev
kwin_scene_opengl: eglInitialize failed
```

Surfaceless-only bypass removed the GBM error but still failed:

```text
MESA-EGL: warning: egl: failed to create dri2 screen
MESA-EGL: warning: DRI2: failed to create screen
kwin_scene_opengl: eglInitialize failed
```

This led to `kwin-anland-surfaceless-display.patch`.

### 2. Vulkan device selection needed a no-DRM case

KWin was rejecting hardware PanVK when no DRM device was attached to the synthetic render device. `kwin-anland-vulkan-selection.patch` changed:

```cpp
const bool needsSoftwareDevice = !drm || drm->busType() == DRM_BUS_FAUX;
```

to:

```cpp
const bool needsSoftwareDevice = drm && drm->busType() == DRM_BUS_FAUX;
```

and skipped DRM property checks when `drm` is null.

### 3. Config selection was wrong

The surfaceless display exposes GL-only pbuffer configs, not ES2 configs. Run10 raw evidence:

```text
Anland EGL config summary total=78 es2=0 pbuffer=78 es2Pbuffer=0
Anland EGL found no ES2 config
```

Current path uses OpenGL API consistently and allows `EGL_NO_CONFIG_KHR` plus enumerated surfaceless configs.

### 4. GLES restore caused the run13 crash

Run13 raw evidence:

```text
Anland EGL checkSupported parts 3d=true unpack=false bgra=false
Anland EGL checkSupported=false
Anland EGL restore GLES API failed error="EGL_BAD_PARAMETER"
epoxy_get_proc_address: Assertion `0 && "Couldn't find current GLX or EGL context.\n"' failed.
```

The fix removed the restore path and treats core desktop GL 3+ as satisfying the GLES-only extension names.

### 5. Fence variable controls working presentation

Run14 and run15 have the same hardware GL initialization. The difference appears after buffer import:

```text
run14: enter_fallback errno=11, generation=1, then working desktop reported
run15: enter_fallback errno=104/25/104/11, generations 1-10, then retrying session
```

Final run15 lines:

```text
kwin_backend_anland: Anland fallback ignored reason=device fallback callback already_in_fallback=1
kwin_backend_anland: cannot import anland buffers without a valid device count 0
kwin_backend_anland: failed to import consumer buffers; retrying session
```

Do not remove `PANVK_KBASE_JM_VGEM_FENCE=1` from the working phone-side launcher.

## Launcher history

| Launcher | Local path | Notes |
| --- | --- | --- |
| diag/fixed/short | `/home/ubuntu/artifacts/kwin-G52-diag.fish`, `kwin-G52-fixed.fish`, `kwin-G52-short.fish` | Early Mesa/Zink helper and env experiments. These used `/opt/panvk` era paths and unset the fence variable. Retired. |
| v6 | `/home/ubuntu/artifacts/kwin-G52-restore-and-run.fish` | Added helper restore, `ANLAND_PRESENT_BACKEND=legacy`, `/opt/panvk-anland`. Echoes `KWIN_LAUNCHER=v6`. Retired. |
| v7 | `/home/ubuntu/artifacts/kwin-G52-restore-and-run-v7.fish` | Added `ANLAND_SCENE_INFLIGHT_MAX 1`, system ICD, no `VK_ICD_FILENAMES`. Echoes `KWIN_LAUNCHER=v7`. Retired. |
| v8 | `/home/ubuntu/artifacts/kwin-G52-restore-and-run-v8.fish` | Marker for the `1a97854` runtime series. Local copy still has `set -e PANVK_KBASE_JM_VGEM_FENCE`. Phone-side working launcher has that unset line removed and sets the fence variable before start. |

Do not overwrite the phone-side launcher with the local v8 copy. Do not create a new suffix without explicit approval.

## Known unresolved issues

These remain after the working GL init:

```text
kwin_vulkan: Device llvmpipe (LLVM 22.1.8, 128 bits) misses required Vulkan extensions
kwin_vulkan: VK_EXT_image_drm_format_modifier
kwin_vulkan: No Vulkan device found for /dev/udmabuf
MESA: error: Opening  failed: No such file or directory
display_producer: enter_fallback errno=...
kwin_backend_anland: frame commit dropped, reason 2
```

`/dev/udmabuf` in KWin logs is a synthetic `RenderDevice` label for Anland/UDmabuf, not proof that the node exists or was opened.

The structural lag cause remains one-frame-in-flight staging: producer render and consumer blit are serialized. Reducing it needs multi-slot staging/pipelined commits in the Anland transport and Android consumer, which crosses the container-only boundary and requires explicit go-ahead.

## Do not redo without new raw evidence

- Do not rebuild KWin just to recheck the ICD. The ICD path is confirmed fine.
- Do not reintroduce `restoreAnlandGlesApi()`.
- Do not go back to ES2-only config selection.
- Do not re-enable GBM/DRI2 render-device fallback for Anland.
- Do not rebuild Xwayland.
- Do not change PanVK defaults, kernel, vgem, Android, or root-side state.
- Do not remove debuginfo or ccache from Fedora 44 KWin builds.
- Do not claim fallback churn is fixed. It is still in raw logs.

## Sources and credits

Local records:

```text
/home/ubuntu/fedora-builder/patches/
/home/ubuntu/fedora-builder/.github/workflows/kwin-anland-fedora44.yml
/home/ubuntu/artifacts/kwin-first-run-45445973025-logs/0_build.txt
/home/ubuntu/artifacts/kwin-run-45646625561/run.log
/home/ubuntu/fresh-run.txt through /home/ubuntu/fresh-run15.txt
/home/ubuntu/half-hour-plasmarun.txt
/home/ubuntu/artifacts/G52-ANLAND-GPU-STACK.md
```

Repository history:

```text
https://github.com/anZxKr/fedora-builder/commits/master
https://github.com/anZxKr/fedora-builder/actions/runs/45646625561
https://github.com/anZxKr/panvk-kbase-android/releases/tag/panvk-g52-vgem-worker-20261124
```
