# 5.2 Access Control Lists (ACLs)

## Purpose

Filter traffic on router interfaces. Process packets top-down — first match wins.
**Implicit deny all** at the end of every ACL.

## ACL Types

### Standard ACL
- Matches: **source IP only**
- Numbers: 1–99, 1300–1999
- Place **close to destination**

### Extended ACL
- Matches: source IP, destination IP, protocol, ports
- Numbers: 100–199, 2000–2699
- Place **close to source** (to block traffic early)

## Wildcard Masks

Inverse of subnet mask. `0` = must match, `1` = ignore.

| Subnet Mask | Wildcard |
|-------------|---------|
| 255.255.255.255 | 0.0.0.0 (match exact host) |
| 255.255.255.0 | 0.0.0.255 (match /24 network) |
| 255.255.0.0 | 0.0.255.255 (match /16 network) |
| 0.0.0.0 | 255.255.255.255 (match any) |

Shortcuts:
- `host 10.1.1.1` = `10.1.1.1 0.0.0.0`
- `any` = `0.0.0.0 255.255.255.255`

## Standard ACL Configuration

```bash
! Numbered standard ACL
access-list 10 permit 192.168.1.0 0.0.0.255
access-list 10 deny any

! Named standard ACL (preferred — more descriptive)
ip access-list standard BLOCK-HOST
 deny host 10.0.0.50
 permit any

! Apply to interface
interface GigabitEthernet0/0
 ip access-group 10 in       ! filter inbound traffic
 ip access-group BLOCK-HOST out   ! filter outbound traffic
```

## Extended ACL Configuration

```bash
! Numbered extended
access-list 100 permit tcp 192.168.1.0 0.0.0.255 any eq 80
access-list 100 permit tcp 192.168.1.0 0.0.0.255 any eq 443
access-list 100 deny ip any any

! Named extended (preferred)
ip access-list extended WEB-FILTER
 remark Allow HTTP and HTTPS from LAN
 permit tcp 192.168.1.0 0.0.0.255 any eq 80
 permit tcp 192.168.1.0 0.0.0.255 any eq 443
 permit icmp 192.168.1.0 0.0.0.255 any
 deny ip any any log

interface GigabitEthernet0/0
 ip access-group WEB-FILTER in
```

### Common Protocol Keywords
```bash
permit tcp ...     ! TCP traffic
permit udp ...     ! UDP traffic
permit icmp ...    ! Ping, traceroute
permit ip ...      ! Any IP protocol
eq 80              ! equal to port 80
gt 1023            ! greater than 1023
lt 1024            ! less than 1024
range 80 443       ! ports 80 through 443
```

## ACL on VTY Lines (restrict SSH access)

```bash
ip access-list standard SSH-ACCESS
 permit 10.0.0.0 0.0.0.255
 deny any

line vty 0 15
 access-class SSH-ACCESS in
```

## Verification

```bash
show access-lists
show access-lists 100
show ip interface GigabitEthernet0/0   ! shows applied ACLs
show running-config | include access

! Clear ACL counters
clear ip access-list counters
```

## ACL Best Practices

1. Place standard ACLs close to destination
2. Place extended ACLs close to source
3. Most specific entries at the top
4. Always end with explicit `deny any` and `log` for visibility
5. Only one ACL per interface per direction
6. Test before applying in production
