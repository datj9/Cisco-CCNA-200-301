# 5.1 Key Security Concepts

## CIA Triad

| Principle | Definition | Example |
|-----------|-----------|---------|
| Confidentiality | Data only seen by authorized parties | Encryption, ACLs |
| Integrity | Data is accurate and untampered | Hashing (MD5, SHA), digital signatures |
| Availability | Systems/data accessible when needed | Redundancy, DDoS protection |

## Common Threats

### Network Attacks
- **DoS (Denial of Service)**: Flood target with traffic to exhaust resources
- **DDoS**: Distributed DoS from many sources (botnet)
- **MITM (Man-in-the-Middle)**: Intercept/alter traffic between two parties
- **Replay attack**: Capture and re-send valid packets
- **Spoofing**: Fake source IP or MAC addresses

### Social Engineering
- **Phishing**: Fake emails/sites to steal credentials
- **Spear phishing**: Targeted phishing at specific individuals
- **Vishing**: Voice phishing (phone calls)
- **Smishing**: SMS phishing
- **Tailgating/piggybacking**: Physical access by following authorized person

### Malware Types
| Type | Description |
|------|-------------|
| Virus | Self-replicates by infecting files |
| Worm | Self-replicates across network (no host file needed) |
| Trojan | Malware disguised as legitimate software |
| Ransomware | Encrypts data, demands payment |
| Spyware | Monitors user activity, steals data |
| Rootkit | Hides presence, gives persistent access |

## Vulnerability vs Threat vs Risk

- **Vulnerability**: Weakness in system (e.g., unpatched software)
- **Threat**: Potential danger (e.g., attacker)
- **Exploit**: Code/method that takes advantage of vulnerability
- **Risk**: Likelihood × Impact of a threat exploiting a vulnerability

## Defense in Depth

Multiple layers of security so no single failure compromises everything:
```
Physical → Network → Host → Application → Data
```

## Authentication, Authorization, Accounting (AAA)

- **Authentication**: Who are you? (username/password, MFA)
- **Authorization**: What can you do? (privilege levels, RBAC)
- **Accounting**: What did you do? (logging, audit trail)

### Multi-Factor Authentication (MFA)
Combine two or more:
1. Something you **know** (password, PIN)
2. Something you **have** (token, smart card, phone)
3. Something you **are** (fingerprint, retina scan)

## Password Security Policies

- Minimum length (8–12+ characters)
- Complexity (uppercase, lowercase, numbers, symbols)
- Expiration (rotate regularly)
- No reuse of recent passwords
- Account lockout after failed attempts

## Physical Security

- Locked server rooms, cages, racks
- Badge/card access with logging
- CCTV surveillance
- Cable locks for devices
- Secure disposal (shredding, wiping)
