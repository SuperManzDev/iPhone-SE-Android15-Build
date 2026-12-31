# Booting and Using Android 15 on iPhone SE (2016)

This build is **tethered and RAM-only**. It does not modify or overwrite iOS on the phone's internal storage. Holding **Power + Home** until the screen turns off returns the device to iOS.

PR #1 is a draft PR and has not yet been tested on real iPhone SE 1st-gen hardware.

## What you need

- First-generation iPhone SE (2016): `n69` (TSMC S8003) or `n69u` (Samsung S8000)
- Linux PC, dual-boot, or live USB (Ubuntu 24.04 / Linux Mint 22 recommended)
- Direct **USB-A to Lightning** cable (avoid USB-C hubs)
- Assets from the `v1.0.0-se1-android15` GitHub Release (or `My Drive/se1-android15-build/`)

## 1. Download and prepare the release files on Linux

```bash
mkdir -p ~/se1-work/boot ~/se1-work/android15/super
cd ~/se1-work
```

Download all assets from the `v1.0.0-se1-android15` release into a temporary folder (for example `~/Downloads/se1-release`), then verify checksums and decompress the `.zst` images:

```bash
cd ~/Downloads/se1-release
sha256sum -c SHA256SUMS.txt

sudo apt-get update && sudo apt-get install -y zstd

cp m1n1-android-n69.bin m1n1-android-n69u.bin pongoterm ~/se1-work/boot/
chmod +x ~/se1-work/boot/pongoterm

cp system.img system_ext.img vendor.img system_dlkm.img ~/se1-work/android15/super/
zstd -d product.img.zst -o ~/se1-work/android15/super/product.img
zstd -d userdata.img.zst -o ~/se1-work/android15/userdata.img
```

Note: `userdata.img` expands to an 8 GB sparse ext4 image (only ~69 MB of actual disk space until Android writes to it).

## 2. Configure the Linux host (`nbd-server` and networking)

Clone this repository on your Linux machine and run the host setup script to install and configure `nbd-server` and USB networking (`cdc_ncm` at `172.16.42.1`):

```bash
cd ~/iPhone-SE-Android15-Build
./scripts/00-host-setup.sh
```

If you use a firewall (`ufw`), make sure the NBD port used by `scripts/boot.sh` and USB interface are allowed over the phone's USB network interface.

## 3. Enter DFU mode and boot PongoOS

1. Download **turdus merula** for Linux from `https://sep.lol`.
2. Connect the iPhone SE directly with a USB-A to Lightning cable.
3. Put the iPhone SE into **DFU mode**:
   - Hold **Power + Home** for 8 seconds.
   - Release **Power** and keep holding **Home** for 8 more seconds (screen stays completely black).
4. Start PongoOS:
   ```bash
   sudo ./bin/turdusra1n -E
   ```
   Wait until the phone screen shows the PongoOS console/logo.

## 4. Tethered-boot Android 15

Select the boot binary that matches your SE's chip variant. Try `n69` (TSMC) first; if it does not boot properly, swap in `n69u` (Samsung).

```bash
# Try TSMC (n69) first:
cp ~/se1-work/boot/m1n1-android-n69.bin ~/se1-work/boot/m1n1-android.bin

# Or for Samsung (n69u):
# cp ~/se1-work/boot/m1n1-android-n69u.bin ~/se1-work/boot/m1n1-android.bin

# Run the boot script
cd ~/iPhone-SE-Android15-Build
./scripts/boot.sh
```

Wait until the terminal reports `BOOTED`. The first boot can take a couple of minutes while Android initializes `/data` over NBD.

## 5. Control the phone and use ADB

Mirror and control the screen from Linux:

```bash
cd ~/iPhone-SE-Android15-Build
./scripts/screen.sh
```

Connect with ADB directly over the USB network:

```bash
adb connect 172.16.42.1:5555
adb devices
adb shell
```

## 6. Returning to iOS

Because nothing is flashed to internal NAND, exiting Android is immediate:

1. Hold **Power + Home** until the screen turns completely black.
2. Release both buttons and let the phone boot normally back into iOS.

Your Android `/data` state stays inside `~/se1-work/android15/userdata.img` on the Linux host for the next tethered boot.

## Troubleshooting

- If `m1n1-android-n69.bin` hangs or fails early, repeat steps 3 and 4 with `m1n1-android-n69u.bin`.
- Avoid USB-C hubs and adapters during DFU/PongoOS; direct USB-A ports are much more reliable for `turdusra1n` and `pongoterm`.
- Verify `nbd-server` is running before executing `scripts/boot.sh`.
- If you see a checksum error in step 1, re-download that specific release asset.
