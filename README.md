# Omarchy Hotspot

A **mobile hotspot that never drops your Wi-Fi**. One click in your Omarchy
bar turns this laptop into a Wi-Fi AP (`OmarchyHotspot`) that shares your
current connection — while the station link stays up the entire time.

> **Fork:** this is `muhammad-shameel-ks/omarchy-hotspot`, a fork of
> `shivamnarkar47/omarchy-hotspot`. It adds an automatic 5 GHz regulatory
> scan, short guard interval, `power_save` off on the AP vif where the driver
> allows it, and an IPv6 INPUT accept for `ap0`. Installing it under this fork's
> plugin id keeps upstream updates from overwriting those changes.

![kinds](https://img.shields.io/badge/Omarchy-shell%20plugin-8b5cf6) ![license](https://img.shields.io/badge/license-MIT-green) ![ci](https://github.com/shivamnarkar47/omarchy-hotspot/actions/workflows/ci.yml/badge.svg)

![Hotspot panel](docs/hotspot-panel.png)

*The hotspot popup: hero toggle, scannable QR code, and live connection details.*


## Features

- 🔥 **Concurrent STA+AP** — your existing Wi-Fi connection keeps working while clients join the hotspot. No radio juggling, no disconnects.
- 📱 **Scannable QR code** — join with any phone camera (`WIFI:T:WPA;S:OmarchyHotspot;P:…;;`), shown right in the popup.
- 🎛️ **Interactive panel** — hero toggle, live status (uplink, channel, connected clients), copy-password, keyboard navigation (`j/k`, `Enter`, `Esc`).
- 🌐 **Shares any uplink** — NAT follows the default route: Ethernet, phone tether, or a VLAN-tagged interface. Whatever carries your internet is shared.
- 📶 **5 GHz by default** — with no station link the AP pins UNII-1 (channel 36) at 40 MHz HT for a stable 2x2 link; set `FIVE_GHZ_SOLO_WIDTH=80` in the helper for VHT80.
- 🔒 **WPA2** with a persistent random password — **editable in the panel** (pencil icon → inline field; takes effect immediately, QR regenerates).
- ⚡ **Passwordless toggling** — a scoped polkit rule lets the bar widget drive the root helper without prompts.

## How it works

The AP runs on a **virtual interface** (`ap0`) alongside your station interface:

```
┌─────────────── phone ───────────────┐        ┌──────────── laptop ────────────┐
│  scan → WPA2 → DHCP → DNS → browse │  ════►  │ ap0 (hostapd + dnsmasq)        │
└─────────────────────────────────────┘        │      │ NAT (iptables MASQUERADE)│
                                               │      ▼                         │
                                               │ wlp0s20f3 (your Wi-Fi, stays up)│
                                               └────────────────────────────────┘
```

- **`hostapd`** serves the AP on `ap0` under a transient systemd unit
  (`omarchy-hotspot.service`) — journald logging, clean lifecycle.
- **`dnsmasq`** hands out `10.42.0.10–200` and resolves DNS
  (`omarchy-hotspot-dns.service`).
- **iptables** does NAT/forwarding, with an explicit INPUT accept on `ap0` —
  UFW's default DROP policy would otherwise eat client DHCP/DNS.
- **A watchdog** (`omarchy-hotspot-watchdog.timer`, every 30 s) restarts the AP
  when hostapd is still running but the vif has lost its channel — the state a
  radio reset, an rfkill toggle or a scan stealing the phy leaves behind, which
  otherwise shows as "on" while nothing can join.
- The bar plugin (`io.github.muhammad-shameel-ks.omarchy-hotspot`) polls `status` via `pkexec` and renders
  the popup with the QR matrix (qrencode → 0/1 modules, same format as
  `omarchy.wifiqr`). `status` reports `on` only when the AP is *actually*
  serving (hostapd active **and** `ap0` holding a channel).

## Requirements

- Omarchy (or any Hyprland + Quickshell setup), `iw`, `nmcli`, `qrencode`
- Packages: `hostapd`, `dnsmasq` (installed by `install.sh` via pacman)
- A Wi-Fi card whose driver supports **concurrent station + AP** on separate
  virtual interfaces. Verify with:
  ```sh
  iw list | grep -A3 "valid interface combinations"
  # look for: #{ managed } <= 1, #{ AP, ... } <= 1
  ```
  Intel AX200/AX210 (iwlwifi) work; the AP **must mirror the station's
  channel and channel width** while it is associated (a single phy context per
  radio, i.e. `#channels <= 1`), which is why the helper follows the station
  and only picks its own band — UNII-1, channel 36 (40 MHz by default, VHT80
  with `FIVE_GHZ_SOLO_WIDTH=80`) — when there is no station link. A width
  mismatch makes iwlwifi silently refuse to beacon.

## Installation

The repository root is a valid Omarchy plugin (`manifest.json` at the root,
validated by `omarchy plugin validate`). Two steps:

```sh
# 1. The bar widget (installs as io.github.muhammad-shameel-ks.omarchy-hotspot from the repo's manifest)
omarchy plugin add https://github.com/muhammad-shameel-ks/omarchy-hotspot --yes
omarchy plugin enable io.github.muhammad-shameel-ks.omarchy-hotspot --section tray --before omarchy.bluetooth

# 2. The system helper (root helper, polkit rule, NM config, packages)
git clone https://github.com/muhammad-shameel-ks/omarchy-hotspot.git
cd omarchy-hotspot
./install.sh          # asks for your password once
```

`install.sh` does:

1. Installs `hostapd` + `dnsmasq` (pacman)
2. Installs `src/omarchy-hotspot-helper` → `/usr/local/bin/`
3. Installs the polkit rule (passwordless `pkexec` for the helper only)
4. Tells NetworkManager to never touch `ap0` (it would force station mode)
5. Installs and enables `omarchy-hotspot-watchdog.timer` (self-repair)

## Removal

```sh
omarchy plugin remove io.github.muhammad-shameel-ks.omarchy-hotspot --yes      # bar widget
sudo rm /usr/local/bin/omarchy-hotspot-helper  # system helper
sudo rm /etc/polkit-1/rules.d/50-omarchy-hotspot.rules
sudo rm /etc/NetworkManager/conf.d/99-unmanaged-ap0.conf
sudo systemctl disable --now omarchy-hotspot-watchdog.timer
sudo rm /etc/systemd/system/omarchy-hotspot-watchdog.{timer,service} && sudo systemctl daemon-reload
nmcli general reload
sudo pacman -Rns hostapd dnsmasq               # optional: if nothing else uses them
```

## Usage

- Click the hotspot icon in the bar → panel opens.
- Flip the switch (or press `Enter`). Status shows uplink, channel, clients.
- Scan the QR with any phone, or join manually:
  - **SSID:** `OmarchyHotspot`
  - **Password:** shown in the panel (copy button included)
- Toggle off when done — your Wi-Fi was never interrupted.

## Troubleshooting

| Symptom | Cause / fix |
|---|---|
| Phone can't see the AP | AP channel width ≠ station width. Recreate the profile / check `journalctl -u omarchy-hotspot`. |
| AP is on 2.4 GHz when you expected 5 GHz | Two causes. **Station associated on 2.4 GHz:** iwlwifi allows only one channel for station + AP, so the AP must mirror it — disconnect the station (share Ethernet instead) and toggle again. **No station, still 2.4 GHz:** the Intel phy's LAR is at the world regdomain and marks every 5 GHz channel `no IR`; the helper asks NetworkManager to rescan before starting hostapd, waits for LAR to allow ch36, then re-checks. If it still falls back to ch1, `iw phy phy0 info \| grep 'MHz \[36\]'` will show `no IR` — the radio has not learned a country and cannot beacon 5 GHz yet. |
| 5 GHz link drops to MCS5/6 with several % MAC retries | The 80 MHz block is too wide for this 2x2 client (frequency-selective fading / weak second chain). The helper defaults solo 5 GHz to 40 MHz HT, which holds MCS15/300 Mbit/s at the same range; set `FIVE_GHZ_SOLO_WIDTH=80` to restore VHT80. |
| Moonlight shows "Slow connection to PC" | This warning means **frame loss ≥15% over 3 s**, not low bandwidth. Check `iw dev ap0 station dump`: MAC `tx retries` above ~0.2% is enough to invalidate frames when each frame is 15–30 packets. The helper defaults to 40 MHz HT and caps HT to 1SS MCS0-7, which keeps retries low on marginal 2x2 clients. On the Sunshine side, `fec_percentage = 50` in `~/.config/sunshine/sunshine.conf` lets the client recover remaining incomplete frames. Confirm the encoder is not saturated with `nvtop` (`encode` well below 100%). |
| Frames still dropped after the link is clean | Check the client's Moonlight stats overlay (`Ctrl+Alt+Shift+S`): "Frames dropped by network connection" and "Network latency variance". High variance with low host-side retries points at the client's Wi-Fi adapter — disable background scanning and set power saving to maximum performance in Windows. |
| Moonlight warns only at 1080p60, 720p is fine | The Vega 8 VCN tops out near 60 fps for 1080p60 HEVC (`nvtop` encode ~65%, ffmpeg standalone ~65 fps). Use 720p60, H.264, or set `hevc_mode = 0` in `sunshine.conf`. |
| IPv6 clients fail to reach Sunshine (UFW `DPT=47989` blocks) | The helper inserts an `ip6tables` INPUT accept on `ap0` alongside the IPv4 one; if you upgraded from an older version, re-run `./install.sh` and toggle the hotspot. |
| Connects but no internet | Check `iptables -L INPUT -n` — UFW's DROP policy must not cover `ap0` (the helper inserts an ACCEPT). |
| Connected on 5 GHz but capped around 20–25 Mbps | hostapd is running legacy 802.11a rates: `iw dev ap0 station dump` shows `tx bitrate: 54.0 MBit/s` and `WMM/WME: no`. HT/VHT need `ieee80211n=1` **and** `wmm_enabled=1` in `hostapd.conf` (the helper writes both; a hand-edited config that omits them beacons 5 GHz without any MCS rates). |
| `nl80211: Match already configured` | The `ap0` vif must be `ip link set up` **before** hostapd starts (the helper does this). |
| No DHCP | `journalctl -u omarchy-hotspot-dns` — verify `--log-dhcp` shows DISCOVER → OFFER → ACK. |
| Bar shows the hotspot on, but no client can see or join it | hostapd kept running while the phy dropped `ap0`'s channel (radio reset, rfkill toggle, something stealing the phy). `iw dev ap0 info` shows no `channel:` line. The helper now reports this as `off`, and `omarchy-hotspot-watchdog.timer` restarts the AP within 30 s — check `journalctl -u omarchy-hotspot-watchdog` for `hotspot wanted but not serving`. |
| Turned on but nothing happens / no error | Opening the popup when the hotspot fails now shows a red **HOTSPOT FAILED TO START** banner with the reason. If the panel stays silent, the toggle itself may not have run the helper (polkit) — check `journalctl -u omarchy-hotspot` and that the passwordless pkexec rule in `/etc/polkit-1/rules.d/50-omarchy-hotspot.rules` matches your user. |

## Extending

The plugin is a plain Quickshell bar widget:

```
plugin/
├── manifest.json   # id, kinds, bar-widget metadata
├── Panel.qml       # bar button + popup UI (hero, QR, details)
└── qr.sh           # QR matrix generator (WIFI: scheme)
```

Ideas: client list with MACs, per-client bandwidth, SSID/password settings
in `shell.json`, a band override for the mirrored-station case, WPA3,
scheduled on/off.

## Credits

This plugin stands on the shoulders of the **Omarchy** desktop environment
(and its Quickshell shell framework) by [Basecamp / DHH](https://github.com/basecamp/omarchy),
without which there would be no bar to plug into.

Specific acknowledgement is due to Omarchy's built-in plugins that this project
learned from and reused patterns from:

- 🧭 **`omarchy.network`** — the bar widget (`plugin/Panel.qml`) is explicitly
  modeled on its structure and conventions.
- 📷 **`omarchy.wifiqr`** — the QR matrix generator reuses the same 0/1 module
  format, so hotspot join codes render identically to Wi-Fi QR codes.

The runtime is powered by excellent upstream free software:

- [hostapd](https://w1.fi/hostapd/) — the IEEE 802.11 AP and WPA/WPA2
  authenticator that serves the `ap0` interface.
- [dnsmasq](https://thekelleys.org.uk/dnsmasq/doc.html) — DHCP and DNS for
  connected clients.
- [NetworkManager](https://networkmanager.dev/) — station connectivity and the
  unmanaged-interface exemption that keeps `ap0` free for the AP.
- [Quickshell](https://quickshell.org/) — the QtQuick shell framework the bar
  widget is written in.
- [qrencode](https://fukuchi.org/works/qrencode/) — encodes the `WIFI:` payload
  into the scannable matrix.

## Contributors

Thanks to everyone who has helped improve this project:

| Contributor | Role |
|---|---|
| **[Shivam Narkar](https://github.com/shivamnarkar47)** — `@shivamnarkar47` | Creator & maintainer |
| **[Muhammad Dicky Isra](https://github.com/DaDecky)** — `@DaDecky` | Contributor (scoped IPv6 resolver fix) |
| **[JunaidIRF](https://github.com/JunaidIRF)** — `@JunaidIRF` | Contributor (inline SSID editor & popup overflow fix) |

Want to join them? See [CONTRIBUTING.md](./CONTRIBUTING.md) for how to get started.

## License

MIT
