# Build Guide (Linux and Google Colab)

This guide reproduces the iPhone SE (2016) Android 15 build for both `n69` (TSMC S8003) and `n69u` (Samsung S8000) from `imusingwinxp-ops/iPhone-SE-Android15` PR #1 (`58a123e`, `OrchardLinux/linux` v7.4 and `OrchardLinux/m1n1`).

## Requirements

- Linux x86_64 host (Ubuntu 24.04 / Linux Mint 22) or Google Colab runtime
- At least 60 GB free disk space and 8 to 12 GB RAM
- Build time: roughly 60 minutes on a 1-core / 2-thread Colab CPU runtime (much faster on multi-core machines)
- Cuttlefish image `aosp_cf_arm64_only_phone-img-17174557.zip` from `https://ci.android.com` (branch `aosp-android-latest-release`, target `aosp_cf_arm64_only_phone`, userdebug)

## 1. Install build dependencies

```bash
export DEBIAN_FRONTEND=noninteractive
apt-get update
apt-get install -y --no-install-recommends \
  git curl wget unzip xz-utils bzip2 zstd cpio gzip python3 python3-pip \
  build-essential bc bison flex libssl-dev libelf-dev libncurses-dev dwarves pkg-config \
  clang lld llvm libclang-dev \
  gcc-aarch64-linux-gnu libc6-dev-arm64-cross binutils-aarch64-linux-gnu device-tree-compiler \
  erofs-utils e2fsprogs android-sdk-libsparse-utils \
  libusb-1.0-0-dev adb openjdk-17-jre-headless netcat-openbsd

# Rust toolchain for the Android Rust Binder kernel driver
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y --default-toolchain stable
export PATH="$HOME/.cargo/bin:$PATH"
rustup component add rust-src
rustup target add aarch64-unknown-none-softfloat
cargo install --locked bindgen-cli

# Orchard CLI for Apple CDN firmware extraction
curl -fSL "https://github.com/OrchardLinux/tools/releases/download/v0.4.69/orchard-linux-x86_64" -o /usr/local/bin/orchard
chmod +x /usr/local/bin/orchard
```

Note: `libc6-dev-arm64-cross` is required when cross-compiling static arm64 BusyBox if `--no-install-recommends` is used.

## 2. Clone the repository and apply fixes

You can use the already-patched scripts in this repository, or clone upstream PR #1 directly:

```bash
export SE1_WORK="$HOME/se1-work"
mkdir -p "$SE1_WORK"
git clone https://github.com/imusingwinxp-ops/iPhone-SE-Android15.git
cd iPhone-SE-Android15
git fetch origin pull/1/head:pr-1-orchard-n69-bringup
git checkout pr-1-orchard-n69-bringup
```

If building from unmodified upstream PR #1 (`58a123e`), apply these fixes:

1. In `scripts/10-kernel.sh`, add these flags before `--enable CONFIG_BRCMFMAC` so `olddefconfig` does not drop Wi-Fi, Bluetooth, or sound drivers:
   `--enable CONFIG_WIRELESS --enable CONFIG_CFG80211 --enable CONFIG_WLAN --enable CONFIG_WLAN_VENDOR_BROADCOM --enable CONFIG_BT --enable CONFIG_SERIAL_DEV_BUS --enable CONFIG_SOUND --enable CONFIG_SND --enable CONFIG_SND_SOC`
2. After `scripts/10-kernel.sh` fetches `$SE1_WORK/linux`, apply `patches-extra/xt_dscp_case_collision.patch` to restore `XT_DSCP_MASK` (`0xfc`), `XT_DSCP_SHIFT` (`2`), and `XT_DSCP_MAX` (`0x3f`) in `include/uapi/linux/netfilter/xt_dscp.h` (overwritten by `xt_DSCP.h` on a case-insensitive filesystem).
3. In `scripts/20-bootchain.sh`, pass `EXTRA_CFLAGS="-mno-outline-atomics"` when calling `make -C m1n1-src` under Clang 18 to prevent undefined `__aarch64_ldclr8_acq` / `__aarch64_ldset8_acq` linker errors.
4. In `scripts/30-busybox.sh`, on an x86_64 host you cannot execute the compiled arm64 `busybox` binary to list applets. Verify `CONFIG_STATIC=y` and `CONFIG_NBDCLIENT=y` in `.config` and copy `$SE1_WORK/busybox/busybox-1.36.1/busybox` to `$SE1_WORK/busybox/busybox-arm64`.
5. In `scripts/40-android-image.sh`, Google's emulator `system.img` is a GPT disk image where the `super` partition starts at LBA 4096 (offset `0x200000`). Slice out the `super` GPT partition into a temporary raw image before running `lpunpack.py`.
6. In `scripts/50-graphics.sh`, change `DRMHWC=$(pick 'drm')` to `DRMHWC=$(pick 'drm_hwcomposer')` so it selects `com.android.hardware.graphics.composer.drm_hwcomposer.apex` instead of `com.android.hardware.drm.clearkey.apex`. If `unzip -p` reports a CRC mismatch on Cuttlefish's `gralloc` APEX, extract the raw `apex_payload.img` entry using Python `zipfile`.

## 3. Build kernel, firmware, bootchain, and BusyBox

```bash
export PATH="$HOME/.cargo/bin:$PATH"

# Kernel (Image.gz) and both DTBs (s8003-n69.dtb and s8000-n69u.dtb)
./scripts/10-kernel.sh

# Peripheral firmware for both variants
SE1_BOARD=n69 ./scripts/15-firmware.sh
rm -rf "$SE1_WORK/firmware-n69" && mv "$SE1_WORK/firmware" "$SE1_WORK/firmware-n69"
SE1_BOARD=n69u ./scripts/15-firmware.sh
rm -rf "$SE1_WORK/firmware-n69u" && mv "$SE1_WORK/firmware" "$SE1_WORK/firmware-n69u"

# Bootloader (m1n1), pongoterm, and static arm64 BusyBox
./scripts/20-bootchain.sh
./scripts/30-busybox.sh
```

## 4. Download Android 15 partitions and patch Cuttlefish graphics

```bash
# Accept Google's Android SDK license when prompted, download the 16 KB page arm64 image,
# unpack super partitions, and create an 8 GB sparse userdata.img
./scripts/40-android-image.sh

# Extract and patch SwiftShader Vulkan, minigbm gralloc, and drm_hwcomposer APEXes
./scripts/50-graphics.sh /path/to/aosp_cf_arm64_only_phone-img-17174557.zip
```

## 5. Pack both bootable m1n1 binaries

```bash
rm -rf "$SE1_WORK/firmware" && cp -a "$SE1_WORK/firmware-n69" "$SE1_WORK/firmware"
SE1_BOARD=n69 ./scripts/60-initramfs.sh
cp "$SE1_WORK/boot/m1n1-android.bin" "$SE1_WORK/boot/m1n1-android-n69.bin"

rm -rf "$SE1_WORK/firmware" && cp -a "$SE1_WORK/firmware-n69u" "$SE1_WORK/firmware"
SE1_BOARD=n69u ./scripts/60-initramfs.sh
cp "$SE1_WORK/boot/m1n1-android.bin" "$SE1_WORK/boot/m1n1-android-n69u.bin"
```

## 6. Using Google Colab instead

Upload `colab/build_se1_android15_colab.ipynb` to Google Colab, place `aosp_cf_arm64_only_phone-img-17174557.zip` at the root of Google Drive, and run cells 1 through 11 in order. Outputs are saved to `My Drive/se1-android15-build/`.
