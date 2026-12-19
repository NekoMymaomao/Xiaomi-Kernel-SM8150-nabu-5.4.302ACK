# 5.4.302 移植笔记

> 历史记录，非源码内容。本文件描述围绕这份内核所做的移植探索，其中**大部分工作不在本源码树内**（构建配置、dtb、AK3 打包属于下游产物）。
> 已排除 / 被推翻的判断见 [`RULED-OUT-ISSUES.md`](RULED-OUT-ISSUES.md)。

## 源码树定位

这份树是**小米 `MI_SM8150_5.4` 厂商内核**，基于 ACK `android12-5.4`，版本 5.4.302（`Makefile`：5 / 4 / 302）。

它不是未改动的纯净 ACK。相对 `kernel_common/android12-5.4` 上游，至少包含以下 OEM 改动：

| 内容 | 说明 |
|---|---|
| `techpack/`、`camera` UAPI 头 | 小米相机/display 栈，纯 ACK 无 |
| `drivers/power/supply/qcom/smb5-lib.c` | 小米 SMB5 充电库，纯 ACK 无此文件 |
| `include/uapi/linux/videodev2.h` | 删除了 `v4l2_area`、`V4L2_BUF_FLAG_M2M_HOLD_CAPTURE_BUF` 等字段 |
| `usr/include/Makefile` | 追加 `USERCFLAGS` 与 13 条 camera/ais UAPI 头文件测试排除 |

许可证：GPL-2.0，见仓库根目录 `LICENSE`（未改动）。

## 开发历程

目标是让 nabu（小米平板 5，SM8150）在保留 HIDL vendor 的前提下用 5.4 内核启动 Android。

| 阶段 | 时间 | 内容 | 结果 |
|---|---|---|---|
| 基线纠错 | 2026-11-23 | 曾用主线 `linux-5.4.300` 做验证；主线无 binder/ashmem/GKI/Android defconfig | 改用 ACK `android12-5.4` 归档 |
| QEMU 验证 | 2026-11-23 | ACK 基线编译通过，QEMU virt 下解压并进入 `start_kernel`，串口链路到 VFS（无 rootfs panic，属预期） | 阶段目标达成 |
| 基线复核 | 2026-11-24 | 重查后确认 DUCKS `MI_SM8150_5.4` 是完整通用 SM8150 5.4 基线（先前因残缺克隆误判为不可用） | 确认可用 |
| qgki 复现 | 2026-11-25 | 照 K20 Pro（raphael）的三层 fragment 配方重编，vendor 驱动内建回内核，不依赖 `vendor_dlkm` | 产出 43 MB Image + wlan.ko，exit=0 |
| config 修复 | 2026-11-26 | 逐项 diff K20P 的真实 IKCONFIG，发现漏掉整套小米驱动 | 已补齐 |
| 点屏修复 | 2026-11-27 | default-panel 指向 sim 模拟屏；真机需覆盖为 K82 屏 | 已修（v5） |
| 打包修正 | 2026-11-27 | v5 整包覆盖 vendor_boot 错误；v6 改为现场只替换其中的 dtb | 已改（v6） |

## 进度

已完成：

- ACK `android12-5.4`（5.4.302）基线归档
- QEMU 启动链路验证（编译 → 解压 → `start_kernel` → 串口到 VFS）
- 确认 `MI_SM8150_5.4` 为可用基线
- 复现 qgki 配方，驱动内建、不依赖 `vendor_dlkm`，编译成功
- 补齐小米驱动 config、修正 default-panel 点屏
- AK3 打包从整包覆盖改为现场替换 dtb

未完成：

- 真机刷入与完整启动验证
- dtbo（13 overlay）在 5.4 下的最终适配
- 充电、手写笔、红外等外设完整功能验证

## 当前状态

- 本仓库：5.4.302 小米厂商源码树，可直接用于编译；**未合入任何移植 patch、root 或隐藏方案**。
- 编译产物（Image、dtb、ramdisk、AK3 包）不在本仓库内，属于下游构建结果。
- 上述移植动作的历史记录保留在本文件与 [`RULED-OUT-ISSUES.md`](RULED-OUT-ISSUES.md)，不代表源码树当前包含这些改动。
