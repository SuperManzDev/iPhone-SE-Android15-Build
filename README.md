# iPhone SE (2016) Android 15 Build (n69 and n69u)

Tethered, RAM-only Android 15 build artifacts and patched build scripts for the first-generation iPhone SE (2016), covering both hardware variants: `n69` (TSMC S8003) and `n69u` (Samsung S8000). Built from `imusingwinxp-ops/iPhone-SE-Android15` PR #1 (`58a123e`) using `OrchardLinux/linux` v7.4 and `OrchardLinux/m1n1`.

> Warning: PR #1 is a draft PR and has not yet been tested on real iPhone SE 1st-gen hardware. Nothing is written to internal NAND; holding Power + Home returns the phone to iOS.

## Documentation

- [BUILD.md](BUILD.md): full step-by-step build instructions for Linux and Google Colab, including every fix applied on top of upstream PR #1.
- [FLASH_AND_USE.md](FLASH_AND_USE.md): how to download the release images, verify checksums, enter DFU/PongoOS, tethered-boot Android 15, control the phone with ADB, and return to iOS.
- [colab/WINDOWS_COLAB_GUIDE.md](colab/WINDOWS_COLAB_GUIDE.md): original Windows to Colab Pro handoff notes.

## Quick start (Linux host with USB)

1. Download all assets from the [`v1.0.0-se1-android15`](https://github.com/SuperManzDev/iPhone-SE-Android15-Build/releases/tag/v1.0.0-se1-android15) release.
2. Verify checksums and decompress `product.img.zst` and `userdata.img.zst`:
   ```bash
   sha256sum -c SHA256SUMS.txt
   mkdir -p ~/se1-work/boot ~/se1-work/android15/super
   cp m1n1-android-n69.bin m1n1-android-n69u.bin pongoterm ~/se1-work/boot/
   chmod +x ~/se1-work/boot/pongoterm
   cp system.img system_ext.img vendor.img system_dlkm.img ~/se1-work/android15/super/
   zstd -d product.img.zst -o ~/se1-work/android15/super/product.img
   zstd -d userdata.img.zst -o ~/se1-work/android15/userdata.img
   ```
3. Run `./scripts/00-host-setup.sh` to set up `nbd-server` and USB networking.
4. Put the SE into DFU mode and boot PongoOS with `turdusra1n -E` (from `https://sep.lol`).
5. Copy `m1n1-android-n69.bin` (or `m1n1-android-n69u.bin` for Samsung S8000) to `~/se1-work/boot/m1n1-android.bin` and run `./scripts/boot.sh`.
6. Control the phone with `./scripts/screen.sh` or `adb connect 172.16.42.1:5555`.

See [FLASH_AND_USE.md](FLASH_AND_USE.md) for the full walkthrough and troubleshooting.

## Boot flow

```mermaid
flowchart LR
    DFU["iPhone SE (DFU)"] --> Pongo["turdusra1n -E (PongoOS)"]
    Pongo --> M1N1["pongoterm + m1n1-android-*.bin"]
    M1N1 --> Kernel["OrchardLinux v7.4 + Initramfs"]
    Kernel --> NBD["Linux Host (nbd-server)"]
    NBD --> A15["Android 15 (16 KB pages)"]
```

## What is included

### Repository files

| Path | Contents |
| --- | --- |
| `artifacts/boot/` | `m1n1-android-n69.bin` (34 MB), `m1n1-android-n69u.bin` (34 MB), `m1n1.bin`, `pongoterm` |
| `artifacts/kernel/` | `Image.gz` (10 MB), `s8003-n69.dtb`, `s8000-n69u.dtb`, `kernel.config` |
| `artifacts/firmware-n69/` | Extracted peripheral firmware for TSMC S8003 (38 files, 6.3 MB) |
| `artifacts/firmware-n69u/` | Extracted peripheral firmware for Samsung S8000 (38 files, 6.3 MB) |
| `artifacts/graphics/` | Patched `vulkan.apex`, `gralloc.apex`, `drmhwc.apex`, and renamed minigbm `gfx/` libraries |
| `artifacts/busybox/` | Static arm64 BusyBox (`busybox-arm64`, 2.1 MB) with `nbd-client` |
| `scripts/`, `configs/`, `patches/`, `tools/` | Patched build scripts used for this build |
| `patches-extra/` | `xt_dscp_case_collision.patch` for `OrchardLinux/linux` v7.4 |
| `colab/` | `build_se1_android15_colab.ipynb` and `WINDOWS_COLAB_GUIDE.md` |

### Release assets (`v1.0.0-se1-android15`)

| Asset | Size | Notes |
| --- | --- | --- |
| `m1n1-android-n69.bin` | 34 MB | Boot binary for TSMC S8003 (`n69`) |
| `m1n1-android-n69u.bin` | 34 MB | Boot binary for Samsung S8000 (`n69u`) |
| `pongoterm` | 26 KB | Sends boot file to PongoOS over USB |
| `system.img` | 851 MB | Unpacked Android 15 system partition |
| `system_ext.img` | 208 MB | Unpacked Android 15 system_ext partition |
| `vendor.img` | 102 MB | Unpacked Android 15 vendor partition |
| `system_dlkm.img` | 6.9 MB | Unpacked Android 15 system_dlkm partition |
| `product.img.zst` | 1.1 GB | Compressed from 2.2 GB raw `product.img` |
| `userdata.img.zst` | 291 KB | Compressed 8 GB sparse ext4 `/data` image |
| `SHA256SUMS.txt` | < 1 KB | SHA-256 checksums for all release assets |

## Fixes applied on top of PR #1 (`58a123e`)

| Area | Issue | Fix |
| --- | --- | --- |
| `scripts/10-kernel.sh` | `CONFIG_BRCMFMAC` dropped by `olddefconfig` | Enabled parent Kconfig options (`CONFIG_WIRELESS`, `CONFIG_CFG80211`, `CONFIG_WLAN`, `CONFIG_WLAN_VENDOR_BROADCOM`, `CONFIG_BT`, `CONFIG_SERIAL_DEV_BUS`, `CONFIG_SOUND`, `CONFIG_SND`, `CONFIG_SND_SOC`) |
| `include/uapi/linux/netfilter/xt_dscp.h` | Undeclared `XT_DSCP_MASK` in `xt_ecn.c` (macOS case collision) | Restored `XT_DSCP_MASK` (`0xfc`), `XT_DSCP_SHIFT` (`2`), and `XT_DSCP_MAX` (`0x3f`) |
| `scripts/20-bootchain.sh` | Undefined `__aarch64_ldclr8_acq` / `__aarch64_ldset8_acq` in `m1n1` | Passed `EXTRA_CFLAGS="-mno-outline-atomics"` under Clang 18 |
| `scripts/30-busybox.sh` | Missing arm64 libc headers and `Exec format error` on x86_64 | Installed `libc6-dev-arm64-cross`, verified `CONFIG_STATIC=y` and `CONFIG_NBDCLIENT=y`, copied `busybox-arm64` |
| `scripts/40-android-image.sh` | `lpunpack.py` rejected Google's GPT-wrapped `system.img` | Extracted the GPT `super` partition (LBA 4096 / offset `0x200000`) before unpacking |
| `scripts/50-graphics.sh` | `pick 'drm'` selected `drm.clearkey.apex`; `unzip -p` CRC mismatch | Changed to `pick 'drm_hwcomposer'` and added raw zip-entry fallback for `gralloc` payload extraction |

## Build provenance

- Upstream repo: `https://github.com/imusingwinxp-ops/iPhone-SE-Android15` (PR #1, commit `58a123e`)
- Kernel: `OrchardLinux/linux` v7.4 (`2348f4003bd6`) with Android Rust Binder and 16 KB pages
- Bootloader: `OrchardLinux/m1n1`
- Firmware tool: `orchard` v0.4.69
- Android base: `system-images;android-35;google_apis_ps16k;arm64-v8a`
- Graphics APEX source: `aosp_cf_arm64_only_phone-img-17174557.zip`
- Build environment: Google Colab x86_64 (Ubuntu 24.04, Clang 18, Rust 1.101.0, bindgen 0.73.2)
