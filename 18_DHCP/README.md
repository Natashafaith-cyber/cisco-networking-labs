# DHCP Server, Client & Relay Agent Lab
## 1. Overview & Objectives
This lab covers **DHCPv4 (Dynamic Host Configuration Protocol)** server pool configuration, IP address exclusions,
DHCP client interfaces, and **DHCP relay agent (`ip helper-address`)** forwarding across routed subnets.

### Lab Tasks Completed:
1. Configured three DHCP pools on `R2` (`POOL1` for `192.168.1.0/24`, `POOL2` for `192.168.2.0/24`, and `POOL3` for `203.0.113.0/30`) with appropriate excluded addresses, DNS server (`8.8.8.8`), domain name (`jeremysitlab.com`), and default gateways (`R1` and `R2`).
2. Configured `R1`'s `GigabitEthernet0/0` interface as a DHCP client (`ip address dhcp`) and verified the dynamically assigned IP address from `POOL3`.
3. Configured `R1` as a DHCP relay agent (`ip helper-address`) for the `192.168.1.0/24` subnet so `PC1`'s broadcast DHCP requests are forwarded to `R2`.
4. Requested and renewed IP addresses from the CLI on `PC1` and `PC2` and verified lease assignments.
