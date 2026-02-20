# 1.6 IPv6 Addressing

## Why IPv6?
- IPv4 exhaustion (~4.3 billion addresses)
- IPv6: 128-bit = 340 undecillion addresses
- No broadcast (uses multicast instead)
- Built-in IPsec, simplified header

## Address Format

- 128 bits, written as 8 groups of 4 hex digits
- Example: `2001:0db8:85a3:0000:0000:8a2e:0370:7334`

### Compression Rules
1. **Leading zeros** in a group can be omitted:
   `2001:0db8` → `2001:db8`
2. **Consecutive all-zero groups** can be replaced with `::` (once only):
   `2001:db8:0:0:0:0:0:1` → `2001:db8::1`

## Address Types

### Global Unicast (GUA)
- Routable on the public internet
- Starts with `2000::/3` (currently `2001:`, `2002:`, etc.)
- Like a public IPv4 address

### Link-Local (LLA)
- Starts with `FE80::/10`
- Automatically assigned on every IPv6-enabled interface
- Not routable, only valid on local link
- Used for neighbor discovery and routing protocols

### Unique Local
- Starts with `FC00::/7` (commonly `FD00::/8`)
- Like private IPv4 (RFC 1918)
- Not routable on internet

### Loopback
- `::1/128` (equivalent to 127.0.0.1)

### Multicast
- Starts with `FF00::/8`
- Replaces broadcast

| Multicast Address | Scope |
|-------------------|-------|
| FF02::1 | All nodes (link-local) |
| FF02::2 | All routers (link-local) |
| FF02::5 | OSPF routers |
| FF02::6 | OSPF DR/BDR |

## EUI-64 Interface ID

Generates the 64-bit host portion from the MAC address:
1. Take 48-bit MAC: `AA:BB:CC:DD:EE:FF`
2. Insert `FFFE` in the middle: `AABB:CCFF:FEDD:EEFF`
3. Flip 7th bit: `A8BB:CCFF:FEDD:EEFF`

## IPv6 Address Configuration

### Manual (Static)
```bash
interface GigabitEthernet0/0
 ipv6 address 2001:db8:1::1/64
 no shutdown
```

### SLAAC (Stateless Address Autoconfiguration)
- Host generates its own address using prefix from Router Advertisement (RA)
- No DHCP server needed

### DHCPv6
- Stateful: server assigns full address
- Stateless: server provides DNS/other info, SLAAC provides address

## NDP (Neighbor Discovery Protocol)
Replaces ARP in IPv6. Uses ICMPv6.

| Message | Purpose | IPv4 Equivalent |
|---------|---------|-----------------|
| RS (Router Solicitation) | Find routers | — |
| RA (Router Advertisement) | Router announces prefix | — |
| NS (Neighbor Solicitation) | Find MAC for IP | ARP Request |
| NA (Neighbor Advertisement) | Reply with MAC | ARP Reply |

## CLI Commands

```bash
# Show IPv6 addresses
show ipv6 interface brief
show ipv6 interface GigabitEthernet0/0

# Verify connectivity
ping ipv6 2001:db8::1
traceroute ipv6 2001:db8::1

# Show neighbor table (like ARP)
show ipv6 neighbors

# Enable IPv6 routing
ipv6 unicast-routing
```
