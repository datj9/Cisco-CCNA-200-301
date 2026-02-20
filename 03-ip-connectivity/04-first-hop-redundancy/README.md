# 3.4 First Hop Redundancy Protocols (FHRP)

## Problem

Hosts use a single default gateway. If that gateway fails, hosts lose connectivity — even if another router exists.

## Solution: FHRP

Create a **virtual IP** (VIP) shared between two routers. Hosts use VIP as default gateway. If active router fails, standby takes over — hosts never change their config.

## HSRP (Hot Standby Router Protocol)

- Cisco proprietary
- Versions: HSRPv1 (IPv4) and HSRPv2 (IPv4 + IPv6)
- One **active** router, one **standby** router
- Virtual IP and Virtual MAC shared between them

### HSRP States
`Initial → Learn → Listen → Speak → Standby → Active`

### Configuration

```bash
! On Router 1 (preferred active)
interface GigabitEthernet0/0
 ip address 192.168.1.2 255.255.255.0
 standby version 2
 standby 1 ip 192.168.1.1          ! virtual IP
 standby 1 priority 110            ! default 100, higher = active
 standby 1 preempt                 ! take back active role when coming back up
 standby 1 authentication md5 key-string MyKey

! On Router 2 (standby)
interface GigabitEthernet0/0
 ip address 192.168.1.3 255.255.255.0
 standby version 2
 standby 1 ip 192.168.1.1
 standby 1 priority 90
 standby 1 preempt
```

### HSRP Tracking

```bash
! If GigabitEthernet0/1 goes down, decrease priority by 20
standby 1 track GigabitEthernet0/1 decrement 20
```

### HSRP Timers

```bash
standby 1 timers 1 3   ! hello=1s, hold=3s (faster failover)
```

### Verify HSRP
```bash
show standby
show standby brief
show standby GigabitEthernet0/0
```

### HSRP Virtual MAC
- HSRPv1: `0000.0c07.acXX` (XX = group number in hex)
- HSRPv2: `0000.0c9f.fXXX` (XXX = group number in hex)

## VRRP (Virtual Router Redundancy Protocol)

- IEEE 802.18B standard (open standard, multivendor)
- **Master** and **Backup** roles (similar to Active/Standby)
- Default priority: 100
- Owner: router with same IP as VIP automatically becomes Master
- Preemption enabled by default

```bash
interface GigabitEthernet0/0
 vrrp 1 ip 192.168.1.1
 vrrp 1 priority 110
```

## GLBP (Gateway Load Balancing Protocol)

- Cisco proprietary
- Provides **load balancing** in addition to redundancy
- One **AVG** (Active Virtual Gateway) assigns virtual MACs
- Multiple **AVF** (Active Virtual Forwarder) — each forwards for some hosts
- Up to 4 forwarders per group

```bash
interface GigabitEthernet0/0
 glbp 1 ip 192.168.1.1
 glbp 1 priority 110
 glbp 1 preempt
 glbp 1 load-balancing round-robin   ! or weighted, host-dependent
```

## Comparison

| Feature | HSRP | VRRP | GLBP |
|---------|------|------|------|
| Standard | Cisco | IEEE | Cisco |
| Load balancing | No | No | Yes |
| Active routers | 1 | 1 | 4 |
| Preempt default | Off | On | Off |
| IPv6 support | HSRPv2 | Yes | Yes |

## Hosts Config

Hosts configure VIP as their default gateway:
```
Default Gateway: 192.168.1.1   (virtual IP — never changes)
```
