# iPhone SE (2016) Android 15 — Windows → Google Colab Pro Handoff Guide

This guide explains what to copy from the Mac to your **Windows PC**, how to run the build in **Google Colab Pro** for **both** iPhone SE 1st gen variants (`n69` TSMC and `n69u` Samsung), and what you'll get back.

> **Source repo:** `https://github.com/imusingwinxp-ops/iPhone-SE-Android15`  
> **Branch / PR:** PR #1 (`refs/pull/1/head`, commit `58a123e`) — rebases kernel & `m1n1` onto **OrchardLinux** (`OrchardLinux/linux` v7.4 + `OrchardLinux/m1n1`) and adds peripheral firmware extraction (`apple_z2` touch, Wi-Fi, BT, audio).  
> **Status:** PR #1 is a **draft PR** and has **not yet been tested on real iPhone SE 1G hardware**.

---

## 1. What to Copy From This Mac to Your Windows PC

Only one file is required to run everything in Colab:

- **Required:** `~/se1-work/build_se1_android15_colab.ipynb`  
  (The Colab notebook clones the repo, checks out PR #1, downloads `orchard`, and builds both boards automatically.)

**Optional (already extracted & SHA-256 verified on the Mac, saves ~3 minutes):**
- `~/se1-work/firmware-n69/` (38 files, 6.2 MB — TSMC S8003)
- `~/se1-work/firmware-n69u/` (38 files, 6.2 MB — Samsung S8000)

*(You do **not** need to copy `~/iPhone-SE-Android15/` or `~/se1-work/tools/orchard` unless you want a local backup.)*

---

## 2. One File You Need to Download on Windows

Before running Step 9 in Colab, download the AOSP Cuttlefish graphics archive:

1. Go to **`https://ci.android.com`**
2. Select branch **`aosp-android-latest-release`**
3. Find target **`aosp_cf_arm64_only_phone`** (`userdebug`)
4. Open a green (passing) build → **Artifacts** → download **`aosp_cf_arm64_only_phone-img-<build>.zip`** (about 1–2 GB).
   - Tested build: **`17174557`**
   - If you get an XML `NoSuchKey` page, try another build or click the file name directly.
5. Upload that `.zip` to the root of your **Google Drive** (`My Drive`).

---

## 3. Running the Build in Google Colab Pro

1. Go to **`https://colab.research.google.com`** and sign in to your **Colab Pro** account.
2. Click **Upload** → choose `build_se1_android15_colab.ipynb`.
3. Before running anything, switch to a stronger runtime:  
   **Runtime → Change runtime type → High-RAM** (and pick a GPU/TPU/CPU shape with plenty of vCPUs if offered).
4. Run the cells **in order (1 through 11)**:
   - **Cell 1:** Prints CPU count, RAM, and free disk space (aim for **60 GB+** free).
   - **Cell 2:** Mounts your Google Drive (`/content/drive`).
   - **Cell 3:** Installs Linux build packages, Rust (`rust-src` + `bindgen-cli` + `aarch64-unknown-none-softfloat`), and `orchard-linux-x86_64` `v0.4.69`.
   - **Cell 4:** Clones `imusingwinxp-ops/iPhone-SE-Android15` and checks out PR #1.
   - **Cell 5:** Builds the `OrchardLinux/linux` v7.4 kernel **once** plus **both** DTBs:
     - `s8003-n69.dtb` (TSMC)
     - `s8000-n69u.dtb` (Samsung)
   - **Cell 6:** Extracts peripheral firmwares for **both** `n69` and `n69u`.
   - **Cell 7:** Builds `m1n1`, `pongoterm`, and static `arm64` BusyBox.
   - **Cell 8:** Downloads Google's **Android 15 emulator image (16 KB pages, arm64)** — **read the SDK license and type `y` to accept** when prompted.
   - **Cell 9:** Set `CF_ZIP` to your uploaded Cuttlefish zip path (default: `/content/drive/MyDrive/aosp_cf_arm64_only_phone-img-17174557.zip`) and run it.
   - **Cell 10:** Packs **both** bootable files:
     - `m1n1-android-n69.bin`
     - `m1n1-android-n69u.bin`
   - **Cell 11:** Saves everything to **`My Drive/se1-android15-build/`**.

---

## 4. What You'll Get in Google Drive

```text
My Drive/se1-android15-build/
├── boot/
│   ├── m1n1-android-n69.bin     # Boot file for TSMC SE (n69)
│   ├── m1n1-android-n69u.bin    # Boot file for Samsung SE (n69u)
│   └── pongoterm                # Sends boot file to PongoOS over USB
└── android15/
    ├── super/
    │   ├── system.img
    │   ├── system_ext.img
    │   ├── product.img
    │   ├── vendor.img
    │   └── system_dlkm.img
    └── userdata.img             # 8 GB sparse ext4 image
```

---

## 5. What Happens After Colab (Booting the Phone)

Colab **cannot** boot the iPhone SE because it has no USB connection to the phone.

When you are ready to boot:
1. You will need a **Linux** environment with direct USB access (Linux Mint 22 / Ubuntu 24.04 PC, dual-boot, or live USB — avoid USB-C hubs; use a USB-A to Lightning cable).
2. Download `se1-android15-build/` from Google Drive to that Linux machine (into `~/se1-work/`).
3. Install **turdus merula** (Linux version from `https://sep.lol`) to put the SE into **PongoOS** (`sudo ./bin/turdusra1n -E`).
4. On Linux, configure `nbd-server` to serve the `super/*.img` and `userdata.img` files (see `scripts/00-host-setup.sh` in the repo).
5. Run `scripts/boot.sh` with:
   - `m1n1-android-n69.bin` first (copy/rename to `~/se1-work/boot/m1n1-android.bin`)
   - If your SE is the Samsung chip variant (`n69u`) and `n69` doesn't boot properly, swap in `m1n1-android-n69u.bin`.
6. Once booted (`BOOTED` in terminal), mirror/control the phone with `scripts/screen.sh` (or `adb` at `172.16.42.1:5555`).

> **Note:** Booting is tethered and RAM-only. To return to iOS, hold **Power + Home** until the screen turns off.
