# 已排除的问题与被推翻的判断

> 本文记录 nabu（小米平板 5，SM8150）5.4 内核移植排查中**已被排除或推翻**的判断，供后来者避免重复。
> 每条给出：错误结论 → 判断依据 → 正确结论。当前进展见 [`PORTING-NOTES.md`](PORTING-NOTES.md)。

---

## 一、基线与来源

### 1. mainline `linux-5.4.300` 不能用于 Android 启动验证

- **错误做法**：用 mainline `linux-5.4.300` 验证"5.4 能否启动 Android"。
- **依据**：mainline 内核不含 binder、ashmem、GKI 与 Android defconfig，不具备 Android 内核的基本组件。
- **正确做法**：使用 ACK `android12-5.4`（Android Common Kernel）归档。
- **结论**：讨论 Android 内核必须以 ACK 为准，mainline 不适用。

### 2. "DUCKS 5.4 vendor 绑死 raphael，不可用" —— 已推翻

- **错误结论**：DUCKS 的 5.4 源码不可用。
- **依据**：
  1. DUCKS 仓库含两个不同分支：`MI_RAPHAEL_5.4` 绑定 raphael（红米 K20 Pro），`MI_SM8150_5.4` 是通用 SM8150 基线。只查前者会得出错误结论。
  2. 判断源码是否完整时，**部分克隆不可信**：`git clone --filter=blob:none` 只拉取元数据、不拉取文件内容，目录结构看似齐全但源码为空。基于这种树的"无源码"结论无效。应做完整克隆，或通过 GitHub API 直接读取文件内容确认。
- **正确结论**：`MI_SM8150_5.4` 是完整的通用 SM8150 5.4 基线，可作为移植起点。
- **通用教训**：用 `--filter=blob:none` 或浅克隆（`--depth=1`）得到的"文件缺失"现象，先确认克隆方式（`git rev-parse --is-shallow-repository`、`.git/config` 中的 `partialclonefilter`）再下结论。

### 3. "没有 5.4 vendor 就不行" —— 归因不成立

- **错误归因**：把"5.4 内核配不上设备的 4.14 vendor"归因为"不存在 5.4 vendor"。
- **依据**：从 Android 17 镜像的 boot 分区提取 kernel 内嵌 IKCONFIG，逐项对比后确认真正原因是：
  - 方向 A（5.4 GKI Image + 4.14 vendor）：vendor 的 ko vermagic 为 `4.14.357`，5.4 内核拒绝加载；且该 vendor 无 `vendor_dlkm`，5.4 GKI 所需的 drm/kgsl/qrtr/geni 模块无从获取 → 能到 earlycon，但点屏、Wi-Fi、相机、充电均失效。
  - 方向 B（寻找或构建 5.4 vendor）：GKI 下 vendor 侧需匹配 KMI 的 `vendor_dlkm`。
- **正确路线**：照 K20P（raphael）的 qgki 配方，把 vendor 驱动**内建**回内核，不依赖 `vendor_dlkm`。
- **结论**：qgki 内建路线可行，已编译成功（43 MB Image + wlan.ko）。

---

## 二、编译与配置

### 4. gki_defconfig 编译出的内核缺少大量驱动 —— 已补齐

- **现象**：使用 `gki_defconfig` 编译，内核缺少触摸、指纹、马达、充电等驱动。
- **依据**：与 K20P（同 SoC、可正常点屏启动的 5.4 内核）的真实 IKCONFIG 逐项 diff 后确认。
- **正确做法**：改用 `vendor/sm8150-qgki_defconfig` + xiaomi fragment，相关驱动以 `=y` 内建。
- **结论**：已补齐。

### 5. GKI_HIDDEN_* 全开导致强制模块化 —— 已纠正

- **错误做法**：`gki_defconfig` 下 17 项 `GKI_HIDDEN_*` 全开，把驱动强制编译为模块，而设备没有 `vendor_dlkm` 承载它们。
- **依据**：K20P 使用 `vendor/sm8150-qgki_defconfig`，`GKI_HIDDEN_*` 为 **0 项**，驱动全部内建。
- **正确做法**：切 qgki 配方，`SERIAL_MSM_GENI` / `QRTR` / `QCOM_KGSL` / `SMB1390` / 马达 / 指纹 / 触摸全部 `=y`。
- **结论**：config 选错是"vendor 不兼容"表象的根因之一，已排除。

---

## 三、点屏与打包

### 6. default-panel 指向 sim 模拟屏 —— 已修复

- **现象**：5.4 display 驱动 probe 阶段一次性从 `qcom,dsi-default-panel` 取 panel；设备 cmdline 未传 `dsi_display0` 时必然走 default-panel。
- **依据**：common dtsi 写死 `qcom,dsi-default-panel = <&dsi_sim_vid>`（sim 模拟屏）；反编译 dtb 确认指向 `qcom,mdss_dsi_sim_video`，而真屏是 K82。4.14 靠 `dsi-display-active` 标记激活真屏，5.4 驱动不认该标记。
- **修复**：在 `nabu/nabu-sm8150.dtsi` 的 `&sde_dsi` 段加入 `qcom,dsi-default-panel = <&dsi_k82_42_02_0a_dual_cphy_video>`，覆盖 common 的 sim 设置。
- **结论**：已修复。

### 7. AnyKernel3 包整分区覆盖 vendor_boot —— 已推翻并改法

- **错误做法**：在 AnyKernel3 包内放入整张 `vendor_boot.img`（96 MB）做整分区覆盖。
- **依据**：`vendor_boot` 中的 vendor ramdisk 与 cmdline 与 ROM 绑定，整包覆盖会把某一 ROM 的 ramdisk/cmdline 强行写入设备，刷其他 ROM 极可能卡在 init。真正需要更新的只有其中的 dtb。K20P 的包内没有 `vendor_boot.img`，只有 `Image.gz` + 裸 `dtb` + `dtbo.img`。
- **正确做法**：现场 `patch_vendor_boot()`：读取设备**当前** vendor_boot → magiskboot unpack → 只替换 dtb → repack → 交给 AnyKernel3 标准刷入流程。ramdisk 与 cmdline 始终来自设备自身。
- **验证**：在 qemu 中用真实 magiskboot 跑通 unpack → 换 dtb → repack → 再 unpack 的完整链路。
- **结论**：已改为现场修补，对任意 ROM 通用。

### 8. K20P 不替换 vendor_boot dtb 的做法不可照搬

- **疑问**：K20P 的包不替换 vendor_boot 内的 dtb，nabu 是否也能照搬。
- **依据**：raphael 设备当前 vendor_boot 里的 dtb 本就是 5.4 版本，只需换 kernel 与 dtbo；nabu 当前是 4.14 dtb，必须现场换成 5.4 base。
- **结论**：不能照搬，nabu 必须在 AnyKernel3 中现场替换 dtb（见第 7 条）。

---

## 四、架构认知

### 9. "nabu 必须增加 init_boot / 改分区表 / 刷 XBL-ABL" —— 不适用

- **错误前提**：把 header v4 新机（存在 init_boot 分区）的规则套到 nabu。
- **依据**：nabu 是 Android 11 出厂的 header v3 设备，出厂 GPT 无 `init_boot_a/b` 分区，ABL 只识别 `boot` 与 `vendor_boot`，generic ramdisk 一直位于 boot.img 内。强行增加 init_boot 需改 GPT、寻找空间、刷新 ABL——既走不通也无必要。
- **结论**：nabu 无论 4.14 还是 5.4 都按 header v3 打包，不碰 init_boot、不改分区表。

### 10. "Android 17 必须配 6.12 GKI / 内核要整套更换" —— 已推翻

- **错误判断**：把 GKI 新机规则套到 nabu，认为 Android 17 只能配 6.12 且须整套更换 vendor。
- **依据**：nabu 属 legacy 老设备，走 Treble 的 system/vendor 解耦路线——system 升级到 Android 17，vendor 继续使用老 HIDL HAL，内核可用老版本（社区 4.14.356 是主流）。GKI 版本绑定不强制老设备。
- **结论**：Android 17 不等于必须 6.12；4.14 legacy 与 6.12 是两条独立路线，5.4 qgki 内建是另一条尝试。

---

## 说明

- 以上均为**已排除、已修复或被推翻**的条目，不代表当前仍存在的问题。
- 本文只记录最终结论，不记录排查过程中的中间状态。
- 当前进度与源码树定位见 [`PORTING-NOTES.md`](PORTING-NOTES.md)。
