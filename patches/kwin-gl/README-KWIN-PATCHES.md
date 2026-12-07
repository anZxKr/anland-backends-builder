# KWin GL Patches (Fedora 44 aarch64, Official Anland + Native Panfrost GL)

Minimal KWin 6.8.4 patch series layered on top of upstream [`SuperTurtleDev/anland`](https://github.com/SuperTurtleDev/anland) (`legacy` branch) for native Gallium Panfrost GL (`mali-panfrost` on `/dev/mali0` + `/dev/ion`, built without GBM or Vulkan).

## Patches

1. [`anland-surfaceless-egl.patch`](./anland-surfaceless-egl.patch) (appended to `producers/kde/Fedora44_v5/kwin.patch`)
   - `src/core/renderdevice.cpp`:
     - Keeps upstream `DrmDevice` + `EGL_PLATFORM_GBM_KHR` first, and falls back to `EGL_PLATFORM_SURFACELESS_MESA` + `UDmabufAllocator` (preserving `st.st_rdev`) when GBM is unavailable.
     - Skips `openVulkanDevice()` on GL-only surfaceless hardware `RenderDevice`s (`!m_device && m_display && !m_display->isSoftwareRenderer()`), avoiding PanVK / Lavapipe ICD initialization.
   - `src/opengl/eglbackend.cpp`:
     - Accepts `EGL_MESA_platform_surfaceless` when `EGL_KHR_platform_gbm` is absent.

2. [`kwin-build-stable-topdir.patch`](./kwin-build-stable-topdir.patch) (applied to `anland`)
   - Uses a fixed RPM build topdir in `producers/kde/Fedora44_v5/build.sh` so `ccache` reuses object files across workflow runs.

## Upstream Differences vs `patches/kwin/`
- Uses upstream `SuperTurtleDev/anland` instead of the `NEURAX-FX/anland` Zink/PanVK `gpu_staging` fork.
- Uses stock KWin `eglcontext.cpp` (`EGL_OPENGL_ES_API` + `EGL_KHR_no_config_context` + `EGL_IMG_context_priority`), `egldisplay.cpp`, and QPA integration without OpenGL 2.0 compatibility overrides or config-enumeration fallbacks.
