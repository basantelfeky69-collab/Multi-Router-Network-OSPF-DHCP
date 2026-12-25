# Multi-Router Network Design (OSPF, DHCP & Server Services)

A complete network topology designed and implemented using **Cisco Packet Tracer**. The project covers IP subnetting, dynamic routing, automated IP assignment, and core application server services across multiple LAN segments.

##  Project Overview
This project connects four separate LAN networks using four routers linked via Serial interfaces, starting from the base network `192.168.1.0`. Every subnet is properly segmented, dynamically routed, and configured to communicate seamlessly with centralized server services.

##  Implemented Features
* **IP Subnetting:** Divided the `192.168.1.0` network into optimized subnets for each LAN and point-to-point router link.
* **Dynamic Routing (OSPF):** Configured Open Shortest Path First (OSPF) across all four routers to enable full end-to-end connectivity.
* **DHCP Configuration:** Set up DHCP pools on each router to automatically assign IP addresses, subnet masks, and default gateways to all connected PCs.
* **Server Services:** Configured a centralized server (`Server0`) providing:
  * **HTTP** (Web service)
  * **DNS** (Domain Name System)
  * **FTP** (File Transfer Protocol)
  * **Email** (SMTP/POP3)

##  Network Topology
* **Routers:** 4 × Router-PT (`Router0` – `Router3`) connected via Serial links (`Se2/0`, `Se3/0`).
* **Switches:** 4 × Cisco 2960-24TT switches managing the local LANs.
* **End Devices:** Multiple PCs across the four subnets + 1 centralized server (`Server0`).

##  Tools Used
* **Cisco Packet Tracer**

##  How to Run
1. Download the `.pkt` file from this repository.
2. Open it using **Cisco Packet Tracer**.
3. Verify connectivity by pinging between PCs in different subnets or accessing the configured HTTP/FTP/Email services via the server's domain name.
