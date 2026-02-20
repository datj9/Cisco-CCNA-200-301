# 3.3 OSPF (Open Shortest Path First)

## Overview

- Link-state routing protocol (IEEE standard)
- AD = 110
- Metric = cost (based on bandwidth: `10^8 / bandwidth`)
- Uses Dijkstra's SPF algorithm
- Supports VLSM, CIDR, authentication
- Groups routers into areas (Area 0 = backbone)

## OSPF Packet Types

| Type | Name | Purpose |
|------|------|---------|
| 1 | Hello | Discover/maintain neighbors |
| 2 | DBD (Database Description) | Summarize LSDB |
| 3 | LSR (Link State Request) | Request specific LSAs |
| 4 | LSU (Link State Update) | Send LSAs |
| 5 | LSAck | Acknowledge LSUs |

## OSPF Neighbor States

```
Down → Init → 2-Way → ExStart → Exchange → Loading → Full
```

- **2-Way**: Seen each other's Hello, basic neighbor
- **ExStart**: Establish master/slave for DBD exchange
- **Exchange**: Exchanging DBD packets
- **Loading**: Requesting missing LSAs
- **Full**: LSDB synchronized — neighbor is fully adjacent

## Hello Packet & Neighbor Requirements

For adjacency to form, these must match:
- Area ID
- Authentication
- Hello/Dead intervals
- Subnet
- Stub flag (MTU optional)

Default timers:
- Broadcast/point-to-point: Hello 10s, Dead 40s
- NBMA: Hello 30s, Dead 120s

## DR/BDR Election (Multi-access networks)

On Ethernet (broadcast), OSPF elects:
- **DR** (Designated Router) — all others form full adjacency with DR
- **BDR** (Backup DR) — takes over if DR fails
- Other routers = **DROther** — form 2-way adjacency with each other

### Election Process
1. Highest **OSPF priority** wins (default: 1, range 0–255)
2. Priority 0 = never becomes DR/BDR
3. Tie: highest **Router ID** wins

### Router ID
Priority: manually configured > highest loopback IP > highest active interface IP

## Configuration (OSPFv2 — Single Area)

### Basic Setup
```bash
! Enable OSPF process (process ID local significance only)
router ospf 1

! Set Router ID manually (recommended)
router-id 1.1.1.1

! Advertise networks (legacy method)
network 192.168.1.0 0.0.0.255 area 0   ! wildcard mask = inverse of subnet mask
network 10.0.0.0 0.0.0.3 area 0

! Interface method (preferred — more precise)
interface GigabitEthernet0/0
 ip ospf 1 area 0
```

### Passive Interface (no OSPF hellos sent)
```bash
router ospf 1
 passive-interface GigabitEthernet0/1   ! specific
 passive-interface default              ! all by default
 no passive-interface GigabitEthernet0/0  ! then enable specific
```

### Default Route Redistribution
```bash
router ospf 1
 default-information originate          ! only if default route exists
 default-information originate always   ! even without default route
```

### Loopback Interface (for stable Router ID)
```bash
interface Loopback0
 ip address 1.1.1.1 255.255.255.255
```

## Cost Manipulation

```bash
! Change reference bandwidth (do on ALL routers)
router ospf 1
 auto-cost reference-bandwidth 10000   ! 10 Gbps reference

! Set cost manually on interface
interface GigabitEthernet0/0
 ip ospf cost 100

! Change bandwidth (affects cost calculation)
interface GigabitEthernet0/0
 bandwidth 100000   ! in kbps
```

## Verification

```bash
show ip ospf
show ip ospf neighbor
show ip ospf neighbor detail
show ip ospf database
show ip ospf interface GigabitEthernet0/0
show ip route ospf
debug ip ospf events   ! (use carefully in production)
```

## OSPFv3 (IPv6)

```bash
ipv6 unicast-routing
ipv6 router ospf 1
 router-id 1.1.1.1

interface GigabitEthernet0/0
 ipv6 ospf 1 area 0
```

## OSPF Cost Table

| Bandwidth | Cost |
|-----------|------|
| 10 Mbps | 10 |
| 100 Mbps | 1 |
| 1 Gbps | 1 (same as 100M without tuning!) |
| 10 Gbps | 1 |

> Always set `auto-cost reference-bandwidth` to match your fastest link.
