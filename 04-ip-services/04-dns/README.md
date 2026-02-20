# 4.4 DNS (Domain Name System)

## Purpose

Translates hostnames to IP addresses (and vice versa).
Port: **UDP/TCP 53**

## DNS Resolution Process

```
Client                DNS Resolver         Root/Auth DNS
  |--query: www.cisco.com-->|
  |                         |---query: .com NS?--->|
  |                         |<--NS: a.gtld-servers--|
  |                         |---query: cisco.com?-->|
  |                         |<--A: 72.163.4.185-----|
  |<--A: 72.163.4.185-------|
```

## DNS Record Types

| Type | Purpose | Example |
|------|---------|---------|
| A | IPv4 address | www → 192.168.1.10 |
| AAAA | IPv6 address | www → 2001:db8::1 |
| CNAME | Alias | mail → mailserver.company.com |
| MX | Mail server | company.com → mail.company.com |
| NS | Name server | company.com → ns1.company.com |
| PTR | Reverse lookup | 10.1.168.192.in-addr.arpa → server |
| SOA | Start of authority | Zone info |
| TXT | Text records | SPF, DKIM |

## Cisco Router DNS Configuration

### Configure DNS Server (for router itself)
```bash
! Tell router which DNS server to use
ip name-server 8.8.8.8 8.8.4.4

! Enable DNS lookups (on by default)
ip domain-lookup

! Set domain name for unqualified hostnames
ip domain-name company.local

! Test
Router# ping www.cisco.com
```

### Router as DNS Server (basic)
```bash
ip dns server

! Static host mapping
ip host Server1 192.168.1.100
ip host PC1 192.168.1.50
```

### Disable DNS Lookup (to avoid delays on mistyped commands)
```bash
no ip domain-lookup
```

## Troubleshooting

```bash
! View DNS cache
show hosts

! Clear DNS cache
clear host *

! Debug DNS
debug ip dns
```
