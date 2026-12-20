# Project 04: Redundant Campus Switching — Inter-VLAN, STP & EtherChannel

**Certification Track:** CCNA: Switching, Routing, and Wireless Essentials (SRWE)  
**Simulation Tool:** Cisco Packet Tracer  

A redundant three-switch campus network demonstrating VLAN segmentation, 802.1Q trunking with a dedicated native VLAN, LACP EtherChannel link aggregation, Rapid PVST+ per-VLAN Root Bridge load balancing, and Router-on-a-Stick inter-VLAN routing.

![Network Topology](diagram.png)

---

## Network Objectives
* **VLAN Segmentation & Trunking:** Create `VLAN 10` (`ADMIN`), `VLAN 20` (`STAFF`), `VLAN 30` (`GUEST`), and `VLAN 99` (`NATIVE`) across `S1`, `S2`, and `S3`, allowing only those four VLANs across 802.1Q trunks with `VLAN 99` configured as the native VLAN.
* **LACP EtherChannel Bundling:** Aggregate parallel inter-switch links into three active LACP port-channels (`Po1`, `Po2`, `Po3`) for increased bandwidth and link redundancy.
* **Rapid PVST+ Load Balancing & Edge Protection:** Enable `rapid-pvst`, rotate primary and secondary Root Bridge roles across `S1`–`S3` by VLAN, and configure `portfast` with `bpduguard` on host access ports.
* **Router-on-a-Stick Inter-VLAN Routing:** Configure 802.1Q subinterfaces on `R1 Gi0/1` (`.10`, `.20`, `.30`, and `.99 native`) to route traffic between all VLANs and switch management SVIs.

---

## Device & Physical Topology

| Device | Model | Role | Connected Ports |
| :--- | :--- | :--- | :--- |
| **R1** | Cisco 2911 | Router-on-a-Stick Gateway | `Gi0/1` → `S1 Gi0/1` (802.1Q Trunk) |
| **S1** | Cisco 2960-24TT | Campus Switch (`VLAN 10, 99` Root) | `Gi0/1` → `R1 Gi0/1`<br>`Fa0/1` → `PC0` (`VLAN 10`)<br>`Fa0/2` → `PC1` (`VLAN 20`)<br>`Fa0/19–20` (`Po1`) → `S2 Fa0/19–20`<br>`Fa0/23–24` (`Po3`) → `S3 Fa0/23–24` |
| **S2** | Cisco 2960-24TT | Campus Switch (`VLAN 20` Root) | `Fa0/1` → `PC2` (`VLAN 20`)<br>`Fa0/2` → `PC3` (`VLAN 30`)<br>`Fa0/19–20` (`Po1`) → `S1 Fa0/19–20`<br>`Fa0/21–22` (`Po2`) → `S3 Fa0/21–22` |
| **S3** | Cisco 2960-24TT | Campus Switch (`VLAN 30` Root) | `Fa0/1` → `PC4` (`VLAN 30`)<br>`Fa0/2` → `PC5` (`VLAN 10`)<br>`Fa0/21–22` (`Po2`) → `S2 Fa0/21–22`<br>`Fa0/23–24` (`Po3`) → `S1 Fa0/23–24` |
| **PC0 – PC5** | PC-PT | Department Client Workstations | `FastEthernet0` |

---

## EtherChannel & Rapid PVST+ Design

| Bundle | Member Ports | Protocol | Trunk Config |
| :--- | :--- | :--- | :--- |
| **Port-channel 1 (`Po1`)** | `S1 Fa0/19–20` ↔ `S2 Fa0/19–20` | LACP (`active` / `active`) | 802.1Q Trunk, Native `99`, Allowed `10,20,30,99` |
| **Port-channel 2 (`Po2`)** | `S2 Fa0/21–22` ↔ `S3 Fa0/21–22` | LACP (`active` / `active`) | 802.1Q Trunk, Native `99`, Allowed `10,20,30,99` |
| **Port-channel 3 (`Po3`)** | `S1 Fa0/23–24` ↔ `S3 Fa0/23–24` | LACP (`active` / `active`) | 802.1Q Trunk, Native `99`, Allowed `10,20,30,99` |

| Switch | Primary Root Bridge | Secondary Root Bridge |
| :--- | :--- | :--- |
| **S1** | `VLAN 10, 99` | `VLAN 20` |
| **S2** | `VLAN 20` | `VLAN 30` |
| **S3** | `VLAN 30` | `VLAN 10, 99` |

---

## VLAN & IPv4 Addressing Table

| Device | Interface / Port | VLAN | VLAN Name | IPv4 Address | Subnet Mask | Default Gateway |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **R1** | `Gi0/1.10` | `10` | `ADMIN` | `192.168.10.1` | `255.255.255.0` | N/A |
| **R1** | `Gi0/1.20` | `20` | `STAFF` | `192.168.20.1` | `255.255.255.0` | N/A |
| **R1** | `Gi0/1.30` | `30` | `GUEST` | `192.168.30.1` | `255.255.255.0` | N/A |
| **R1** | `Gi0/1.99` | `99` | `NATIVE` | `192.168.99.1` | `255.255.255.0` | N/A |
| **S1** | `Vlan99` (SVI) | `99` | `NATIVE` | `192.168.99.2` | `255.255.255.0` | `192.168.99.1` |
| **S2** | `Vlan99` (SVI) | `99` | `NATIVE` | `192.168.99.3` | `255.255.255.0` | `192.168.99.1` |
| **S3** | `Vlan99` (SVI) | `99` | `NATIVE` | `192.168.99.4` | `255.255.255.0` | `192.168.99.1` |
| **PC0** | `S1 Fa0/1` | `10` | `ADMIN` | `192.168.10.10` | `255.255.255.0` | `192.168.10.1` |
| **PC1** | `S1 Fa0/2` | `20` | `STAFF` | `192.168.20.10` | `255.255.255.0` | `192.168.20.1` |
| **PC2** | `S2 Fa0/1` | `20` | `STAFF` | `192.168.20.11` | `255.255.255.0` | `192.168.20.1` |
| **PC3** | `S2 Fa0/2` | `30` | `GUEST` | `192.168.30.10` | `255.255.255.0` | `192.168.30.1` |
| **PC4** | `S3 Fa0/1` | `30` | `GUEST` | `192.168.30.11` | `255.255.255.0` | `192.168.30.1` |
| **PC5** | `S3 Fa0/2` | `10` | `ADMIN` | `192.168.10.11` | `255.255.255.0` | `192.168.10.1` |

---

## Verification & Testing

* **EtherChannel Status (`show etherchannel summary`):** Confirmed `Po1`, `Po2`, and `Po3` report `(SU)` (Layer 2, in use) using `LACP`, with all physical member ports bundled as `(P)`.
* **Trunk & VLAN Verification (`show interfaces trunk`, `show vlan brief`):** Verified `Native vlan 99` and allowed VLANs `10,20,30,99` across `S1 Gi0/1`, `Po1`, `Po2`, and `Po3`, and confirmed access port assignments for `PC0`–`PC5`.
* **Rapid PVST+ Root Placement (`show spanning-tree`):** Verified `S1` acts as Root Bridge for `VLAN 10, 99`, `S2` for `VLAN 20`, and `S3` for `VLAN 30`, with alternate links blocked per VLAN to prevent loops.
* **Subinterface & Connectivity Checks (`show ip interface brief`, `ping`):** Verified `R1 Gi0/1` and all four subinterfaces (`.10`, `.20`, `.30`, `.99`) report `up/up`, and tested intra-VLAN (`PC0` ↔ `PC5`) and inter-VLAN connectivity across `VLAN 10`, `20`, `30`, and management `VLAN 99`.

---

## Folder Contents

* [`topology.pkt`](topology.pkt) — Cisco Packet Tracer simulation file
* [`diagram.png`](diagram.png) — Logical topology screenshot with VLAN, EtherChannel, and IP documentation
* [`configs/r1-running-config.txt`](configs/r1-running-config.txt) — Router `R1` running configuration
* [`configs/s1-running-config.txt`](configs/s1-running-config.txt) — Switch `S1` running configuration
* [`configs/s2-running-config.txt`](configs/s2-running-config.txt) — Switch `S2` running configuration
* [`configs/s3-running-config.txt`](configs/s3-running-config.txt) — Switch `S3` running configuration