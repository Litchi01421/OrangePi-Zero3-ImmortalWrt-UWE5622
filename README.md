# OrangePi Zero3 · ImmortalWrt 24.10.5（板载 UWE5622 / AW859A 5 GHz AP）

> **本项目只针对 OrangePi Zero3（Allwinner H618，aarch64）。**
> 基底镜像由 [wukongdaily/ImmortalWrt-ImageBuilder](https://github.com/wukongdaily/ImmortalWrt-ImageBuilder) 的 GitHub Actions 工作流构建，本仓库在其上补齐板载 **UWE5622（丝印 AW859A）SDIO WiFi** 的完整驱动栈，产出可直接刷写的成品镜像：开机即是一台 **5 GHz 802.11ac 80 MHz 接入点**。

## 这个项目是什么

OrangePi Zero3 出厂的 ImmortalWrt / OpenWrt 镜像里**没有**这块板载 WiFi 的任何支持：没有厂商驱动、没有 `mac80211`/`cfg80211`/`wpad`，设备树里连 WiFi 的电源/使能节点都没有。所以原厂镜像刷完只能用有线口，板载 WiFi 完全不工作。

本仓库做的事情是：以 wukongdaily 的 ImageBuilder 产物为基底，把 UWE5622 的驱动栈、补丁过的设备树、模块自加载和无线配置一次性做好并验证，最后打包成一个**刷完就能用的整卡镜像**（`.img.gz`），附中英文说明与 SHA256。

## 支持什么

| 能力 | 状态 | 说明 |
|---|---|---|
| 5 GHz 802.11ac **VHT80** AP | ✅ 可用 | 信道 36（中心 42），country `CN`，WPA2-PSK |
| 应用层吞吐 | ✅ 实测 **约 116 Mbps** | 已贴 SDIO 4-bit/50 MHz 总线物理上限（约 120 Mbps） |
| 有线千兆口 | ✅ 可用 | `eth0`（`dwmac-sun8i` + YT8531 PHY），默认 **DHCP 客户端** |
| LuCI 中文界面 / SSH | ✅ 可用 | `http://<设备IP>/`，root 空密码（见安全提示） |
| 无线概况看关联设备 | ✅ 部分可用 | `ubus call iwinfo assoclist` / LuCI 能看到客户端 **MAC 与连接时长** |
| 单客户端速率 / 信号强度 | ❌ 显示 `unknown` / `0` | 固件 `WIFI_CMD_GET_STATION` 不带对端地址参数，属驱动硬限制 |
| 2.4 GHz | ⚠️ 未启用 | 同一驱动上 2.4G 实测上限约 56 Mbps 且不稳定，故只开 5G |
| 信道 149 / DFS（如 52） | ❌ 不发信标 | 该固件在这些信道上不出 beacon，请固定 ch36 |
| 修改无线配置 | ⚠️ 必须冷启动 | `wifi reload` 会让固件 AFW 命令通道堵死（详见下文） |
| OpenVPN 服务端 | ✅ 已预置（**默认关闭**） | 包与防火墙/`vpn0` 都配好，证书需自建（镜像不含任何私钥） |
| OpenClash | ✅ 保留 | `luci-app-openclash 0.48.002`，Dashboard 口令已清空 |
| USB | ⚠️ 仅 USB 2.0 | 实测 U 盘读约 39 MB/s、写约 26 MB/s，无 xHCI |
| Docker | ❌ 未包含 | 基底构建时 `include_docker=no` |

## 与上游 wukongdaily/ImmortalWrt-ImageBuilder 的区别

| 维度 | [wukongdaily/ImmortalWrt-ImageBuilder](https://github.com/wukongdaily/ImmortalWrt-ImageBuilder) | 本项目 |
|---|---|---|
| 定位 | **通用镜像构建器**：GitHub Actions 现编现发，`sunxi-cortexa53` 下可选 10 种板型 | **单一板型的成品镜像**仓库，只针对 OrangePi Zero3 |
| 产物 | 官方 ImmortalWrt 原样镜像（另加 store / 主题 / 中文等） | 同一基底 + UWE5622 驱动栈 + 补丁 DTB + 模块自加载 + `wireless` 配置，直接可刷 |
| 板载 WiFi | **不支持**（无驱动、DTB 无 WiFi 电源节点） | **5 GHz VHT80 AP 可用**，实测约 116 Mbps |
| 构建参数 | `luci_version` 24.10.0–24.10.6、`rootfs_partsize` 1G–4G、`include_docker`、`enable_store`、10 种 `profile` 任选 | 固定 `luci_version=24.10.5`、`rootfs_partsize=1G`、`include_docker=no`、`enable_store=true`、`profile=xunlong_orangepi-zero3` |
| 交付方式 | Actions 构建日志 + Release 资产 | 校验过的 `.img.gz`（Releases）+ 中英 README + `SHA256SUMS.txt` |
| 可维护性 | 上游持续更新板型与版本 | 本仓库不编译固件，只记录驱动适配、验证结论与已知限制；要换版本就回上游工作流重编基底 |

一句话：**上游解决"把 ImmortalWrt 编出来"，本项目解决"让 Zero3 的板载 WiFi 真的能用"。**

## 下载与校验

- 镜像：见本仓库 [Releases](../../releases/latest)
- 校验：`SHA256SUMS.txt`

```text
OrangePi-Zero3-immortalwrt-24.10.5-UWE5622-VHT80.img.gz
  size   87,727,192 bytes (~83.7 MiB)
  sha256 9D0A484386E7F8E5D6308DD0D170742A84F41B5F175EBF62CB27C2C4549C08DC

解压后 .img
  size   1,096,810,496 bytes (1046 MiB)
  sha256 4AE83A7D6454166A161CF09B0FFC35AD4DC1AFC692DDEBB0B431A5CAB47C215A
```

## 镜像信息

| 项目 | 内容 |
|---|---|
| 系统 | ImmortalWrt 24.10.5 `r33805-7c4e882aaf6f`（`sunxi/cortexa53`） |
| 内核 | 6.6.122（SMP，aarch64） |
| 基底构建 | wukongdaily/ImmortalWrt-ImageBuilder，工作流 `build-sunxi-cortexa53-24.10.x.yml` |
| 基底版本标记 | `DISTRIB_DESCRIPTION='Packaged by wukongdaily'` |

镜像只覆盖前 1046 MiB（U-Boot + boot 分区 + 系统分区），卡上剩余容量未包含、未格式化，所以**≥2 GB 的卡就能用**（overlay 固定 1 GB）。

磁盘布局：

| 偏移 | 大小 | 内容 |
|---|---|---|
| 0 – 1 MiB | 1 MiB | MBR + Allwinner boot0 / U-Boot SPL + U-Boot |
| 1 MiB（LBA 2048） | 20 MiB | FAT16 引导分区：`boot.scr`、`dtb`、`uImage` |
| 22 MiB（LBA 45056） | 1 GiB | squashfs 根文件系统（约 18 MiB）+ f2fs overlay（约 1004 MiB） |

## 刷写

```bash
gunzip OrangePi-Zero3-immortalwrt-24.10.5-UWE5622-VHT80.img.gz
sudo dd if=OrangePi-Zero3-immortalwrt-24.10.5-UWE5622-VHT80.img of=/dev/sdX bs=4M conv=fsync status=progress
```

Windows 可用 [balenaEtcher](https://etcher.balena.io/)（直接吃 `.gz`）或 Rufus（DD 模式，需先解压）。**写入会清空目标卡，务必确认盘符。**

## 默认配置

| 项目 | 默认值 |
|---|---|
| 主机名 | `ImmortalWrt` |
| LAN | `br-lan`（桥接 `eth0`），**proto = dhcp**，从上联路由器取地址 |
| WiFi | SSID `OrangePi-Zero3`，WPA2-PSK，密码 `orangepi2026` |
| 频段 | 5 GHz，信道 36，VHT80（中心 42），country `CN` |
| root 密码 | **空** |
| 时区 | Asia/Shanghai |
| Web | LuCI（`http://<设备IP>/`） |

> **LAN 是 DHCP 客户端**：把网口接到已有路由器的 LAN 口，然后到上联路由后台或 `arp -a` 找它拿到的 IP。没有 DHCP 服务器时，需要自己把卡上 `/etc/config/network` 改成静态（如 `option proto 'static'` / `option ipaddr '192.168.1.1'`）后冷启动。

### 安全提示

- **root 密码为空**，LuCI 与 SSH 均可直接登录。只建议在可信内网使用，首次登录立刻改密码（`passwd` 或 LuCI「系统 → 管理权」）。
- 镜像**不含** SSH 主机密钥：`dropbear` 首次启动会自己生成一对新的 ED25519/RSA 密钥（已实测：刷该镜像后生成的密钥与打包机原密钥无关）。手动轮换：

  ```sh
  /etc/init.d/dropbear stop
  rm -f /etc/dropbear/dropbear_*_host_key
  /etc/init.d/dropbear start
  ```

## 板载 WiFi：驱动与实测

驱动组成（缺一不可）：

| 文件 | 说明 | MD5 |
|---|---|---|
| `/lib/modules/6.6.122/sprdwl_ng.ko` | 厂商 WiFi 驱动（d21） | `af164e4a993efc74284288fc322a238b` |
| `/lib/modules/6.6.122/uwe5622_bsp_sdio.ko` | UWE5622 SDIO BSP 总线层 | `3b13ff91b1ae592c5da35904941569c3` |
| `/lib/modules/6.6.122/sprdbt_tty.ko` | 蓝牙 UART 桥（WiFi 时序依赖） | — |
| `/lib/firmware/wcnmodem.bin` | WiFi/BT 共用 AFW 固件 | `82ddc1a685be22fda5fb30fb8da632d3` |
| boot 分区 `dtb` | 已补 WiFi 电源/使能节点 | `87bf99ac82f70be0cb47e86864b45d66` |

开机自加载：`/etc/modules.d/{59-mac80211,60-uwe5622-bsp,61-uwe5622-wifi}`；AP 侧为 `wpad-basic 2024.09.15` + `iwinfo`。

实测（手机作客户端，距板子约 0.5 m）：应用层 **约 116 Mbps**（40 MB 文件网页下载约 3 秒，接口 TX 增量 45.6 MB）。这已经贴在 SDIO 4-bit / 50 MHz 的物理上限附近，不是配置问题。

### ⚠️ 改无线配置必须冷启动

该固件的 AFW **不支持运行时改 beacon / IE**。执行 `wifi reload`（或 LuCI 里热重载无线）会让固件命令通道堵死：

- 手机能关联但拿不到 DHCP、ping 不通
- `dmesg` 反复刷 `WIFI_CMD_SET_IE timeout (num=550)` / `sprdwl_change_beacon failed`
- 随后 `NETDEV WATCHDOG: transmit queue 0 timed out`

**正确做法**：改完 `/etc/config/wireless` 后**断电冷启动**，不要 `wifi reload`、不要 `service wifi restart`。

## OpenVPN（已装，默认关闭，需自建 PKI）

已装：`openvpn-openssl 2.6.23-r1`、`openvpn-easy-rsa 3.1.3-r1`、`luci-app-openvpn-server 2.0-r14`（含中文界面）。

`/etc/config/openvpn` 预置 `myvpn` 段（**`enabled='0'`**）：`proto tcp4` / `dev tun` / `topology subnet` / `port 1194` / `server 10.8.0.0 255.255.255.0` / `max_clients 88` / `auth_user_pass_verify /etc/openvpn/server/checkpsw.sh via-env` / `comp_lzo no`，push 了 `route 10.0.0.0 255.255.255.0`、`dhcp-option DNS`、`redirect-gateway def1 bypass-dhcp`。

防火墙已配：`vpn` zone（masq + forward ACCEPT）、`vpntolan`/`vpntowan`、wan 侧 `1194/tcp+udp` 放行；网络侧已建 `vpn0`（`tun0`）。**补齐证书并启用即可用。**

### 1）生成 PKI（设备上）

镜像内 `/etc/openvpn/pki/` **为空**（作者私钥全部移除）：

```sh
export EASYRSA_PKI=/etc/openvpn/pki
export EASYRSA_BATCH=1
easyrsa init-pki
easyrsa build-ca nopass
easyrsa gen-dh
easyrsa build-server-full server nopass
easyrsa build-client-full client1 nopass
```

配置里的路径正好对应 `/etc/openvpn/pki/{ca.crt,dh.pem,server.crt,server.key}`，无需改动；`server.key` 保持 `600`。

### 2）账号密码

`/etc/openvpn/server/psw-file` 是占位内容：

```text
user1 changeme
```

改成自己的 `用户名 密码`（每行一个，空格分隔），权限 `600`。`/etc/openvpn/server/checkpsw.sh` 已修复：`755`、日志写 `/tmp/openvpn-password.log`、用 `awk -v u="$username"` 精确匹配第一列、空密码或未知用户一律拒绝（与 `script_security 3` 兼容）。

### 3）启用

```sh
uci set openvpn.myvpn.enabled=1
uci commit openvpn
/etc/init.d/openvpn start
```

验证：`ifconfig tun0` 为 `10.8.0.1`；`netstat -lntp | grep 1194` 有监听；日志出现 `Initialization Sequence Completed`。

> ⚠️ 服务端 push 了 `redirect-gateway def1 bypass-dhcp`，客户端连上后默认路由会全走隧道（全局代理的预期行为）。但**不要用这套配置在路由器本机回连自己**——隧道会劫持路由器自身出站流量，导致 LAN/SSH 失联。

## OpenClash

`luci-app-openclash 0.48.002` 已安装，**Dashboard 用户名/密码已清空**，请自行在「OpenClash → 全局设置 → 覆写设置 → Dashboard」重设。`GeoSite.dat` 等规则数据保留。

## 首次启动耗时与常见现象

实测一次正常冷启动（加电到网络真正可用）约 **28 秒**：

| 时刻 | 事件 |
|---|---|
| 12.3 s | eth0（`dwmac-sun8i` + YT8531）探测完成 |
| 15.4 s | eth0 链路 Up（1 Gbps） |
| 17.0 s | f2fs overlay 挂载切换完成 |
| 18–26 s | eth0 会短暂断链一次（板子固有时序，正常） |
| 20.0 s | SDIO 扫卡、WiFi 固件版本读取完成 |
| 27.6 s | `phy0-ap0` 进入 forwarding，`br-lan` 链路 up |
| 27.8 s | eth0 重新 Up |

- **前 25 秒内看不到网口/热点是正常的**，请等 30 秒再判断。
- **刷机后第一次启动更慢**：镜像是在一次非正常断电状态下抓取的，f2fs 要先做一次日志回放（roll-forward），可能多花几十秒；第二次起恢复。
- 若 **60 秒后仍无 eth0 链路或热点**，**冷启动一次**（拔电 5 秒再上电）即可——这块板子的 eth0 PHY 偶发不重新建链，与镜像内容无关。

## 构建来源与二次修改（复现）

基底 = ImageBuilder 工作流 [`build-sunxi-cortexa53-24.10.x.yml`](https://github.com/wukongdaily/ImmortalWrt-ImageBuilder/blob/master/.github/workflows/build-sunxi-cortexa53-24.10.x.yml)，参数：

| 参数 | 值 |
|---|---|
| `profile` | `xunlong_orangepi-zero3` |
| `luci_version` | `24.10.5` |
| `rootfs_partsize` | `1G` |
| `include_docker` | `no` |
| `enable_store` | `true`（故自带 `luci-app-store 0.2.1-r1`） |

二次修改（全部可复现）：

1. 离线装 `mac80211.ko`（官方 24.10.5 ipk 手工解包到 `/lib/modules/6.6.122/`）
2. 放入厂商驱动 `sprdwl_ng.ko`(d21) + `uwe5622_bsp_sdio.ko` + `sprdbt_tty.ko` + `wcnmodem.bin` + BT ini
3. 替换 boot 分区 `dtb` 为补过 WiFi 电源/使能节点的版本——这是 `sdiohal_scan_card` 能过、`probe` 成功的前提
4. 新增 `/etc/modules.d/{59-mac80211,60-uwe5622-bsp,61-uwe5622-wifi}`
5. 写 `/etc/config/wireless`：5 GHz / ch36 / VHT80 / country `CN` / SSID 与密码
6. 安装配置 OpenVPN 四件套、修 `checkpsw.sh`、配 `vpn0` 与防火墙
7. 清理作者私密材料（见下）

## 本镜像做过哪些清理

1. 删除 `/etc/openvpn/pki`、`/etc/openvpn/pki-root`、`/etc/easy-rsa/pki` 全部证书与私钥
2. 导出并移除客户端配置 `client1.ovpn`
3. `psw-file` 换占位账号；OpenClash 两处口令清空
4. 移除 `/etc/dropbear` 主机密钥并强制 f2fs checkpoint 落盘（刷机后首次开机会自动生成新密钥）
5. 对 overlay（f2fs）做过「写满零」覆盖，并逐块扫描镜像字节确认无 `PRIVATE KEY` 实体、无旧口令残留

> 镜像内仍可能出现 `BEGIN PRIVATE KEY` 字符串，那是 LuCI/OpenVPN 帮助文本里的 `MIIE...example` 占位示例，不含真实密钥；`changeme` 是各包默认占位值。

## 致谢

- 基底镜像与构建工作流：[wukongdaily/ImmortalWrt-ImageBuilder](https://github.com/wukongdaily/ImmortalWrt-ImageBuilder)
- 系统：[ImmortalWrt](https://github.com/immortalwrt/immortalwrt)、[OpenWrt](https://openwrt.org/)
- UWE5622 驱动栈来自厂商 BSP 与社区移植（`uwe5622-ng`、`uwe5622-5ghz-fix` 等项目的思路参考）

## 免责声明

- 刷机有风险，自行承担。镜像内软件来自 ImmortalWrt 及其上游软件源，遵循各自许可证。
- 该驱动栈基于厂商 BSP 模块 + 上游 `mac80211`，属「能用且实测稳定」的状态，但不是 OpenWrt 官方支持的组合；升级内核或换版本需重新编译驱动。
- 不建议当作安全边界设备：root 空密码、固件较老，公网暴露前务必加固（改密码、改 SSH 端口、关掉不需要的服务）。
