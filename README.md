Device configuration for Motorola Edge 30 Pro / Edge Plus (2022) / Edge Plus 5G UW / Edge X30 (hiphi/hiphic/hiphid)
=========================================

The Motorola Edge 30 Pro / Edge Plus (2022) / Edge Plus 5G UW / Edge X30 (codenamed _"hiphi/hiphic/hiphid"_) is a flagship smartphone from Motorola mobility announced in December 2021.

## Device specifications

Basic   | Spec Sheet
-------:|:-------------------------
SoC     | Qualcomm SM8450 Snapdragon 8 Gen 1 (4 nm)
CPU     | Octa-core (1x3.0 GHz Kryo 780 & 3x2.5 GHz Kryo 780 & 4x1.8GHz Kryo 780)
GPU     | Adreno 730
Memory  | 8/12 GB RAM (LPDDR5)
Shipped Android Version | 12.0, My UX 3.0 (Global) / MY UI 3.0 (China)
Storage | 128/256/512 GB (UFS 3.1)
Battery | Non-removable Li-Po 4800 mAh (Global) / 5000 mAh (China) battery
Display | 2400 x 1080 pixels, 6.18 inches (~403 ppi density)
Camera  | 50MP (Main) + 50MP (Ultra-wide) + 2MP (Depth) + 60MP (Selfie)

## Device picture
![Motorola Edge 30 Pro / Edge Plus (2022) / Edge Plus 5G UW / Edge X30](https://i.imgur.com/B0cNJ79.png)

# Status
Current state of features:
- [x] Correct screen/recovery size
- [x] Working touch, display
- [x] Screen goes off and on
- [x] Backup/restore to/from internal/external storage and adb
- [x] Poweroff
- [x] Reboot to system, bootloader, recovery, fastboot, edl
- [x] ADB (including sideload)
- [x] Support EROFS/F2FS/EXT4/exFAT/FAT32/NTFS
- [x] Decrypt /data
- [x] Flashing zip/images
- [x] MTP export
- [x] All important partitions listed in wipe/mount/backup lists
- [x] Input devices via USB-OTG
- [x] USB mass storage export
- [x] Correct date
- [x] Battery level
- [x] Flashlight
- [x] Set brightness
- [x] Vibrate and set vibration
- [x] Screenshot
- [x] Advanced features and addons

# Building
```bash
export FOX_BUILD_DEVICE=hiphi
source build/envsetup.sh
lunch twrp_hiphi-eng
mka recoveryimage -j$(nproc --all)
```

**Copyright (C) 2023 The OrangeFox Recovery Project**


# hiphi-6.6-aospa branch

Fork of motorola-sm8450-devs/recovery_device_motorola_hiphi (fox_13,
OrangeFox R13 bringup by 7Soldier), adapted for the hiphi kernel 6.6
set and the AOSPA calcite trees (annelinaro). Upstream authorship and
licenses are preserved; this branch only changes configuration.

## What changed and why

- The 20 prebuilt kernel modules under recovery/root/vendor/lib/modules
  (vermagic 5.10.136-gki) and their insmod list in
  init.recovery.qcom.rc are removed. With a 6.6 kernel every one of
  them is rejected, which kills display/touch in recovery and
  fastbootd. Modules must come from the vendor_boot ramdisk
  modules.load.recovery of the matched 6.6 set
  (annelinaro/android_kernel_motorola_sm8450, branch hiphi-6.6,
  vermagic 6.6.164-4k-g624b2e8d007c), including
  phy-qcom-ufs-qmp-v4-waipio, msm_drm, goodix_brl_mmi,
  touchscreen_mmi, sx937x_sar, mmi_charger and the ADSP loader chain.
- The recovery image stays ramdisk-only
  (BOARD_EXCLUDE_KERNEL_FROM_RECOVERY_IMAGE): the kernel comes from
  boot_a, DTB from vendor_boot and overlays from dtbo, all from the
  same matched 6.6 set. Never mix this recovery with a 5.10 boot or
  vendor_boot, or the other way around.
- arm64-only: the 32-bit secondary arch is dropped, matching AOSPA
  calcite (core_64_bit_only). Dynamic partitions keep
  system/system_ext/product/vendor/vendor_dlkm with erofs image types;
  recovery.fstab and twrp.flags already list ext4 and erofs for every
  logical partition, including vendor_dlkm.
- AVB stays with --flags 3 (verity and verification disabled), as on
  the device. fastbootd and update_engine sideload are kept.
- Decryption keeps FBE v2 with metadata encryption via qcom_decrypt,
  gatekeeper@1.0 and keymaster@4.1 from the ramdisk blobs, matching
  the AOSPA calcite vendor (no StrongBox). Fingerprint and build desc
  now match the current stock base (Android 14, U1SHS34.1-177-6-4).
- Boot control stays android.hardware.boot@1.2-impl-qti for now; it
  must be checked against the AOSPA qcom-bootctrl split-LUN slot
  handling before sideload/OTA use. Slot _b is never assumed valid.

## Building (later, not done yet)

Use the OrangeFox fox_13 manifest with this tree at
device/motorola/hiphi, then:

```bash
export FOX_BUILD_DEVICE=hiphi
source build/envsetup.sh
lunch twrp_hiphi-eng
mka recoveryimage
```

## Still to prove

- Recovery builds in the fox_13 manifest with the changes above.
- modules.load.recovery in the packed 6.6 vendor_boot really contains
  every module recovery needs (display, touch, UFS PHY, charger, ADSP).
- First test without permanent flash if possible; otherwise flash
  recovery_a only, slot _a, with the previous recovery backed up and
  the matched 6.6 boot/vendor_boot/dtbo/vendor_dlkm already in place.
- /data decryption against AOSPA calcite, fastbootd flashing of
  vendor_dlkm, and adb sideload.
