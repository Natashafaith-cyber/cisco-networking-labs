# SNMP Configuration, Monitoring, and Management Lab
## Overview
This lab demonstrates how to configure Simple Network Management Protocol (SNMP) community strings on a Cisco router (`R1`), 
query system and interface telemetry using SNMP `Get` operations from a management host (`PC1`), a
and modify a device parameter (`sysName`) remotely using an SNMP `Set` operation.

## Topology & Addressing
- **R1 (Router):** `GigabitEthernet0/0` — `192.168.1.254/24`.
- **SW1 (Switch):** Layer 2 interconnect between `R1` and `PC1`.
- **PC1 (Management Workstation):** `192.168.1.1/24` (using the MIB Browser).

  ## Lab Objectives
1. Configure read-only (`Cisco1`) and read/write (`Cisco2`) SNMP communities on `R1`.
2. Query `R1` from `PC1` via the MIB Browser using SNMP `Get` to inspect:
   - System uptime (`sysUpTime`).
   - Configured hostname (`sysName`).
   - Total interface count (`ifNumber`).
   - Interface names/descriptions (`ifDescr`) and operational status (`ifOperStatus`).
   - Additional system details (`sysDescr`, `sysContact`, `sysLocation`).
3. Remotely update `R1`'s hostname from `PC1` using an SNMP `Set` request.

## Key OIDs Reference
| Object | OID | Purpose |
| :--- | :--- | :--- |
| `sysDescr` | `1.3.6.1.2.1.1.1.0` | Device/IOS description |
| `sysUpTime` | `1.3.6.1.2.1.1.3.0` | Time since last network management re-initialization |
| `sysContact` | `1.3.6.1.2.1.1.4.0` | Configured system contact |
| `sysName` | `1.3.6.1.2.1.1.5.0` | System hostname (readable & writable via `rw` community) |
| `sysLocation` | `1.3.6.1.2.1.1.6.0` | Physical system location |
| `ifNumber` | `1.3.6.1.2.1.2.1.0` | Number of network interfaces |
| `ifDescr` | `1.3.6.1.2.1.2.2.1.2` | Interface descriptions/names |
| `ifOperStatus` | `1.3.6.1.2.1.2.2.1.8` | Operational state of each interface |


## Verification & Security Notes
- Verify reachability between `PC1` (`192.168.1.1`) and `R1` (`192.168.1.254`) before running SNMP queries.
- Community strings in SNMPv1/v2c (`Cisco1`, `Cisco2`) are transmitted in cleartext; in production networks,
   prefer **SNMPv3** with authentication and encryption (`authPriv`) and restrict access with ACLs.
