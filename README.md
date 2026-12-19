# Xiaomi SM8150 (nabu) Kernel — 5.4.302 ACK

小米平板 5（代号 nabu，SM8150）的 **5.4.302 Android Common Kernel（ACK `android12-5.4`）** 源码快照。

这是小米开源的 SM8150 内核源码基线，版本由内核 `Makefile` 确定：`VERSION = 5 / PATCHLEVEL = 4 / SUBLEVEL = 302`。本仓库保存的是**原始 ACK 源码树**，未内嵌任何第三方 root、隐藏或美化方案。

> 所有"已排除的坑 / 被推翻的判断 / 误报"统一记录在 **[`EXCLUDED-PITFALLS.md`](EXCLUDED-PITFALLS.md)**，本文件只记录源码本身、协议、开发历程、进度与当前状态。

---

## 一、源码与开源协议

- **内核版本**：5.4.302（ACK `android12-5.4`，即 Android Common Kernel）
- **许可证**：**GPL-2.0**。源码各文件的 SPDX 头（`// SPDX-License-Identifier: GPL-2.0`）、根目录 `LICENSE` 与 `COPYING` 均为原始内容，未改动。
- **上游来源**：小米开源的内核归档 `android_kernel_xiaomi_sm8150-MI_SM8150_5.4.tar.gz`（对应分支 `MI_SM8150_5.4`），与 AOSP 官方 `kernel_common/android12-5.4` ACK 同源。
- **保留的上游文档**：ACK 官方的补丁提交规范原文未删除，改名保存为 [`README-ACK-upstream.md`](README-ACK-upstream.md)；内核通用说明见 [`README`](README) 与 `Documentation/`。

> 说明：本仓库仅提供**源码**。任何在此基线上做的移植改动（dts、驱动、config）都应在独立分支或独立仓库进行，不要把第三方方案混进这份 ACK 基线。

---

## 二、开发历程

这条 5.4 路线的目标一直是：**让 nabu 在保留 HIDL vendor 的前提下，用 5.4 内核启动 Android**。时间线按实测记录整理：

| 阶段 | 时间 | 做了什么 | 结论 |
|---|---|---|---|
| 基线纠错 | 2026-11-23 | 最初误用主线 `linux-5.4.300` 做 QEMU；发现主线没有 binder/ashmem/GKI/Android defconfig，不能开安卓 | 改用 ACK `android12-5.4` 官方归档 |
| QEMU 验证 | 2026-11-23 | ACK 基线编译通过，在 QEMU virt 成功解压并进入 `start_kernel`，串口链路跑通到 VFS（无 rootfs 而 panic，属预期） | 阶段目标达成 |
| "葫芦"复核 | 2026-11-24 | 用户指出 K20 Pro（raphael）有可用轮子；重查后确认 DUCKS 有完整的通用 `MI_SM8150_5.4` 基线 | 推翻"DUCKS 5.4 不可用"的旧判断 |
| qgki 复现 | 2026-11-25 | 照 K20P 的三层 fragment 配方重编，把 vendor 驱动**内建**回内核（不依赖 `vendor_dlkm`） | 成功产出 43MB Image + wlan.ko，exit=0 |
| config 修复 | 2026-11-26 | 逐项 diff K20P 的真实 IKCONFIG，发现编译 config 漏掉整套小米驱动 | 已补齐 |
| 点屏修复 | 2026-11-27 | 发现 default-panel 指向 sim 模拟屏；真机依赖 `dsi-default-panel` 覆盖 | 已修（v5） |
| 打包方式修正 | 2026-11-27 | v5 把整张 96MB vendor_boot 塞进 AK3 整分区覆盖是错的；v6 改为只现场替换其中的 dtb | 已改（v6） |

---

## 三、进度

已完成：

- ✅ ACK `android12-5.4`（5.4.302）基线源码归档
- ✅ QEMU 启动链路验证（编译 → 解压 → `start_kernel` → 串口到 VFS）
- ✅ 确认 DUCKS `MI_SM8150_5.4` 是可用基线（非残缺克隆）
- ✅ 复现 K20P qgki 配方，驱动内建、不依赖 `vendor_dlkm`，编译成功
- ✅ 补齐整套小米驱动 config、修正 default-panel 点屏
- ✅ AK3 打包从"整包覆盖"改为"现场只换 dtb"

进行中 / 未完成：

- ⏳ 真机刷入验证（尚未在 nabu 实机完成完整启动）
- ⏳ dtbo（13 overlay）在 5.4 下的最终适配
- ⏳ 充电栈、手写笔、红外等外设的完整功能验证

---

## 四、当前状态

- 本仓库：5.4.302 ACK **原始源码快照**，可直接用于编译；不含任何移植 patch。
- 编译产物（Image、dtb、ramdisk、AK3 包）不在本仓库内，属于下游构建结果。
- 所有被推翻/排除的判断、误报、踩坑记录见 [`EXCLUDED-PITFALLS.md`](EXCLUDED-PITFALLS.md)。

> **免责声明**：这是开源源码归档，不保证在任意 ROM / 设备上直接可用。刷机有风险，操作前请自行备份并了解恢复方式。
