# 5.4 VPN & IPsec

## VPN Overview

Virtual Private Network — encrypted tunnel over untrusted network (internet).

### Types of VPN

| Type | Description | Use Case |
|------|-------------|---------|
| Site-to-Site | Router-to-router tunnel | Connect branch offices |
| Remote Access | Client-to-network | Work from home |
| SSL/TLS VPN | Browser-based or client | Easy remote access |
| MPLS VPN | Provider-managed | Enterprise WAN |

## IPsec Framework

IPsec provides: Confidentiality, Integrity, Authentication, Anti-replay

### IPsec Components

| Component | Options | Notes |
|-----------|---------|-------|
| Encryption | AES-128, AES-256, 3DES | AES preferred |
| Hashing/Integrity | MD5, SHA-1, SHA-256 | SHA-256 preferred |
| Key Exchange | Diffie-Hellman (DH) groups | Higher group = more secure |
| Authentication | Pre-shared key (PSK), Digital certificates (PKI) | |

### IPsec Protocols

| Protocol | Number | Purpose |
|----------|--------|---------|
| AH (Authentication Header) | 51 | Integrity + Authentication (no encryption) |
| ESP (Encapsulating Security Payload) | 50 | Encryption + Integrity + Authentication |

> For CCNA: ESP is used in most cases (provides encryption).

### IPsec Modes

| Mode | Description | Use Case |
|------|-------------|---------|
| Transport | Encrypts payload only, original IP header preserved | End-to-end |
| Tunnel | Encrypts entire original packet, new IP header added | Site-to-site VPN |

## IKE (Internet Key Exchange)

Negotiates IPsec security associations (SAs) — two phases:

```
Phase 1 (IKE SA):
  - Authenticate peers
  - Negotiate encryption/hash for management channel
  - Exchange DH keys
  - Creates secure channel for Phase 2

Phase 2 (IPsec SA):
  - Negotiate IPsec transform set (encryption, hash)
  - Creates IPsec tunnels (one for each direction)
```

### IKE Versions
- **IKEv1** — Original, two separate phases
- **IKEv2** — Faster, more efficient, built-in mobility support

## Site-to-Site IPsec VPN (Classic IKEv1)

```bash
! --- ISAKMP Phase 1 Policy ---
crypto isakmp policy 10
 encryption aes 256
 hash sha256
 authentication pre-share
 group 14           ! DH group 14 = 2048-bit
 lifetime 86400

! Pre-shared key for peer
crypto isakmp key MySecretKey address 203.0.113.2

! --- IPsec Phase 2 Transform Set ---
crypto ipsec transform-set MY-TS esp-aes 256 esp-sha256-hmac
 mode tunnel

! --- Crypto ACL (what traffic to encrypt) ---
ip access-list extended VPN-TRAFFIC
 permit ip 192.168.1.0 0.0.0.255 10.2.2.0 0.0.0.255

! --- Crypto Map ---
crypto map MY-MAP 10 ipsec-isakmp
 set peer 203.0.113.2
 set transform-set MY-TS
 match address VPN-TRAFFIC

! --- Apply to WAN Interface ---
interface GigabitEthernet0/1
 crypto map MY-MAP
```

## Remote Access VPN

### Cisco AnyConnect (SSL VPN)
- Client software on user's device
- Connects to Cisco ASA/FTD or router
- Encrypts all traffic through SSL/TLS

### Key Concepts
- Split tunneling: only corporate traffic through VPN
- Full tunnel: all traffic through VPN (more secure)

## Verify VPN

```bash
show crypto isakmp sa      ! Phase 1 status
show crypto ipsec sa       ! Phase 2 status + packet counts
show crypto map
debug crypto isakmp        ! troubleshoot Phase 1
debug crypto ipsec         ! troubleshoot Phase 2
```
