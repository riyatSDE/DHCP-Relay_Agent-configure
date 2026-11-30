# DHCP-Relay_Agent-configure
Cisco Packet Tracer lab demonstrating DHCP Relay Agent (ip helper-address) configuration to dynamically assign IP addresses across multiple subnets.
## 📌 Project Overview
By default, routers do not forward broadcast packets (such as DHCP Discover messages) across different networks. In this lab, a Cisco router is configured as a **DHCP Relay Agent** to convert client DHCP broadcasts into unicast packets and forward them directly to the DHCP server.

### Key Concepts Covered:
- Centralized DHCP Server Pool Configuration
- IP Helper-Address (`ip helper-address`) Setup
- Inter-Network Routing between Subnets
- Dynamic IP Verification on End Devices

---

## 📂 Repository Contents
* **`DHCP Relay_Agent configure.pkt`** — Complete Cisco Packet Tracer topology and configuration file.
* **`route 0.png` & `router 1.png`** — Router CLI configuration and interface status screenshots.
* **`PC 0.png` & `PC 1.png`** — Verification screenshots showing successful dynamic IP assignment on client PCs.
