# IP Addressing Plan

## WAN and Point-to-Point Links

| Segment / Link         | Subnet          | Key IP Addresses                     | Notes       |
| ---------------------- | --------------- | ------------------------------------ | ----------- |
| R1 ↔ ISP1              | 203.0.113.0/30  | R1: 203.0.113.2, ISP1: 203.0.113.1   | eBGP AS100  |
| R1 ↔ ISP2 (Cross Link) | 198.51.100.4/30 | R1: 198.51.100.6, ISP2: 198.51.100.5 | eBGP AS200  |
| R2 ↔ ISP2              | 198.51.100.0/30 | R2: 198.51.100.2, ISP2: 198.51.100.1 | eBGP AS200  |
| R2 ↔ ISP1 (Cross Link) | 203.0.113.4/30  | R2: 203.0.113.6, ISP1: 203.0.113.5   | eBGP AS100  |
| R1 ↔ MLS1              | 10.0.0.0/30     | R1: 10.0.0.1, MLS1: 10.0.0.2         | OSPF Area 0 |
| R1 ↔ MLS2              | 12.0.0.0/30     | R1: 12.0.0.1, MLS2: 12.0.0.2         | OSPF Area 0 |
| R2 ↔ MLS1              | 21.0.0.0/30     | R2: 21.0.0.1, MLS1: 21.0.0.2         | OSPF Area 0 |
| R2 ↔ MLS2              | 10.0.0.4/30     | R2: 10.0.0.5, MLS2: 10.0.0.6         | OSPF Area 0 |

---

## VLAN Addressing Plan

| VLAN ID | Department | Network Address | HSRP Virtual IP (Default Gateway) |
| ------- | ---------- | --------------- | --------------------------------- |
| 10      | IT         | 10.10.10.0/24   | 10.10.10.1                        |
| 20      | HR         | 10.10.20.0/24   | 10.10.20.1                        |
| 30      | Finance    | 10.10.30.0/24   | 10.10.30.1                        |
| 40      | Sales      | 10.10.40.0/24   | 10.10.40.1                        |
| 50      | Servers    | 10.10.50.0/24   | 10.10.50.1                        |
| 60      | Management | 10.10.60.0/24   | 10.10.60.1                        |
| 70      | Developers | 10.10.70.0/24   | 10.10.70.1                        |

---

## Loopback Interfaces

| Device | Interface | IP Address | Purpose       |
| ------ | --------- | ---------- | ------------- |
| R1     | Loopback0 | 1.1.1.1/32 | BGP Router-ID |
| R2     | Loopback0 | 2.2.2.2/32 | BGP Router-ID |

---

## Routing and Redundancy Summary

| Technology             | Purpose                                                          |
| ---------------------- | ---------------------------------------------------------------- |
| OSPF Area 0            | Internal dynamic routing between routers and multilayer switches |
| iBGP (AS 65001)        | Internal BGP peering between R1 and R2                           |
| eBGP (AS 100 & AS 200) | External connectivity to multiple ISPs                           |
| HSRP                   | First-hop gateway redundancy for VLANs                           |
| EtherChannel (LACP)    | Link aggregation and redundancy                                  |
| PVST+                  | Layer 2 loop prevention                                          |
| NAT/PAT                | Internet access for internal hosts                               |

---

## Design Highlights

* Dual-homed enterprise network connected to two independent ISPs.
* Redundant WAN connectivity using eBGP.
* Internal route exchange using OSPF and iBGP.
* High availability for end users through HSRP virtual gateways.
* Layer 2 redundancy using EtherChannel and PVST+.
* Segregation of departments through dedicated VLANs.
* Centralized server infrastructure hosted in VLAN 50.
