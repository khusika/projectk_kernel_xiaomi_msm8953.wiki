# ProjectK #
-------------------------------
> ProjectK is a kernel based on CAF 3.18 kernel source with linux-stable merged in comingout with bunch of features for MSM8953.

## Info ##
-------------------------------
* [Release Notes](https://github.com/khusika/projectk_kernel_xiaomi_msm8953/releases)
* [AnyKernel2](https://github.com/khusika/AnyKernel2/)

## Supported Devices ##
-------------------------------

| DEVICE                         |      CONFIGS      |  DOWNLOAD LINK  |
| :----------------------------- | :---------------- | :-------------- |
| Mi A1 (Tissot)                 | tissot_defconfig  | [XDA-DEVELOPERS](https://forum.xda-developers.com/mi-a1/development/kernel-projectk-t3771691)  |
| Redmi Note 4X (Mido)           | mido_defconfig    | COMINGSOON      |
| Redmi 4 Prime (Markw)          | COMINGSOON        | COMINGSOON      |
| Redmi 5 Plus (Vince)           | COMINGSOON        | COMINGSOON      |

## Features ##
-------------------------------

* Only for Custom ROM 8.1.0
* Treble/Non-Treble Support
* Linux version 3.18.120
* CAF Tag LA.UM.6.6.r1-09600-89xx.0
* Build with CLANG 8.0.340596 optimized for arm64 compiled with [build-tools-clang](https://github.com/khusika/build-tools-clang)
*  [Kernel Hardening from Copperhead OS](https://copperhead.co/android/docs/technical_overview#kernel-hardening)
* CPU Governors: elementalx, relaxed, chill, electron, impulse, zzmoove, alucard, darkness, nightmare, yankactive, intelliactive, blu_active, _**interactive**_, conservative, ondemand, powersave, performance, userspace
* I/O Schedulers: noop, deadline, row, _**cfq**_, zen, fiops, sio, maple, bfq
* Live Display Driver
* Native DT2W support
* WireGuard VPN support
* KCAL colour control
* Sound Control
* Vibration Intensity Control
* Boeffla wakelock blocker
* sdFAT, exFAT, and NTFS Support
* Better performance
* CRC & SHA256 crypto algorithms
* Blocked many wakelocks
* Removed safetynet flags (no need of magisk to bypass safteynet)
* Improved zRAM with lz4 compression
* Tweaked Westwood TCP Congestion set as default
* CPU Boost
* Support PowerSuspend
* Adreno idler
* Spectrum Kernel Manager
* for more info check my [commits](https://github.com/khusika/projectk_kernel_xiaomi_msm8953/commits/projectk)