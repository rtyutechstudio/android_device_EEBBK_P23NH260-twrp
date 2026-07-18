```markdown
# TWRP Device Tree for EEBBK S8 – Unisoc T760 (UMS9620)

This repository provides the device tree and build instructions for **TWRP (Team Win Recovery Project)** on the **EEBBK S8** smartphone powered by the **Unisoc T760 (UMS9620)** SoC.

> **✅ Status: Fully Functional**  
> ADB, MTP, backup/restore, flashing, and touch input are all confirmed working.  
> Unisoc‑specific and Himax touch patches for the TWRP source are required (provided in this tree) – see the build instructions below.

---

## Device Specifications

| Item | Details |
|------|---------|
| **Model** | EEBBK S8 |
| **SoC / CPU** | Unisoc T760 (UMS9620) |
| **CPU Architecture** | ARM64‑v8A (Octa‑core) |
| **Android Version** | 13 |

---

## About This Tree

This tree contains:
- Board configuration for TWRP
- Partition layout (`fstab`)
- Recovery UI settings
- Build scripts for the UMS9620 platform

**Current Status:**  
- TWRP builds successfully with the provided patches.
- All core recovery features are **fully functional** without any kernel panic or integrity issues.

**Working Features:**
- ✅ADB (sideload, shell, logcat)
- ✅MTP (file transfer between PC and device)
- ✅`/data` partition mount (no decryption required; FBE is not used)
- ✅Backup / Restore (including system, data, boot, etc.)
- ✅Flashing ZIP and IMG files
- ✅Touchscreen input (with Himax fix applied)
- ✅Brightness control

---

## Prerequisites

- **OS:** 64‑bit Linux (Ubuntu 18.04+)
- **Disk space:** ≥30 GB
- **RAM:** ≥4 GB (8+ GB recommended)
- **Packages** (install with `sudo apt install ...`):

```
git-core gnupg flex bison gperf zip curl zlib1g-dev gcc-multilib g++-multilib libc6-dev-i386 lib32ncurses5-dev x11proto-core-dev libx11-dev lib32z-dev ccache libgl1-mesa-dev libxml2-utils xsltproc unzip openjdk-8-jdk build-essential
```

Enable ccache (optional but recommended):

```bash
export USE_CCACHE=1
ccache -M 50G   # adjust size as needed
```

---

## Build Instructions

Follow these steps to build TWRP for this device:

1. **Set up the TWRP build environment** (use the **twrp-12.1** branch):

   ```bash
   repo init -u https://github.com/minimal-manifest-twrp/platform_manifest_twrp_aosp.git -b twrp-12.1
   repo sync
   ```

2. **Clone this device tree** into `device/EEBBK/P23NH260`:

   ```bash
   git clone https://github.com/rtyutechstudio/android_device_EEBBK_P23NH260-twrp ./device/EEBBK/P23NH260
   ```

   (Adjust the clone URL to your actual repository if different.)

3. **Apply the Unisoc‑specific TWRP source patch and Himax touch patch** (required for proper DRM and touchscreen handling on UMS9620):

   ```bash
   cd ./device/EEBBK/P23NH260/prebuilt/sourcecode
   chmod +x patch.sh recovery.sh
   ./patch.sh
   cd -
   git clone https://github.com/rtyutechstudio/himax_twrp_sourcecode-patch
   cp himax_twrp_sourcecode-patch/events.cpp bootable/recovery/minuitwrp/
   ```

   This script will:
   - Backup the original TWRP source files.
   - Apply necessary modifications to the TWRP codebase to support Unisoc DRM.
   - Replace `events.cpp` with a version that correctly handles BTN_TOUCH events for Himax controllers (fixing touch‑release issues).

4. **Set up the build environment** and choose the lunch target:

   ```bash
   source ./build/envsetup.sh
   lunch twrp_P23NH260-eng
   ```

   (Ensure your BoardConfig.mk defines `TARGET_DEVICE` as `P23NH260` or adjust accordingly.)

5. **Build the recovery image**:

   ```bash
   mka recoveryimage
   ```

   The output image will be located at `out/target/product/P23NH260/recovery.img`.

6. **After the build completes**, restore the original TWRP source files for the Unisoc patch (the Himax patch can remain):

   ```bash
   cd ./device/EEBBK/P23NH260/prebuilt/sourcecode
   ./recovery.sh
   ```

7. **Flash the recovery**:

   ```bash
   fastboot flash recovery recovery.img
   ```

   Reboot to recovery and enjoy!

---

## Kernel and DRM Notes

This device does **not** require a kernel integrity bypass. All kernel checks are already handled by the device tree and the TWRP source patches. The Unisoc patch modifies TWRP's DRM‑related components to ensure proper UI rendering, and the Himax patch corrects touch event handling for the S8’s touchscreen (hxchipset series). Together they enable a stable recovery experience.

---

## Credits

- TeamWin for TWRP
- @rtyutechstudio
- The open‑source community
- Special thanks to those who contributed to the Unisoc‑specific and Himax patches

---

## License

This device tree is licensed under the Apache License, Version 2.0.

---

**Use this software at your own risk. The authors are not responsible for bricked devices or data loss.**
```