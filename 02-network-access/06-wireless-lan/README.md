# 2.6 Wireless LAN

## Wireless LAN Architecture

### Autonomous AP
- Configured individually via CLI or GUI
- Each AP manages its own clients, RF, security
- Good for small deployments (1–5 APs)

### Centralized (WLC + Lightweight AP)
- APs managed by Wireless LAN Controller (WLC)
- Lightweight APs only handle RF (real-time functions)
- WLC handles authentication, roaming, management
- Uses CAPWAP tunnel (UDP 5246 control, 5247 data)

### FlexConnect (Hybrid)
- APs can locally switch traffic even if WLC unreachable
- Used for branch offices with slow WAN links

## WLC Deployment Options
- Physical appliance (e.g., Cisco 9800)
- Virtual (Cisco vWLC)
- Embedded in switch (Catalyst Center integrated)
- Cloud-managed (Cisco Meraki)

## CAPWAP

```
[Client] ---- 802.11 ---- [Lightweight AP]
                                |
                         CAPWAP tunnel
                                |
                              [WLC]
                                |
                           [Network]
```

- AP joins WLC via CAPWAP discovery (DHCP Option 43, DNS, broadcast)
- All management traffic goes through WLC
- Data can be centrally switched (through WLC) or locally switched (FlexConnect)

## WLAN Configuration on WLC

Key settings when creating a WLAN:
- **SSID** – network name
- **VLAN/Interface** – which VLAN clients are placed in
- **Security** – WPA2-PSK or WPA2-Enterprise (802.1X)
- **QoS** – voice, video, best-effort, background
- **Band steering** – push dual-band clients to 5 GHz

## 802.1X / WPA2-Enterprise

```
[Client] ----- [AP/WLC] ----- [RADIUS Server]
   |                                |
   |<-- EAP exchange -------------->|
   |<-- authenticated --------------|
```

- Client authenticates with username/password (or certificate)
- RADIUS server (e.g., Cisco ISE) validates credentials
- More secure than PSK — individual credentials per user

## Wireless Security Best Practices

- Use WPA3 or WPA2-Enterprise
- Disable legacy protocols (WEP, WPA, TKIP)
- Use strong PSK (20+ characters) for WPA2-Personal
- Enable Management Frame Protection (MFP)
- Separate guest SSID into isolated VLAN
- Use WIDS/WIPS for rogue AP detection

## CLI Commands (WLC via SSH/Telnet)

```bash
# Show WLANs
show wlan summary

# Show APs
show ap summary

# Show client associations
show client summary

# Show WLAN details
show wlan 1
```
