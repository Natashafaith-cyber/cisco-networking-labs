# DNS Configuration & Name Resolution Lab
## 1. Overview & Objectives
This lab covers **DNS (Domain Name System)** client and router configuration, static local host mappings on a Cisco IOS router, 
default routing toward an external network, and inspecting DNS/ICMP traffic in Packet Tracer **Simulation mode**.

### Lab Tasks Completed:
1. Configured a default static route on `R1` pointing toward the Internet gateway (`203.0.113.2`).
2. Configured `PC1`, `PC2`, and `PC3` to use `1.1.1.1` as their DNS server.
3. Configured `R1` to use `1.1.1.1` as its DNS server (`ip name-server 1.1.1.1`), added static host entries (`ip host`) on `R1` for `PC1`, `PC2`, and `PC3`, and tested name resolution by pinging `PC1` by hostname from `R1`.
4. Switched to **Simulation mode** and pinged `youtube.com` by name from `PC1` to analyze the DNS query/response and ICMP packets exchanged.

   ## 2. Network Topology & Addressing Overview
   * **Internal LAN (`192.168.0.0/24`):** Connects `PC1` (`.1`), `PC2` (`.2`), and `PC3` (`.3`) through switch `SW1` to router `R1` (`GigabitEthernet0/1`, `.254`).
* **WAN / Internet Link (`203.0.113.0/30`):** Connects `R1` (`GigabitEthernet0/0`, `.1`) to the Internet cloud/router (`.2`), providing reachability to external DNS (`1.1.1.1`) and `youtube.com`.
