# 5.3 Layer 2 Security

## Port Security

Limits which MAC addresses can use a switch port.

### Configuration

```bash
interface GigabitEthernet0/1
 switchport mode access
 switchport port-security                         ! enable port security
 switchport port-security maximum 2               ! max 2 MACs
 switchport port-security mac-address sticky      ! learn MACs dynamically
 switchport port-security mac-address 0011.2233.4455  ! or static MAC

 ! Violation action:
 switchport port-security violation shutdown      ! (default) err-disable port
 ! switchport port-security violation restrict    ! drop + log, port stays up
 ! switchport port-security violation protect     ! drop silently, no log
```

### Recover from err-disabled Port

```bash
! Option 1: Manual
interface GigabitEthernet0/1
 shutdown
 no shutdown

! Option 2: Auto-recovery
errdisable recovery cause psecure-violation
errdisable recovery interval 300    ! recover after 5 minutes
```

### Verify Port Security

```bash
show port-security
show port-security interface GigabitEthernet0/1
show port-security address
```

## DHCP Snooping

Protects against rogue DHCP servers. Only allows DHCP replies from trusted ports.

```bash
! Enable globally
ip dhcp snooping

! Enable on specific VLANs
ip dhcp snooping vlan 10,20

! Mark uplink to real DHCP server as trusted
interface GigabitEthernet0/24
 ip dhcp snooping trust

! Rate limit DHCP requests on untrusted ports
interface GigabitEthernet0/1
 ip dhcp snooping limit rate 15   ! max 15 DHCP packets/sec

! Verify
show ip dhcp snooping
show ip dhcp snooping binding
```

## Dynamic ARP Inspection (DAI)

Validates ARP packets using DHCP snooping binding table. Prevents ARP spoofing/poisoning.

```bash
! Enable on VLANs
ip arp inspection vlan 10,20

! Trust uplink ports
interface GigabitEthernet0/24
 ip arp inspection trust

! Verify
show ip arp inspection
show ip arp inspection vlan 10
show ip arp inspection statistics
```

## 802.1X Port Authentication

Requires clients to authenticate before accessing the network.

Components:
- **Supplicant**: Client requesting access
- **Authenticator**: Switch port (enforcer)
- **Authentication Server**: RADIUS (Cisco ISE)

```bash
! Global 802.1X
aaa new-model
aaa authentication dot1x default group radius

dot1x system-auth-control

! Configure RADIUS server
radius server ISE
 address ipv4 10.0.0.100 auth-port 1812 acct-port 1813
 key MyRadiusSecret

! Enable on interface
interface GigabitEthernet0/1
 authentication port-control auto
 dot1x pae authenticator
```

## VLAN Hopping

### Double Tagging Attack
Attacker sends double-tagged 802.1Q frames to reach native VLAN.

Mitigation:
```bash
! Change native VLAN to unused VLAN
switchport trunk native vlan 999

! Or tag native VLAN
vlan dot1q tag native
```

### Switch Spoofing
Attacker's device pretends to be a switch (DTP).

Mitigation:
```bash
! Disable DTP on access ports
interface GigabitEthernet0/1
 switchport mode access
 switchport nonegotiate
```
