# 2.3 Layer 2 Discovery (CDP & LLDP)

## CDP (Cisco Discovery Protocol)

- Cisco proprietary Layer 2 protocol
- Enabled by default on Cisco devices
- Discovers directly connected Cisco neighbors
- Sends hello every 60 seconds, hold-time 180 seconds

### CDP Commands
```bash
# Show all CDP neighbors
show cdp neighbors

# Show detailed info (IP address, IOS version, etc.)
show cdp neighbors detail

# Show CDP info for specific interface
show cdp entry R1

# Show CDP status
show cdp
show cdp interface

# Disable CDP globally
no cdp run

# Disable CDP on interface (security best practice on edge ports)
interface GigabitEthernet0/1
 no cdp enable
```

### CDP Output Fields
- **Device ID** – hostname of neighbor
- **Local Interface** – your interface connected to neighbor
- **Holdtime** – time until entry expires
- **Capability** – R (Router), S (Switch), etc.
- **Platform** – device model
- **Port ID** – neighbor's interface

## LLDP (Link Layer Discovery Protocol)

- IEEE 802.1AB standard (vendor-neutral)
- Not enabled by default on Cisco devices
- Works with non-Cisco devices
- Sends hello every 30 seconds, hold-time 120 seconds

### LLDP Commands
```bash
# Enable LLDP globally
lldp run

# Disable transmit/receive on interface
interface GigabitEthernet0/1
 no lldp transmit
 no lldp receive

# Show LLDP neighbors
show lldp neighbors
show lldp neighbors detail
show lldp

# Show LLDP neighbor for specific device
show lldp entry *
```

## CDP vs LLDP

| Feature | CDP | LLDP |
|---------|-----|------|
| Standard | Cisco proprietary | IEEE 802.1AB |
| Enabled by default | Yes | No (Cisco) |
| Multivendor support | No | Yes |
| Hello interval | 60s | 30s |
| Hold time | 180s | 120s |

## Security Considerations

- Disable CDP/LLDP on user-facing ports (prevents topology leakage)
- Leave enabled on uplinks for troubleshooting

```bash
! Disable on user-facing interfaces
interface range GigabitEthernet0/1 - 24
 no cdp enable
 no lldp transmit
 no lldp receive
```
