# 1.4 TCP/IP & OSI Model

## OSI Model (7 Layers)

| Layer | Name         | Function                                      | Examples                    |
|-------|--------------|-----------------------------------------------|-----------------------------|
| 7     | Application  | Interface between network and applications    | HTTP, FTP, DNS, SMTP, DHCP  |
| 6     | Presentation | Formatting, encryption, compression           | SSL/TLS, JPEG, ASCII, MPEG  |
| 5     | Session      | Establish, manage, terminate sessions         | NetBIOS, RPC, PPTP           |
| 4     | Transport    | End-to-end delivery, segmentation             | TCP, UDP                    |
| 3     | Network      | Logical addressing, routing                   | IP, ICMP, OSPF, EIGRP       |
| 2     | Data Link    | Physical addressing, framing, error detection | Ethernet, 802.11, PPP       |
| 1     | Physical     | Bit transmission over medium                  | Cables, hubs, NICs, repeaters|

## TCP/IP Model (4 Layers)

| TCP/IP Layer     | Maps to OSI         |
|------------------|---------------------|
| Application      | 7 + 6 + 5           |
| Transport        | 4                   |
| Internet         | 3                   |
| Network Access   | 2 + 1               |

## TCP (Transmission Control Protocol)

### Three-Way Handshake
```
Client          Server
  |---SYN-------->|
  |<--SYN-ACK-----|
  |---ACK-------->|
  (connection established)
```

### Four-Way Teardown
```
Client          Server
  |---FIN-------->|
  |<--ACK---------|
  |<--FIN---------|
  |---ACK-------->|
```

### TCP Features
- Sequencing and acknowledgment
- Flow control (sliding window)
- Congestion control
- Reliable, ordered delivery

### Well-Known TCP Ports
| Port | Protocol |
|------|----------|
| 20/21 | FTP (data/control) |
| 22 | SSH |
| 23 | Telnet |
| 25 | SMTP |
| 80 | HTTP |
| 443 | HTTPS |
| 110 | POP3 |
| 143 | IMAP |

## UDP (User Datagram Protocol)

- Connectionless, no handshake
- No reliability, no ordering
- Lower overhead, faster

### Well-Known UDP Ports
| Port | Protocol |
|------|----------|
| 53 | DNS |
| 67/68 | DHCP |
| 69 | TFTP |
| 123 | NTP |
| 161/162 | SNMP |

## Encapsulation / De-encapsulation

```
Application Data
  → [Transport] adds TCP/UDP header    → Segment
  → [Network]   adds IP header         → Packet
  → [Data Link] adds Ethernet header+trailer → Frame
  → [Physical]  converts to bits       → Bits
```

## Key Concepts

### MTU (Maximum Transmission Unit)
- Default Ethernet MTU: **1500 bytes**
- Jumbo frames: 9000 bytes (data center use)

### Port Numbers
- Well-known: 0–1023
- Registered: 1024–49151
- Dynamic/Ephemeral: 49152–65535
