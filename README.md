# gs_usb Driver Toolkit

[中文](README.zh.md) | EN

## Overview

This directory is the canonical source for the Linux `gs_usb` driver toolkit. It is intended to become the shared driver subrepository `gs-usb-drivers`.

It serves these visible entries:

- Parent repository entry: `SDK/模块通信SDK/gs_usb_drives`
- `USB2CANFD` module repository entry: `驱动/gs_usb_drives`
- `USB2CANFD-Dual` module repository entry: `驱动/gs_usb_drives`

Only this canonical driver toolkit should be maintained. Module repository entries should mount the same driver repository as a submodule instead of copying source files or `.ko` files.

## Platform Entries

- [gs_usb_sppe_Orin_NX/README_zh-CN.md](gs_usb_sppe_Orin_NX/README_zh-CN.md) - Jetson Orin Chinese notes
- [gs_usb_sppe_Orin_NX/README_en.md](gs_usb_sppe_Orin_NX/README_en.md) - Jetson Orin English notes
- [gs_usb_sppe_RK_board/README_zh-CN.md](gs_usb_sppe_RK_board/README_zh-CN.md) - RK3588 Chinese notes
- [gs_usb_sppe_RK_board/README_en.md](gs_usb_sppe_RK_board/README_en.md) - RK3588 English notes

## Quick Start

- For Jetson Orin boards, start from `gs_usb_sppe_Orin_NX/README_zh-CN.md` or `README_en.md`.
- For RK3588 boards, start from `gs_usb_sppe_RK_board/README_zh-CN.md` or `README_en.md`.
- After entering the platform folder, choose the matching kernel version and follow the build, load, and verification steps.

## Maintenance Policy

- `gs_usb` is the Linux SocketCAN driver name, so the directory keeps its English technical name.
- Platform folders may keep source files, Makefiles, compatibility headers, and generated `.ko` modules.
- New platforms or kernel versions should be maintained in this driver repository instead of being copied into module folders.
- Gitee keeps the current source path; GitHub publishing maps it to `GS-USB-Drivers`.
