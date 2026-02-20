# 2.4 EtherChannel

## What is EtherChannel?

- Bundles multiple physical links into one logical link
- Increases bandwidth and provides redundancy
- STP sees it as a single link (no blocking needed)
- Up to 8 active ports per bundle

## Protocols

### LACP (Link Aggregation Control Protocol)
- IEEE 802.3ad standard (multivendor)
- Modes: **active** (initiates) or **passive** (waits)
- Active + Active = forms EtherChannel
- Active + Passive = forms EtherChannel
- Passive + Passive = NO EtherChannel

### PAgP (Port Aggregation Protocol)
- Cisco proprietary
- Modes: **desirable** (initiates) or **auto** (waits)
- Desirable + Desirable = forms EtherChannel
- Desirable + Auto = forms EtherChannel
- Auto + Auto = NO EtherChannel

### Static (On)
- No negotiation protocol
- Both sides must be set to `on`
- Risky — no checks, potential loop if misconfigured

## Configuration

### LACP EtherChannel
```bash
! On both switches
interface range GigabitEthernet0/1 - 2
 channel-group 1 mode active    ! or passive
 channel-protocol lacp

interface port-channel 1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
```

### PAgP EtherChannel
```bash
interface range GigabitEthernet0/1 - 2
 channel-group 1 mode desirable  ! or auto
```

### Static EtherChannel
```bash
interface range GigabitEthernet0/1 - 2
 channel-group 1 mode on
```

## Verification
```bash
show etherchannel summary
show etherchannel port-channel
show interfaces port-channel 1
show lacp neighbor
show pagp neighbor
```

### EtherChannel Status Codes
| Code | Meaning |
|------|---------|
| P | Bundled in port-channel |
| D | Down |
| I | Standalone (not bundled) |
| H | Hot-standby |
| s | Suspended |
| u | Unsuitable |

## Requirements for EtherChannel
All ports in the bundle must have identical:
- Speed and duplex
- VLAN configuration (access or trunk, same VLANs)
- STP settings
- Native VLAN (on trunks)

## Load Balancing
```bash
# View current load balance method
show etherchannel load-balance

# Change method
port-channel load-balance src-dst-mac    ! default for switches
port-channel load-balance src-dst-ip     ! better for routed traffic
```
