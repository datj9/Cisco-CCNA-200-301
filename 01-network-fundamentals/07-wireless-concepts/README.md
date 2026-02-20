# 1.7 Wireless Concepts

## 802.11 Standards

| Standard | Band | Max Speed | Notes |
|----------|------|-----------|-------|
| 802.11b | 2.4 GHz | 11 Mbps | Legacy |
| 802.11a | 5 GHz | 54 Mbps | Legacy |
| 802.11g | 2.4 GHz | 54 Mbps | Backward compat with b |
| 802.11n (Wi-Fi 4) | 2.4/5 GHz | 600 Mbps | MIMO |
| 802.11ac (Wi-Fi 5) | 5 GHz | 3.5 Gbps | MU-MIMO |
| 802.11ax (Wi-Fi 6) | 2.4/5/6 GHz | 9.6 Gbps | OFDMA, BSS Coloring |

## Frequency Bands & Channels

### 2.4 GHz
- Range: channels 1–14
- Non-overlapping channels: **1, 6, 11**
- Better range, more interference (microwaves, Bluetooth)

### 5 GHz
- More channels, less interference
- Less range than 2.4 GHz

### 6 GHz (Wi-Fi 6E only)
- 59 new channels, very low interference

## SSID (Service Set Identifier)
- Network name broadcast by AP
- Multiple APs with same SSID = Extended Service Set (ESS)
- Roaming: client moves between APs with same SSID

## Wireless Service Sets

| Type | Description |
|------|-------------|
| IBSS (Ad-hoc) | Direct device-to-device, no AP |
| BSS (Infrastructure) | Single AP + clients |
| ESS | Multiple APs with same SSID |

## AP Deployment Modes

### Autonomous AP
- Self-contained, individually configured
- Suitable for small deployments

### Lightweight AP (LWAP)
- Managed by WLC via CAPWAP tunnel
- Configuration pushed from WLC
- Scalable for enterprise

### CAPWAP (Control And Provisioning of Wireless APs)
- Control channel: UDP 5246 (encrypted)
- Data channel: UDP 5247

## Wireless Security Standards

| Standard | Protocol | Encryption | Notes |
|----------|----------|------------|-------|
| WEP | RC4 | 40/104-bit | Broken, never use |
| WPA | TKIP | 128-bit | Improved WEP, deprecated |
| WPA2 | CCMP/AES | 128-bit | Current standard |
| WPA3 | SAE/AES | 128/192-bit | Latest, stronger |

### Authentication Modes
- **Personal (PSK)**: Pre-shared key (home/small office)
- **Enterprise (802.1X)**: RADIUS server, per-user credentials

## RF (Radio Frequency) Concepts

- **RSSI** – Received Signal Strength Indicator (higher = better)
- **SNR** – Signal-to-Noise Ratio (higher = better)
- **Channel overlap** – causes interference, use non-overlapping channels
- **Hidden node problem** – two clients can't hear each other but both talk to AP
- **Near/far problem** – close client overpowers distant client signal
