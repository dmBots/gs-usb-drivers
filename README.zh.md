# gs_usb 驱动工具包

中文 | [EN](README.en.md)

## 概述

本目录是 Linux `gs_usb` 驱动工具包的 canonical 源头，后续建议独立成共享驱动子仓 `gs-usb-drivers`。

它同时服务以下入口：

- 父仓全局入口：`SDK/模块通信SDK/gs_usb_drives`
- `USB2CANFD` 模块仓内部入口：`驱动/gs_usb_drives`
- `USB2CANFD-Dual` 模块仓内部入口：`驱动/gs_usb_drives`

多入口发布时只维护这一份驱动工具包，模块仓内部入口通过子模块挂载同一个驱动仓，不复制源码或 `.ko` 文件。

## 平台入口

- [gs_usb_sppe_Orin_NX/README_zh-CN.md](gs_usb_sppe_Orin_NX/README_zh-CN.md) - Jetson Orin 中文说明
- [gs_usb_sppe_Orin_NX/README_en.md](gs_usb_sppe_Orin_NX/README_en.md) - Jetson Orin English notes
- [gs_usb_sppe_RK_board/README_zh-CN.md](gs_usb_sppe_RK_board/README_zh-CN.md) - RK3588 中文说明
- [gs_usb_sppe_RK_board/README_en.md](gs_usb_sppe_RK_board/README_en.md) - RK3588 English notes

## 快速开始

- Jetson Orin 系列板卡：先看 `gs_usb_sppe_Orin_NX/README_zh-CN.md` 或 `README_en.md`。
- RK3588 系列板卡：先看 `gs_usb_sppe_RK_board/README_zh-CN.md` 或 `README_en.md`。
- 进入对应平台说明后，再按实际内核版本选择子目录并执行编译、加载和验证步骤。

## 维护规则

- `gs_usb` 是 Linux SocketCAN 相关驱动名称，目录名保留英文。
- 平台目录内可以保留源码、Makefile、兼容头文件和已生成的 `.ko`。
- 后续新增平台或内核版本时，只在本驱动仓维护，不在模块目录中复制一份。
- Gitee 端保留当前目录；GitHub 端由发布脚本映射为 `GS-USB-Drivers`。
