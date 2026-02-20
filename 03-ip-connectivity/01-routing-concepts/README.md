# 3.1 Routing Concepts

## How Routing Works

1. Packet arrives on interface
2. Router checks destination IP
3. Router looks up routing table (longest prefix match)
4. Forwards out appropriate interface (or drops if no match)

## Routing Table

```
Router# show ip route
Codes: C - connected, S - static, R - RIP, O - OSPF,
       B - BGP, D - EIGRP, EX - EIGRP external ...

      10.0.0.0/8 is variably subnetted, 2 subnets, 2 masks
C        10.1.1.0/24 is directly connected, GigabitEthernet0/0
L        10.1.1.1/32 is directly connected, GigabitEthernet0/0
O     192.168.1.0/24 [110/2] via 10.1.1.2, 00:01:15, GigabitEthernet0/0
S*    0.0.0.0/0 [1/0] via 203.0.113.1
```

### Reading a Route Entry
`O  192.168.1.0/24 [110/2] via 10.1.1.2, 00:01:15, GigabitEthernet0/0`

| Field | Value | Meaning |
|-------|-------|---------|
| `O` | O | Source = OSPF |
| `192.168.1.0/24` | Network/Mask | Destination |
| `[110/2]` | AD/Metric | AD=110, cost=2 |
| `via 10.1.1.2` | Next-hop IP | |
| `00:01:15` | Age | How long since learned |
| `GigabitEthernet0/0` | Exit interface | |

### Route Types
- **C** – Directly connected network
- **L** – Local (exact IP of the interface — /32)
- **S** – Static
- **O** – OSPF
- **D** – EIGRP
- **R** – RIP
- **B** – BGP
- **S*** – Default static route

## Connected Routes

Added automatically when:
- Interface has an IP address configured
- Interface is in `up/up` state

```bash
interface GigabitEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
```

This adds two routes:
- `C 192.168.1.0/24` – connected network
- `L 192.168.1.1/32` – local host route

## Forwarding Decision

```
Packet to 192.168.1.50
       |
Check routing table:
   192.168.1.0/24 via Gi0/0  ← longest match
   192.168.0.0/16 via Gi0/1
   0.0.0.0/0 via 10.0.0.1     ← default (last resort)
       |
Forward out Gi0/0
```

If no match → packet dropped, ICMP "Destination Unreachable" sent back

## Routing Protocol Types

### Distance Vector
- Shares routing table with neighbors
- Routes based on hop count or metric
- Examples: RIP (hop count), EIGRP (composite metric)
- Slower convergence (Bellman-Ford algorithm)

### Link State
- Shares link state info with all routers in area
- Each router builds complete topology map (Dijkstra's SPF)
- Examples: OSPF, IS-IS
- Faster convergence, more CPU/memory

### Path Vector
- BGP (used for internet routing between ASes)
- Makes routing decisions based on paths, policies, rules

## CEF (Cisco Express Forwarding)

- Hardware-based forwarding (FIB + Adjacency table)
- Avoids process-switching overhead
- Default on modern Cisco devices
