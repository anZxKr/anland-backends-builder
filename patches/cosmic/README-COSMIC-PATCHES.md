# COSMIC Anland Patches (Arch Linux ARM `aarch64`)

Pure patch series layered onto [`SuperTurtleDev/anland`](https://github.com/SuperTurtleDev/anland) (`legacy`) and [`pop-os/cosmic-comp`](https://github.com/pop-os/cosmic-comp) (`epoch-1.12.0`) during CI build in `.github/workflows/cosmic-anland-arch.yml`:

## Patches

1. [`anland-cosmic-producer.patch`](./anland-cosmic-producer.patch) (applied to `anland`)
   - Adds `producers/cosmic/anland_backend/` (`CMakeLists.txt`, `anland_cosmic_bridge.c`, `anland_cosmic_bridge.h`, `bounded_input_read.h`) wrapping `libdisplay_producer`.
   - Adds `producers/cosmic/Arch_v5/` (`PKGBUILD`, `build.sh`, `startup.sh`) to build `cosmic-comp-anland` (`provides=("cosmic-comp=1.12.0")`) on Arch Linux ARM.

2. [`switch_to_libdisplay-info-rs_0.4.0_fork.patch`](./switch_to_libdisplay-info-rs_0.4.0_fork.patch) (applied to `cosmic-comp` `epoch-1.12.0`)
   - Switches `libdisplay-info` to `PolyMeilex/libdisplay-info-rs` (`libdisplay-0.4`) matching Arch's `libdisplay-info` 0.4 package (`smithay` rev `8a27023`).

3. [`cosmic-comp-anland.patch`](./cosmic-comp-anland.patch) (applied to `cosmic-comp` `epoch-1.12.0`)
   - Adds `BackendData::Anland` (`src/backend/anland/*.rs`) and hooks `COSMIC_BACKEND=anland` / `ANLAND=1`, `build.rs` bridge linking, `ANLAND-0` internal/output input routing, and `CompSelectionUserData` clipboard integration.

## Runtime on Arch container
```sh
pacman -U cosmic-comp-anland-*.pkg.tar.zst
start-cosmic-anland
```
Or standalone compositor only:
```sh
start-cosmic-anland --comp-only
```
