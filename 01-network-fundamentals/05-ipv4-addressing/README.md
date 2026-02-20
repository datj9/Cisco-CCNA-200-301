# 1.5 IPv4 Addressing & Subnetting

## IP Address Structure

- 32-bit address, written in dotted decimal: `192.168.1.1`
- Two parts: **Network** portion + **Host** portion
- Subnet mask defines the boundary

## Address Classes (Legacy)

| Class | First Octet | Default Mask | Use |
|-------|-------------|--------------|-----|
| A | 1–126 | /8 (255.0.0.0) | Large networks |
| B | 128–191 | /16 (255.255.0.0) | Medium networks |
| C | 192–223 | /24 (255.255.255.0) | Small networks |
| D | 224–239 | N/A | Multicast |
| E | 240–255 | N/A | Reserved/Experimental |

> `127.x.x.x` = Loopback (reserved)

## Private IP Ranges (RFC 1918)

| Range | CIDR |
|-------|------|
| 10.0.0.0 – 10.255.255.255 | 10.0.0.0/8 |
| 172.16.0.0 – 172.31.255.255 | 172.16.0.0/12 |
| 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 |

## Subnetting

### Key Formula
- **Number of subnets** = 2^(borrowed bits)
- **Hosts per subnet** = 2^(host bits) - 2
  - Subtract 2 for network address and broadcast

### CIDR to Subnet Mask Table

| CIDR | Mask | Hosts | Increment |
|------|------|-------|-----------|
| /24 | 255.255.255.0 | 254 | 256 |
| /25 | 255.255.255.128 | 126 | 128 |
| /26 | 255.255.255.192 | 62 | 64 |
| /27 | 255.255.255.224 | 30 | 32 |
| /28 | 255.255.255.240 | 14 | 16 |
| /29 | 255.255.255.248 | 6 | 8 |
| /30 | 255.255.255.252 | 2 | 4 |

### Subnetting Example

**Given:** 192.168.1.0/24, need 4 subnets

- Borrow 2 bits from host → /26
- Each subnet: 64 addresses, 62 usable hosts
- Subnets:
  - 192.168.1.0/26   (hosts: .1–.62, broadcast: .63)
  - 192.168.1.64/26  (hosts: .65–.126, broadcast: .127)
  - 192.168.1.128/26 (hosts: .129–.190, broadcast: .191)
  - 192.168.1.192/26 (hosts: .193–.254, broadcast: .255)

### Quick Subnetting Method
1. Find the interesting octet (where mask isn't 0 or 255)
2. Block size = 256 - interesting octet value
3. Subnets start at multiples of block size

## Special Addresses

| Address | Purpose |
|---------|---------|
| 0.0.0.0 | Unspecified / default route |
| 127.0.0.1 | Loopback |
| 169.254.x.x | APIPA (link-local, no DHCP) |
| 255.255.255.255 | Limited broadcast |
| x.x.x.255 | Directed broadcast (end of subnet) |

## CLI Commands

```bash
# Show IP addresses
show ip interface brief
show interfaces

# Assign IP to interface
interface GigabitEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown

# Verify connectivity
ping 192.168.1.2
traceroute 192.168.1.2
```

## Practice Problems

1. How many /27 subnets fit in 192.168.10.0/24?
2. What is the network address of 10.1.2.130/28?
3. A host is 172.16.45.200/22 — what is the broadcast address?
