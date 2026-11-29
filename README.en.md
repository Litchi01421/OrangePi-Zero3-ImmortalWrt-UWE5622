<div align="center">

<img src="docs/banner.svg" alt="OrangePi Zero3 · ImmortalWrt 24.10.5 · UWE5622 VHT80" width="900" />

<p><strong>The missing piece for the OrangePi Zero3: a board WiFi that actually works — UWE5622 / AW859A, 5 GHz 802.11ac 80 MHz.</strong></p>

[![Release](https://img.shields.io/github/v/release/Litchi01421/OrangePi-Zero3-ImmortalWrt-UWE5622?style=for-the-badge&color=ff7a18)](https://github.com/Litchi01421/OrangePi-Zero3-ImmortalWrt-UWE5622/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Litchi01421/OrangePi-Zero3-ImmortalWrt-UWE5622/total?style=for-the-badge)](https://github.com/Litchi01421/OrangePi-Zero3-ImmortalWrt-UWE5622/releases)
[![License](https://img.shields.io/github/license/Litchi01421/OrangePi-Zero3-ImmortalWrt-UWE5622?style=for-the-badge)](LICENSE)
[![Kernel](https://img.shields.io/badge/kernel-6.6.122-4c8bf5?style=for-the-badge)]()
[![WiFi](https://img.shields.io/badge/WiFi-5GHz%20VHT80-ff7a18?style=for-the-badge)]()
[![Board](https://img.shields.io/badge/board-OrangePi%20Zero3-2ea043?style=for-the-badge)]()

<p><a href="README.md">中文</a> | English</p>

</div>

## Why this image?

| 📶 Stock images ship a dead radio | ⚡ Flash and go |
| --- | --- |
| Official ImmortalWrt/OpenWrt images for the Zero3 have no UWE5622 driver, no `mac80211`/`wpad`, and the DTB lacks even the WiFi power nodes. Wired works; the radio never comes up. | Driver stack, patched DTB, load-on-boot entries and wireless config are done and verified here: one boot gives you a 5 GHz VHT80 AP at **~116 Mbps** measured. |
| 🧩 Only what's needed | 🧪 Claims backed by measurements |
| No Docker, no 2.4 GHz (that driver caps around 56 Mbps there and is unstable). The goal is one job done well: a dedicated 5 GHz AP. | Throughput at the SDIO ceiling, boot timeline, the `wifi reload` wedge, missing per-client rate — all documented instead of hidden. |
| 🔒 Scrubbed before publishing | 🔁 Fully reproducible |
| No keys, no PKI, no SSH host keys, OpenClash credentials cleared; the raw image was byte-scanned to confirm. | Base build inputs, driver MD5s and the DTB patch are public — rebuild the same base with the upstream workflow. |

## Support matrix

| Capability | Status | Notes |
|---|---|---|
| 5 GHz 802.11ac **VHT80** AP | ✅ | channel 36 (centre 42), country `CN`, WPA2-PSK |
| App throughput | ✅ **~116 Mbps** | at the SDIO 4-bit / 50 MHz ceiling (~120 Mbps) |
| Wired Gigabit | ✅ | `eth0` (`dwmac-sun8i` + YT8531), **DHCP client** by default |
| LuCI (Chinese) / SSH | ✅ | `http://<device-ip>/`, root password empty (see Security) |
| Client list | ✅ partial | `ubus call iwinfo assoclist` / LuCI shows **MAC + connected time** |
| Per-client rate / RSSI | ❌ | firmware `WIFI_CMD_GET_STATION` takes no peer address — always `unknown` / `0` |
| 2.4 GHz | ⚠️ disabled | ~56 Mbps cap and unstable on this driver |
| ch149 / DFS | ❌ | firmware emits no beacon there; keep ch36 |
| Changing wireless config | ⚠️ cold boot | `wifi reload` wedges the AFW command channel |
| OpenVPN server | ✅ disabled by default | packages/firewall/`vpn0` ready, bring your own PKI |
| OpenClash | ✅ kept | `0.48.002`, dashboard credentials cleared |
| USB | ⚠️ 2.0 only | ~39 MB/s read, ~26 MB/s write, no xHCI |
| Docker | ❌ | base built with `include_docker=no` |

## How it differs from the upstream ImageBuilder

| Aspect | [wukongdaily/ImmortalWrt-ImageBuilder](https://github.com/wukongdaily/ImmortalWrt-ImageBuilder) | This repo |
|---|---|---|
| Purpose | **generic builder**: Actions builds on demand, 10 board profiles | **finished image for one board**: OrangePi Zero3 only |
| Output | stock ImmortalWrt (plus store/themes/Chinese UI) | same base + UWE5622 stack + patched DTB + `wireless` config |
| On-board WiFi | **unsupported** | **5 GHz VHT80 AP works**, ~116 Mbps measured |
| Inputs | LuCI 24.10.0–24.10.6, rootfs 1–4G, docker, store, 10 profiles | fixed 24.10.5 / 1G / no docker / store=true / `xunlong_orangepi-zero3` |
| Delivery | Actions logs + Release | verified `.img.gz` + bilingual docs + `SHA256SUMS.txt` |

**One line**: upstream builds ImmortalWrt; this repo makes the Zero3's on-board WiFi actually usable.

## Quick start

```bash
# download from Releases, then
gunzip OrangePi-Zero3-immortalwrt-24.10.5-UWE5622-VHT80.img.gz
sudo dd if=OrangePi-Zero3-immortalwrt-24.10.5-UWE5622-VHT80.img of=/dev/sdX bs=4M conv=fsync status=progress
```

Windows: [balenaEtcher](https://etcher.balena.io/) (handles `.gz`) or Rufus in DD mode (decompress first). **Flashing erases the card — check the drive.**

- Card: **≥ 2 GB** (image covers 1046 MiB, overlay fixed at 1 GB)
- Wait **~30 s** after power-on (first boot is slower), plug Ethernet into your router's LAN, find the DHCP address, open LuCI
- Default WiFi: `OrangePi-Zero3` / `orangepi2026`, 5 GHz ch36 VHT80

## Defaults

| Item | Value |
|---|---|
| Hostname | `ImmortalWrt` |
| LAN | `br-lan` (bridges `eth0`), `proto dhcp` |
| WiFi | SSID `OrangePi-Zero3`, WPA2-PSK, `orangepi2026` |
| Radio | 5 GHz / ch36 (centre 42) / VHT80 / country `CN` |
| root password | **empty** |
| Timezone | Asia/Shanghai |
| Web | LuCI at `http://<device-ip>/` |

> LAN is a DHCP client. Without a DHCP server, set `/etc/config/network` to static (`option proto 'static'`, `option ipaddr '192.168.1.1'`) and cold boot.

## On-board WiFi: driver stack & measurements

| File | Role | MD5 |
|---|---|---|
| `/lib/modules/6.6.122/sprdwl_ng.ko` | vendor WiFi driver (d21) | `af164e4a993efc74284288fc322a238b` |
| `/lib/modules/6.6.122/uwe5622_bsp_sdio.ko` | UWE5622 SDIO BSP bus layer | `3b13ff91b1ae592c5da35904941569c3` |
| `/lib/modules/6.6.122/sprdbt_tty.ko` | BT UART bridge (WiFi init depends on it) | — |
| `/lib/firmware/wcnmodem.bin` | shared WiFi/BT AFW firmware | `82ddc1a685be22fda5fb30fb8da632d3` |
| boot `dtb` | patched with WiFi power/enable nodes | `87bf99ac82f70be0cb47e86864b45d66` |

Load-on-boot: `/etc/modules.d/{59-mac80211,60-uwe5622-bsp,61-uwe5622-wifi}`; AP side is `wpad-basic 2024.09.15` + `iwinfo`.

Measured (phone client, ~0.5 m): **~116 Mbps** (40 MB over HTTP in ~3 s, TX delta 45.6 MB).

<p align="center"><img src="docs/luci-wireless.png" width="860" alt="LuCI wireless overview"></p>

<p align="center"><sub>LuCI → Network → Wireless: radio1 as Master on 5 GHz ch36, with a phone associated (MAC / host redacted).<br>
The 0 Mbit/s rate and blank signal columns are the known firmware limitation, not a link problem.</sub></p>


### ⚠️ Cold boot is mandatory after wireless changes

This firmware's AFW **cannot change beacon/IE at runtime**. `wifi reload` wedges the command channel:

- associates but no DHCP, no ping
- `dmesg` spams `WIFI_CMD_SET_IE timeout (num=550)` / `sprdwl_change_beacon failed`
- then `NETDEV WATCHDOG: transmit queue 0 timed out`

Edit `/etc/config/wireless`, then **power-cycle**. Never `wifi reload`, never `service wifi restart`.

## OpenVPN (installed, disabled by default)

Installed: `openvpn-openssl 2.6.23-r1`, `openvpn-easy-rsa 3.1.3-r1`, `luci-app-openvpn-server 2.0-r14` (Chinese UI included). `myvpn` ships **`enabled='0'`** with `proto tcp4` / `dev tun` / `topology subnet` / `port 1194` / `server 10.8.0.0 255.255.255.0` / `max_clients 88` / `auth_user_pass_verify /etc/openvpn/server/checkpsw.sh via-env`, pushing `route 10.0.0.0 255.255.255.0`, `dhcp-option DNS`, `redirect-gateway def1 bypass-dhcp`. Firewall zones and `vpn0` (`tun0`) are ready.

```sh
# 1) PKI (/etc/openvpn/pki ships empty)
export EASYRSA_PKI=/etc/openvpn/pki EASYRSA_BATCH=1
easyrsa init-pki && easyrsa build-ca nopass && easyrsa gen-dh
easyrsa build-server-full server nopass
easyrsa build-client-full client1 nopass

# 2) credentials: edit /etc/openvpn/server/psw-file (placeholder user1 changeme), mode 600

# 3) enable
uci set openvpn.myvpn.enabled=1 && uci commit openvpn && /etc/init.d/openvpn start
```

Check: `ifconfig tun0` → `10.8.0.1`; `netstat -lntp | grep 1194` listening; log ends with `Initialization Sequence Completed`. `checkpsw.sh` is fixed: mode `755`, logs to `/tmp/openvpn-password.log`, exact first-field match via `awk`, rejects empty passwords/unknown users.

> ⚠️ The server pushes `redirect-gateway`, so clients route everything through the tunnel. **Don't connect the router to itself with this profile** — it hijacks the router's own egress and you lose LAN/SSH.

## OpenClash

`luci-app-openclash 0.48.002` included, **dashboard credentials cleared** — set them in Global Settings → Overwrite Settings → Dashboard. Rule data (`GeoSite.dat` etc.) kept.

## Troubleshooting & known behaviour

A normal cold boot reaches a usable network in ~**28 s**:

| Time | Event |
|---|---|
| 12.3 s | eth0 probed |
| 15.4 s | eth0 link up (1 Gbps) |
| 17.0 s | f2fs overlay mounted and switched |
| 18–26 s | eth0 drops its link once (board bring-up ordering) |
| 20.0 s | SDIO scan + WiFi firmware read OK |
| 27.6 s | `phy0-ap0` enters forwarding |
| 27.8 s | eth0 link up again |

- **No link/AP in the first ~25 s is normal** — wait ~30 s
- **First boot after flashing is slower**: the image came from an unclean power-off, so f2fs does a one-time roll-forward
- **Nothing after 60 s?** Power-cycle once (unplug 5 s) — the eth0 PHY occasionally fails to re-link, unrelated to the image
- 2.4 GHz off, ch149/DFS silent, per-client rate `unknown` — driver/firmware limits, not misconfiguration

## Build provenance & reproduction

Base = workflow [`build-sunxi-cortexa53-24.10.x.yml`](https://github.com/wukongdaily/ImmortalWrt-ImageBuilder/blob/master/.github/workflows/build-sunxi-cortexa53-24.10.x.yml) of [wukongdaily/ImmortalWrt-ImageBuilder](https://github.com/wukongdaily/ImmortalWrt-ImageBuilder):

| Input | Value |
|---|---|
| `profile` | `xunlong_orangepi-zero3` |
| `luci_version` | `24.10.5` |
| `rootfs_partsize` | `1G` |
| `include_docker` | `no` |
| `enable_store` | `true` (hence `luci-app-store 0.2.1-r1`) |

Modifications (all reproducible):

1. `mac80211.ko` installed offline (official ipk unpacked by hand into `/lib/modules/6.6.122/`)
2. vendor driver `sprdwl_ng.ko` (d21) + `uwe5622_bsp_sdio.ko` + `sprdbt_tty.ko` + `wcnmodem.bin` + BT ini
3. boot `dtb` replaced with the patched one (prerequisite for `sdiohal_scan_card` and `probe`)
4. `/etc/modules.d/{59,60,61}` load-on-boot entries
5. `/etc/config/wireless` (5 GHz / ch36 / VHT80 / CN)
6. OpenVPN packages configured, `checkpsw.sh` fixed, `vpn0` + firewall rules
7. author's private material scrubbed

## Verify

```text
OrangePi-Zero3-immortalwrt-24.10.5-UWE5622-VHT80.img.gz
  87,727,192 bytes  sha256 9D0A484386E7F8E5D6308DD0D170742A84F41B5F175EBF62CB27C2C4549C08DC
OrangePi-Zero3-immortalwrt-24.10.5-UWE5622-VHT80.img
  1,096,810,496 bytes  sha256 4AE83A7D6454166A161CF09B0FFC35AD4DC1AFC692DDEBB0B431A5CAB47C215A
```

## Security

- **Empty root password** — trusted LANs only; run `passwd` right after first login
- **No SSH host keys** — `dropbear` generates a fresh pair on first boot (verified unrelated to the build machine's keys)
- Removed before publishing: all certs/keys in `/etc/openvpn/{pki,pki-root}`, `/etc/easy-rsa/pki`, the client `client1.ovpn`, both OpenClash passwords, `/etc/dropbear` host keys; `psw-file` replaced with a placeholder
- Overlay overwritten with zeros, then the raw image byte-scanned: no real `PRIVATE KEY` material, no leftover credentials (stray `BEGIN PRIVATE KEY` strings are `MIIE...example` help-text placeholders)

## Credits & license

- Base image and workflow: [wukongdaily/ImmortalWrt-ImageBuilder](https://github.com/wukongdaily/ImmortalWrt-ImageBuilder)
- System: [ImmortalWrt](https://github.com/immortalwrt/immortalwrt) / [OpenWrt](https://openwrt.org/)
- UWE5622 driver stack: vendor BSP plus community ports (ideas from `uwe5622-ng`, `uwe5622-5ghz-fix`)

Docs and scripts in this repo are [MIT](LICENSE); third-party software inside the image keeps its own license.

## Disclaimer

Flash at your own risk. The stack (vendor BSP + upstream `mac80211`) works in testing but is not officially supported by OpenWrt; kernel/version bumps need a driver rebuild. Don't use it as a security boundary: empty password, old firmware — harden before exposing.
