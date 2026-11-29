# device/motorola/vegas-kernel

Prebuilt stock GKI for vegas, laid out the way Evolution X MediaTek trees
expect (`KERNEL_PATH := device/motorola/vegas-kernel`).

| Path | Source |
|------|--------|
| `Image.gz` | `boot_a` kernel (Linux 5.15.180-android13-8) |
| `dtb/mt6835.dtb` | `vendor_boot_a` DTB |
| `dtbo.img` | `dtbo_a` |
| `modules/vendor_ramdisk.modules.load` | stock vendor_boot `modules.load` |
| `modules/vendor_ramdisk.modules.load.recovery` | stock `modules.load.recovery` |

The `.ko` objects stay inside the prebuilt `vendor_dlkm` image until
`erofs-utils` can extract them into `modules/`.
