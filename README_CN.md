<h1 align="center">T-Halow-RJ45</h1>

<p align="center">
  基于 HaLow（802.11ah）的长距离低功耗无线以太网模块
</p>

<p align="center">
  <b>中文</b> | <a href="./README.md">English</a>
</p>

---

![产品图](./docs/product.png)

## 简介

T-Halow-RJ45 是一款集成 HaLow（IEEE 802.11ah）无线模块与 RJ45 以太网接口的设备，支持长距离、低功耗的无线组网。适用于工业物联网、远程监控、智慧农业等场景。

工作示意图：

![工作示意图](./docs/image.png)

---

## 特性

- 支持 HaLow（802.11ah）Sub-1GHz 无线通信
- AP / STA / APSTA / GROUP 多种工作模式
- 支持 WPA-PSK 加密
- 支持中继（Relay）、漫游（Roaming）、组播（Multicast）
- 支持低功耗休眠模式
- 通过 AT 命令配置，串口通信

---

## 快速配对

- 将一个设备设置为 AP，将拨码开关拨到 NO 位置，
- 另一个设备设置为 STA 将拨码开关拨到 1 位置，
- 然后两个设备同时按键 connect 键配对
- 等待 conn 指示灯快速闪烁表示配对成功，配对成功后，RSSI 信号等会亮起，亮起的 RSSI 小灯越多表示信号越好



## 快速开始

### 1. 硬件连接

将模块通过 RJ45 接口连接到网络设备，同时通过串口连接到主机或调试工具。

### 2. 串口配置

使用串口工具连接模块，选择**新行模式**发送 AT 命令（AT 命令不区分大小写）。

### 3. 基本配网（AP + STA）

**AP 端配置：**

```
AT+MODE=AP
AT+SSID=my_network
AT+KEYMGMT=WPA-PSK
AT+PSK=baa58569a9edd7c3a55e446bc658ef76a7173d023d256786832474d737756a82
```

**STA 端配置：**

```
AT+MODE=STA
AT+SSID=my_network
AT+KEYMGMT=WPA-PSK
AT+PSK=baa58569a9edd7c3a55e446bc658ef76a7173d023d256786832474d737756a82
```

配置完成后设备会自动建立连接。

### 4. 快速配对（无需预设 SSID）

```
AT+PAIR=1   // AP 和 STA 同时开启配对
// 等待出现 PAIR SUCCESS 消息
AT+PAIR=0   // 停止配对，设备自动连接
```

---

## 工作模式

| 模式 | 说明 |
|------|------|
| `AP` | 接入点模式，作为热点供 STA 连接 |
| `STA` | 站点模式，连接到 AP |
| `APSTA` | 中继模式，同时作为 AP 和 STA |
| `GROUP` | 组播/广播模式 |

切换模式：

```
AT+MODE=AP      // 设置为 AP 模式
AT+MODE=STA     // 设置为 STA 模式
AT+MODE=APSTA   // 设置为中继模式
AT+MODE=GROUP   // 设置为组播模式
```

---

## 固件升级

固件文件位于 `firmware/` 目录下。

当前固件版本：`huge-ic-ah_v1.6.4.3-38054_2025.12.12_.bin`

查看固件版本：

```
AT+VERSION=?
```

---

## 常用 AT 命令速查

完整 AT 命令文档见 [docs/AT_cmd.md](./docs/AT_cmd.md)。

### 基础网络

| 命令 | 说明 |
|------|------|
| `AT+MODE=[ap/sta/group/apsta]` | 设置工作模式 |
| `AT+SSID=[ssid]` | 设置 SSID（最多 32 字符） |
| `AT+KEYMGMT=[WPA-PSK/NONE]` | 设置加密方式 |
| `AT+PSK=[64位hex密码]` | 设置加密密码 |
| `AT+PAIR=[0/1]` | 开启/停止配对 |
| `AT+BSS_BW=[1/2/4/8]` | 设置信道带宽 |
| `AT+FREQ_RANGE=[start,end]` | 设置频率范围（单位：0.1MHz） |
| `AT+CHAN_LIST=[freq1,freq2,...]` | 设置非连续频点列表（最多16个） |

### 状态查询

| 命令 | 说明 |
|------|------|
| `AT+RSSI=?` | 查询信号强度 |
| `AT+CONN_STATE` | 查看连接状态 |
| `AT+WNBCFG` | 查看设备参数 |
| `AT+SCAN_AP=2` | 扫描 AP（STA 模式下执行） |
| `AT+BSSLIST` | 获取扫描到的 AP 列表 |
| `AT+MAC_ADDR=?` | 查看设备 MAC 地址 |
| `AT+VERSION=?` | 查看固件版本 |

### 高级参数

| 命令 | 说明 |
|------|------|
| `AT+TXPOWER=[6~20]` | 设置最大发射功率（dBm） |
| `AT+ACKTMO=[us]` | 设置 ACK 超时（超过 1km 时需设置，公式：10×(距离km-1)） |
| `AT+TX_MCS=[0~7/255]` | 设置发送 MCS，255 为自动 |
| `AT+HEART_INT=[ms]` | 设置心跳包间隔（建议：STA数量×50ms） |

### 中继模式（APSTA）

```
AT+MODE=APSTA
AT+R_SSID=upper_ap_ssid     // 设置上级 AP 的 SSID
AT+R_PSK=<64位hex密码>       // 设置上级 AP 的密码
```

### 漫游

漫游仅需在 STA 端开启：

```
AT+ROAM=1   // 开启漫游
AT+ROAM=0   // 关闭漫游
```

AP 的 SSID 支持全字匹配或模糊匹配（SSID 总长度大于 8 字符，末 3 位不同，如 `HUGE_IC_AH001`、`HUGE_IC_AH002`）。

### 组播模式

```
AT+MODE=GROUP
AT+JOINGROUP=11:22:33:44:55:66,3   // 加入组播网络，AID=3
```

### 休眠模式（STA）

| 模式 | 说明 |
|------|------|
| `AT+PS_MODE=0` | 无休眠（等同模式 3） |
| `AT+PS_MODE=1` | 休眠时模块自行与服务器保活 |
| `AT+PS_MODE=2` | 休眠时由 AP 代为保活（最低功耗） |
| `AT+PS_MODE=3` | 休眠时保持与 AP 连接，单播包可唤醒 |
| `AT+PS_MODE=4` | 休眠时仅保持与 AP 连接，只能由 `AT+WAKEUP` 唤醒 |

### 调试

```
AT+LOADDEF=1        // 恢复出厂设置
AT+SYSDBG=LMAC,1   // 开启空口统计打印
AT+SYSDBG=WNB,1    // 开启网络层统计打印
```

---

## 相关文档

- [AT 命令完整文档](./docs/AT_cmd.md)
- [硬件原理图](./hardware/T-Halow%20RJ45%20V0.1.pdf)
