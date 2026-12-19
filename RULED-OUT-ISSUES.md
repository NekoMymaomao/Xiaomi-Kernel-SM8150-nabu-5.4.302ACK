# 已排除的雷 / 被推翻的判断 / 误报

> 这份文档**只记录被排除、被推翻或已修复的问题**，用于避免重复踩坑和误判。
> 它不是"当前问题清单"——移植历程与当前状态见 [`PORTING-NOTES.md`](PORTING-NOTES.md)。
> 每条给出：错误判断 → 纠正依据 → 结论。

---

## 一、基线与来源类

### 1. 用主线 `linux-5.4.300` 验证"开安卓" —— 错误基线

- **错误做法**：用清华镜像的主线 `linux-5.4.300` 源码做 QEMU 验证，当成"5.4 内核"。
- **依据**：主线内核没有 binder / ashmem / GKI / Android defconfig，根本不是 Android 内核。
- **纠正**：改用 ACK `android12-5.4` 官方归档重新配置、编译、验证。
- **结论**：主线 ≠ ACK。讨论"5.4 能不能开安卓"必须以 ACK 为准。

### 2. "DUCKS 5.4 vendor 绑死 raphael/vayu，不能用" —— 已推翻

- **错误判断**：写在早期 `nabu-a17-vendor-analysis.md`，据此认为 DUCKS 5.4 不可用。
- **依据**：
  1. 本地 `ducks-5.4` 是残缺克隆（`git clone --filter=blob:none`，只有 37 个文件），基于残缺树下的判断不可靠——和 4.14 踩过的"残缺树误判"是同一类。
  2. 混淆了两个分支：绑 raphael 的是 `MI_RAPHAEL_5.4`；通用的是 `MI_SM8150_5.4`，之前根本没查。
- **纠正**：用 GitHub API 直读确认 `MI_SM8150_5.4` 是完整的通用 SM8150 5.4 基线。
- **结论**：DUCKS 有可用的完整基线，是"照葫芦画瓢"的正确葫芦。

### 3. "没有 5.4 vendor 就不行" —— 判断不成立

- **错误归因**：把"5.4 内核配不上 A17 4.14 vendor"归因为"没有 5.4 vendor"。
- **依据**：从真机 A17 镜像提取 boot kernel 内嵌 IKCONFIG 逐项对比后发现，真正原因是：
  - 方向 A（5.4 GKI Image + A17 4.14 vendor）：vendor 的 ko vermagic 是 `4.14.357`，5.4 内核拒绝加载；且 A17 vendor 无 `vendor_dlkm`，5.4 GKI 所需的 drm/kgsl/qrtr/geni 模块无处可来 → 能到 earlycon，但点屏/Wi-Fi/相机/充电全废。
  - 方向 B（找/做 5.4 vendor）：GKI 下 vendor 侧需匹配 KMI 的 `vendor_dlkm`。
- **纠正**：改用 K20P 的 qgki 配方——把 vendor 驱动**内建**回内核，不依赖 `vendor_dlkm`。
- **结论**："没有 5.4 vendor"不是死路；qgki 内建路线可行，已编译成功。

---

## 二、编译与配置类

### 4. 编译 config 漏掉整套小米驱动 —— 已修复

- **现象**：早期编译出的内核缺大量驱动。
- **依据**：用 K20P（同 SoC、能点屏能启动的 5.4 内核）的真实 IKCONFIG 逐项 diff，发现 config 漏了整套小米驱动（触摸、指纹、马达、充电等）。
- **纠正**：按 K20P 的 `vendor/sm8150-qgki_defconfig` + xiaomi fragment 补齐（这些驱动在 qgki 下是 `=y` 内建，不是模块）。
- **结论**：已补齐（v3 修正）。

### 5. GKI_HIDDEN_* 全开导致强制模块化 —— 已纠正

- **错误配置**：用 `gki_defconfig` 且 GKI_HIDDEN_* 17 项全开，把驱动强制模块化，而设备没有 `vendor_dlkm` 承载它们。
- **依据**：K20P 实际用的是 `vendor/sm8150-qgki_defconfig`，GKI_HIDDEN_* **0 项**，驱动内建。
- **纠正**：切 qgki 配方，SERIAL_MSM_GENI / QRTR / QCOM_KGSL / SMB1390 / 马达 / 指纹 / 触摸全部 `=y`。
- **结论**：config 选错是"vendor 不兼容"表象的根因之一，已排除。

---

## 三、点屏与打包类

### 6. default-panel 指向 sim 模拟屏 —— 已修复

- **现象**：5.4 display 驱动 probe 阶段一次性从 `qcom,dsi-default-panel` 取 panel；真机 cmdline 无 `dsi_display0`，必然走 default-panel。
- **依据**：common dtsi 写死 `qcom,dsi-default-panel = <&dsi_sim_vid>`（sim 模拟屏）；反编译 dtb 确认指向 `qcom,mdss_dsi_sim_video`，而真屏是 K82。4.14 靠 `dsi-display-active` 激活真屏，5.4 驱动不认这个标记。
- **纠正**：在 `nabu/nabu-sm8150.dtsi` 的 `&sde_dsi` 段加 `qcom,dsi-default-panel = <&dsi_k82_42_02_0a_dual_cphy_video>` 覆盖 common 的 sim。
- **结论**：已修（v5）。

### 7. v5 整包覆盖 vendor_boot —— 已推翻并改法

- **错误做法**：v5 把整张 96MB DerpFest `vendor_boot.img` 塞进 AK3 做整分区覆盖。
- **依据**：`vendor_boot` 里的 vendor ramdisk + cmdline 跟 ROM 绑死，整包覆盖等于把 DerpFest 的 ramdisk/cmdline 硬灌到用户当前 ROM，刷别的 ROM 极可能进不了 init。真正要更新的只有 dtb。对照 K20P（包里根本没有 vendor_boot.img，只有 `Image.gz` + 裸 `dtb` + `dtbo.img`）。
- **纠正**：v6 改为现场 `patch_vendor_boot()`：读设备当前 vendor_boot → magiskboot unpack → 只换 dtb → repack → 交给 AK3 标准刷入。ramdisk/cmdline 永远来自设备自身。
- **结论**：已改（v6），端到端在 qemu 用真实 magiskboot 验证通过。

### 8. K20P 不换 vendor_boot dtb 的适用性 —— 已辨明边界

- **疑问**：K20P 包里不换 vendor_boot 的 dtb，nabu 是否也能照搬？
- **依据**：raphael 当前 vendor_boot 里的 dtb 本就是 5.4 的，只需换 kernel + dtbo；nabu 当前是 4.14 dtb，必须现场换成 5.4 base。
- **结论**：不能照搬。nabu 必须在 AK3 里现场替换 dtb（见第 7 条）。

---

## 四、架构认知类（跨项目，避免再犯）

### 9. "nabu 必须改 init_boot / 分区表 / xbl-abl" —— 不适用

- **错误前提**：把 header v4 新机（有 init_boot 分区）的规则套到 nabu。
- **依据**：nabu 是 Android 11 出厂的 header v3 设备，出厂 GPT 无 `init_boot_a/b` 分区，ABL 只认 `boot`/`vendor_boot`；generic ramdisk 一直在 boot.img 里。强行加 init_boot 要改 GPT、找空间、刷新 ABL——走不通，且根本不需要。
- **结论**：nabu 不管 4.14 还是 5.4 都是 header v3 打包，不碰 init_boot、不改分区表。

### 10. "A17 必须 6.12 GKI / 内核要整套换" —— 已推翻

- **错误判断**：把 GKI 新机规则套到 nabu，认为 A17 只能配 6.12 且要整套换 vendor。
- **依据**：nabu 是 legacy 老设备，走 Treble 的 system/vendor 解耦路线——换 system 为 A17，vendor 继续用老 HIDL HAL，内核可用老版本（社区 4.14.356 是主流）。GKI 版本绑定不强制老设备。
- **结论**：A17 ≠ 必须 6.12；4.14 legacy 与 6.12 是两条独立路线。5.4 qgki 内建是另一条尝试。

---

## 五、说明

- 以上均为**已排除 / 已修复 / 被推翻**的条目，不代表当前仍存在的问题。
- 部分判断在对话过程中反复（比如 vendor 绑定、DUCKS 可用性、init_boot），这里按**最终纠正后的结论**记录，而不是按当时的错误说法。
- 未在此列出的，要么是已确认的当前限制（见 `PORTING-NOTES.md`），要么是需要真机数据才能定的开放问题。
