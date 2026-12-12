# Multi-Router Enterprise Network: VLSM, OSPF, and DHCP

A Cisco Packet Tracer network engineering lab demonstrating Variable Length Subnet Masking (VLSM), single-area OSPF dynamic routing across a redundant three-router mesh, and automated host addressing via DHCP.

![Network Topology](cisco-packet-tracer-projects\vlsm-ospf-dhcp\topology\image.png)

## Network Overview
* **Routers:** 3x Cisco 2911 (`R1`, `R2`, `R3`) interconnected via redundant Serial WAN links
* **Switches:** 6x Cisco 2960-24TT (`Switch0` - `Switch5`)
* **End Devices:** 12x PCs (`PC0` - `PC11`) representing 6 distinct LAN segments ranging from 50 to 300 hosts
* **Routing Protocol:** OSPFv2 (Process ID `[11]`, Area `51`)
* **Address Assignment:** Router-based DHCPv4 pools with excluded gateway addresses

---

## VLSM IP Addressing Table

| LAN / Link | Host Requirement | Network Address | Subnet Mask | CIDR | Default Gateway | Broadcast Address |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **LAN 1 (Switch0)** | 300 Hosts | `[192.168.10.0]` | `[255.255.254.0]` | `/23` | `[192.168.10.254]` | `[192.168.11.255]` |
| **LAN 2 (Switch2)** | 250 Hosts | `[192.168.12.0]` | `[255.255.255.0]` | `/24` | `[192.168.12.254]` | `[x192.168.12.255]` |
| **LAN 3 (Switch3)** | 200 Hosts | `[192.168.13.0]` | `[255.255.255.0]` | `/24` | `[192.168.13.254]` | `[192.168.13.255]` |
| **LAN 4 (Switch5)** | 150 Hosts | `[192.168.14.0]` | `[255.255.255.0]` | `/24` | `[192.168.14.254]` | `[192.168.14.255]` |
| **LAN 5 (Switch4)** | 100 Hosts | `[192.168.15.0]` | `[255.255.255.128]` | `/25` | `[192.168.15.126]` | `[192.168.13.127]` |
| **LAN 6 (Switch1)** | 50 Hosts | `[192.168.15.128]` | `[255.255.255.192]` | `/26` | `[192.168.15.190]` | `[192.168.15.191]` |
| **WAN Link R0-R1** | 2 Hosts | `[192.168.15.192]` | `[255.255.255.252]` | `/30` | N/A | `[192.168.15.195]` |
| **WAN Link R0-R2** | 2 Hosts | `[192.168.15.196]` | `[255.255.255.252]` | `/30` | N/A | `[192.168.15.199]` |
| **WAN Link R1-R2** | 2 Hosts | `[192.168.15.200]` | `[255.255.255.252]` | `/30` | N/A | `[192.168.15.203]` |

---

## Key Configurations Implemented
* **Interface & WAN Setup:** Configured GigabitEthernet LAN gateways and Serial WAN point-to-point links with clock rates on DCE interfaces.
* **DHCP Services:** Configured excluded default-gateway addresses and local DHCP pools on `R1`, `R2`, and `R3` for all six subnets.
* **Dynamic Routing:** Enabled OSPFv2 Area 11 across all routers using exact wildcard masks for each VLSM subnet

---

## Verification & Testing
* **DHCP Lease Verification:** Confirmed all 12 PCs dynamically obtained valid IPv4 addresses, subnet masks, and default gateways.
* **OSPF Neighbor Adjacency:** Verified `FULL` neighbor states across all three routers using `show ip ospf neighbor`.
* **End-to-End Connectivity & Failover:** Verified 100% ICMP ping success across all subnets and tested link redundancy by shutting down one serial WAN link and confirming automatic OSPF route reconvergence.

---

## Repository Contents
* [`lab/vlsm-ospf-dhcp-topology.pkt`](lab/vlsm-ospf-dhcp-topology.pkt) — Cisco Packet Tracer simulation file
* [`configs/`](configs/) — Plain-text `running-config` exports for all three routers