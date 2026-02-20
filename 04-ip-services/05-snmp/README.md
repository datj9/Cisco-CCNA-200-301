# 4.5 SNMP (Simple Network Management Protocol)

## Purpose

Monitor and manage network devices remotely.
Port: **UDP 161** (agent), **UDP 162** (trap receiver)

## SNMP Components

| Component | Role |
|-----------|------|
| Manager (NMS) | Polls devices, receives traps |
| Agent | Runs on device, responds to queries |
| MIB | Database of objects that can be queried |
| OID | Unique identifier for each MIB object |

## SNMP Operations

| Operation | Description |
|-----------|-------------|
| GET | Manager requests a single value |
| GETNEXT | Manager requests next OID value |
| GETBULK | Manager requests multiple values (v2/v3) |
| SET | Manager changes a value on agent |
| TRAP | Agent sends alert to manager (unreliable) |
| INFORM | Agent sends alert, manager must acknowledge (v2/v3) |

## SNMP Versions

| Version | Security | Notes |
|---------|----------|-------|
| v1 | Community strings (plaintext) | Original, insecure |
| v2c | Community strings (plaintext) | Better performance, 64-bit counters |
| v3 | Username + auth + encryption | Secure, use for production |

## SNMPv2c Configuration

```bash
! Read-only access with community string
snmp-server community PUBLIC ro

! Read-write access
snmp-server community PRIVATE rw

! Restrict access with ACL
access-list 10 permit 10.0.0.100
snmp-server community PUBLIC ro 10

! Define contact and location
snmp-server contact admin@company.com
snmp-server location "Server Room, Rack 3"

! Send traps to NMS
snmp-server host 10.0.0.100 version 2c PUBLIC

! Enable specific traps
snmp-server enable traps
snmp-server enable traps snmp linkdown linkup
snmp-server enable traps ospf state-change
```

## SNMPv3 Configuration

```bash
! Create view (what OIDs are visible)
snmp-server view MY-VIEW iso included

! Create group with security level
snmp-server group MY-GROUP v3 priv read MY-VIEW

! Create user (noAuthNoPriv | authNoPriv | authPriv)
snmp-server user MY-USER MY-GROUP v3
 auth sha MyAuthPassword
 priv aes 128 MyPrivPassword
```

### SNMPv3 Security Levels
| Level | Auth | Encryption |
|-------|------|------------|
| noAuthNoPriv | None | None |
| authNoPriv | Yes (MD5/SHA) | None |
| authPriv | Yes | Yes (AES/DES) |

## Verification

```bash
show snmp
show snmp community
show snmp user
show snmp group
show snmp host
show snmp engineID
```
