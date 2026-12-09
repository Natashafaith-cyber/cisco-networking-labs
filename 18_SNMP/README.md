# SNMP Configuration, Monitoring, and Management Lab
## Overview
This lab demonstrates how to configure Simple Network Management Protocol (SNMP) community strings on a Cisco router (`R1`), 
query system and interface telemetry using SNMP `Get` operations from a management host (`PC1`), a
and modify a device parameter (`sysName`) remotely using an SNMP `Set` operation.

## Topology & Addressing
- **R1 (Router):** `GigabitEthernet0/0` — `192.168.1.254/24`[cite: 1]
- **SW1 (Switch):** Layer 2 interconnect between `R1` and `PC1`[cite: 1]
- **PC1 (Management Workstation):** `192.168.1.1/24` (using the MIB Browser)[cite: 1]
