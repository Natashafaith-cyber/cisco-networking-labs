# NTP (Network Time Protocol) Configuration & Authentication Lab
## 1. Overview & Objectives
This lab covers time synchronization across network devices using **NTP (Network Time Protocol)**,
including setting the software clock, configuring time zones, synchronizing to an external NTP server,
acting as an NTP master with a specified stratum, enabling NTP authentication, and updating hardware calendars.


### Lab Tasks Completed:
1. Configured the software clock on `R1`, `R2`, and `R3` to `12:00:00 Dec 30 2020` (UTC).
2. Configured the local time zone (`EAT`, UTC+3) on `R1`, `R2`, and `R3`.
3. Configured `R1` to synchronize to external NTP server `1.1.1.1` over the Internet (with default routing and OSPF preconfigured).
4. Configured `R1` as a **stratum 8** NTP master and synchronized `R2` and `R3` to `R1` using NTP authentication and `R1`'s physical interface IP addresses.
5. Enabled `ntp update-calendar` on `R1`, `R2`, and `R3` so NTP updates the hardware calendar periodically.

   ## 2. Network Topology & Time Sync Architecture

* **External Time Source (`1.1.1.1` / `SRV1`):** Reached via the Internet link (`203.0.113.0/30`) using `R1`'s default route.
* **Internal OSPF Core (`R1`, `R2`, `R3`):** Connected over `/30` point-to-point subnets (`192.168.12.0/30`, `192.168.13.0/30`, and `192.168.23.0/30`) with OSPF Area 0 preconfigured.
* **Hierarchy & Stratum:** An NTP server synced to a reference clock/upstream source operates one stratum level deeper than its upstream source; configuring `ntp master 8` on `R1` sets its advertised stratum to `8` for downstream clients (`R2` and `R3` synchronize at stratum `9` when synced to `R1`).

## 3. Key Concepts & Takeaways
* **Software Clock vs. Hardware Calendar:** `clock set` updates the IOS software clock in privileged EXEC mode, while `ntp update-calendar` synchronizes the hardware clock at regular intervals.
* **NTP Authentication:** Uses symmetric keys (`ntp authentication-key`), marks trusted keys (`ntp trusted-key`), and enforces authentication (`ntp authenticate`) so clients only accept time updates from authenticated peers/servers.
* **Packet Tracer Limitations:** Commands such as `ntp source` and viewing the hardware calendar (`show calendar`) are unsupported or limited in Packet Tracer, so `R1`'s physical interface IPs are targeted directly.
