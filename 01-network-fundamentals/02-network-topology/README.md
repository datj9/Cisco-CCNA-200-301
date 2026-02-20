# 1.2 Network Topology Architectures

## Enterprise LAN Topologies

### 2-Tier (Collapsed Core)
- Access layer + Distribution/Core (combined)
- Used in smaller networks
- Distribution switches connect access switches and provide routing

```
[Distribution/Core Switches] <-- redundant links
        |         |
  [Access]    [Access]
  Switch      Switch
```

### 3-Tier (Hierarchical)
- Access → Distribution → Core
- Access: connects end devices
- Distribution: aggregation, policies, inter-VLAN routing
- Core: high-speed backbone, no policies

```
         [Core]
        /      \
  [Dist]        [Dist]
  /    \        /    \
[Acc] [Acc]  [Acc] [Acc]
```

### Spine-Leaf (Data Center)
- Every leaf connects to every spine
- Consistent low-latency east-west traffic
- Scalable: add spines for bandwidth, add leafs for ports

```
[Spine1] -- [Spine2]
  | X |       | X |
[Leaf][Leaf][Leaf][Leaf]
  |    |    |    |
[Servers / VMs]
```

## WAN Topologies

| Type | Description |
|------|-------------|
| Point-to-Point | Direct link between two sites |
| Hub-and-Spoke | Central hub, branch spokes |
| Full Mesh | Every site connects to every site |
| Partial Mesh | Some redundant paths |
| Dual-homed | Site connects to two ISPs |

## SOHO (Small Office / Home Office)
- Single router/switch combo (often ISP-provided)
- Usually: modem → router → switch/AP → clients
- NAT to share single public IP

## On-Premises vs Cloud

| | On-Premises | Cloud |
|-|-------------|-------|
| Hardware | You own it | Provider owns it |
| Cost | CapEx (upfront) | OpEx (monthly) |
| Control | Full control | Limited control |
| Scalability | Manual, slower | Rapid, elastic |
| Examples | Your own DC | AWS, Azure, GCP |

## Cloud Service Models

- **IaaS** – Infrastructure as a Service: VMs, networking (you manage OS up)
- **PaaS** – Platform as a Service: managed runtime (you manage app/data)
- **SaaS** – Software as a Service: fully managed app (just use it)
