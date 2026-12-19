# Connecting Multiple Networks & Static Routing (Cisco Packet Tracer)

> Part of the **[Cisco Packet Tracer Enterprise Networking Labs](../../tree/main)** repository (see `main` for RIP & OSPF dynamic routing).

---

## Problem Statement
Interconnect multiple separate LAN subnets through routers and synchronous serial **WAN links** in Cisco Packet Tracer:
1. Assign IP addressing schemes, default gateways, and serial link configurations across routers.
2. Verify inter-network connectivity using PDU tests and identify failure causes when routes are missing (`100% packet loss`).
3. Configure static routing and trace an **ICMP Echo Request hop-by-hop** in Simulation Mode to inspect **Layer 2 frame decapsulation/re-encapsulation** and **Layer 3 IP header** forwarding at each router.

---

## Topology & Verification Screenshots

### Multi-Network Topology
![Multi-Network Topology](docs/images/multi-network-topology.png)

### PDU Connectivity Verification
![PDU Verification](docs/images/pdu-verification.png)

### Post-Lab Static Routing Topology
![Post-Lab Topology](docs/images/postlab-topology.png)

### Hop-by-Hop ICMP Trace (Simulation Mode)
![ICMP Hop-by-Hop Trace](docs/images/icmp-hop-by-hop-trace.png)

---

## Topology Files
- In-Lab Multi-Network Topology: [`topologies/inlab-multi-network.pkt`](topologies/inlab-multi-network.pkt)
- Verified Multi-Network Topology: [`topologies/multi-network-verified.pkt`](topologies/multi-network-verified.pkt)
- Post-Lab Static Routing Topology: [`topologies/postlab-static-routing.pkt`](topologies/postlab-static-routing.pkt)

---

## How to Open & Verify
1. Open any `.pkt` file from [`topologies/`](topologies/) in **Cisco Packet Tracer**.
2. Inspect routes with `show ip route` on each router CLI.
3. Trace ICMP Echo Request/Reply packets in **Simulation Mode** to observe L2 MAC rewrites at each hop.
