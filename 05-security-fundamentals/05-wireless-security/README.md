# 5.5 Wireless Security

## Wireless Security Standards (Evolution)

| Standard | Encryption | Auth | Status |
|----------|-----------|------|--------|
| WEP | RC4 (40-bit) | Open/Shared | Broken — never use |
| WPA | TKIP/RC4 | PSK or 802.1X | Deprecated |
| WPA2 | CCMP/AES | PSK or 802.1X | Current standard |
| WPA3 | GCMP/AES | SAE or 802.1X | Latest, most secure |

## WPA2 Personal (PSK)

- Pre-shared key — same password for all users
- Used in homes and small offices
- 4-way handshake to derive encryption keys

```
Access Point                    Client
     |--- Beacon/Probe -------->|
     |<-- Auth request ---------|
     |--- Auth response ------->|
     |<-- Association request --|
     |--- Association response->|
     |<-- EAPOL (4-way handshake)|
     (Both derive PTK from PSK + nonces)
```

## WPA2 Enterprise (802.1X)

- Each user has unique credentials (no shared password)
- Requires RADIUS server (e.g., Cisco ISE)
- More secure, scalable for enterprise

```
Client ---- [EAP over 802.11] ---- AP/WLC ---- [RADIUS] ---- Auth Server
```

### EAP Methods
| Method | Description |
|--------|-------------|
| EAP-TLS | Mutual certificate auth (most secure) |
| PEAP | Protected EAP — server cert + username/password |
| EAP-FAST | Cisco's fast replacement for LEAP |
| EAP-TTLS | Similar to PEAP, more flexible |

## WPA3 Improvements

- **SAE (Simultaneous Authentication of Equals)**: Replaces PSK, resistant to offline dictionary attacks
- **OWE (Opportunistic Wireless Encryption)**: Encrypts open networks (no password)
- **192-bit security mode**: For enterprise (WPA3-Enterprise)
- Forward secrecy: past sessions can't be decrypted even if key is compromised

## Common Wireless Attacks

| Attack | Description | Mitigation |
|--------|-------------|-----------|
| Evil twin / Rogue AP | Fake AP with same SSID | WIPS, 802.1X |
| De-auth attack | Force clients to reconnect | MFP (Management Frame Protection) |
| WEP cracking | Capture IVs, crack key | Use WPA2/WPA3 |
| WPA2 KRACK | Key reinstallation attack | Patch clients |
| Dictionary attack | Guess PSK offline | Strong PSK (20+ chars) |
| Jamming | RF interference to cause DoS | Spectrum analysis |

## WLAN Security on WLC

Key settings:
```
Security > Layer 2 Security:
  - WPA+WPA2 Policy
  - WPA2 Policy: enabled
  - AES encryption: enabled (TKIP disabled)
  - Auth Key Mgmt: PSK (personal) or 802.1X (enterprise)

Security > Layer 3 Security:
  - Web Auth (guest portal)
```

## Best Practices

```
1. Use WPA3 or WPA2-Enterprise (802.1X)
2. Disable WEP, WPA, TKIP
3. Use strong passphrase (20+ chars, random)
4. Separate guest SSID with client isolation
5. Enable Management Frame Protection (MFP)
6. Monitor for rogue APs (WIPS)
7. Keep AP firmware updated
8. Use dedicated management VLAN for APs
9. Disable SSID broadcast on sensitive networks (security through obscurity — limited benefit)
10. Use 802.11w (Protected Management Frames)
```
