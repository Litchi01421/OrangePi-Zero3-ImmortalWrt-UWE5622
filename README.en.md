# OrangePi Zero3 · ImmortalWrt 24.10.5 (on-board UWE5622 / AW859A 5 GHz AP)

> **This project targets the OrangePi Zero3 (Allwinner H618, aarch64) only.**
> The base image is built by [wukongdaily/ImmortalWrt-ImageBuilder](https://github.com/wukongdaily/ImmortalWrt-ImageBuilder) on GitHub Actions; this repository layers the full driver stack for the on-board **UWE5622 (AW859A) SDIO WiFi** on top of it and ships a ready-to-flash image that boots straight into a **5 GHz 802.11ac 80 MHz access point**.

## What this is

Stock OrangePi Zero3 ImmortalWrt/OpenWrt images have **no support** for the on-board WiFi: no vendor driver, no `mac80211`/`cfg80211`/`wpad`, and the device tree lacks even the WiFi power/enable nodes. With a stock image you get wired Ethernet only, and the radio stays dead.

This repo takes a wukongdaily ImageBuilder artifact as the base, then installs the UWE5622 driver stack, a patched DTB, load-on-boot module entries and the wireless config, verifies it end to end, and packages it as a single **SD-card image** (`.img.gz`) with bilingual docs and SHA256 sums.

## What works / what doesn't

| Capability | Status | Notes |
|---|---|---|
| 5 GHz 802.11ac **VHT80** AP | ✅ works | channel 36 (centre 42), country `CN`, WPA2-PSK |
| Application throughput | ✅ **~116 Mbps** measured | already at the SDIO 4-bit/50 MHz bus ceiling (~120 Mbps) |
| Wired Gigabit Ethernet | ✅ works | `eth0` (`dwmac-sun8i` + YT8531 PHY), **DHCP client** by default |
| LuCI (Chinese UI) / SSH | ✅ works | `http://<device-ip>/`, root has an empty password (see Security) |
| Client list in LuCI | ✅ partially | `ubus call iwinfo assoclist` / LuCI shows client **MAC and connected time** |
| Per-client rate / RSSI | ❌ shows `unknown` / `0` | firmware `WIFI_CMD_GET_STATION` takes no peer address; driver limitation |
| 2.4 GHz | ⚠️ disabled | same driver tops out at ~56 Mbps on 2.4 GHz and is unstable, so 5 GHz only |
| Channel 149 / DFS (e.g. 52) | ❌ no beacon | firmware never emits beacons there; keep ch36 |
| Changing wireless config | ⚠️ cold boot required | `wifi reload` wedges the firmware AFW command channel (see below) |
| OpenVPN server | ✅ pre-wired (**disabled**) | packages, firewall and `vpn0` ready; you must build your own PKI (no keys shipped) |
| OpenClash | ✅ kept | `luci-app-openclash 0.48.002`, dashboard credentials cleared |
| USB | ⚠️ USB 2.0 only | measured ~39 MB/s read, ~26 MB/s write, no xHCI |
| Docker | ❌ not included | base built with `include_docker=no` |

## How it differs from wukongdaily/ImmortalWrt-ImageBuilder

| Aspect | [wukongdaily/ImmortalWrt-ImageBuilder](https://github.com/wukongdaily/ImmortalWrt-ImageBuilder) | This repo |
|---|---|---|
| Purpose | **generic image builder**: GitHub Actions builds on demand, 10 board profiles under `sunxi-cortexa53` | **finished image for a single board**, OrangePi Zero3 only |
| Output | stock ImmortalWrt image (plus store/themes/Chinese UI) | same base + UWE5622 driver stack + patched DTB + load-on-boot + `wireless` config, flash-and-go |
| On-board WiFi | **unsupported** (no driver, no WiFi power nodes in DTB) | **5 GHz VHT80 AP works**, ~116 Mbps measured |
| Build inputs | `luci_version` 24.10.0–24.10.6, `rootfs_partsize` 1G–4G, `include_docker`, `enable_store`, any of 10 `profile`s | fixed `luci_version=24.10.5`, `rootfs_partsize=1G`, `include_docker=no`, `enable_store=true`, `profile=xunlong_orangepi-zero3` |
| Delivery | Actions logs + Release assets | verified `.img.gz` in Releases + bilingual README + `SHA256SUMS.txt` |
| Maintenance | upstream keeps adding boards and versions | this repo does not build firmware; it records driver work, verification and known limits — rebuild the base upstream to change versions |

In one line: **the upstream project builds ImmortalWrt; this project makes the Zero3's on-board WiFi actually usable.**

## Download & verify

- Image: see [Releases](../../releases/latest)
- Checksums: `SHA256SUMS.txt`

```text
OrangePi-Zero3-immortalwrt-24.10.5-UWE5622-VHT80.img.gz
  size   87,727,192 bytes (~83.7 MiB)
  sha256 9D0A484386E7F8E5D6308DD0D170742A84F41B5F175EBF62CB27C2C4549C08DC

OrangePi-Zero3-immortalwrt-24.10.5-UWE5622-VHT80.img (uncompressed)
  size   1,096,810,496 bytes (1046 MiB)
  sha256 4AE83A7D6454166A161CF09B0FFC35AD4DC1AFC692DDEBB0B431A5CAB47C215A
```

## Image details

| Item | Value |
|---|---|
| OS | ImmortalWrt 24.10.5 `r33805-7c4e882aaf6f` (`sunxi/cortexa53`) |
| Kernel | 6.6.122 (SMP, aarch64) |
| Base build | wukongdaily/ImmortalWrt-ImageBuilder, workflow `build-sunxi-cortexa53-24.10.x.yml` |
| Base version string | `DISTRIB_DESCRIPTION='Packaged by wukongdaily'` |

The image covers only the first 1046 MiB (U-Boot + boot partition + system partition); anything beyond that on the card is neither included nor formatted, so **any card ≥ 2 GB works** (overlay stays at 1 GB).

Layout:

| Offset | Size | Content |
|---|---|---|
| 0 – 1 MiB | 1 MiB | MBR + Allwinner boot0 / U-Boot SPL + U-Boot |
| 1 MiB (LBA 2048) | 20 MiB | FAT16 boot partition: `boot.scr`, `dtb`, `uImage` |
| 22 MiB (LBA 45056) | 1 GiB | squashfs rootfs (~18 MiB) + f2fs overlay (~1004 MiB) |

## Flashing

```bash
gunzip OrangePi-Zero3-immortalwrt-24.10.5-UWE5622-VHT80.img.gz
sudo dd if=OrangePi-Zero3-immortalwrt-24.10.5-UWE5622-VHT80.img of=/dev/sdX bs=4M conv=fsync status=progress
```

On Windows use [balenaEtcher](https://etcher.balena.io/) (handles `.gz`) or Rufus in DD mode (decompress first). **Flashing erases the target card — double-check the drive.**

## Defaults

| Item | Value |
|---|---|
| Hostname | `ImmortalWrt` |
| LAN | `br-lan` (bridges `eth0`), **proto = dhcp**, address from your upstream router |
| WiFi | SSID `OrangePi-Zero3`, WPA2-PSK, password `orangepi2026` |
| Radio | 5 GHz, channel 36, VHT80 (centre 42), country `CN` |
| root password | **empty** |
| Timezone | Asia/Shanghai |
| Web | LuCI at `http://<device-ip>/` |

> **LAN is a DHCP client**: plug the Ethernet port into an existing router's LAN port, then look up the address it got in the router's admin page or with `arp -a`. Without a DHCP server, edit `/etc/config/network` on the card to a static address (e.g. `option proto 'static'` / `option ipaddr '192.168.1.1'`) and cold boot.

### Security

- **root has an empty password** — LuCI and SSH log straight in. Trusted LANs only; change it immediately (`passwd` or LuCI → System → Administration).
- The image ships **no** SSH host keys: `dropbear` generates a fresh ED25519/RSA pair on first boot (verified — the keys after flashing are unrelated to the build machine's). Rotate manually with:

  ```sh
  /etc/init.d/dropbear stop
  rm -f /etc/dropbear/dropbear_*_host_key
  /etc/init.d/dropbear start
  ```

## On-board WiFi: driver stack & measurements

All of these are required:

| File | Role | MD5 |
|---|---|---|
| `/lib/modules/6.6.122/sprdwl_ng.ko` | vendor WiFi driver (d21) | `af164e4a993efc74284288fc322a238b` |
| `/lib/modules/6.6.122/uwe5622_bsp_sdio.ko` | UWE5622 SDIO BSP bus layer | `3b13ff91b1ae592c5da35904941569c3` |
| `/lib/modules/6.6.122/sprdbt_tty.ko` | BT UART bridge (WiFi init depends on it) | — |
| `/lib/firmware/wcnmodem.bin` | shared WiFi/BT AFW firmware | `82ddc1a685be22fda5fb30fb8da632d3` |
| boot `dtb` | patched with WiFi power/enable nodes | `87bf99ac82f70be0cb47e86864b45d66` |

Load-on-boot: `/etc/modules.d/{59-mac80211,60-uwe5622-bsp,61-uwe5622-wifi}`; AP side is `wpad-basic 2024.09.15` + `iwinfo`.

Measured (phone as client, ~0.5 m away): **~116 Mbps** at the application layer (40 MB file downloaded over HTTP in ~3 s, interface TX delta 45.6 MB). That is at the SDIO 4-bit / 50 MHz physical ceiling, not a config issue.

### ⚠️ Cold boot is mandatory after wireless changes

This firmware's AFW **cannot change beacon/IE at runtime**. `wifi reload` (or any hot reload of wireless config) wedges its command channel:

- the phone associates but never gets DHCP and cannot ping
- `dmesg` spams `WIFI_CMD_SET_IE timeout (num=550)` / `sprdwl_change_beacon failed`
- then `NETDEV WATCHDOG: transmit queue 0 timed out`

**Do this instead**: edit `/etc/config/wireless`, then **power-cycle**. Never `wifi reload`, never `service wifi restart`.

## OpenVPN (installed, disabled by default, bring your own PKI)

Installed: `openvpn-openssl 2.6.23-r1`, `openvpn-easy-rsa 3.1.3-r1`, `luci-app-openvpn-server 2.0-r14` (Chinese UI included).

`/etc/config/openvpn` ships a `myvpn` section (**`enabled='0'`**): `proto tcp4`, `dev tun`, `topology subnet`, `port 1194`, `server 10.8.0.0 255.255.255.0`, `max_clients 88`, `auth_user_pass_verify /etc/openvpn/server/checkpsw.sh via-env`, `comp_lzo no`; pushes `route 10.0.0.0 255.255.255.0`, `dhcp-option DNS`, `redirect-gateway def1 bypass-dhcp`.

Firewall is ready: `vpn` zone (masq + forward ACCEPT), `vpntolan`/`vpntowan`, `1194/tcp+udp` on wan; `vpn0` (`tun0`) exists. **Add certificates, enable it, done.**

### 1) Build the PKI (on the device)

`/etc/openvpn/pki/` ships **empty** (all author keys removed):

```sh
export EASYRSA_PKI=/etc/openvpn/pki
export EASYRSA_BATCH=1
easyrsa init-pki
easyrsa build-ca nopass
easyrsa gen-dh
easyrsa build-server-full server nopass
easyrsa build-client-full client1 nopass
```

The config already points at `/etc/openvpn/pki/{ca.crt,dh.pem,server.crt,server.key}`; keep `server.key` at `600`.

### 2) Credentials

`/etc/openvpn/server/psw-file` is a placeholder:

```text
user1 changeme
```

Replace with your own `username password` lines (space-separated, one per line), mode `600`. `/etc/openvpn/server/checkpsw.sh` is fixed: mode `755`, logs to `/tmp/openvpn-password.log`, matches the first field exactly via `awk -v u="$username"`, rejects empty passwords and unknown users (compatible with `script_security 3`).

### 3) Enable

```sh
uci set openvpn.myvpn.enabled=1
uci commit openvpn
/etc/init.d/openvpn start
```

Check: `ifconfig tun0` shows `10.8.0.1`; `netstat -lntp | grep 1194` listens; the log ends with `Initialization Sequence Completed`.

> ⚠️ The server pushes `redirect-gateway def1 bypass-dhcp`, so clients route everything through the tunnel (intended for full-tunnel use). Do **not** connect the router to itself with this profile — the tunnel hijacks the router's own egress and you lose LAN/SSH.

## OpenClash

`luci-app-openclash 0.48.002` is included, but **dashboard username/password are cleared**; set them in OpenClash → Global Settings → Overwrite Settings → Dashboard. `GeoSite.dat` and other rule data are intact.

## First-boot timing & known quirks

A normal cold boot reaches a usable network in about **28 s**:

| Time | Event |
|---|---|
| 12.3 s | eth0 (`dwmac-sun8i` + YT8531) probed |
| 15.4 s | eth0 link up (1 Gbps) |
| 17.0 s | f2fs overlay mounted and switched |
| 18–26 s | eth0 drops its link once (board bring-up ordering, normal) |
| 20.0 s | SDIO card scan + WiFi firmware version read OK |
| 27.6 s | `phy0-ap0` enters forwarding, `br-lan` up |
| 27.8 s | eth0 link up again |

- **No Ethernet link or AP during the first ~25 s is normal** — wait ~30 s before diagnosing.
- **The very first boot after flashing is slower**: the image was captured from an unclean power-off, so f2fs runs a one-time log roll-forward; later boots are normal.
- If **after 60 s** there is still no eth0 link or no AP, **power-cycle once** (unplug 5 s). The eth0 PHY on this board occasionally fails to re-link; unrelated to the image.

## Build provenance & reproduction

Base = ImageBuilder workflow [`build-sunxi-cortexa53-24.10.x.yml`](https://github.com/wukongdaily/ImmortalWrt-ImageBuilder/blob/master/.github/workflows/build-sunxi-cortexa53-24.10.x.yml) with:

| Input | Value |
|---|---|
| `profile` | `xunlong_orangepi-zero3` |
| `luci_version` | `24.10.5` |
| `rootfs_partsize` | `1G` |
| `include_docker` | `no` |
| `enable_store` | `true` (hence `luci-app-store 0.2.1-r1`) |

Modifications (all reproducible):

1. `mac80211.ko` installed offline (official 24.10.5 ipk unpacked by hand into `/lib/modules/6.6.122/`)
2. Vendor driver added: `sprdwl_ng.ko` (d21) + `uwe5622_bsp_sdio.ko` + `sprdbt_tty.ko` + `wcnmodem.bin` + BT ini
3. boot `dtb` replaced with the patched one carrying WiFi power/enable nodes — the prerequisite for `sdiohal_scan_card` and a successful `probe`
4. Added `/etc/modules.d/{59-mac80211,60-uwe5622-bsp,61-uwe5622-wifi}`
5. `/etc/config/wireless` written: 5 GHz / ch36 / VHT80 / country `CN` / SSID + PSK
6. OpenVPN packages installed/configured, `checkpsw.sh` fixed, `vpn0` + firewall rules added
7. Author's private material scrubbed (below)

## What was scrubbed

1. Removed all certificates/keys in `/etc/openvpn/pki`, `/etc/openvpn/pki-root`, `/etc/easy-rsa/pki`
2. Exported and removed the client profile `client1.ovpn`
3. `psw-file` replaced with a placeholder account; both OpenClash passwords cleared
4. `/etc/dropbear` host keys removed with a forced f2fs checkpoint (fresh keys are generated on first boot)
5. Overlay (f2fs) overwritten with zeros, then the raw image was byte-scanned to confirm no real `PRIVATE KEY` material and no leftover credentials

> `BEGIN PRIVATE KEY` strings may still appear: they are `MIIE...example` placeholders in LuCI/OpenVPN help text, not real keys. `changeme` is a package default.

## Credits

- Base image and build workflow: [wukongdaily/ImmortalWrt-ImageBuilder](https://github.com/wukongdaily/ImmortalWrt-ImageBuilder)
- System: [ImmortalWrt](https://github.com/immortalwrt/immortalwrt), [OpenWrt](https://openwrt.org/)
- UWE5622 driver stack comes from vendor BSP plus community ports (ideas from projects such as `uwe5622-ng` and `uwe5622-5ghz-fix`)

## Disclaimer

- Flash at your own risk. Software comes from ImmortalWrt and its upstream feeds under their respective licenses.
- The driver stack is vendor BSP modules + upstream `mac80211`: it works and has been tested, but it is not an officially supported OpenWrt combination. Kernel/version bumps require rebuilding the driver.
- Don't treat this as a security boundary: empty root password, old firmware. Harden it before exposing anything (change password, move SSH, disable unused services).
