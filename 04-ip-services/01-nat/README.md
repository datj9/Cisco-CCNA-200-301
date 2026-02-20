# 4.1 NAT (Network Address Translation)

## Purpose

Translates private IP addresses to public IP addresses. Allows multiple internal hosts to share one or few public IPs.

## NAT Terminology

| Term | Description |
|------|-------------|
| Inside local | Private IP of internal host |
| Inside global | Public IP representing internal host (after NAT) |
| Outside local | IP of external host as seen from inside |
| Outside global | Actual IP of external host |

## Types of NAT

### Static NAT
- One-to-one mapping: one private IP ↔ one public IP
- Used for servers that need to be reachable from internet

```bash
! Map inside host 192.168.1.10 to public IP 203.0.113.10
ip nat inside source static 192.168.1.10 203.0.113.10

! Define inside/outside interfaces
interface GigabitEthernet0/0
 ip nat inside
interface GigabitEthernet0/1
 ip nat outside
```

### Dynamic NAT
- Pool of public IPs assigned dynamically as needed
- When pool exhausted, new connections fail

```bash
! Define pool of public IPs
ip nat pool MY-POOL 203.0.113.10 203.0.113.20 netmask 255.255.255.0

! Define which internal addresses are translated
access-list 1 permit 192.168.1.0 0.0.0.255

! Enable NAT
ip nat inside source list 1 pool MY-POOL

interface GigabitEthernet0/0
 ip nat inside
interface GigabitEthernet0/1
 ip nat outside
```

### PAT (Port Address Translation) — NAT Overload
- Many private IPs → single public IP (uses port numbers to differentiate)
- Most common type (home/office routers use this)

```bash
! PAT using pool
ip nat inside source list 1 pool MY-POOL overload

! PAT using interface IP (most common for single IP)
ip nat inside source list 1 interface GigabitEthernet0/1 overload

access-list 1 permit 192.168.0.0 0.0.255.255

interface GigabitEthernet0/0
 ip nat inside
interface GigabitEthernet0/1
 ip nat outside
```

## Verification

```bash
show ip nat translations
show ip nat translations verbose
show ip nat statistics

! Clear NAT table
clear ip nat translation *
clear ip nat translation inside 192.168.1.10 outside 8.8.8.8
```

## NAT Translation Table Example

```
Pro  Inside global       Inside local        Outside local       Outside global
tcp  203.0.113.1:1024    192.168.1.10:1024   8.8.8.8:53          8.8.8.8:53
tcp  203.0.113.1:1025    192.168.1.11:1025   8.8.8.8:80          8.8.8.8:80
---  203.0.113.10        192.168.1.20        ---                 ---   (static)
```
