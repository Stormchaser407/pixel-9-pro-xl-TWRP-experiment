# Archive notice — 2026-08-19

**Lifecycle:** `reference`  
**Disposition:** archive-ready historical experiment  
**Reason:** this Pixel 9 Pro XL TWRP/rooting experiment is not part of the current Endgame-managed Pixel baseline.  
**Current mobile authority:** `Stormchaser407/endgame-pixel`.  
**Preservation:** the experimental notes and Git history remain intact below; nothing is deleted by this notice.

This repository is frozen as historical research and may be placed under GitHub's repository archive flag. It must not be interpreted as current device doctrine or as authorization to modify the current Pixel baseline.

---

# pixel-9-pro-xl-TWRP-experiment
Attempts to create a working TWRP for my pixel 9 pro xl
Pixel 9 Pro XL Hybrid TWRP (Komodo Recovery)
A hybrid TWRP build for the Pixel 9 Pro XL (“Komodo”) that fuses AOSP’s recovery framework with Google’s proprietary display drivers. Enjoy fullscreen TWRP at native resolution without compromising AVB bypass.

Features
• 	Full touchscreen UI at 1440×3120 resolution
• 	Qualcomm DRM/KMS display path with Google panel HAL
• 	Stock  overlays baked in for correct panel timings
• 	AVB/verity disabled on  for seamless flashing
• 	Integrated  in  for instant ADB in recovery
• 	Reproducible build system with AOSP’s  tree

Prerequisites
• 	AOSP source with  device tree
• 	Android SDK Platform-Tools (, )
• 	Pixel 9 Pro XL factory image ()
• 	Linux or WSL for mounting sparse images
• 	Java 11+, Python 3+, standard AOSP build dependencies

Setup
1. 	Clone your AOSP tree and this recovery into .
2. 	Download and unzip the Pixel factory image to .
3. 	Ensure  is on your PATH or symlinked at .

Extract Stock Display Blobs
# Convert vendor.img to raw
simg2img factory/vendor.img factory/vendor.raw

# Mount and copy proprietary HAL & modules
mkdir -p blobs/lib/hw blobs/lib etc/init dtbo_overlays
sudo mount -o loop factory/vendor.raw /mnt/vendor
cp /mnt/vendor/lib*/hw/display*.so blobs/lib/hw/
cp /mnt/vendor/lib*/modules/libmdss_mdp.so blobs/lib/
cp /mnt/vendor/etc/init/display*.rc blobs/etc/init/
sudo umount /mnt/vendor

# Mount dtbo and copy overlays
sudo mount -o loop factory/dtbo.img /mnt/dtbo
cp /mnt/dtbo/* blobs/dtbo_overlays/
sudo umount /mnt/dtbo

Integrate Blobs into AOSP
1. 	Copy  into 
2. 	Update BoardConfig.mk:

TW_USE_QCOM_KMS       := true
TW_FORCE_KMS          := true
TARGET_PREBUILT_RECOVERY_DTBO := vendor/dtbo.img

PRODUCT_COPY_FILES += \
  vendor/lib/hw/display.primary.default.so:vendor/lib/hw/display.primary.default.so \
  vendor/lib/libmdss_mdp.so:vendor/lib/libmdss_mdp.so \
  vendor/etc/init/display_primary.rc:vendor/etc/init/display_primary.rc

on post-fs-data
    mount vendor

+   insmod /vendor/lib/modules/libmdss_mdp.so
+   start display_primary
+   wait /sys/class/drm/card0

    start adbd
    ...
    3. 	Patch init.recovery.rc to load the HAL before TWRP services:


Build


Flash


Verification
Once TWRP boots:

UI should render full-screen without distortion.

Troubleshooting
• 	Wrong resolution: confirm  flash and  flags.
• 	ADB not listing: ensure  is in your  and use .
• 	Touch misaligned: compare  in stock vs recovery and adjust touch driver params.
• 	Build errors: clean with  before rebuilding.

Contributing
1. 	Fork this repo
2. 	Extract updated blobs from new factory images
3. 	Submit PRs with patched , , or build scripts
4. 	Tag issues for new device-tree or driver integration needs
5. 	
