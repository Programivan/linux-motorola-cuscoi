# linux-motorola-cuscoi

Android GKI 6.6.118 (`android15-6.6.118_r00`) kernel source with downstream patches for **Motorola Edge 50 Fusion (`motorola-cuscoi`, Snapdragon 6 Gen 1 / SM6450)**.

## Patches on top of `android15-6.6.118_r00`
- `drivers/gpu/drm/tiny/simpledrm.c` & `drivers/video/fbdev/simplefb.c`: simple framebuffer / DRM fixes for Android bootloader handoff (`alpinoid_cuscoi_stub_panel=1`).
- `drivers/gpu/drm/drm_panel.c` & `drivers/gpu/drm/drm_drv.c`: stub DSI panel lookup & aperture cleanup.
- `drivers/of/property.c`: optional `panel` / `remote-endpoint` fw_devlink ordering.
- `drivers/tty/vt/vt.c`: early `tty0` console & loglevel visibility.
- `drivers/thermal/thermal_hwmon.c`: safe sysfs hwmon registration.
- `drivers/virt/gunyah/vm_mgr*.c`: `kvcalloc`/`kvfree` for large VM memory parcels.
- `arch/arm64/configs/cuscoi_gki_defconfig`: standalone config (`CONFIG_INITRAMFS_SOURCE=""`, `CONFIG_PANIC_TIMEOUT=0`).

## Prebuilt Release Package (`pmaports`)
Prebuilt standalone kernel `Image` + DTB (`parrot-cuscoi.dtb`) + ABI-matched GKI & vendor DLKM modules (`linux-motorola-cuscoi-6.6.118.tar.gz`) are published in [Releases](https://github.com/Programivan/linux-motorola-cuscoi/releases) for [`device-motorola-cuscoi`](https://github.com/Programivan/device-motorola-cuscoi).
