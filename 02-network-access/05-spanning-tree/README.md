# 2.5 Spanning Tree Protocol (STP)

## Purpose

Prevents Layer 2 loops in redundant switch topologies by blocking redundant paths.
Without STP: broadcast storms, MAC table instability, multiple frame copies.

## STP Variants

| Version | Standard | Convergence | VLANs |
|---------|----------|-------------|-------|
| STP (802.1D) | IEEE | 30–50 sec | Single tree |
| PVST+ | Cisco | 30–50 sec | Per-VLAN |
| RSTP (802.1w) | IEEE | ~1-6 sec | Single tree |
| Rapid PVST+ | Cisco | ~1-6 sec | Per-VLAN |
| MSTP (802.1s) | IEEE | ~1-6 sec | Multiple instances |

> Cisco default: **Rapid PVST+**

## STP Process

### 1. Root Bridge Election
- Lowest **Bridge ID** wins
- Bridge ID = Priority (2 bytes) + MAC address (6 bytes)
- Default priority: **32768** (+ VLAN ID in PVST+)
- Ties broken by lowest MAC address

```bash
! Force a switch to be root
spanning-tree vlan 10 priority 4096
! or use macro
spanning-tree vlan 10 root primary    ! sets to 24576 or lower
spanning-tree vlan 10 root secondary  ! sets to 28672
```

### 2. Root Port Selection (non-root switches)
Each non-root switch selects one root port — best path to root.
Best path = lowest cost:

| Speed | STP Cost |
|-------|----------|
| 10 Mbps | 100 |
| 100 Mbps | 19 |
| 1 Gbps | 4 |
| 10 Gbps | 2 |

Tiebreakers: lowest upstream bridge ID → lowest upstream port ID

### 3. Designated Port Selection
- Each segment has one designated port (on root bridge or best-path switch)
- All other ports = non-designated (blocked)

## STP Port States (Classic STP)

| State | Duration | Forwards? | Learns MACs? |
|-------|----------|-----------|--------------|
| Blocking | 20s | No | No |
| Listening | 15s | No | No |
| Learning | 15s | No | Yes |
| Forwarding | — | Yes | Yes |
| Disabled | — | No | No |

Total: up to 50 seconds to converge.

## RSTP Port States & Roles

| RSTP State | Classic Equivalent |
|------------|--------------------|
| Discarding | Blocking + Listening |
| Learning | Learning |
| Forwarding | Forwarding |

RSTP converges in seconds using proposal/agreement mechanism.

## STP Enhancements

### PortFast
- Skips Listening/Learning — immediately goes to Forwarding
- Only for access ports connected to end devices (not switches)
```bash
interface GigabitEthernet0/1
 spanning-tree portfast
! or globally for all access ports
spanning-tree portfast default
```

### BPDU Guard
- Disables port if a BPDU is received (protects against rogue switches)
- Usually paired with PortFast
```bash
interface GigabitEthernet0/1
 spanning-tree bpduguard enable
! or globally on PortFast ports
spanning-tree portfast bpduguard default
```

### Root Guard
- Prevents external switches from becoming root
- Place on ports facing downstream switches
```bash
interface GigabitEthernet0/2
 spanning-tree guard root
```

### Loop Guard
- Prevents ports from transitioning to forwarding when BPDUs stop
```bash
spanning-tree loopguard default
```

## Verification
```bash
show spanning-tree
show spanning-tree vlan 10
show spanning-tree interface GigabitEthernet0/1
show spanning-tree summary
```
