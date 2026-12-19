# Configuring DHCP Services on a Router (Cisco Packet Tracer)

> Part of the **[Cisco Packet Tracer Enterprise Networking Labs](../../tree/main)** repository (see `main` for RIP & OSPF dynamic routing).

---

## Problem Statement
Design and verify **Dynamic Host Configuration Protocol (DHCP)** services in a multi-subnet Cisco Packet Tracer topology:
1. Trace the **DORA** handshake (`Discover`, `Offer`, `Request`, `Acknowledge`) in Simulation Mode across hosts obtaining dynamic leases.
2. Configure DHCP address pools across multiple LAN segments.
3. Introduce a **second DHCP server** on the same broadcast domain to analyze rogue/dual-server race conditions and address pool contention.
4. Configure **router-based DHCP services** directly on Cisco IOS to dynamically serve client subnets.

---

## Topology & Verification Screenshots

### DHCP Network Topology
![DHCP Network Topology](docs/images/dhcp-network-topology.png)

### Simulation Mode — DORA Process
![DHCP Simulation DORA](docs/images/dhcp-simulation-dora.png)

### Dual DHCP Servers Contention
![Dual DHCP Servers](docs/images/dual-dhcp-servers.png)

### Post-Lab Router DHCP Configuration
![Post-Lab Router DHCP](docs/images/postlab-router-dhcp.png)

---

## Topology Files
- Router DHCP Post-Lab Topology: [`topologies/router-dhcp-topology.pkt`](topologies/router-dhcp-topology.pkt)

---

## How to Open & Verify
1. Open [`topologies/router-dhcp-topology.pkt`](topologies/router-dhcp-topology.pkt) in **Cisco Packet Tracer**.
2. Switch to **Simulation Mode**, enable the `DHCP` filter, and renew IP leases on client PCs.
3. Check active pools and bindings via `show ip dhcp binding` and `show ip dhcp pool` on the router CLI.
