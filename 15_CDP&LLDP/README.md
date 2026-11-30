# CDP & LLDP Discovery, Hardening & Verification Lab
## 1. Overview & Objectives
This lab covers Layer 2 neighbor discovery protocols **CDP (Cisco Discovery Protocol)** and **LLDP (Link Layer Discovery Protocol)** 
including mapping device interfaces and IP addresses across a multi-router/multi-switch topology, disabling CDP on host-facing ports and globally, 
enabling LLDP globally and per interface (`Tx`/`Rx`), and observing protocol/packet activity in Packet Tracer Simulation mode.

### Lab Tasks Completed:
1. Used CDP and show commands to discover and label interface IDs and IP addresses across `R1`, `R2`, `R3`, `SW1`, `SW2`, and `SW3`.
2. Disabled CDP on switch interfaces connected to end hosts (`PC1`, `PC2`, `PC3`) using `no cdp enable`.
3. Disabled CDP globally (`no cdp run`) across network devices.
4. Enabled LLDP globally (`lldp run`) and enabled `Tx` and `Rx` (`lldp transmit` / `lldp receive`) on inter-device links.
5. Verified connectivity and frame/packet forwarding in Simulation mode across the switches and end hosts (`PC1`, `PC2`, `PC3`).

## 2. Network Topology & Addressing Overview

The topology consists of three routers (`R1`, `R2`, `R3`), three switches (`SW1`, `SW2`, `SW3`), and three PCs (`PC1`, `PC2`, `PC3`):

* **Router-to-Router Links (`/30` subnets):** `10.0.12.0/30` (`R1`–`R2`), `10.0.13.0/30` (`R1`–`R3`), and `10.0.23.0/30` (`R2`–`R3`).
* **LAN 1 (`192.168.1.0/24`):** Connects `R1` (`GigabitEthernet0/0`, `.254`) through `SW1` to `PC1` (`FastEthernet0`, `.1`).
* **LAN 2 (`192.168.2.0/24`):** Connects `R2` (`GigabitEthernet1/0`, `.254`) through `SW2` to `PC2` (`FastEthernet0`, `.1`).
* **LAN 3 (`192.168.3.0/24`):** Connects `R3` (`GigabitEthernet2/0`, `.254`) through `SW3` to `PC3` (`FastEthernet0`, `.1`).

  ## 3. Key Concepts & Takeaways
* **CDP vs. LLDP:** CDP is Cisco-proprietary and active by default on Cisco IOS devices,
  whereas LLDP is the vendor-neutral IEEE 802.1AB standard requiring global and/or interface-level activation.
* **Port Hardening:** Turning off CDP on access ports facing PCs (`no cdp enable`) and globally (`no cdp run`)
  reduces unnecessary neighbor advertisement exposure on edge links.
* **Explicit LLDP `Tx`/`Rx`:** Enabling `lldp run` globally must be paired with `lldp transmit` and `lldp receive`
   on inter-device interfaces so neighbors can both advertise and learn link/device information.
