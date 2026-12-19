# Cisco Packet Tracer Enterprise Networking Labs

A multi-branch collection of **Cisco Packet Tracer** enterprise networking topologies, IOS configurations, and simulation verifications covering LAN switching, inter-network static routing, router-based DHCP services, and dynamic routing protocols (**RIP** & **OSPF**).

> **Branch Overview:**
> - `main` — **Dynamic Routing: RIP & Multi-Area OSPF Configuration** (6-router RIP/OSPF + 4-router redundant failover topology)
> - [`variant/router-dhcp-services`](../../tree/variant/router-dhcp-services) — **Router DHCP Services & DORA Analysis** (Multi-subnet pools, dual-DHCP server contention, IOS DHCP server)
> - [`variant/multi-network-static-routing`](../../tree/variant/multi-network-static-routing) — **Connecting Multiple Networks & Hop-by-Hop ICMP Tracing** (WAN serial links, L2/L3 decapsulation & re-encapsulation)
> - [`variant/small-lan-switching`](../../tree/variant/small-lan-switching) — **Small LAN Switching & MAC Address Table Learning** (Star topology, Class B/C addressing, dual-switch 12-host interconnect)

---

## Problem Statement (Dynamic Routing — RIP & OSPF)
Configure, verify, and compare **RIP** (distance-vector) and **multi-area OSPF** (link-state, `router ospf 10`) dynamic routing across multi-router topologies in Cisco Packet Tracer:
1. Configure IP addressing and DCE serial clock rates across all point-to-point WAN links.
2. Enable **RIP** on a 6-router network, inspect learned routing tables (`show ip route`), and trace packet forwarding in Simulation Mode.
3. Replace RIP (`no router rip`) with **multi-area OSPF** (`router ospf 10`), analyze lowest-cost path selection across parallel branches, and verify convergence.
4. Build a **4-router redundant serial-link topology** to observe dynamic routing table updates and failover behavior.

---

## Topology & Verification Screenshots

### 6-Router RIP Topology
![RIP Topology](docs/images/rip-topology.png)

### RIP Routing Table Verification
![RIP Routing Table](docs/images/rip-routing-table.png)

### Multi-Area OSPF Topology
![OSPF Topology](docs/images/ospf-topology.png)

### OSPF Lowest-Cost Path Selection
![OSPF Path Selection](docs/images/ospf-path-selection.png)

### 4-Router Redundant Topology (Post-Lab)
![Post-Lab 4-Router Topology](docs/images/postlab-4router-topology.png)

### `show ip route` OSPF Output
![show ip route OSPF](docs/images/show-ip-route-ospf.png)

---

## Topology Files
- 6-Router RIP Topology: [`topologies/rip-6router-topology.pkt`](topologies/rip-6router-topology.pkt)
- Multi-Area OSPF Topology: [`topologies/ospf-multi-area-topology.pkt`](topologies/ospf-multi-area-topology.pkt)
- 4-Router Redundant Post-Lab: [`topologies/postlab-4router-redundant.pkt`](topologies/postlab-4router-redundant.pkt)
- 4-Router Redundant Archive: [`topologies/postlab-4router-redundant.pkz`](topologies/postlab-4router-redundant.pkz)

---

## How to Open & Verify
1. Install **Cisco Packet Tracer** (v8.x or newer recommended).
2. Open any `.pkt` / `.pkz` file from [`topologies/`](topologies/).
3. Run `show ip route`, `show ip ospf neighbor`, and `show ip protocols` in Router CLI.
4. Use **Simulation Mode** (ICMP filter) to trace hop-by-hop path selection and test link failover.
