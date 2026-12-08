# Proprietary vendor files: onn. 11 Tablet Pro

Proprietary blobs for the onn. 11 Tablet Pro (BOE `100146660`, codename `onn11TabletPro`,
Qualcomm SM6225 `khaje` / platform `bengal`), used by the device tree's LineageOS 23.2 build.
The tree sits at `vendor/boe/onn11TabletPro` in an Android source checkout.

| | |
|---|---|
| Source firmware | `onn/onn11TabletPro/onn11TabletPro:14/UKQ1.231121.002/049:user/release-keys` |
| Vendor API / VNDK | 33 / 33, FCM target 7, vendor security patch 2025-05-05 |
| Branch | `lineage-23.2` |
| Files | 1142 |

## How this tree is made

These files are **generated**. Do not edit them by hand. The device tree's `extract-files.py`
copies the blobs listed in its `proprietary-files.txt` out of stock vendor 049 and applies the
fixups recorded there:
- the `gettid` syscall is added to several arm64 seccomp policies (codec2, GNSS), because newer bionic calls it;
- some `DT_NEEDED` entries are renamed (`needed-fixups.tsv`).

It then writes `Android.bp`, `Android.mk`, `BoardConfigVendor.mk` and `onn11TabletPro-vendor.mk`.

To refresh it, run `extract-files.py` from the device tree against a stock 049 dump and commit the
result here as a single commit that names the source firmware.

Nothing in this repository is unit-specific: no persist, calibration, Wi-Fi/BT MAC or serial data.
Keys are never committed.

## Part of the onn11TabletPro project

| Repository | Contents |
|---|---|
| [android_manifest](https://github.com/kewb/android_manifest) | repo manifests for the kernel, LineageOS and TWRP builds |
| [android_device_boe_onn11tabletpro](https://github.com/kewb/android_device_boe_onn11tabletpro) | device tree |
| **android_vendor_boe_onn11tabletpro** | this repository |
| [android_kernel_boe_sm6225](https://github.com/kewb/android_kernel_boe_sm6225) | kernel source (Android Common Kernel `android13-5.15`) |
| [onn11tabletpro_firmware_tools](https://github.com/kewb/onn11tabletpro_firmware_tools) | host tools for stock firmware |

## Notice

The files under `proprietary/` belong to their respective owners (Qualcomm Technologies, Inc.,
BOE / onn., and their suppliers). They are redistributed unmodified apart from the fixups listed
above, only to build software for the device they came from. No license is granted for them.
