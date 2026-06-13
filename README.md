# Design and Simulation of Hierarchical Enterprise Network Architecture

## Overview
This project demonstrates the design and implementation of a scalable three-tier enterprise network architecture using **EVE-NG**, **Cisco IOS**, and enterprise-grade networking devices.

## Project Highlights

### Network Architecture
- **Designed and implemented** a scalable three-tier enterprise network architecture comprising:
  - **Core Layer**: High-speed backbone for inter-distribution connectivity
  - **Distribution Layer**: Aggregation and policy enforcement
  - **Access Layer**: End-user device connectivity across multiple departments
  
  This architecture supports efficient communication and scalability across the entire organization.

### Security & Network Organization
- **Configured VLANs** and **Inter-VLAN Routing** for logical network segmentation
- **802.1Q Trunking** for efficient VLAN management across switches
- **VTP (VLAN Trunking Protocol)** for centralized VLAN administration
- **NAT/PAT** (Network Address Translation/Port Address Translation) for secure internet connectivity
- **DHCP** for automated IP address management
- **DNS** for domain name resolution
- **SSH v2** for secure remote device management
- **Layer-2 Security Mechanisms** to prevent unauthorized network access

### High Availability & Optimization
- **OSPF (Open Shortest Path First)** dynamic routing protocol for optimal path selection
- **HSRP (Hot Standby Routing Protocol)** for gateway redundancy and failover
- **EtherChannel** for link aggregation and load balancing
- **Rapid PVST+** for fast spanning tree convergence
- **Dual ISP Connectivity** for multi-path internet access and fault tolerance

These technologies ensure high availability, automatic failover, optimized load distribution, and reliable network operation.

### Enterprise Services & Operations
- **Deployed centralized services**:
  - DHCP server for automated address allocation
  - DNS server for name resolution
  - NAT services for secure external connectivity
  - Web hosting services for intranet applications
  
- **Network verification and troubleshooting** using:
  - Cisco IOS commands for configuration validation
  - Connectivity testing tools (ping, traceroute, etc.)
  - Performance monitoring and diagnostics

---

## Network Topology

![Network Topology Diagram](https://github.com/geniusff676/Hierarchical-Enterprise-Network-Architecture/blob/main/Topology.png)

*Figure: Hierarchical three-tier enterprise network architecture showing core, distribution, and access layers with VLANs, security zones, and ISP connectivity.*

---

## EVE-NG Simulation File

This project includes **`project1.unl`** — the EVE-NG (Emulated Virtual Environment - Next Generation) project file that can be directly imported into EVE-NG for network simulation and lab exercises.

### How to Import:
1. Open EVE-NG
2. Import the `project1.unl` file
3. Start the topology to simulate the entire enterprise network
4. Configure and test network services as needed

---

## Technologies Used

| Technology | Purpose |
|-----------|---------|
| **EVE-NG** | Network simulation and emulation platform |
| **Cisco IOS** | Operating system for routers and switches |
| **Cisco Routers** | Core and distribution layer routing |
| **Cisco Switches** | Access and distribution layer switching |
| **OSPF** | Dynamic routing protocol |
| **HSRP** | Router redundancy |
| **EtherChannel** | Link aggregation |
| **VLANs** | Logical network segmentation |

---

## Project Files

- `project1.unl` - EVE-NG topology file (import this into EVE-NG)
- `README.md` - Project documentation
- `Hierarchical-Enterprise-Network-Architecture/` - Detailed architecture files and configurations

---

## Getting Started

1. **Install EVE-NG** on your system
2. **Import `project1.unl`** into EVE-NG
3. **Start the topology** to begin network simulation
4. **Configure** network services as per requirements
5. **Test connectivity** across all VLANs and network segments

---

## Key Learning Outcomes

- Understanding three-tier enterprise network design principles
- Hands-on experience with Cisco IOS configuration
- Implementation of VLANs and inter-VLAN routing
- Deployment of redundancy and failover mechanisms
- Network security best practices
- Enterprise service deployment and management
