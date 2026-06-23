# HaLow Ethernet bridge on Linux: OpenWrt router ↔ Raspberry Pi

A practical, end-to-end recipe for using two **T-Halow (RJ45)** boards as a
long-range, sub-GHz **Ethernet extender** between an OpenWrt router and a
remote Raspberry Pi (or any Linux host). The WNB firmware the boards ship with
bridges the **RJ45 jack ↔ HaLow** transparently at layer 2.

> Tested on firmware `hgSDK-v1.6.4.3 (TAIXIN-WNB)`, a GL-MT6000 (OpenWrt 21.02)
> and Ubuntu 24.04. Single board pair, 908 MHz / 8 MHz BW. Treat exact numbers
> as a starting point, not gospel.

## The one thing that trips everyone up

**The data path is the RJ45 jack. The USB-C port is power + an AT config
console (a CH340 serial port) — it is _not_ the network link.** Don't try to
push traffic over USB or via `AT+TXDATA`; that AT path is a manual,
single-frame debug interface (it enters a sticky data-mode and rewrites the
EtherType), not a bridge. Plug an Ethernet cable into the RJ45 and you're done.

```
 Router LAN ──┐                                      ┌── Raspberry Pi
              │ RJ45                            RJ45 │   (or its USB-Eth dongle)
        [T-Halow AP] ))))  ~900 MHz HaLow  (((( [T-Halow STA]
              │ USB-C (power + config)    USB-C │
            5V power                      5V power
```

## 1. Configure the two radios

Do this once from any Linux box with Python 3 (a laptop is easiest — you don't
need Python on the router). Use the helper in `tools/thalow_config.py`:

```bash
# Board A -> Access Point ; Board B -> Station. Same SSID / freq / bandwidth.
sudo ./thalow_config.py /dev/ttyUSB0 ap  --ssid halowlink --freq 9080 --bw 8 --open
sudo ./thalow_config.py /dev/ttyUSB0 sta --ssid halowlink --freq 9080 --bw 8 --open

# verify (run on the STA a few seconds after powering both):
./thalow_config.py /dev/ttyUSB0 status      # look for +CONNECTED and a sane +RSSI
```

`--freq 9080` = 908.0 MHz (US band). Pick a single channel legal in **your**
region and set the **same** value on both boards. `AT+PAIR` is **not** required —
a plain SSID match associates and forwards. (Raw AT equivalents are in the
vendor's `docs/AT_cmd.md` if you'd rather not use the script.)

> The CH340 only appears as `/dev/ttyUSB0` if your host has the `ch341` driver.
> It's built in on Raspberry Pi OS / Debian. On **OpenWrt** you must
> `opkg update && opkg install kmod-usb-serial-ch341` first — otherwise the
> board enumerates with `Driver=(none)` and no tty appears.

## 2. Wire it up

- Router **LAN port** → **AP** board's RJ45.
- Pi **eth0** (or a USB-Ethernet dongle) → **STA** board's RJ45.
- Power both boards over USB-C.

The RJ45 PHY negotiates at **100 Mb/s full-duplex** — make sure the host port
supports 100M (a 10baseT-only NIC will never link). Check with
`cat /sys/class/net/<iface>/speed` (should read `100`) and `.../carrier` (`1`).

## 3. Give each side an IP

**Recommended: a small dedicated subnet** between the two ends (a routed/point-
to-point segment). This is the pattern verified here and it avoids the flooding
problem below.

On the **router** (OpenWrt), put the AP board's port on its own L3 interface
instead of the main `br-lan`:

```sh
# say the AP board is plugged into lan5:
ip link set lan5 nomaster          # remove it from br-lan
ip addr add 10.99.0.2/24 dev lan5
ip link set lan5 up
```

On the **Raspberry Pi**:

```bash
sudo ip addr add 10.99.0.1/24 dev eth0   # or the USB dongle iface
sudo ip link set eth0 up
```

Verify across the HaLow link:

```bash
ping 10.99.0.2                       # from the Pi
ping -M do -s 1472 10.99.0.2         # confirm full 1500-byte MTU passes
ssh root@10.99.0.2                   # TCP works too
```

Expect a few-ms RTT and ~5–7 Mbit/s at 8 MHz BW (it scales down with
bandwidth and distance). To make this survive reboots, encode the addresses in
UCI (`/etc/config/network`) on the router and systemd-networkd /
NetworkManager on the Pi.

> **Want the Pi on your real LAN (DHCP + internet)?** You _can_ bridge the AP
> port straight into `br-lan`, but a busy LAN's broadcast/multicast will flood
> the small module — it runs out of buffers (`malloc fail` / `no skb` on the
> serial console) and the Ethernet path stalls. Safer options: keep the
> bridged segment quiet, or use the dedicated subnet above and **route**
> between it and your LAN on the router (add a route + enable forwarding).

## Troubleshooting

| Symptom | Cause / fix |
|---|---|
| No `/dev/ttyUSB0` on OpenWrt | install `kmod-usb-serial-ch341` |
| Console spams `LMAC STATUS` | `AT+SYSDBG=LMAC,0` and `AT+SYSDBG=WNB,0` (the script does this) |
| AT commands ignored / garbage | console stuck in `AT+TXDATA` data-mode — send ~1700 filler bytes then an AT (the script's resync), or power-cycle |
| `+CONNECTED` but no Ethernet traffic | you're bridging a busy LAN → `no skb` flood; isolate the port (above). Also confirm traffic is on the **RJ45**, not USB |
| Host NIC never links | module PHY is 100M; a 10baseT-only port won't negotiate — use a 10/100 NIC or USB dongle |
| Module misbehaving after experiments | `thalow_config.py <port> reset` (`AT+LOADDEF=1`), then reconfigure |

## Regulatory

`--freq 9080` (908 MHz, 20 dBm) is the US 902–928 band. It is **not**
licence-exempt everywhere (e.g. the UK/EU use 863–868 MHz, which won't fit an
8 MHz channel — use `--bw 1` or `--bw 2` and a legal centre frequency). Set a
frequency/power legal in your region before transmitting.
