# iPhone SE (2016) Android 15 Build (n69 and n69u)

Private archive of the built Android 15 artifacts for the first-generation iPhone SE (2016), covering both the TSMC S8003 (`n69`) and Samsung S8000 (`n69u`) variants. Built from `imusingwinxp-ops/iPhone-SE-Android15` PR #1 (`58a123e`, `OrchardLinux/linux` v7.4 and `OrchardLinux/m1n1`).

## Status

PR #1 is a draft PR and has not been tested on real iPhone SE 1st-gen hardware. Booting is tethered and RAM-only; holding Power + Home returns to iOS.

## Contents in this repository

- `artifacts/boot/`: `m1n1-android-n69.bin`, `m1n1-android-n69u.bin`, `m1n1.bin`, `pongoterm`
- `artifacts/kernel/`: `Image.gz`, `s8003-n69.dtb`, `s8000-n69u.dtb`, `kernel.config`
- `artifacts/firmware-n69/` and `artifacts/firmware-n69u/`: extracted peripheral firmware (38 files each)
- `artifacts/graphics/`: patched `vulkan.apex`, `gralloc.apex`, `drmhwc.apex`, and renamed minigbm `gfx/` libraries
- `artifacts/busybox/busybox-arm64`: static arm64 BusyBox with `nbd-client`
- `scripts/`, `configs/`, `patches/`, `tools/`: patched build scripts used for this run
- `patches-extra/xt_dscp_case_collision.patch`: Linux header fix applied before linking
- `colab/`: Colab build notebook and handoff guide

## Large partition images (GitHub Release)

The Android 15 partition images exceed GitHub's 100 MB per-file git limit and are attached to the `v1.0.0-se1-android15` release:

- `system.img` (851 MB)
- `system_ext.img` (208 MB)
- `vendor.img` (102 MB)
- `system_dlkm.img` (6.9 MB)
- `product.img.zst` (or split parts if over 1.9 GB)
- `userdata.img.zst` (8 GB sparse ext4 image, compressed)
- `m1n1-android-n69.bin`, `m1n1-android-n69u.bin`, `pongoterm`
- `SHA256SUMS.txt`

Decompress `.zst` images with:

```bash
zstd -d userdata.img.zst -o userdata.img
zstd -d product.img.zst -o product.img
```

## Build fixes applied on top of PR #1

1. `scripts/10-kernel.sh`: added missing parent Kconfig options (`CONFIG_WIRELESS`, `CONFIG_CFG80211`, `CONFIG_WLAN`, `CONFIG_WLAN_VENDOR_BROADCOM`, `CONFIG_BT`, `CONFIG_SERIAL_DEV_BUS`, `CONFIG_SOUND`, `CONFIG_SND`, `CONFIG_SND_SOC`) so `olddefconfig` kept `CONFIG_BRCMFMAC=y`.
2. `include/uapi/linux/netfilter/xt_dscp.h`: restored `XT_DSCP_MASK` (`0xfc`), `XT_DSCP_SHIFT` (`2`), and `XT_DSCP_MAX` (`0x3f`) because `xt_DSCP.h` overwrote `xt_dscp.h` on a case-insensitive filesystem.
3. `scripts/20-bootchain.sh`: passed `EXTRA_CFLAGS="-mno-outline-atomics"` when building `m1n1` under Clang 18 to avoid undefined `__aarch64_ldclr8_acq` / `__aarch64_ldset8_acq` references.
4. `scripts/30-busybox.sh`: compiled `busybox` with `libc6-dev-arm64-cross` and copied `busybox-arm64` directly (cannot execute the arm64 binary on an x86_64 host).
5. `scripts/40-android-image.sh`: extracted the `super` partition from Google's GPT-partitioned `system.img` (LBA 4096 / offset `0x200000`) before running `lpunpack.py`.
6. `scripts/50-graphics.sh`: changed `DRMHWC=$(pick 'drm')` to `DRMHWC=$(pick 'drm_hwcomposer')` so it did not pick `com.android.hardware.drm.clearkey.apex`, and added a raw zip-entry fallback for the Cuttlefish `gralloc` APEX CRC mismatch.

## Booting on Linux

Colab cannot talk to the phone over USB. On a Linux machine with direct USB-A to Lightning access:

1. Download the release assets into `~/se1-work/android15/super/`, `~/se1-work/android15/userdata.img`, and `~/se1-work/boot/`.
2. Install `turdus merula` for Linux (`https://sep.lol`) and enter PongoOS with `sudo ./bin/turdusra1n -E`.
3. Configure `nbd-server` using `scripts/00-host-setup.sh`.
4. Copy `m1n1-android-n69.bin` to `~/se1-work/boot/m1n1-android.bin` and run `scripts/boot.sh`. Swap in `m1n1-android-n69u.bin` if your SE has the Samsung S8000 chip.
5. Mirror or control the device with `scripts/screen.sh` or `adb` at `172.16.42.1:5555`.
