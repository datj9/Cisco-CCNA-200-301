# 2.1 VLANs (Virtual Local Area Networks)

## What is a VLAN?

- Logical segmentation of a LAN
- Devices in different VLANs cannot communicate at Layer 2
- Requires Layer 3 routing to communicate between VLANs
- Reduces broadcast domains

## Default VLAN

- VLAN 1 is the default and native VLAN on Cisco switches
- All ports belong to VLAN 1 by default
- Best practice: change native VLAN, don't use VLAN 1 for data

## VLAN Ranges

| Range | Use |
|-------|-----|
| 1 | Default |
| 2–1001 | Normal VLANs (configurable) |
| 1002–1005 | Legacy (FDDI, Token Ring) |
| 1006–4094 | Extended VLANs (requires VTP transparent/off) |

## Access Ports vs Trunk Ports

| | Access Port | Trunk Port |
|-|-------------|------------|
| Carries | Single VLAN | Multiple VLANs |
| Used for | End devices | Switch-to-switch, switch-to-router |
| Tagging | No tag | 802.1Q tag (except native VLAN) |

## Configuration

### Create VLAN and Name It
```bash
Switch(config)# vlan 10
Switch(config-vlan)# name Sales
Switch(config-vlan)# vlan 20
Switch(config-vlan)# name Engineering
```

### Assign Port to VLAN (Access)
```bash
Switch(config)# interface GigabitEthernet0/1
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 10
```

### Configure Voice VLAN
```bash
Switch(config-if)# switchport voice vlan 100
```

### Verify
```bash
show vlan brief
show vlan id 10
show interfaces GigabitEthernet0/1 switchport
```

## Inter-VLAN Routing

VLANs are Layer 2 segments — to route between them, need Layer 3:

### Option 1: Router on a Stick (ROAS)
- One physical link (trunk) from switch to router
- Subinterfaces on router for each VLAN

```bash
# On router
interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0

interface GigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
```

### Option 2: Layer 3 Switch (SVI)
- Switched Virtual Interface on L3 switch

```bash
Switch(config)# ip routing
Switch(config)# interface vlan 10
Switch(config-if)# ip address 192.168.10.1 255.255.255.0
Switch(config-if)# no shutdown
```
