# Xiaomi Pad 5 (nabu) Kernel 5.4.302 ACK

## 已知问题

- `idtp9418` 驱动已内置，`wireless` power_supply 已上线，但还没绑定到对应的 I2C 从机节点（`0-003b` / `4-003b`），手写笔无线充电待继续排查
- GPU 目前稳定上限是 675 MHz（`NOM_L1`），直接往 `sm8150-v2-nabu.dts` 加 685 MHz（`TURBO`）会不开机，已回退，要往上调得先核对 5.4 的 `gpucc` / GMU 频表与电压
- Perf HAL 会提示 `soc:qcom,gpubw/available_frequencies` 不存在，属于 5.4 切到 ICC `interconnects` 后的旧节点探测日志
- `power.stats@1.0` 未在原厂 vendor VINTF manifest 注册，属原厂侧提示
- `thermal_message/cpu_nolimit_temp` 和 `thermal_message/board_sensor_temp_comp` 默认权限是 `root:root 0664`，`powerkeeper` 写入需要 init 那边 chown 到 `system:system`
- 开机日志里有 2 次早期 `init` `SIGABRT` 和几条原厂 SELinux 提示（比如 `schedtune` 已被 5.4 的 `uclamp` 取代），目前不影响日用
- 暂未放出预编译镜像，自编译时留意 `firmware/` 下 4 个 NT36523 固件默认被 `.gitignore` 忽略

感谢：https://github.com/NekoMymaomao
尸体：https://github.com/Baizhi-Zero
