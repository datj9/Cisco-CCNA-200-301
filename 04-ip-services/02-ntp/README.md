# 4.2 NTP (Network Time Protocol)

## Purpose

Synchronizes clocks across network devices. Critical for:
- Log correlation (syslog timestamps)
- Security certificates (SSL/TLS validity)
- Authentication protocols (Kerberos)
- Troubleshooting

Port: **UDP 123**

## NTP Hierarchy (Stratum Levels)

```
Stratum 0 — Atomic clock, GPS (reference clock)
    |
Stratum 1 — Server connected directly to stratum 0
    |
Stratum 2 — Server synced from stratum 1
    |
Stratum 3 — Server synced from stratum 2 (etc.)
    ...
Stratum 15 — Maximum (16 = unsynchronized)
```

## Configuration

### NTP Client
```bash
! Sync from NTP server
ntp server 216.239.35.0          ! Google NTP
ntp server 10.0.0.1 prefer       ! internal NTP, mark as preferred

! Verify sync
show ntp status
show ntp associations
```

### NTP Server
```bash
! Act as NTP server for clients
ntp master 3    ! stratum 3 (only if no external server available)
```

### NTP Authentication (recommended)
```bash
ntp authenticate
ntp authentication-key 1 md5 MyNTPKey
ntp trusted-key 1
ntp server 10.0.0.1 key 1
```

### Timezone & Daylight Saving
```bash
clock timezone EST -5             ! UTC-5
clock summer-time EDT recurring   ! US Eastern DST
```

## Verification

```bash
show clock
show clock detail
show ntp status
show ntp associations
```

### NTP Status Output
```
Clock is synchronized, stratum 3, reference is 10.0.0.1
...
```

- `synchronized` = clock is synced
- `unsynchronized` = not yet synced (or no server reachable)

## Manual Clock Set (if NTP not available)

```bash
clock set 14:30:00 20 Feb 2026
```
