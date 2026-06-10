<h1 align="center">T-Halow-RJ45</h1>

<p align="center">
  Long-range, low-power wireless Ethernet module based on HaLow (802.11ah)
</p>

<p align="center">
  <a href="./README_CN.md">中文</a> | <b>English</b>
</p>

---

![Product](./docs/product.png)

## Introduction

T-Halow-RJ45 is a device integrating a HaLow (IEEE 802.11ah) wireless module with an RJ45 Ethernet interface. It supports long-range, low-power wireless networking and is suited for industrial IoT, remote monitoring, smart agriculture, and similar scenarios.

Working diagram:

![Working diagram](./docs/image.png)

---

## Features

- HaLow (802.11ah) Sub-1GHz wireless communication
- AP / STA / APSTA / GROUP operating modes
- WPA-PSK encryption support
- Relay, Roaming, and Multicast support
- Low-power sleep modes
- AT command configuration via UART

---

## Quick Pairing

- Set one device to AP mode and move the DIP switch to the **NO** position.
- Set the other device to STA mode and move the DIP switch to the **1** position.
- Press the **Connect** button on both devices simultaneously.
- Wait for the **conn** LED to flash rapidly — this indicates pairing success. After pairing, the RSSI LEDs will light up; more LEDs lit means a stronger signal.

---

## Getting Started

### 1. Hardware Connection

Connect the module to a network device via the RJ45 port, and connect to a host or debug tool via the serial port.

### 2. Serial Port Setup

Use a serial tool to connect to the module. Select **newline mode** when sending AT commands. AT commands are case-insensitive.

### 3. Basic Network Setup (AP + STA)

**AP configuration:**

```
AT+MODE=AP
AT+SSID=my_network
AT+KEYMGMT=WPA-PSK
AT+PSK=baa58569a9edd7c3a55e446bc658ef76a7173d023d256786832474d737756a82
```

**STA configuration:**

```
AT+MODE=STA
AT+SSID=my_network
AT+KEYMGMT=WPA-PSK
AT+PSK=baa58569a9edd7c3a55e446bc658ef76a7173d023d256786832474d737756a82
```

The devices will connect automatically after configuration.

### 4. Quick Pairing (no preset SSID required)

```
AT+PAIR=1   // Start pairing on both AP and STA
// Wait for PAIR SUCCESS message
AT+PAIR=0   // Stop pairing — devices connect automatically
```

---

## Operating Modes

| Mode | Description |
|------|-------------|
| `AP` | Access point — provides connection for STAs |
| `STA` | Station — connects to an AP |
| `APSTA` | Relay — acts as both AP and STA simultaneously |
| `GROUP` | Multicast / broadcast mode |

Switch modes:

```
AT+MODE=AP      // Set to AP mode
AT+MODE=STA     // Set to STA mode
AT+MODE=APSTA   // Set to relay mode
AT+MODE=GROUP   // Set to multicast mode
```

---

## Firmware Upgrade

Firmware files are located in the `firmware/` directory.

Current firmware version: `huge-ic-ah_v1.6.4.3-38054_2025.12.12_.bin`

Check firmware version:

```
AT+VERSION=?
```

---

## AT Command Reference

Full AT command documentation: [docs/AT_cmd.md](./docs/AT_cmd.md)

### Basic Networking

| Command | Description |
|---------|-------------|
| `AT+MODE=[ap/sta/group/apsta]` | Set operating mode |
| `AT+SSID=[ssid]` | Set SSID (max 32 characters) |
| `AT+KEYMGMT=[WPA-PSK/NONE]` | Set encryption type |
| `AT+PSK=[64-char hex password]` | Set encryption password |
| `AT+PAIR=[0/1]` | Start / stop pairing |
| `AT+BSS_BW=[1/2/4/8]` | Set channel bandwidth |
| `AT+FREQ_RANGE=[start,end]` | Set frequency range (unit: 0.1 MHz) |
| `AT+CHAN_LIST=[freq1,freq2,...]` | Set non-contiguous frequency list (max 16 entries) |

### Status Query

| Command | Description |
|---------|-------------|
| `AT+RSSI=?` | Query signal strength |
| `AT+CONN_STATE` | View connection status |
| `AT+WNBCFG` | View device parameters |
| `AT+SCAN_AP=2` | Scan for APs (run in STA mode) |
| `AT+BSSLIST` | Get scanned AP list |
| `AT+MAC_ADDR=?` | View device MAC address |
| `AT+VERSION=?` | View firmware version |

### Advanced Parameters

| Command | Description |
|---------|-------------|
| `AT+TXPOWER=[6~20]` | Set max transmit power (dBm) |
| `AT+ACKTMO=[us]` | Set ACK timeout — required beyond 1 km; formula: 10 × (distance_km − 1) |
| `AT+TX_MCS=[0~7/255]` | Set TX MCS; 255 = auto |
| `AT+HEART_INT=[ms]` | Set heartbeat interval (recommended: STA_count × 50 ms) |

### Relay Mode (APSTA)

```
AT+MODE=APSTA
AT+R_SSID=upper_ap_ssid     // SSID of the upstream AP
AT+R_PSK=<64-char hex>      // Password of the upstream AP
```

### Roaming

Enable roaming on the STA side only:

```
AT+ROAM=1   // Enable roaming
AT+ROAM=0   // Disable roaming
```

AP SSIDs support full-word or fuzzy matching. For fuzzy matching, SSIDs must be longer than 8 characters with the last 3 characters differing per AP (e.g., `HUGE_IC_AH001`, `HUGE_IC_AH002`).

### Multicast Mode

```
AT+MODE=GROUP
AT+JOINGROUP=11:22:33:44:55:66,3   // Join multicast group, AID=3
```

### Sleep Mode (STA)

| Command | Description |
|---------|-------------|
| `AT+PS_MODE=0` | No sleep (same as mode 3) |
| `AT+PS_MODE=1` | Sleep — module maintains server keepalive |
| `AT+PS_MODE=2` | Sleep — AP maintains server keepalive (lowest power) |
| `AT+PS_MODE=3` | Sleep — keeps AP connection; any unicast packet wakes device |
| `AT+PS_MODE=4` | Sleep — keeps AP connection; only `AT+WAKEUP` wakes device |

### Debugging

```
AT+LOADDEF=1        // Factory reset
AT+SYSDBG=LMAC,1   // Enable air interface statistics output
AT+SYSDBG=WNB,1    // Enable network layer statistics output
```

---

## Related Documents

- [AT Command Reference](./docs/AT_cmd.md)
- [Hardware Schematic](./hardware/T-Halow%20RJ45%20V0.1.pdf)
