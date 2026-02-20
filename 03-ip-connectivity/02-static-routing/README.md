# 3.2 Static Routing

## What is Static Routing?

- Manually configured routes
- AD = 1 (very trusted)
- No overhead (no protocol traffic)
- No automatic updates — must manually update on topology changes

## Static Route Syntax

```bash
ip route [destination-network] [subnet-mask] [next-hop-IP | exit-interface] [AD]
```

## Types of Static Routes

### Standard Static Route
```bash
ip route 192.168.2.0 255.255.255.0 10.0.0.2
ip route 192.168.2.0 255.255.255.0 GigabitEthernet0/1     ! exit interface
ip route 192.168.2.0 255.255.255.0 GigabitEthernet0/1 10.0.0.2  ! both (recommended)
```

> Use **both** next-hop IP and exit interface for point-to-point links — avoids unnecessary ARP.

### Default Route
```bash
ip route 0.0.0.0 0.0.0.0 10.0.0.1      ! via next-hop
ip route 0.0.0.0 0.0.0.0 GigabitEthernet0/0  ! via interface (usually WAN)
```

- Matches ANY destination not in routing table
- "Gateway of last resort"
- Verified in routing table as `S*`

### Host Route
```bash
ip route 192.168.1.100 255.255.255.255 10.0.0.2   ! /32 = specific host
```

### Summary Route
```bash
! Instead of four /24 routes, use one /22:
ip route 192.168.0.0 255.255.252.0 10.0.0.2
```

### Floating Static Route
```bash
! AD of 5 = only used if primary OSPF (AD 110) route fails
ip route 192.168.2.0 255.255.255.0 10.0.0.2 5
```

## IPv6 Static Routes

```bash
! Enable IPv6 routing first
ipv6 unicast-routing

! Static route
ipv6 route 2001:db8:2::/64 2001:db8:12::2

! Default route
ipv6 route ::/0 2001:db8:12::1

! Link-local next-hop (must specify exit interface)
ipv6 route 2001:db8:2::/64 GigabitEthernet0/0 FE80::2
```

## Verification

```bash
show ip route
show ip route static
show ip route 192.168.2.0

! Test reachability
ping 192.168.2.1
traceroute 192.168.2.1

! IPv6
show ipv6 route
show ipv6 route static
```

## Recursive vs Non-Recursive Routes

- **Recursive**: next-hop IP → router must look up that IP in routing table
  `ip route 10.0.2.0/24 via 10.0.1.2` → router looks up 10.0.1.2
- **Non-recursive (directly attached)**: exit interface specified
  `ip route 10.0.2.0/24 Gi0/0` → no lookup needed
- **Fully specified**: both IP and interface → most efficient
