# Enterprise Network Infrastructure Lab

**In Progress · v0.2 · December 28, 2026**

In this hands-on Cisco Packet Tracer lab, I configured the Operations and IT access switches, traced a native VLAN mismatch with CDP and per-VLAN spanning tree, and verified routed connectivity. The final test set returned **55/55 replies** across 13 paths.

[Implementation and release notes](documentation/v0.2.md) · [Connectivity matrix](documentation/connectivity-v0.2.md) · [Topology](diagrams/topology.md) · [Roadmap](documentation/v0.2.md#roadmap) · [v0.1 baseline](documentation/v0.1.md)

## Lab environment and topology

Cisco Packet Tracer **9.0.1.0858**. This portfolio documents the implementation through sanitized transcripts, test results and screenshots. Simulation files are intentionally excluded from public distribution.

![Original Packet Tracer topology showing the core, access switches, routers and VLANs 10, 20, 30 and 40](diagrams/enterprise-network-topology-v0.1.png)

| Device | Model and connections | Implementation status |
|---|---|---|
| SW-CORE | Catalyst 3560-24PS, IOS 12.2(37)SE1, three access uplinks | All three trunks forward VLAN 999 |
| SW-ADMIN | Catalyst 2960-24TT, IOS 15.0(2)SE4, PC0–PC2 | Configured and validated for Administration and management |
| SW-OPS | 2960-24TT, PC3–PC5 | VLAN 20 access · management 192.168.99.12 |
| SW-IT | 2960-24TT, PC6–PC7, SRV-DHCP-DNS and SRV-WEB | VLAN 30 and 40 access · management 192.168.99.13 |
| R1-EDGE and R2-ISP | 2911 routers, core to edge to ISP | Configuration pending |

## VLAN and IP addressing plan

| VLAN | Purpose | IPv4 network | Core SVI / gateway | Access status |
|---|---|---|---|---|
| 10 | Administration | 192.168.10.0/24 | 192.168.10.1 | SW-ADMIN Fa0/1–3 connected in VLAN 10 |
| 20 | Operations | 192.168.20.0/24 | 192.168.20.1 | SW-OPS Fa0/1–3 |
| 30 | IT | 192.168.30.0/24 | 192.168.30.1 | SW-IT Fa0/1–2 |
| 40 | Servers | 192.168.40.0/24 | 192.168.40.1 | SW-IT Fa0/3–4 |
| 99 | Management | 192.168.99.0/24 | 192.168.99.1 | SW-ADMIN .11, SW-OPS .12, SW-IT .13 |
| 999 | Native | None documented | No SVI configured | Matched on all three uplinks |

## Implementation and validation

The [IOS captures](documentation/v0.2.md#access-layer) show static access ports, PortFast, BPDU Guard, management SVIs and saved settings on SW-OPS and SW-IT. CDP maps SW-CORE Fa0/1, Fa0/2 and Fa0/3 to SW-ADMIN, SW-OPS and SW-IT respectively, each on Fa0/24.

All three 802.1Q core trunks use native VLAN 999 and forward VLANs 10, 20, 30, 40, 99 and 999. SW-CORE is the VLAN 999 root. [PC3, PC6, server and core tests](documentation/connectivity-v0.2.md) verify representative reachability. Application services and security isolation remain unverified.

### v0.1 validation baseline

| Check | Observed result |
|---|---|
| Configuration persistence | Verified for SW-CORE and SW-ADMIN. Both captures include running and startup configurations. |
| [Core routing](configurations/SW-CORE-validation.txt) | `ip routing` enabled. Five directly connected /24 routes via VLANs 10, 20, 30, 40 and 99. No default route. |
| [Administration uplink](configurations/SW-ADMIN-validation.txt) | CDP confirms SW-ADMIN Fa0/24 to SW-CORE Fa0/1. Both ends trunk using 802.1Q with native VLAN 999. |
| VLAN forwarding | Both ends allow 10, 20, 30, 40, 99 and 999. Only 10, 99 and 999 are active and forwarding on SW-ADMIN. |
| Management ping | SW-ADMIN to 192.168.99.1 returned 4/5 replies, then 5/5. The cause of the initial loss is unconfirmed. |
| [Core interfaces](configurations/SW-CORE-interface-validation.txt) | All five routed SVIs are operational. Fa0/1–3 connected as trunks. VLANs 10, 20, 30, 40 and 99 all show up/up. |
| [PC0 connectivity](documentation/PC0-connectivity-validation.txt) | PC0 (192.168.10.10/24) received 12/12 replies overall, 4/4 each from its gateway 192.168.10.1, the core at 192.168.99.1 and SW-ADMIN at 192.168.99.11. |
| TR-001 endpoint retest | Both management destinations went from 0/4 to 4/4 replies each. No separate server test was recorded. |

The switch files contain sanitized console transcripts, including running and startup configurations. They are evidence, not configuration scripts. A connected route alone does not prove endpoint reachability.

## Troubleshooting

- [TR-001 — Missing Endpoint Default Gateway](troubleshooting/001-missing-default-gateway.md) (Resolved — Verified). [Original screenshots and transcript](screenshots/TR-001/).
- [TR-002 — Native VLAN mismatch and PVID inconsistency](troubleshooting/002-native-vlan-pvid.md). VLAN 999 forwarding recovered. SW-OPS and SW-IT still report a VLAN 1 inconsistency on Fa0/24. VLAN 1 is excluded from the trunks.

## Lessons Learned

- **Access layer.** Match MAC table entries to endpoint addresses and check the saved configuration. Verify each VLAN after a controlled reset. [Phase two lessons](documentation/v0.2.md#lessons-learned)

- **Core switching and routing.** Check the native VLAN and spanning-tree state on both sides. A trunk can be up while a single VLAN is blocked.
- **Administration access.** Compare the allowed VLAN list with the active and forwarding lists before assessing reachability.
- **Endpoint troubleshooting.** Verify the gateway alongside the IP address and mask. Local traffic can succeed with no route off the subnet.

Every implementation phase must include a **Lessons Learned** section covering observations, evidence, limitations and the next verification step. Use the [phase template](documentation/phase-template.md).

## Security and privacy

This simulated lab uses private IPv4 addresses. The original project stays local. The repository excludes Packet Tracer project and activity files.
