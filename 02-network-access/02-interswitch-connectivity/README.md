# 2.2 Interswitch Connectivity (Trunking)

## 802.1Q Trunking

- Standard for carrying multiple VLANs over a single link
- Adds a 4-byte tag to Ethernet frame (VLAN ID in 12 bits → up to 4094 VLANs)
- Native VLAN frames are sent untagged

## Trunk Configuration

```bash
interface GigabitEthernet0/1
 switchport trunk encapsulation dot1q    ! (may need on some switches)
 switchport mode trunk
 switchport trunk native vlan 999        ! change native VLAN
 switchport trunk allowed vlan 10,20,30  ! limit VLANs on trunk
```

### Verify Trunk
```bash
show interfaces trunk
show interfaces GigabitEthernet0/1 trunk
show interfaces GigabitEthernet0/1 switchport
```

## DTP (Dynamic Trunking Protocol)

Cisco proprietary protocol that auto-negotiates trunking.

| Mode | Behavior |
|------|----------|
| access | Always access port, never trunk |
| trunk | Always trunk |
| dynamic auto | Passively waits for trunk negotiation |
| dynamic desirable | Actively tries to form trunk |
| nonegotiate | Trunk, but no DTP messages |

### DTP Negotiation Table
| Side A | Side B | Result |
|--------|--------|--------|
| trunk | trunk | trunk |
| trunk | dynamic auto | trunk |
| trunk | dynamic desirable | trunk |
| dynamic desirable | dynamic desirable | trunk |
| dynamic desirable | dynamic auto | trunk |
| dynamic auto | dynamic auto | access |

> Security best practice: Disable DTP on access ports
> ```bash
> switchport mode access
> switchport nonegotiate
> ```

## Native VLAN

- VLAN carried untagged on a trunk
- Both ends must match — mismatch causes traffic to be placed in wrong VLAN
- Security risk: VLAN hopping attack uses native VLAN
- Best practice: Change native VLAN to unused VLAN (e.g., 999)

## Allowed VLANs on Trunk

By default, all VLANs (1–4094) are allowed on a trunk.
Limit to only needed VLANs:

```bash
switchport trunk allowed vlan 10,20,30
switchport trunk allowed vlan add 40
switchport trunk allowed vlan remove 30
switchport trunk allowed vlan except 999
```
