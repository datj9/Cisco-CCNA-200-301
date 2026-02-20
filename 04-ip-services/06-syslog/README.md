# 4.6 Syslog

## Purpose

Logging system for network devices. Records events like interface state changes, errors, security events, etc.
Port: **UDP 514** (traditional), **TCP 6514** (encrypted)

## Syslog Severity Levels

| Level | Name | Description | Mnemonic |
|-------|------|-------------|---------|
| 0 | Emergency | System unusable | **E**very |
| 1 | Alert | Immediate action required | **A**ction |
| 2 | Critical | Critical conditions | **C**auses |
| 3 | Error | Error conditions | **E**rrors |
| 4 | Warning | Warning conditions | **W**ith |
| 5 | Notice | Normal significant conditions | **N**othing |
| 6 | Informational | Informational messages | **I**nteresting |
| 7 | Debug | Debug messages | **D**ata |

**Mnemonic:** Every Action Causes Errors With Nothing Interesting Done

> Lower number = more severe. Level 0 is most critical.

## Syslog Message Format

```
%FACILITY-SEVERITY-MNEMONIC: Message
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0, changed state to up
```

- **%LINEPROTO** — Facility (which process generated the message)
- **5** — Severity (Notice)
- **UPDOWN** — Mnemonic (short description)

## Configuration

### Send Logs to Syslog Server
```bash
! Enable logging to syslog server
logging host 10.0.0.200
logging host 10.0.0.201 transport tcp port 514   ! TCP syslog

! Set minimum severity to send
logging trap warnings     ! send levels 0-4 (warning and more severe)
logging trap informational  ! send levels 0-6
```

### Logging Destinations

```bash
! Console logging (on by default)
logging console informational

! Buffer (in memory)
logging buffered 16384 debugging   ! 16KB buffer, all levels

! VTY (terminal) logging
terminal monitor   ! enable for current session
logging monitor informational

! Disable logging to console (reduces interruptions)
no logging console
```

### Timestamps
```bash
! Add timestamps to logs (important for troubleshooting)
service timestamps log datetime msec localtime show-timezone
```

### Source Interface
```bash
! Use consistent source IP for syslog
logging source-interface Loopback0
```

## Verification
```bash
show logging
show logging | include OSPF
```

### show logging Output
```
Syslog logging: enabled (0 messages dropped, 0 flushes, 0 overruns)
    Console logging: level debugging, 42 messages logged
    Monitor logging: level debugging, 0 messages logged
    Buffer logging:  level debugging, 42 messages logged
    Trap logging:    level informational, 35 message lines logged
        Logging to 10.0.0.200 (udp port 514)
```
