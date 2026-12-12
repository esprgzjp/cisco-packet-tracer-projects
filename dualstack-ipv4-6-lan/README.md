# Project 01: Dual-Stack IPv4/IPv6 Branch Office LAN

**Certification Track:** CCNA: Introduction to Networks (ITN)  
**Simulation Tool:** Cisco Packet Tracer  

A dual-stack enterprise branch network demonstrating IPv4 and IPv6 addressing, basic Cisco IOS device hardening, Switch Virtual Interface (SVI) management, and encrypted remote administration via SSHv2.

---

## Network Objectives
* **Device Hardening:** Configure hostnames, encrypted privileged EXEC passwords (`enable secret`), console/VTY access controls, password encryption, DNS lookup suppression, and legal MOTD banners across all routers and switches.
* **Secure Remote Management (SSHv2):** Configure IPv4 management SVIs (`VLAN 1`) and default gateways on `S1` and `S2`, generate 1024-bit RSA keys, and restrict VTY lines exclusively to SSHv2 (`transport input ssh`).
* **Dual-Stack IPv4/IPv6 Routing:** Enable `ipv6 unicast-routing` on `R1` and configure both IPv4 subnets and IPv6 Global Unicast (`/64`) + Link-Local (`fe80::1`) addresses across two separate LAN segments.
* **End-to-End Verification:** Validate dual-stack inter-LAN connectivity to an internal server and verify remote SSH login to both access switches.

---

## Dual-Stack IP Addressing Table

| Device | Interface | IPv4 Address | Subnet Mask | IPv6 Global Unicast | IPv6 Link-Local | Default Gateway |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **R1** | `G0/1` | `192.168.10.1` | `255.255.255.0` | `2001:db8:acad:10::1/64` | `fe80::1` | N/A |
| **R1** | `G0/2` | `192.168.11.1` | `255.255.255.0` | `2001:db8:acad:11::1/64` | `fe80::1` | N/A |
| **S1** | `Vlan1` | `192.168.10.2` | `255.255.255.0` | - | - | `192.168.10.1` |
| **PC1** | `Fa0` | `192.168.10.10` | `255.255.255.0` | `2001:db8:acad:10::2/64` | Auto | IPv4: `192.168.10.1`<br>IPv6: `fe80::1` |
| **PC2** | `Fa0` | `192.168.10.11` | `255.255.255.0` | `2001:db8:acad:10::3/64` | Auto | IPv4: `192.168.10.1`<br>IPv6: `fe80::1` |
| **S2** | `Vlan1` | `192.168.11.2` | `255.255.255.0` | - | - | `192.168.11.1` |
| **PC3** | `Fa0` | `192.168.11.3` | `255.255.255.0` | `2001:db8:acad:11::2/64` | Auto | IPv4: `192.168.11.1`<br>IPv6: `fe80::1` |
| **PC4** | `Fa0` | `192.168.11.4` | `255.255.255.0` | `2001:db8:acad:11::3/64` | Auto | IPv4: `192.168.11.1`<br>IPv6: `fe80::1` |
| **Server1** | `Fa0` | `192.168.10.5` | `255.255.255.0` | `2001:db8:acad:10::4/64` | Auto | IPv4: `192.168.10.1`<br>IPv6: `fe80::1` |

---

## Verification & Testing

* **Interface Status (`R1`, `S1`, `S2`):** Verified `up/up` Layer 1 and Layer 2 states and dual-stack IP assignments using `show ip interface brief` and `show ipv6 interface brief`.
* **SSHv2 Status (`S1`, `S2`):** Confirmed SSH version 2.0 is active via `show ip ssh` and successfully established remote sessions from `PC1` (`ssh -l admin 192.168.10.2` and `ssh -l admin 192.168.11.2`).
* **Dual-Stack Connectivity:** Verified 0% packet loss from `PC1` (LAN 1) to `Server1` (LAN 2) over both IPv4 (`ping 192.168.10.5`) and IPv6 (`ping 2001:db8:acad:10::4`).

---