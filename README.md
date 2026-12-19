# Small LAN Switching & MAC Address Table Analysis (Cisco Packet Tracer)

> Part of the **[Cisco Packet Tracer Enterprise Networking Labs](../../tree/main)** repository (see `main` for RIP & OSPF dynamic routing).

---

## Problem Statement
Build and analyze switched Local Area Networks (LANs) using star topology in Cisco Packet Tracer:
1. Build a multi-host star topology, assign **Class C** addresses to the first 6 PCs and **Class B** addresses to the remaining 3 PCs, and analyze whether PDU transmission succeeds.
2. Inspect the switch's dynamic learning via `show mac address-table` and correlate MAC-to-port mappings with generated traffic.
3. Extend the LAN to **12 hosts across two interconnected switches** using the appropriate crossover/uplink cable, verify end-to-end ping connectivity, and compare MAC tables learned on both switches.

---

## Topology & Verification Screenshots

### Small LAN Star Topology
![Small LAN Topology](docs/images/small-lan-topology.png)

### Switch MAC Address Table
![Switch MAC Table](docs/images/switch-mac-table.png)

### Post-Lab 12-Host Dual-Switch Topology
![Post-Lab 12-Host Topology](docs/images/postlab-12host-topology.png)

### Dual-Switch MAC Learning Verification
![Dual-Switch MAC Learning](docs/images/dual-switch-mac-learning.png)

---

## Topology Files
- Pre-Lab LAN Topology: [`topologies/prelab-lan.pkt`](topologies/prelab-lan.pkt)
- Post-Lab 12-Host Dual-Switch Topology: [`topologies/postlab-12host-dual-switch.pkt`](topologies/postlab-12host-dual-switch.pkt)

---

## How to Open & Verify
1. Open the `.pkt` files from [`topologies/`](topologies/) in **Cisco Packet Tracer**.
2. Send ICMP pings across hosts attached to different switches.
3. Open each switch's CLI and run `show mac address-table` to verify learned MAC-to-port mappings.
