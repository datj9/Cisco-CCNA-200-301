# 1.1 Network Components

## Devices to Know

### Routers
- Operate at Layer 3 (Network)
- Connect different networks / subnets
- Use routing tables to forward packets
- Support WAN interfaces (serial, fiber, etc.)

### Switches
- Operate at Layer 2 (Data Link)
- Forward frames based on MAC address table
- Layer 3 switches also perform routing (inter-VLAN routing)
- Connect devices within a LAN

### Firewalls
- Filter traffic based on rules (ACLs, stateful inspection)
- Can operate at multiple layers
- Types: stateless, stateful, next-generation (NGFW)
- Cisco ASA, Firepower (FTD)

### Access Points (APs)
- Provide wireless connectivity (802.11)
- Can be autonomous (standalone) or lightweight (managed by WLC)
- Connect wireless clients to wired LAN

### Wireless LAN Controllers (WLC)
- Centrally manages lightweight APs
- Handles roaming, configuration, firmware updates
- Uses CAPWAP tunnel between AP and WLC

### Endpoints
- PCs, phones, printers, IoT devices
- Generate and consume network traffic

### Servers
- Provide services: DNS, DHCP, HTTP, file sharing
- Can be physical or virtual

## Network Components in Context

```
Internet
   |
[ISP Modem/Router]
   |
[Firewall]
   |
[Core/Distribution Switch]
   |          |
[Access     [WLC]
 Switch]      |
   |         [AP] ))) wireless clients
[PCs, Servers]
```

## Cisco Device Naming Conventions

| Series | Type |
|--------|------|
| Cisco ISR (1000, 4000) | Integrated Services Routers |
| Cisco Catalyst (9000 series) | Enterprise Switches |
| Cisco Nexus | Data Center Switches |
| Cisco ASA / FTD | Firewalls |
| Cisco Aironet / Catalyst AP | Access Points |
| Cisco 9800 | WLC |

## Key CLI Commands

```bash
# Show connected devices
show cdp neighbors
show lldp neighbors

# Show interfaces
show interfaces
show ip interface brief

# Show version/hardware
show version
```
