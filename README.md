<div align="center">

<img src="docs/banner.svg" alt="OrangePi Zero3 · ImmortalWrt 24.10.5 · UWE5622 VHT80" width="900" />

<p><strong>OrangePi Zero3 唯一还差的那一步：把板载 UWE5622 / AW859A 的 5 GHz 802.11ac 80 MHz 接入点真正跑起来。</strong></p>

[![Release](https://img.shields.io/github/v/release/Litchi01421/OrangePi-Zero3-ImmortalWrt-UWE5622?style=for-the-badge&color=ff7a18)](https://github.com/Litchi01421/OrangePi-Zero3-ImmortalWrt-UWE5622/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Litchi01421/OrangePi-Zero3-ImmortalWrt-UWE5622/total?style=for-the-badge)](https://github.com/Litchi01421/OrangePi-Zero3-ImmortalWrt-UWE5622/releases)
[![License](https://img.shields.io/github/license/Litchi01421/OrangePi-Zero3-ImmortalWrt-UWE5622?style=for-the-badge)](LICENSE)
[![Kernel](https://img.shields.io/badge/kernel-6.6.122-4c8bf5?style=for-the-badge)]()
[![WiFi](https://img.shields.io/badge/WiFi-5GHz%20VHT80-ff7a18?style=for-the-badge)]()
[![Board](https://img.shields.io/badge/board-OrangePi%20Zero3-2ea043?style=for-the-badge)]()

<p>中文 | <a href="README.en.md">English</a></p>

</div>

## 为什么是这个镜像？

| 📶 出厂镜像的 WiFi 是死的 | ⚡ 刷完即用，不用再折腾驱动 |
| --- | --- |
| OrangePi Zero3 的官方 ImmortalWrt/OpenWrt 镜像里没有 UWE5622 驱动、没有 `mac80211`/`wpad`，设备树里连 WiFi 电源节点都没有。插上网线能用，板载无线永远静默。 | 本镜像把驱动栈、补丁 DTB、模块自加载和无线配置一次做完并验证：开机就是一个 5 GHz VHT80 热点，实测 **约 116 Mbps**。 |
| 🧩 只补该补的，不堆功能 | 🧪 结论都有实测支撑 |
| 不塞 Docker、不追 2.4 GHz（该驱动在 2.4G 上只有 ~56 Mbps 且不稳）。目标是把这台小板做成一台**专职 5G AP**。 | 吞吐贴着 SDIO 物理上限、首启时序、`wifi reload` 会锁死固件、单客户端速率显示不了——全写在文档里，不藏坑。 |
| 🔒 发布前清过私密材料 | 🔁 完全可复现 |
| 无私钥、无 PKI、无 SSH 主机密钥、OpenClash 口令已清，逐字节扫过镜像确认。 | 基底构建参数、驱动文件 MD5、DTB 补丁全部公开，你可以在上游工作流里重编一份同样的基底。 |

## 支持矩阵

| 能力 | 状态 | 说明 |
|---|---|---|
| 5 GHz 802.11ac **VHT80** AP | ✅ | 信道 36（中心 42），country `CN`，WPA2-PSK |
| 应用层吞吐 | ✅ **约 116 Mbps** | 已贴 SDIO 4-bit / 50 MHz 物理上限（约 120 Mbps） |
| 有线千兆口 | ✅ | `eth0`（`dwmac-sun8i` + YT8531），默认 **DHCP 客户端** |
| LuCI 中文界面 / SSH | ✅ | `http://<设备IP>/`，root 空密码（见安全章节） |
| 关联设备列表 | ✅ 部分 | `ubus call iwinfo assoclist` / LuCI 可见 **MAC 与连接时长** |
| 单客户端速率 / 信号 | ❌ | 固件 `WIFI_CMD_GET_STATION` 不带对端地址，恒为 `unknown` / `0` |
| 2.4 GHz | ⚠️ 未启用 | 同驱动 2.4G 上限约 56 Mbps 且不稳定 |
| 信道 149 / DFS | ❌ | 该固件在这些信道上不发信标，固定 ch36 |
| 修改无线配置 | ⚠️ 必须冷启动 | `wifi reload` 会锁死 AFW 命令通道 |
| OpenVPN 服务端 | ✅ 默认关闭 | 包 / 防火墙 / `vpn0` 就绪，证书需自建 |
| OpenClash | ✅ 保留 | `0.48.002`，Dashboard 口令已清 |
| USB | ⚠️ 仅 2.0 | 实测读 ~39 MB/s、写 ~26 MB/s，无 xHCI |
| Docker | ❌ | 基底构建时 `include_docker=no` |

## 与上游 ImageBuilder 的区别

| 维度 | [wukongdaily/ImmortalWrt-ImageBuilder](https://github.com/wukongdaily/ImmortalWrt-ImageBuilder) | 本项目 |
|---|---|---|
| 定位 | **通用构建器**：Actions 现编现发，`sunxi-cortexa53` 下可选 10 种板型 | **单板成品镜像**：只做 OrangePi Zero3 |
| 产物 | 官方 ImmortalWrt 原样镜像（加 store / 主题 / 中文） | 同基底 + UWE5622 驱动栈 + 补丁 DTB + 自加载 + `wireless` |
| 板载 WiFi | **不支持** | **5 GHz VHT80 AP 可用**，实测 ~116 Mbps |
| 参数 | LuCI 24.10.0–24.10.6、rootfs 1–4G、docker、store、10 种 profile | 固定 24.10.5 / 1G / no docker / store=true / `xunlong_orangepi-zero3` |
| 交付 | Actions 日志 + Release | 校验过的 `.img.gz` + 中英文档 + `SHA256SUMS.txt` |

**一句话**：上游解决"把 ImmortalWrt 编出来"，本项目解决"让 Zero3 的板载 WiFi 真的能用"。

## 快速开始

```bash
# 1. 下载（见 Releases），2. 解压，3. 写卡
gunzip OrangePi-Zero3-immortalwrt-24.10.5-UWE5622-VHT80.img.gz
sudo dd if=OrangePi-Zero3-immortalwrt-24.10.5-UWE5622-VHT80.img of=/dev/sdX bs=4M conv=fsync status=progress
```

Windows 用 [balenaEtcher](https://etcher.balena.io/)（直接吃 `.gz`）或 Rufus（DD 模式，先解压）。**写卡会清空目标盘，务必确认盘符。**

- 卡容量：**≥ 2 GB**（镜像只覆盖前 1046 MiB，overlay 固定 1 GB）
- 上电后等 **约 30 秒**（首次启动更久），网口接上游路由器 LAN 口，到路由后台找它拿到的 IP 打开 LuCI
- 默认 WiFi：`OrangePi-Zero3` / `orangepi2026`，5 GHz ch36 VHT80

## 默认配置

| 项目 | 默认值 |
|---|---|
| 主机名 | `ImmortalWrt` |
| LAN | `br-lan`（桥 `eth0`），`proto dhcp` |
| WiFi | SSID `OrangePi-Zero3`，WPA2-PSK，密码 `orangepi2026` |
| 频段 | 5 GHz / ch36（中心 42）/ VHT80 / country `CN` |
| root 密码 | **空** |
| 时区 | Asia/Shanghai |
| Web | LuCI `http://<设备IP>/` |

> LAN 是 DHCP 客户端。没有 DHCP 服务器时，把卡上 `/etc/config/network` 改成静态（`option proto 'static'`、`option ipaddr '192.168.1.1'`）再冷启动。

## 板载 WiFi：驱动与实测

| 文件 | 作用 | MD5 |
|---|---|---|
| `/lib/modules/6.6.122/sprdwl_ng.ko` | 厂商 WiFi 驱动（d21） | `af164e4a993efc74284288fc322a238b` |
| `/lib/modules/6.6.122/uwe5622_bsp_sdio.ko` | UWE5622 SDIO BSP 总线层 | `3b13ff91b1ae592c5da35904941569c3` |
| `/lib/modules/6.6.122/sprdbt_tty.ko` | 蓝牙 UART 桥（WiFi 时序依赖） | — |
| `/lib/firmware/wcnmodem.bin` | WiFi/BT 共用 AFW 固件 | `82ddc1a685be22fda5fb30fb8da632d3` |
| boot 分区 `dtb` | 补了 WiFi 电源/使能节点 | `87bf99ac82f70be0cb47e86864b45d66` |

开机自加载：`/etc/modules.d/{59-mac80211,60-uwe5622-bsp,61-uwe5622-wifi}`；AP 侧 `wpad-basic 2024.09.15` + `iwinfo`。

实测（手机作客户端，距板约 0.5 m）：**约 116 Mbps**（40 MB 文件网页下载约 3 秒，接口 TX 增量 45.6 MB）。

<p align="center"><img src="docs/luci-wireless.png" width="860" alt="LuCI 无线概况"></p>

<p align="center"><sub>LuCI → 网络 → 无线：radio1 在 5 GHz ch36 上以 Master 模式工作，已关联手机可见（MAC / 主机已打码）。<br>
「速率」「接收/发送速率」显示 0 Mbit/s、信号显示 — dBm 是固件限制，不是链路问题。</sub></p>


### ⚠️ 改无线配置必须冷启动

该固件 AFW **不支持运行时改 beacon / IE**。`wifi reload` 会让命令通道堵死：

- 能关联但拿不到 DHCP、ping 不通
- `dmesg` 反复刷 `WIFI_CMD_SET_IE timeout (num=550)` / `sprdwl_change_beacon failed`
- 随后 `NETDEV WATCHDOG: transmit queue 0 timed out`

改完 `/etc/config/wireless` 后**断电冷启动**，不要 `wifi reload`、不要 `service wifi restart`。

## OpenVPN（已安装，默认关闭）

已装：`openvpn-openssl 2.6.23-r1`、`openvpn-easy-rsa 3.1.3-r1`、`luci-app-openvpn-server 2.0-r14`（含中文界面）。`myvpn` 段 `enabled='0'`：`proto tcp4` / `dev tun` / `topology subnet` / `port 1194` / `server 10.8.0.0 255.255.255.0` / `max_clients 88` / `auth_user_pass_verify /etc/openvpn/server/checkpsw.sh via-env`，push `route 10.0.0.0 255.255.255.0`、`dhcp-option DNS`、`redirect-gateway def1 bypass-dhcp`。防火墙与 `vpn0`（`tun0`）已配好。

```sh
# 1) 建 PKI（镜像内 /etc/openvpn/pki 为空）
export EASYRSA_PKI=/etc/openvpn/pki EASYRSA_BATCH=1
easyrsa init-pki && easyrsa build-ca nopass && easyrsa gen-dh
easyrsa build-server-full server nopass
easyrsa build-client-full client1 nopass

# 2) 账号：编辑 /etc/openvpn/server/psw-file（占位 user1 changeme），权限 600

# 3) 启用
uci set openvpn.myvpn.enabled=1 && uci commit openvpn && /etc/init.d/openvpn start
```

验证：`ifconfig tun0` 为 `10.8.0.1`；`netstat -lntp | grep 1194` 有监听；日志出现 `Initialization Sequence Completed`。`checkpsw.sh` 已修（`755`、日志 `/tmp/openvpn-password.log`、`awk` 精确匹配、空密码/未知用户拒绝）。

> ⚠️ 服务端 push 了 `redirect-gateway`，客户端默认全流量走隧道。**别用这套配置在路由器本机回连自己**——会劫持自身出站流量，导致 LAN/SSH 失联。

## OpenClash

`luci-app-openclash 0.48.002` 已装，**Dashboard 口令已清空**，请到「全局设置 → 覆写设置 → Dashboard」重设；`GeoSite.dat` 等规则数据保留。

## 排障与已知现象

正常冷启动到网络可用约 **28 秒**：

| 时刻 | 事件 |
|---|---|
| 12.3 s | eth0 探测完成 |
| 15.4 s | eth0 链路 Up（1 Gbps） |
| 17.0 s | f2fs overlay 挂载切换 |
| 18–26 s | eth0 短暂断链一次（板子固有时序，正常） |
| 20.0 s | SDIO 扫卡、WiFi 固件版本读取完成 |
| 27.6 s | `phy0-ap0` 进入 forwarding |
| 27.8 s | eth0 重新 Up |

- **前 25 秒没网口/热点是正常的**，等 30 秒再判断
- **刷机后首启更慢**：镜像取自非正常断电状态，f2fs 要做一次日志回放，可能多花几十秒
- **60 秒后仍无链路或热点**：冷启动一次（拔电 5 秒）即可——eth0 PHY 偶发不重新建链，与镜像无关
- 2.4 GHz 不启用、ch149/DFS 不发信标、单客户端速率显示 `unknown` 都是驱动/固件限制，不是配置错

## 构建来源与复现

基底 = [wukongdaily/ImmortalWrt-ImageBuilder](https://github.com/wukongdaily/ImmortalWrt-ImageBuilder) 工作流 [`build-sunxi-cortexa53-24.10.x.yml`](https://github.com/wukongdaily/ImmortalWrt-ImageBuilder/blob/master/.github/workflows/build-sunxi-cortexa53-24.10.x.yml)：

| 参数 | 值 |
|---|---|
| `profile` | `xunlong_orangepi-zero3` |
| `luci_version` | `24.10.5` |
| `rootfs_partsize` | `1G` |
| `include_docker` | `no` |
| `enable_store` | `true`（自带 `luci-app-store 0.2.1-r1`） |

二次修改（全部可复现）：

1. 离线装 `mac80211.ko`（官方 ipk 手工解包到 `/lib/modules/6.6.122/`）
2. 放入厂商驱动 `sprdwl_ng.ko`(d21) + `uwe5622_bsp_sdio.ko` + `sprdbt_tty.ko` + `wcnmodem.bin` + BT ini
3. 换 boot 分区 `dtb` 为补过 WiFi 电源/使能节点的版本（`sdiohal_scan_card` 能过、`probe` 成功的前提）
4. 写 `/etc/modules.d/{59,60,61}` 自加载
5. 写 `/etc/config/wireless`（5 GHz / ch36 / VHT80 / CN）
6. 装 OpenVPN 四件套、修 `checkpsw.sh`、配 `vpn0` 与防火墙
7. 清理作者私密材料

## 校验

```text
OrangePi-Zero3-immortalwrt-24.10.5-UWE5622-VHT80.img.gz
  87,727,192 bytes  sha256 9D0A484386E7F8E5D6308DD0D170742A84F41B5F175EBF62CB27C2C4549C08DC
OrangePi-Zero3-immortalwrt-24.10.5-UWE5622-VHT80.img
  1,096,810,496 bytes  sha256 4AE83A7D6454166A161CF09B0FFC35AD4DC1AFC692DDEBB0B431A5CAB47C215A
```

## 安全

- **root 密码为空**：只在可信内网用，首次登录立刻 `passwd` 改掉
- **不含 SSH 主机密钥**：`dropbear` 首次启动自动生成一对新密钥（已实测与打包机原密钥无关）
- 发布前已删除：`/etc/openvpn/{pki,pki-root}`、`/etc/easy-rsa/pki` 全部证书私钥、客户端 `client1.ovpn`、OpenClash 两处口令、`/etc/dropbear` 主机密钥；`psw-file` 换占位账号
- overlay 做过「写满零」覆盖，并逐字节扫过镜像：无 `PRIVATE KEY` 实体、无旧口令残留（残留的 `BEGIN PRIVATE KEY` 只是 LuCI 帮助里的 `MIIE...example` 示例）

## 致谢与许可

- 基底与构建工作流：[wukongdaily/ImmortalWrt-ImageBuilder](https://github.com/wukongdaily/ImmortalWrt-ImageBuilder)
- 系统：[ImmortalWrt](https://github.com/immortalwrt/immortalwrt) / [OpenWrt](https://openwrt.org/)
- UWE5622 驱动栈来自厂商 BSP 与社区移植（`uwe5622-ng`、`uwe5622-5ghz-fix` 等项目思路参考）

本仓库的文档与脚本采用 [MIT](LICENSE)；镜像内第三方软件遵循各自许可证。

## 免责声明

刷机有风险，自行承担。该驱动栈是厂商 BSP + 上游 `mac80211` 的组合，实测可用但非 OpenWrt 官方支持；换内核或版本需重编驱动。不建议当安全边界设备：空密码、固件较老，公网暴露前务必加固。
