# 5.4.302 移植笔记

> 历史记录，非源码内容。本文描述围绕这份内核所做的移植探索，其中大部分工作**不在本源码树内**（构建配置、dtb、AnyKernel3 打包属于下游产物）。
> 已排除 / 被推翻的判断见 [`RULED-OUT-ISSUES.md`](RULED-OUT-ISSUES.md)。

## 源码树定位

这份树是**小米 `MI_SM8150_5.4` 厂商内核**，基于 ACK `android12-5.4`，版本 5.4.302（`Makefile`：5 / 4 / 302）。

它不是未改动的纯净 ACK。相对 `kernel_common/android12-5.4` 上游，至少包含以下 OEM 改动：

| 内容 | 说明 |
|---|---|
| `techpack/`、camera UAPI 头 | 小米相机/display 栈，纯 ACK 无 |
| `drivers/power/supply/qcom/smb5-lib.c` | 小米 SMB5 充电库，纯 ACK 无此文件 |
| `include/uapi/linux/videodev2.h` | 删除了 `v4l2_area`、`V4L2_BUF_FLAG_M2M_HOLD_CAPTURE_BUF` 等字段 |
| `usr/include/Makefile` | 追加 `USERCFLAGS` 与 13 条 camera/ais UAPI 头文件测试排除 |

许可证：GPL-2.0，见仓库根目录 `LICENSE`（未改动）。

## 开发历程

目标：让 nabu（小米平板 5，SM8150）在保留 HIDL vendor 的前提下用 5.4 内核启动 Android。

| 阶段 | 时间 | 内容 | 结果 |
|---|---|---|---|
| 基线选择 | 2026-11-23 | 排除 mainline `linux-5.4.300`（无 Android 组件），改用 ACK `android12-5.4` | 确定 ACK 基线 |
| QEMU 验证 | 2026-11-23 | ACK 基线编译通过，QEMU virt 下解压并进入 `start_kernel`，串口链路到 VFS（无 rootfs panic，属预期） | 阶段目标达成 |
| 基线复核 | 2026-11-24 | 通过完整源码确认 DUCKS `MI_SM8150_5.4` 为可用通用基线（部分克隆会误判，详见排除清单第 2 条） | 确认可用 |
| qgki 复现 | 2026-11-25 | 照 K20P（raphael）的三层 fragment 配方重编，vendor 驱动内建回内核，不依赖 `vendor_dlkm` | 产出 43 MB Image + wlan.ko，exit=0 |
| config 补齐 | 2026-11-26 | 逐项 diff K20P 的真实 IKCONFIG，补齐整套小米驱动 | 已补齐 |
| 点屏修复 | 2026-11-27 | default-panel 指向 sim 模拟屏，覆盖为 K82 真屏 | 已修复 |
| 打包修正 | 2026-11-27 | 整包覆盖 vendor_boot 改为现场只替换其中的 dtb | 已修正 |

## 进度

已完成：

- ACK `android12-5.4`（5.4.302）基线归档
- QEMU 启动链路验证（编译 → 解压 → `start_kernel` → 串口到 VFS）
- 确认 `MI_SM8150_5.4` 为可用基线
- 复现 qgki 配方，驱动内建、不依赖 `vendor_dlkm`，编译成功
- 补齐小米驱动 config、修正 default-panel 点屏
- AnyKernel3 打包从整包覆盖改为现场替换 dtb

未完成：

- 真机刷入与完整启动验证
- dtbo（13 overlay）在 5.4 下的最终适配
- 充电、手写笔、红外等外设完整功能验证

## 当前状态

- 本仓库：5.4.302 小米厂商源码树，可直接用于编译；**未合入任何移植 patch、root 或隐藏方案**。
- 编译产物（Image、dtb、ramdisk、AnyKernel3 包）不在本仓库内，属于下游构建结果。
- 上述移植动作的历史记录保留在本文与 [`RULED-OUT-ISSUES.md`](RULED-OUT-ISSUES.md)，不代表源码树当前包含这些改动。

## 后续路线：动态分区重建与 vendor_dlkm 模块化

> 本节是**规划方向，尚未执行**。当前源码树仍为上节所述的驱动内建形态，未做任何 super 分区或模块化改动。

### 事实基础

- nabu 的 `super` 是动态分区容器，内部逻辑分区（`system` / `vendor` / `product` / `system_ext` / `odm`）的大小由 LP metadata 定义，不写死在 GPT。
- 对真机 A17 镜像的解析显示：`super` 内只有上述五个分区，**没有 `vendor_dlkm` / `system_dlkm`**，绝大多数驱动内建在 boot kernel 中——这是 4.14 非 GKI 布局。
- 本源码树的 `arch/arm64/configs/defconfig` 与 `gki_defconfig` 均已开启 `CONFIG_MODULES=y`，编译体系支持把驱动编为 `.ko`。

### 为什么模块化不只服务于当前内核

AOSP 对 GKI 的定义（[Generic Kernel Image](https://source.android.com/docs/core/architecture/kernel/generic-kernel-image)）：

> "moving SoC and board support out of the core kernel into loadable vendor modules. GKI also presents a stable Kernel Module Interface (KMI) for vendor modules, so modules and kernel can be updated independently."

把驱动从 boot 拆到 `vendor_dlkm`，本质是提前完成内核与 vendor 的解耦。其价值不局限于某一版内核：

| 解耦后的结构 | 带来的能力 |
|---|---|
| boot 变为可替换的薄内核 | 换内核大版本时只替换 boot，system / vendor 不动 |
| 驱动位于独立分区 | system 大版本 OTA 不触碰模块，系统升级不再被内核版本绑定 |
| 硬件驱动有稳定落点 | 上层更换系统时，模块与 firmware 不必重新塞回 boot |

动态分区 + `vendor_dlkm` 正是 GKI 的标准容器形态。因此重建 `super` 布局、建立 `vendor_dlkm` 并迁入驱动，是为后续任何新内核/新架构准备可复用底座，而非一次性的分区调整。

### 与"内核与 vendor 不可直接搭配"结论的关系

`RULED-OUT-ISSUES.md` 中记录了"某版内核与现有 A17 vendor 不可直接搭配"的结论。该结论针对的是**把内核直接塞进现有 vendor** 的做法（耦合点在于少量 `.ko` 的 vermagic 与 HAL 依赖的内核 UAPI）。本节路线是从根源上绕开该耦合：先把驱动模块化、再解耦 boot 与 vendor，两者不矛盾。

### 技术边界

AOSP 同一文档明确：

> "The GKI kernel exposes a stable KMI to drivers **within a given LTS**."

- **可复用**：分区容器、加载框架（fstab 挂载 + init 早期 modprobe）、system/vendor 解耦结构。
- **不可复用**：模块二进制本身。KMI 只在同一 LTS 内稳定，跨大版本（例如 5.4 → 6.12）模块必须重新编译。

即"换内核时无需重建分区布局和加载机制"，而非"模块二进制通吃所有内核版本"。这是解耦红利的真实边界。

### 实施方式（不涉及 GPT / XBL / ABL）

- 离线重建：`lpunpack super.img` → 调整分区大小或新增 `vendor_dlkm` → `lpmake` 重新打包 → `fastboot flash super`。
- 在线调整：`fastboot reboot fastboot` 后用 `delete-logical-partition` / `create-logical-partition` / `flash`。
- 配套修改：ramdisk 的 fstab 增加 `vendor_dlkm` 挂载项，init 阶段早期 modprobe；空间不足时在 super 总容量内缩小其他逻辑分区腾挪。

两种做法都只改 `super` 内部的 LP metadata 与逻辑分区分配，不改 GPT 中 `super` 分区本身，因此无需改动引导链（XBL / ABL）。

### 前提与顺序

真正的卡点不是"能否建分区"，而是"是否有成套模块可放入"。当前工作区尚未产出 5.4 的全套 `.ko`（此前仅得到 Image 与 `wlan.ko`）；空分区没有意义。建议顺序：

1. 将 5.4 全套驱动编成 `.ko`（逐项确认哪些因 initcall / 依赖顺序无法模块化）。
2. 用 `lpmake` 在 super 内建立 `vendor_dlkm`，并配套 fstab / init 加载逻辑。
3. 验证模块确实从 `vendor_dlkm` 加载成功。
4. 此后接入新内核只需替换 boot 并重新编译模块，super 其余分区保持不变。
