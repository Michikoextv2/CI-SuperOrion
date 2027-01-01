# Xiaomi Redmi Note 7 (lavender) Custom Kernel

[![Total Downloads](https://img.shields.io/github/downloads/Michikoextv2/CI-SuperOrion/total?style=for-the-badge&label=Total%20Downloads)](https://github.com/Michikoextv2/CI-SuperOrion/releases)
[![Total Views](https://gitviews.com/repo/Michikoextv2/CI-SuperOrion.svg?label=Total%20Views)](https://github.com/Michikoextv2/CI-SuperOrion)

This repository contains the custom kernel source code and releases for the Xiaomi Redmi Note 7 (device codename: lavender) based on the Qualcomm SDM660 platform.

## Overview

This kernel is built with a focus on stability and efficiency while maintaining balanced performance. It is designed to work reliably across AOSP-based ROMs, MIUI, HyperOS, and other ported distributions.

## Supported Devices

| Device | Codename |
|---|---|
| Xiaomi Redmi Note 7 | `lavender` |

## Kernel Variants

This project provides a kernel variant built for the Qualcomm SDM660 platform:

* **SuperOrion**
  * **Base:** SouthWest-NG
  * **Description:** Built upon the SouthWest-NG SDM660 kernel tree.

## ROM Compatibility

| ROM Type | Status |
|---|---|
| AOSP-based ROMs | Supported |
| MIUI | Supported |
| HyperOS | Supported |
| Ported ROMs | Supported |

## Flashing Instructions

1. Reboot the device into a custom recovery.
2. Flash the selected kernel `.zip` package (SuperOrion).
3. Reboot the system.

*Note: It is highly recommended to back up your current `boot` and `dtbo` partitions before flashing.*

## Credits and Acknowledgments

* [pix106](https://github.com/pix106) for the SDM660 kernel source.
* [LineageOS Project](https://github.com/LineageOS) for the SDM660 kernel base.
* All open-source contributors and testers.
