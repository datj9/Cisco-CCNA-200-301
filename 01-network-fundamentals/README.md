# Module 1: Network Fundamentals (20%)

## Topics

1. [Network Components](./01-network-components/README.md)
2. [Network Topology Architectures](./02-network-topology/README.md)
3. [Physical Interfaces & Cabling](./03-physical-interfaces/README.md)
4. [TCP/IP & OSI Model](./04-tcpip-osi-model/README.md)
5. [IPv4 Addressing & Subnetting](./05-ipv4-addressing/README.md)
6. [IPv6 Addressing](./06-ipv6-addressing/README.md)
7. [Wireless Concepts](./07-wireless-concepts/README.md)
8. [Virtualization & Cloud](./08-virtualization-cloud/README.md)

## Key Objectives

- Identify and describe functions of network components (routers, switches, firewalls, APs, WLCs)
- Describe characteristics of network topology architectures (2-tier, 3-tier, spine-leaf, WAN, SOHO, on-premise vs. cloud)
- Compare physical interface types and cabling standards
- Understand OSI and TCP/IP models and the role of each layer
- Configure and verify IPv4 addressing and subnetting
- Configure and verify IPv6 addressing and prefix
- Understand wireless principles (non-overlapping channels, SSID, RF)
- Describe virtualization concepts (server, network, cloud service models)

## OSI Model Cheat Sheet

| Layer | Name         | PDU    | Protocols / Devices           |
|-------|--------------|--------|-------------------------------|
| 7     | Application  | Data   | HTTP, FTP, DNS, DHCP, SNMP   |
| 6     | Presentation | Data   | SSL/TLS, JPEG, ASCII          |
| 5     | Session      | Data   | NetBIOS, RPC                  |
| 4     | Transport    | Segment| TCP, UDP                      |
| 3     | Network      | Packet | IP, ICMP, OSPF — Routers     |
| 2     | Data Link    | Frame  | Ethernet, 802.11 — Switches  |
| 1     | Physical     | Bits   | Cables, hubs, repeaters       |

**Mnemonic (top-down):** All People Seem To Need Data Processing

## TCP vs UDP

| Feature | TCP | UDP |
|---------|-----|-----|
| Connection | Connection-oriented | Connectionless |
| Reliability | Reliable (ACK) | Unreliable |
| Order | Ordered delivery | No ordering |
| Speed | Slower | Faster |
| Use cases | HTTP, FTP, SSH | DNS, DHCP, VoIP, TFTP |

## Study Checklist

- [ ] Identify all network devices and their functions
- [ ] Describe 2-tier vs 3-tier vs spine-leaf architectures
- [ ] Explain each OSI layer with examples
- [ ] Calculate subnets from a /24, /16, /8 block
- [ ] Convert between binary and decimal for IP addresses
- [ ] Identify IPv6 address types (global unicast, link-local, multicast)
- [ ] Know 802.11 wireless standards (a/b/g/n/ac/ax)
