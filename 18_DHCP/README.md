# DHCP Server, Client & Relay Agent Lab
## 1. Overview & Objectives
This lab covers **DHCPv4 (Dynamic Host Configuration Protocol)** server pool configuration, IP address exclusions,
DHCP client interfaces, and **DHCP relay agent (`ip helper-address`)** forwarding across routed subnets.

### Lab Tasks Completed:
1. Configured three DHCP pools on `R2` (`POOL1` for `192.168.1.0/24`, `POOL2` for `192.168.2.0/24`, and `POOL3` for `203.0.113.0/30`) with appropriate excluded addresses, DNS server (`8.8.8.8`), domain name (`jeremysitlab.com`), and default gateways (`R1` and `R2`).
2. Configured `R1`'s `GigabitEthernet0/0` interface as a DHCP client (`ip address dhcp`) and verified the dynamically assigned IP address from `POOL3`.
3. Configured `R1` as a DHCP relay agent (`ip helper-address`) for the `192.168.1.0/24` subnet so `PC1`'s broadcast DHCP requests are forwarded to `R2`.
4. Requested and renewed IP addresses from the CLI on `PC1` and `PC2` and verified lease assignments.

## 2. Network Topology & DHCP Architecture

* **DHCP Server (`R2`):** Hosts the DHCP pools for `192.168.1.0/24` (`POOL1`), `192.168.2.0/24` (`POOL2`), and `203.0.113.0/30` (`POOL3`), serving `PC2` directly on `192.168.2.0/24` and `R1` (`G0/0`) on `203.0.113.0/30`.
* **DHCP Relay & Client (`R1`):** Acts as a DHCP client on `GigabitEthernet0/0` (`203.0.113.0/30`) and relays DHCP broadcast traffic from `PC1` (`192.168.1.0/24`, entering on `GigabitEthernet0/1`) as unicast packets toward `R2`.
* **End Hosts (`PC1` & `PC2`):** Obtain IPv4 addresses, subnet masks, default gateways, DNS (`8.8.8.8`), and domain suffix (`jeremysitlab.com`) dynamically via DHCP.

## 3. Key Concepts & Takeaways
* **Excluded Addresses (`ip dhcp excluded-address`):** Reserves static/infrastructure addresses (such as router gateways `.1` through `.10` on the LANs and `.1` on `203.0.113.0/30`) so they are not dynamically leased to clients.
* **DHCP Relay Agent (`ip helper-address`):** Because routers do not forward Layer 2 broadcast DHCP discovery packets across broadcast domains, `ip helper-address <DHCP-server-IP>` converts client broadcasts into unicast packets directed to the DHCP server (and forwards standard helper services such as DHCP/BOOTP).
* **Router as DHCP Client (`ip address dhcp`):** Allows a router interface to dynamically acquire its IP address and subnet mask from an upstream DHCP server.
