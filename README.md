# Lunaris AOSP 16.2 - Realme 6 (RMX2001)

Device-tree repository for the Indian/Global Realme 6 using the MT6785 (RM6785) platform.

## Status

This repository is a build workspace placeholder. The Android 16 compatibility work is still required before it can be considered buildable.

## Suggested locations

- Device tree: `device/realme/RMX2001`
- Vendor tree: `vendor/realme/RMX2001`
- Kernel: `kernel/realme/mt6785`

## Next work

1. Import a compatible Android 13/14 MT6785 device tree.
2. Adapt partitions, fstab, sepolicy, recovery, and proprietary blobs.
3. Resolve Lunaris AOSP 16.2 makefile, Soong, and framework API changes.
4. Produce and boot-test `lunch lineage_RMX2001-bp4a-user`.