# 6.1 Automation Overview

## Why Automation?

Traditional network management:
- Configure each device individually via CLI
- Error-prone, time-consuming, inconsistent
- Hard to scale

With automation:
- Consistent configurations across all devices
- Faster deployment and changes
- Version control for network configs
- Reduced human error
- Self-healing networks (event-driven automation)

## Traditional vs SDN vs IBN

### Traditional Networking
- Distributed control plane (each device decides)
- Individual device CLI management
- Static configuration

### SDN (Software Defined Networking)
- Centralized control plane (controller)
- Southbound APIs to devices (OpenFlow, NETCONF)
- Northbound APIs for applications

```
[Applications]
      | Northbound APIs (REST)
[SDN Controller]
      | Southbound APIs (OpenFlow, NETCONF, RESTCONF)
[Network Devices (Data Plane only)]
```

### IBN (Intent-Based Networking)
- Translate business intent into network configuration
- Self-configure, self-monitor, self-heal
- Cisco DNA Center is Cisco's IBN platform

```
Business Intent → Translation → Activation → Assurance
```

## Network Planes Review

| Plane | Function | Example |
|-------|---------|---------|
| Data/Forwarding | Forward packets | CEF, FIB |
| Control | Decide where to forward | OSPF, STP, ARP |
| Management | Monitor/configure | SSH, SNMP, Syslog |

In SDN, the control plane is separated and centralized.

## Configuration Management Tools

### Ansible
- **Agentless** — SSH/API to devices, no agent installed
- Uses **YAML playbooks**
- Push model — controller pushes to devices
- Easy to start, Python-based

```yaml
# Simple Ansible playbook example
- name: Configure hostname
  cisco.ios.ios_hostname:
    config:
      hostname: Router1
```

### Puppet
- **Agent-based** — agent runs on managed device
- Pull model — agents pull config from Puppet master
- Uses its own DSL (Puppet language)
- Better for large-scale server management

### Chef
- **Agent-based**
- Pull model
- Uses Ruby DSL ("recipes" and "cookbooks")
- More complex than Ansible, powerful for developers

### Comparison

| Tool | Model | Agent | Language | Best For |
|------|-------|-------|----------|---------|
| Ansible | Push | No (agentless) | YAML | Network devices |
| Puppet | Pull | Yes | Puppet DSL | Large server fleets |
| Chef | Pull | Yes | Ruby | Dev-heavy teams |

## Version Control with Git

Store network configs in Git for:
- Track changes over time
- Rollback to previous configs
- Collaboration and code review
- Audit trail

```bash
git init
git add router1-config.txt
git commit -m "Initial router1 config"
git diff            # see changes
git log             # history
```
