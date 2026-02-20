# 6.2 Network Programmability

## REST APIs

**RE**presentational **S**tate **T**ransfer — most common API style for network automation.

### HTTP Verbs (CRUD)

| HTTP Verb | CRUD Operation | Description |
|-----------|----------------|-------------|
| GET | Read | Retrieve data |
| POST | Create | Create new resource |
| PUT | Update/Replace | Replace full resource |
| PATCH | Update/Modify | Partial update |
| DELETE | Delete | Remove resource |

### HTTP Status Codes

| Code | Meaning |
|------|---------|
| 200 | OK |
| 201 | Created |
| 204 | No Content (success, no body) |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 500 | Internal Server Error |

### REST API Example (Cisco DNA Center)

```http
GET /dna/intent/api/v1/network-device
Host: dnacenter.company.com
Content-Type: application/json
X-Auth-Token: <token>
```

Response:
```json
{
  "response": [
    {
      "id": "abc123",
      "hostname": "Router1",
      "managementIpAddress": "10.0.0.1",
      "platformId": "C9300-48P"
    }
  ]
}
```

## Data Formats

### JSON (JavaScript Object Notation)

Most common for REST APIs.

```json
{
  "hostname": "Router1",
  "interfaces": [
    {
      "name": "GigabitEthernet0/0",
      "ip": "192.168.1.1",
      "mask": "255.255.255.0",
      "status": "up"
    }
  ],
  "routing": true
}
```

### XML (eXtensible Markup Language)

Used by NETCONF.

```xml
<device>
  <hostname>Router1</hostname>
  <interface>
    <name>GigabitEthernet0/0</name>
    <ip>192.168.1.1</ip>
    <mask>255.255.255.0</mask>
  </interface>
</device>
```

### YAML (YAML Ain't Markup Language)

Used by Ansible playbooks and config files.

```yaml
hostname: Router1
interfaces:
  - name: GigabitEthernet0/0
    ip: 192.168.1.1
    mask: 255.255.255.0
    status: up
routing: true
```

### Comparison

| Feature | JSON | XML | YAML |
|---------|------|-----|------|
| Human readable | Good | Moderate | Best |
| Verbosity | Low | High | Lowest |
| Used by | REST APIs | NETCONF | Ansible |
| Data types | Yes | No (strings) | Yes |

## Python for Network Automation

Quick example using `requests` library:

```python
import requests
import json

# Get token from DNA Center
url = "https://dnac.example.com/dna/system/api/v1/auth/token"
response = requests.post(url, auth=("admin", "password"), verify=False)
token = response.json()["Token"]

# Get device list
headers = {"X-Auth-Token": token, "Content-Type": "application/json"}
devices_url = "https://dnac.example.com/dna/intent/api/v1/network-device"
devices = requests.get(devices_url, headers=headers, verify=False)

for device in devices.json()["response"]:
    print(f"{device['hostname']} - {device['managementIpAddress']}")
```
