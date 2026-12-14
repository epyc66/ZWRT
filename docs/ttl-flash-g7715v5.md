# ZTE ZXHN G7715V5 持久化刷写与已知问题

2026-12-14：G7715V5 在上游 `next` 采用与 G7615AV5 相同的 nand-ubi 布局，实机验证持久化、重启自恢复、sysupgrade、PON O5 与 PPPoE。

## 一、分区布局（8 分区）

| MTD | 名称 | 偏移 | 大小 | 属性 |
| :--- | :--- | :--- | :--- | :--- |
| mtd0 | `u-boot` | `0x0000000` | 3 MiB | 只读 |
| mtd1 | `others` | `0x0300000` | 2 MiB | 只读 |
| mtd2 | `parameter tags` | `0x0500000` | 2 MiB | 只读 |
| mtd3 | `wlan` | `0x0700000` | 2 MiB | 只读 |
| mtd4 | `usercfg` | `0x0900000` | 8 MiB | 只读 |
| mtd5 | `middle` | `0x1100000` | 6 MiB | 只读 |
| mtd6 | `kernel` | `0x1700000` | 16 MiB | 裸 FIT（`config-1`），可写 |
| mtd7 | `ubi` | `0x2700000` | 217 MiB | `linux,ubi`，可写 |

- 前 6 个原厂分区（共 23 MiB）保持 `read-only`。
- 原厂 `kernel1` / `kernel2` / `osgi1` / `osgi2` / `plugin_data` 已全部并入 UBI，**没有原厂系统回退槽**；刷坏只能走 TTL + TFTP 救砖。
- UBI：本机 7 个出厂坏块、33 个保留 PEB；卷 0 `rootfs`（SquashFS，126 LEB ≈ 15.2 MiB）、卷 1 `rootfs_data`（UBIFS overlay，1566 LEB ≈ 189.6 MiB）。
- U-Boot 环境（`saveenv` 后）：`mtdparts` 为上述 8 项；`bootcmd='mtd read kernel 0x88000000; bootm 0x88000000#config-1'`。

## 二、首次刷入流程

1. TTL：3.3V、115200 8N1、TX/RX/GND（不接 VCC），上电连按回车停在 U-Boot。先 `printenv`、`mtd list` 留档，并 `dd` 备份 mtd0–mtd5（含 `parameter tags` 身份/光校准）。
2. TFTP 启动 initramfs：

   ```text
   tftpboot 0x88000000 zwrt-zte-zx279133-zte_g7715v5-initramfs.itb
   bootm 0x88000000#config-1
   ```

3. 核对 `/proc/mtd` 已是 8 分区（`mtd6=kernel`、`mtd7=ubi`）后写入：

   ```text
   ubiformat /dev/mtd7 -y
   sysupgrade -n <squashfs-sysupgrade.bin>
   ```

   `sysupgrade` 会写 `mtd6`（kernel）与 UBI 的 `rootfs`，保留 `rootfs_data` 配置。

4. 改 U-Boot 环境并保存：

   ```text
   setenv mtdparts '...'   （上述 8 项）
   setenv bootcmd 'mtd read kernel 0x88000000; bootm 0x88000000#config-1'
   saveenv
   ```

5. 断电冷启动确认：`mtd6` 与包内 kernel 的 sha256 一致、`ubiblock0_0` 与包内 root 一致、overlay 可写。

注意事项：`flash_erase` 必须整段擦，U-Boot 的 `mtd write` 不自动擦除（只擦头会得到 ECC -74 / FIT 校验失败）；写入长度按 2048 页对齐；U-Boot 没有 `iminfo`/`md5sum`，以 `bootm` 的 crc32+sha1 OK 为准；`ping` 可能被主机防火墙挡 ICMP，但 `tftpboot` 正常。

## 三、实机验证

- **持久化**：断电冷启动进入系统，`/` 为 `overlayfs on /overlay (ubifs)`，配置跨重启保留。
- **sysupgrade**：升级后 `mtd6` 更新为包内 kernel（sha256 实测一致），重启后 PON 自动回到 O5。
- **PON（XG-PON，华为 OLT）**：LOID 认证通过 → `O5`，ONU-ID 2，OMCI rx/tx ≈ 393/397，`service_ready=1`，3 条 flow（VLAN 50 / 3502 / multicast）；DDM RX ≈ -23.3 dBm、TX ≈ 2.6 dBm、Bias ≈ 10.6 mA。
- **PPPoE**：`pon.3502`（8021q VLAN 3502）拨号成功，IPv4/IPv6 正常。
- **救砖**：TTL + TFTP 重写 `mtd6`（`flash_erase` 整段 + `nandwrite -p`）；UBI 分区用 `ubiformat` 重建。

PON 使用注意：

- `pon.main.enabled` 默认 `0`，首次需 `uci set pon.main.enabled=1 && uci commit pon`（或 LuCI 打开 PON Optical Master Switch）再 `zte-ponctl apply`。
- `uci pon.main.loid` 需设为 OLT 认可的 LOID（默认可能来自工厂值）。
- 光模块校准来自 `parameter tags` 的 `bob_GN28L96_gpon.bin`，每次开机自动重写（BOSA 的 LUT 在 RAM 中）。**不要**改用 `bobdefault_gpon.bin`，其 APD LUT 会导致 RX 读数为 -40 dBm、无法注册。

## 四、已知问题

- **Wi-Fi（QCN9224 / ath12k）**：当前不可用。`invalid OTP board id 0x0` → `board_id 0xff`；`VDEV_START` 超时 `-110` → 固件 recovery；`scan` 可用但无法起 AP（`woe_enable=0` 在本基线同样无效）。
- **FTTR 下行**：`UX3326` mini-OLT 无驱动，`port@2` 未启用。
- **外设**：无面板 LED、复位键、USB 节点。
- **无原厂回退**：见第一节布局说明。

---

规范参考：[新机型与 PR 规范](new-device-and-pr-guide.md)。
