# 6.4 Cisco DNA Center

## What is Cisco DNA Center?

Cisco's **Intent-Based Networking (IBN)** platform for campus and branch networks.
- Centralized network management
- Automation and orchestration
- Network assurance and analytics
- Security policy enforcement

## DNA Center Architecture

```
[DNA Center Controller]
        |
   REST APIs
        |
  ┌─────┴───────┐
  │  Switches   │  Routers  │  APs  │  WLCs  │
  └─────────────┘
```

Southbound: NETCONF/RESTCONF, SNMP, CLI (via SSH)

## Key Features

### Design
- Create network hierarchy (sites, buildings, floors)
- Define IP address pools
- Define SSIDs, VLANs, QoS policies
- Manage device images (Cisco SWIM)

### Policy
- Define user/device access policies
- Group-Based Policy (Cisco TrustSec SGT)
- Application-level QoS policies

### Provision
- Plug and Play (PnP) — zero-touch deployment
- Deploy configs to devices based on design templates
- Day-0/Day-N provisioning

### Assurance
- Real-time network health dashboard
- AI/ML-driven insights and anomaly detection
- Client 360° visibility
- Path trace (troubleshoot connectivity)
- Issues and recommendations

## Cisco DNA Center APIs

```
Northbound (for custom apps):
  REST API → Intent API, Platform API

Southbound (to devices):
  NETCONF, RESTCONF, SNMP, SSH/CLI
```

### Common DNA Center API Tasks

```python
# Authenticate
POST /dna/system/api/v1/auth/token

# Get all network devices
GET /dna/intent/api/v1/network-device

# Get device by IP
GET /dna/intent/api/v1/network-device?managementIpAddress=10.0.0.1

# Run command on device
POST /dna/intent/api/v1/network-device-poller/cli/read-request

# Get sites
GET /dna/intent/api/v1/site

# Get client details
GET /dna/intent/api/v1/client-detail?macAddress=00:11:22:33:44:55
```

## Cisco SD-Access (SDA)

Built on DNA Center — creates fabric-based campus network:
- **Underlay**: Physical network (routed access)
- **Overlay**: Virtual network using VXLAN tunnels
- **Control plane**: LISP (Locator/ID Separation Protocol)
- **Policy**: Group-Based Policy via TrustSec

Benefits:
- Macro and micro-segmentation
- Consistent policy across wired and wireless
- Automated provisioning

## DNA Center vs Traditional Management

| | Traditional | DNA Center |
|-|-------------|------------|
| Config | Per-device CLI | Intent → templates |
| Monitoring | Multiple tools | Single pane of glass |
| Troubleshooting | Manual | AI-driven assurance |
| Security policy | Per-device ACLs | Group-based policy |
| Deployment | Manual | PnP automation |
