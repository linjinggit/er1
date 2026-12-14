<div align="center">
<h1>ER1 OpenWrt 固件（云编译）</h1>
</div>

基于 [laipeng668/openwrt-ci-roc](https://github.com/laipeng668/openwrt-ci-roc) 精简，面向 **京东云太乙 ER1（JDCloud RE-CS-07 / `jdcloud_re-cs-07`）** 定制构建。

## 特别提示

- **本人不对任何人因使用本固件所遭受的任何理论或实际的损失承担责任！**
- **本固件禁止用于任何商业用途，请务必严格遵守国家互联网使用相关法律规定！**

## 固件说明

- 目标设备：`jdcloud_re-cs-07`（太乙 ER1，qualcommax/ipq60xx）
- 源码：`https://github.com/laipeng668/openwrt-6.x`（`25.12-nss`，kernel 6.12）
- 默认管理地址：`192.168.1.1`
- 默认用户：`root`
- 默认密码：空（none）
- 默认主机名：`ER1`
- LuCI：`luci-ssl`（支持 HTTP/HTTPS）
- 保留 NSS 相关配置（`ATH11K_MEM_PROFILE_512M` / `NSS_FIRMWARE_VERSION_11_4` / `ATH11K_NSS_MESH_SUPPORT`）

## 预置/调整

- 文件共享：`ksmbd` + `ksmbd-avahi-service`（不含 `ksmbd-hotplug`，挂载位置手动管理）
- 下载：`aria2` + `ariang` + `luci-app-aria2`（默认不自启）
- DNS/DHCP：`adguardhome` + `luci-app-adguardhome`
  - **不安装 `dnsmasq`**；AdGuardHome 独占 `53` 端口并提供 LAN DHCPv4
  - AdGuardHome Web UI：`http://192.168.1.1:3000`
  - DHCP 地址池：`192.168.1.100 - 192.168.1.249`
  - 上游 DNS：自动读取 WAN DHCP/PPPoE 下发的 DNS；无可用上游时回退到 `223.5.5.5` / `119.29.29.29`
  - IPv6：保留 `odhcpd` 负责 RA/SLAAC，不参与 DHCPv4
  - LuCI 自带的「DHCP」「DNS」页面已隐藏，避免误改 dnsmasq 配置
- 容器：`podman`
- 硬盘休眠：`luci-app-hd-idle`（保留，需手动配置）
- 已移除：UPnP 等非必要组件（见 `configs/General.config`）

## 构建

- 在 GitHub Actions 运行 `ER1-LibWrt`（手动触发）。
- 如需修改默认设置/插件，请编辑 `configs/General.config`、`configs/IPQ60XX.config`、`scripts/init-settings.sh`。
- `podman` 会通过 `netavark`/`aardvark-dns` 触发 host `rust` 构建；`scripts/init-settings.sh` 会强制 `llvm.download-ci-llvm=false`，改用源码编译 LLVM，避免 rust-lang CI 预编译 LLVM 产物过期导致的 404 失败（首次编译会更慢）。

## 说明

- `files/etc/uci-defaults/95-adguardhome-init`：首次启动写入 AdGuardHome 配置，监听 `53`，在 `br-lan` 上提供 DHCPv4，并设置 WAN DNS 上游文件。
- `files/etc/hotplug.d/iface/90-adguardhome-upstream`：WAN 上线/更新时把 `resolv.conf.auto` 中的 DNS 转成 AdGuardHome 上游列表，必要时重启服务。
- `files/etc/config/dhcp`：不包含 dnsmasq 配置，仅保留 odhcpd 的 IPv6 RA 配置。
- `files/etc/uci-defaults/93-hide-dnsmasq-pages`：隐藏 LuCI 中基于 dnsmasq 的 DHCP/DNS 页面。
- `files/etc/uci-defaults/99-disable-services`：首次启动禁用 `aria2`、`autoreboot` 自启。
- 从旧固件升级时会保留已有 AdGuardHome 配置；仅当检测到旧模板（`5353` 端口或没有 `dhcp` 段）时自动重写为 `53` + DHCPv4，并备份原文件为 `adguardhome.yaml.bak`。
