# 6.3 RESTCONF & NETCONF

## NETCONF (Network Configuration Protocol)

- RFC 6241
- Uses **XML** for data encoding
- Uses **SSH** (port 830) or TLS for transport
- Based on **YANG** data models
- Operations: get, get-config, edit-config, copy-config, delete-config, commit, lock, unlock

### NETCONF Architecture

```
[Application]
    |  XML over SSH
[NETCONF Manager]
    |  XML/SSH (port 830)
[NETCONF Agent on Device]
    |
[Device Configuration/State]
```

### NETCONF Datastores

| Datastore | Description |
|-----------|-------------|
| running | Currently active config |
| candidate | Proposed changes (not yet applied) |
| startup | Saved config (loaded on boot) |

### NETCONF Example (Python with ncclient)

```python
from ncclient import manager

with manager.connect(
    host="192.168.1.1",
    port=830,
    username="admin",
    password="cisco",
    hostkey_verify=False
) as m:
    # Get running config
    config = m.get_config(source='running')
    print(config)
```

## RESTCONF

- RFC 8040
- REST-style API on top of YANG models
- Uses **JSON or XML** encoding
- Uses **HTTPS** (port 443)
- More intuitive than NETCONF for developers

### RESTCONF URL Structure

```
https://{host}/restconf/data/{yang-module}:{container}/{list}={key}
```

Example:
```
https://router1/restconf/data/ietf-interfaces:interfaces/interface=GigabitEthernet0%2F0
```

### Enable RESTCONF on Cisco IOS-XE

```bash
! Enable RESTCONF
restconf

! Required: HTTP secure server
ip http secure-server
ip http authentication local

! Required: local user with privilege 15
username admin privilege 15 secret Password123
```

### RESTCONF HTTP Methods

| Method | Operation |
|--------|-----------|
| GET | Read config/state |
| POST | Create new resource |
| PUT | Create or replace |
| PATCH | Partial update |
| DELETE | Delete resource |

### RESTCONF Example

```bash
# Get interface config
GET https://192.168.1.1/restconf/data/ietf-interfaces:interfaces
Headers:
  Accept: application/yang-data+json
  Authorization: Basic <base64-encoded-credentials>

# Response
{
  "ietf-interfaces:interfaces": {
    "interface": [
      {
        "name": "GigabitEthernet0/0",
        "type": "iana-if-type:ethernetCsmacd",
        "enabled": true,
        "ietf-ip:ipv4": {
          "address": [{"ip": "192.168.1.1", "prefix-length": 24}]
        }
      }
    ]
  }
}
```

## YANG Data Models

- **YANG** (Yet Another Next Generation) — data modeling language (RFC 6020)
- Defines the structure of configuration and state data
- Used by NETCONF and RESTCONF
- Standard models: IETF, OpenConfig
- Vendor-specific: Cisco-IOS-XE, Cisco-NX-OS

```yang
module ietf-interfaces {
  container interfaces {
    list interface {
      key "name";
      leaf name { type string; }
      leaf enabled { type boolean; }
    }
  }
}
```

## NETCONF vs RESTCONF

| Feature | NETCONF | RESTCONF |
|---------|---------|---------|
| Transport | SSH (port 830) | HTTPS (port 443) |
| Encoding | XML | JSON or XML |
| Protocol | Custom RPC | REST/HTTP |
| Transactions | Yes (candidate, commit) | No |
| Complexity | Higher | Lower (developer friendly) |
| Use case | Complex config mgmt | Simple read/write |
