# 1.8 Virtualization & Cloud

## Server Virtualization

- **Hypervisor** runs multiple VMs on one physical server
- Type 1 (Bare-metal): VMware ESXi, Microsoft Hyper-V, KVM
- Type 2 (Hosted): VirtualBox, VMware Workstation (runs on top of OS)

### Benefits
- Server consolidation (reduce physical hardware)
- Rapid provisioning, snapshots, live migration
- Disaster recovery

## Network Virtualization

### Virtual Switches (vSwitch)
- Software switch inside hypervisor
- Connects VMs to each other and to physical network

### VLANs
- Logical network segmentation on physical switches
- Covered in Module 2

### VRF (Virtual Routing and Forwarding)
- Multiple routing tables on one router
- Traffic isolation between customers/departments

## SDN (Software Defined Networking)

### Traditional vs SDN

| | Traditional | SDN |
|-|-------------|-----|
| Control plane | Distributed (each device) | Centralized (controller) |
| Configuration | Per-device CLI | Central controller |
| Programmability | Limited | APIs, automation |

### SDN Architecture
- **Data plane** (forwarding): switches/routers forward packets
- **Control plane**: decides where to forward (routing protocols, ACLs)
- **Management plane**: SSH, SNMP, Telnet

In SDN, the control plane is moved to a centralized **SDN controller**.

## Cloud Computing

### Deployment Models
- **Public cloud**: Resources shared, owned by provider (AWS, Azure, GCP)
- **Private cloud**: Dedicated to one organization
- **Hybrid cloud**: Mix of on-premises and public cloud
- **Community cloud**: Shared by organizations with common interests

### Service Models (IaaS, PaaS, SaaS)

```
SaaS  [        Application        ]  User manages: nothing
PaaS  [  App  |  Runtime  |  OS   ]  User manages: App + Data
IaaS  [  App  |  ...  |  Hardware ]  User manages: OS up
      [        Hardware            ]  Provider manages: hardware
```

| Model | Examples |
|-------|---------|
| IaaS | AWS EC2, Azure VMs, GCP Compute |
| PaaS | Heroku, AWS Elastic Beanstalk, Azure App Service |
| SaaS | Office 365, Salesforce, Gmail, Webex |

## Cisco DNA Center & SD-WAN

- **Cisco DNA Center**: Management and automation platform for campus/branch networks
- **Cisco SD-WAN (Viptela)**: Software-defined WAN, central policy, multiple transports (MPLS, broadband, LTE)
