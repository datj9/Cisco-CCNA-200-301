# 1.3 Physical Interfaces & Cabling

## Copper Cabling

### UTP (Unshielded Twisted Pair)
- Most common for Ethernet LANs
- Categories:
  | Cat | Speed | Max Distance |
  |-----|-------|-------------|
  | Cat5 | 100 Mbps | 100m |
  | Cat5e | 1 Gbps | 100m |
  | Cat6 | 1 Gbps (10G up to 55m) | 100m |
  | Cat6a | 10 Gbps | 100m |

### Cable Types
- **Straight-through**: Connect different device types (PC to switch, router to switch)
- **Crossover**: Connect same device types (switch to switch, PC to PC)
- **Rollover (console)**: Management access to Cisco devices (RJ-45 to USB/serial)

> Modern Cisco switches support **Auto-MDIX** — automatically detects and adjusts, so cable type usually doesn't matter.

## Fiber Cabling

| Type | Core | Distance | Use Case |
|------|------|----------|----------|
| SMF (Single-Mode) | 9 µm | Up to 100km | WAN, long-haul |
| MMF (Multi-Mode) | 50/62.5 µm | Up to ~500m | Campus/DC |

### Connectors
- **SC** – Subscriber Connector (push-pull)
- **LC** – Lucent Connector (small form factor, common in data centers)
- **ST** – Straight Tip (twist-lock, older)

## Ethernet Standards

| Standard | Speed | Cable |
|----------|-------|-------|
| 10BASE-T | 10 Mbps | Cat3/5 UTP |
| 100BASE-TX | 100 Mbps | Cat5 UTP |
| 1000BASE-T | 1 Gbps | Cat5e/6 UTP |
| 10GBASE-T | 10 Gbps | Cat6a UTP |
| 1000BASE-SX | 1 Gbps | MMF |
| 1000BASE-LX | 1 Gbps | SMF or MMF |
| 10GBASE-SR | 10 Gbps | MMF |
| 10GBASE-LR | 10 Gbps | SMF |

## Interface Speeds & Duplex

- **Half-duplex**: Send OR receive, not both (old hubs)
- **Full-duplex**: Send AND receive simultaneously (switches)
- **Auto-negotiation**: Devices negotiate speed/duplex automatically

### Common Issues
- **Duplex mismatch**: One side full, other half → collisions, slowness
- **Speed mismatch**: Link won't come up or runs at lower speed

## PoE (Power over Ethernet)

| Standard | Power |
|----------|-------|
| 802.3af (PoE) | 15.4W |
| 802.3at (PoE+) | 30W |
| 802.3bt (PoE++) | 60W / 100W |

Used to power APs, IP phones, cameras without separate power cables.

## CLI Commands

```bash
show interfaces GigabitEthernet0/0
show interfaces status
show controllers ethernet-controller
```
