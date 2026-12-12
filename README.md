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
- 保留 NSS 相关配置（`ATH11K_MEM_PROFILE_512M` / `NSS_FIRMWARE_VERSION_11_4` / `ATH11K_NSS_MESH_SUPPORT`）

## 预置/调整

- 文件共享：`ksmbd`（替代 samba4）
- 下载：`aria2` + `ariang` + `luci-app-aria2`（默认不自启）
- DNS：`adguardhome` + `luci-app-adguardhome`（默认不自启，需手动配置后启用；dnsmasq 保持默认启用以避免新刷机无 DNS/DHCP）
- 容器：`podman`
- 硬盘休眠：`luci-app-hd-idle`（保留，需手动配置）
- 已移除：UPnP 等非必要组件（见 `configs/General.config`）

## 构建

- 在 GitHub Actions 运行 `ER1-LibWrt`（手动触发）。
- 如需修改默认设置/插件，请编辑 `configs/General.config`、`configs/IPQ60XX.config`、`scripts/init-settings.sh`。

## 说明

- `files/etc/uci-defaults/99-disable-services` 用于首次启动时禁用部分服务自启（当前：`aria2`、`autoreboot`、`AdGuardHome`）。
- AdGuardHome 接管 DNS/DHCP 前请先在 LuCI 完成配置，避免与 `dnsmasq` 冲突。
