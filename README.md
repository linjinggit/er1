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
- LuCI：`luci-ssl`（默认同时监听 HTTP 80 / HTTPS 443，自签证书）
- 保留 NSS 相关配置（`ATH11K_MEM_PROFILE_512M` / `NSS_FIRMWARE_VERSION_11_4` / `ATH11K_NSS_MESH_SUPPORT`）

## 预置/调整

- 文件共享：`ksmbd` + `ksmbd-avahi-service`（不含 `ksmbd-hotplug`，挂载位置手动管理）
- 下载：`aria2` + `ariang` + `luci-app-aria2`（默认不自启）
- DNS：`adguardhome` + `luci-app-adguardhome`（只负责 DNS）
  - **不安装 `dnsmasq`**；AdGuardHome 独占 `53` 端口（IPv4/IPv6）
  - AdGuardHome Web UI：`http://192.168.1.1:8080`（HTTPS：`https://192.168.1.1:8443`）
  - HTTPS 使用首次启动时生成的自签证书（SAN 含 `192.168.1.1`）；浏览器提示不受信任时继续访问即可，HTTP 8080 同时保留
  - 上游 DNS：自动读取 WAN DHCP/PPPoE 下发的 DNS；无可用上游时回退到 `223.5.5.5` / `119.29.29.29`
  - odhcpd 的 DHCP 主机名会写入 `/etc/hosts`，AdGuardHome 可显示客户端名称并解析 `主机名` / `主机名.lan`（需保持 AdGuardHome 的「保护/过滤」开启，才会使用 `/etc/hosts`）
- DHCP：`odhcpd` 完整版（不是 `odhcpd-ipv6only`）统一负责
  - DHCPv4 + DHCPv6 + IPv6 RA/SLAAC 都由 odhcpd 提供
  - DHCP 地址池：`192.168.1.100 - 192.168.1.249`，租期 `12h`
  - WAN 默认 `dhcp`，刷机后插网线即可上网；LAN 默认 `192.168.1.1`
  - AdGuardHome 的 DHCP 功能被关闭；它只从 `/etc/hosts` 读取 odhcpd 的 DHCP 主机名，不参与 DHCP 服务或租约管理
  - LuCI 的「DHCP」页面保留（管理 odhcpd）；`dnsmasq` 专属的「DNS」页面自动隐藏
- 容器：不预装 `podman`（编译耗时长）；需要时从软件源单独安装：`apk add podman`
- 硬盘休眠：`luci-app-hd-idle`（保留，需手动配置）
- 已移除：UPnP 等非必要组件（见 `configs/General.config`）

## 构建

- 在 GitHub Actions 运行 `ER1-LibWrt`（手动触发）。
- 如需修改默认设置/插件，请编辑 `configs/General.config`、`configs/IPQ60XX.config`、`scripts/init-settings.sh`。

## 说明

- `files/etc/config/dhcp`：不包含 dnsmasq 配置，odhcpd 作为唯一 DHCP 服务（`maindhcp=1`），LAN 上同时开启 DHCPv4、DHCPv6 和 RA/SLAAC。
- `files/usr/sbin/odhcpd-hosts-sync`：把 `/tmp/hosts/odhcpd.hosts.*` 合并到 `/etc/hosts` 的受管区块；odhcpd 的 `leasetrigger` 在租约/主机名变化时调用它，AdGuardHome 从 `/etc/hosts` 读取客户端名称并解析本地主机名。
- `files/etc/init.d/odhcpd-hosts-sync`：开机时在 AdGuardHome 启动前清理上一次启动遗留的 DHCP 主机名，避免 `/tmp` 中的租约丢失后仍解析到旧地址。
- `files/etc/uci-defaults/95-odhcpd-dhcp`：首次启动/升级时把 `/etc/config/dhcp` 迁移为 odhcpd 统一 DHCP，兼容旧固件遗留的 `dhcpv4=disabled`、`maindhcp=0` 配置；把 `leasetrigger` 指向 `odhcpd-hosts-sync`（保留用户自定义的 trigger）。
- `files/etc/uci-defaults/96-adguardhome-dns`：首次启动写入 AdGuardHome 配置，监听 `53`，关闭其 DHCP，上游 DNS 由 Web UI 的 `upstream_dns` 管理（默认 `223.5.5.5`、`119.29.29.29`）；旧配置中的 `dhcp.enabled: true` 会被就地改为 `false`，旧的 `upstream_dns_file` 会被移除。同时把宿主 `/etc` 以只读方式加入 AdGuardHome jail，使其能感知 `/etc/hosts` 的更新。
- `files/etc/uci-defaults/94-wan-dhcp`：仅在 `network.wan.proto` 为空或 `none` 时补成 `dhcp`，不会覆盖已有的 PPPoE/静态 WAN。
- `files/etc/sysupgrade.conf`：保留 `/etc/adguardhome/adguardhome.yaml`，Web UI 中编辑的上游 DNS、过滤器等设置刷机后仍生效。WAN DNS 不再自动写入 AdGuardHome；如需使用上级路由器 DNS，请在 Web UI 的「上游 DNS 服务器」中手动填写（留空会使用 AdGuardHome 内置默认上游，而不是 WAN DNS）。
- `files/etc/uci-defaults/93-hide-dns-page`：隐藏 LuCI 中仅适用于 dnsmasq 的「DNS」页面（odhcpd 的「DHCP」页面保留）。
- `files/etc/uci-defaults/99-disable-services`：首次启动禁用 `aria2`、`autoreboot` 自启。
- 从旧固件升级时会保留已有 AdGuardHome 配置；仅当检测到旧模板（`5353` 端口）时自动重写为 `53`，并备份原文件为 `adguardhome.yaml.bak`。
