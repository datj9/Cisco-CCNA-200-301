# Module 3: IP Connectivity (25%)

## Topics

1. [Routing Concepts](./01-routing-concepts/README.md)
2. [Static Routing](./02-static-routing/README.md)
3. [OSPF](./03-ospf/README.md)
4. [First Hop Redundancy (FHRP)](./04-first-hop-redundancy/README.md)

## Key Objectives

- Interpret routing table components (routing protocols, AD, metric, next-hop, timestamps)
- Determine how a router makes forwarding decisions (longest prefix match)
- Configure and verify IPv4 and IPv6 static routes
- Configure and verify single-area OSPFv2
- Describe the purpose and operation of FHRPs (HSRP)

## Routing Table Fundamentals

### Administrative Distance (AD)
Lower AD = more trusted (preferred) route.

| Source | AD |
|--------|-----|
| Connected | 0 |
| Static | 1 |
| EIGRP summary | 5 |
| BGP (external) | 20 |
| EIGRP (internal) | 90 |
| IGRP | 100 |
| OSPF | 110 |
| IS-IS | 115 |
| RIP | 120 |
| Unknown/Unusable | 255 |

### Longest Prefix Match
Router chooses the most specific (longest prefix) matching route.

Example: Packet to `192.168.1.5`
- Route 1: `192.168.0.0/16` → match
- Route 2: `192.168.1.0/24` → match (more specific, **chosen**)
- Route 3: `192.168.1.4/30` → match (most specific, **chosen**)

## Study Checklist

- [ ] Read and interpret a routing table
- [ ] Configure IPv4 static routes (default, host, floating)
- [ ] Configure IPv6 static routes
- [ ] Configure OSPFv2 single area
- [ ] Verify OSPF neighbor adjacency
- [ ] Understand OSPF DR/BDR election
- [ ] Configure HSRP for gateway redundancy
