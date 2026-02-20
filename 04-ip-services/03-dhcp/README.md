# 4.3 DHCP (Dynamic Host Configuration Protocol)

## Purpose

Automatically assigns IP configuration to clients:
- IP address
- Subnet mask
- Default gateway
- DNS server
- Lease time

Port: **UDP 67** (server), **UDP 68** (client)

## DORA Process

```
Client                    Server
  |---DISCOVER (broadcast)-->|   "I need an IP"
  |<--OFFER (broadcast)------|   "Here, take 192.168.1.10"
  |---REQUEST (broadcast)--->|   "I'll take 192.168.1.10"
  |<--ACK (broadcast)--------|   "It's yours for 24 hours"
```

## Router as DHCP Server

```bash
! Exclude addresses for static assignment (routers, servers)
ip dhcp excluded-address 192.168.1.1 192.168.1.10

! Create DHCP pool
ip dhcp pool LAN-POOL
 network 192.168.1.0 255.255.255.0   ! network to serve
 default-router 192.168.1.1          ! gateway
 dns-server 8.8.8.8 8.8.4.4         ! DNS servers
 domain-name company.local
 lease 1 0 0                         ! 1 day, 0 hours, 0 minutes

! Verify
show ip dhcp pool
show ip dhcp binding
show ip dhcp conflict
show ip dhcp server statistics
```

## DHCP Relay (ip helper-address)

When clients and server are on different subnets, the router relays DHCP broadcasts as unicast to the server.

```bash
! On router interface facing clients
interface GigabitEthernet0/0
 ip helper-address 10.0.0.100    ! IP of DHCP server

! helper-address also relays: TFTP, DNS, BOOTP, NTP, TACACS
```

## Router as DHCP Client

```bash
interface GigabitEthernet0/0
 ip address dhcp       ! get IP from DHCP
 no shutdown
```

## DHCPv6

### Stateless DHCPv6 (SLAAC + DHCPv6 for options)
```bash
ipv6 dhcp pool IPv6-POOL
 dns-server 2001:4860:4860::8888
 domain-name company.local

interface GigabitEthernet0/0
 ipv6 dhcp server IPv6-POOL
 ipv6 nd other-config-flag    ! tell clients to use DHCPv6 for options
```

### Stateful DHCPv6 (full address assignment)
```bash
ipv6 dhcp pool IPv6-POOL
 address prefix 2001:db8:1::/64
 dns-server 2001:4860:4860::8888

interface GigabitEthernet0/0
 ipv6 dhcp server IPv6-POOL
 ipv6 nd managed-config-flag  ! tell clients to get IP from DHCPv6
```
