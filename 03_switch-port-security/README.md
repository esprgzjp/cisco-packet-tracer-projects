# Project 03: Switch Port Security & Layer 2 Diagnostics

**Certification Track:** CCNA: Introduction to Networks (ITN)  
**Simulation Tool:** Cisco Packet Tracer  

A Layer 2 security and diagnostics lab demonstrating unused switch port lockdown via a blackhole VLAN, dynamic sticky MAC address binding, and comparative port-security violation enforcement (`restrict` vs. `shutdown`) across two access switches.

---

## Network Objectives
* **Unused Port Lockdown:** Create `VLAN 999` (`blackhole`), assign all inactive FastEthernet and GigabitEthernet ports to it, and administratively shut them down to mitigate unauthorized physical access.
* **Switch Port Security & Sticky MACs:** Enable port security on active host access ports (`Fa0/2`-`Fa0/3`) with a maximum limit of `1` MAC address and dynamic sticky MAC address learning (`mac-address sticky`).
* **Violation Mode Comparison:** Configure `restrict` violation mode on `S1` (dropping unauthorized frames and logging violation counters while keeping the port active) and `shutdown` violation mode on `S2` (transitioning the port into an `err-disabled` state upon violation).
* **Layer 2 Diagnostics & Recovery:** Verify MAC address table bindings, inspect port-security counters, trigger live violations using an unauthorized host (`Rogue-Laptop`), and execute interface recovery (`shutdown` / `no shutdown`).

---

## Device & Physical Topology

| Device | Model | Role | Connected Ports |
| :--- | :--- | :--- | :--- |
| **R1** | Cisco 2911 | Inter-LAN Gateway Router | `Gi0/1` - `S1 Fa0/1`<br>`Gi0/2` - `S2 Fa0/1` |
| **S1** | Cisco 2960-24TT | LAN 1 Access Switch (`shutdown` policy) | `Fa0/1` - `R1 Gi0/1`<br>`Fa0/2` - `PC0`<br>`Fa0/3` - `PC1`<br>`Fa0/4-24, Gi0/1-2` - `VLAN 999` (Shutdown) |
| **S2** | Cisco 2960-24TT | LAN 2 Access Switch (`restrict` policy) | `Fa0/1` - `R1 Gi0/2`<br>`Fa0/2` - `PC2`<br>`Fa0/3` - `PC3`<br>`Fa0/4-24, Gi0/1-2` - `VLAN 999` (Shutdown) |
| **PC0 - PC3** | PC-PT | Authorized Client Workstations | `FastEthernet0` |
| **Rogue-Laptop** | Laptop-PT | Unauthorized Violation Test Host | `FastEthernet0` (Swapped onto `Fa0/3` during testing) |

---

## IPv4 Addressing & Security Policy Table

| Device | Interface | IPv4 Address | Subnet Mask | Default Gateway | Port Security Policy |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **R1** | `Gi0/1` | `192.168.10.254` | `255.255.255.0` | N/A | - |
| **R1** | `Gi0/2` | `192.168.20.254` | `255.255.255.0` | N/A | - |
| **S1** | `Vlan1` (SVI) | `192.168.10.253` | `255.255.255.0` | `192.168.10.254` | Management SVI |
| **PC0** | `S1 Fa0/2` | `192.168.10.1` | `255.255.255.0` | `192.168.10.254` | Max: `1` \| Sticky MAC \| Violation: `restrict` |
| **PC1** | `S1 Fa0/3` | `192.168.10.2` | `255.255.255.0` | `192.168.10.254` | Max: `1` \| Sticky MAC \| Violation: `restrict` |
| **S2** | `Vlan1` (SVI) | `192.168.20.253` | `255.255.255.0` | `192.168.20.254` | Management SVI |
| **PC2** | `S2 Fa0/2` | `192.168.20.1` | `255.255.255.0` | `192.168.20.254` | Max: `1` \| Sticky MAC \| Violation: `shutdown` |
| **PC3** | `S2 Fa0/3` | `192.168.20.2` | `255.255.255.0` | `192.168.20.254` | Max: `1` \| Sticky MAC \| Violation: `shutdown` |
| **Rogue-Laptop** | `Fa0` | `192.168.10.50` / `.20.50` | `255.255.255.0` | `.10.254` / `.20.254` | Unauthorized Test Endpoint |

---

## Violation Testing & Diagnostics Summary

* **Sticky MAC Binding (`show mac address-table` & `show port-security`):** Verified that `S1` and `S2` dynamically learned and saved the MAC addresses of `PC0`-`PC3` into the running configuration (`CurrentAddr: 1`) prior to violation testing.
* **Test 1 - `shutdown` Mode & Recovery (`S2 Fa0/3`):** Replacing `PC3` with `Rogue-Laptop` (`192.168.20.50`) immediately disabled the interface (`Secure-shutdown` / `err-disabled` under `show interfaces status`). After reconnecting `PC3`, normal operation was restored by resetting the interface (`shutdown` followed by `no shutdown`).
* **Test 2 - `restrict`  Mode (`S1 Fa0/3`):** Replacing `PC1` with `Rogue-Laptop` (`192.168.10.50`) blocked all unauthorized ICMP traffic while keeping the physical interface `Secure-up`. Inspecting `show port-security interface fa0/3` confirmed the `Security Violation Count` incremented, and reconnecting `PC1` restored normal connectivity immediately without administrator intervention.

---