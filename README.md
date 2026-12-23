# Enterprise Network Infrastructure Lab

**v0.1 · VLAN segmentation, inter-VLAN routing and troubleshooting**

This Cisco Packet Tracer lab connects an Administration access switch to a multilayer core. The core routes five local networks. The evidence covers the Administration uplink and selected management destinations. Other access switches and WAN routing are pending.

[v0.1 release](https://github.com/coreybeingcorey-oss/enterprise-network-infrastructure-lab/releases/tag/v0.1) · [Release notes and readiness review](documentation/v0.1.md) · [Topology diagram](diagrams/topology.md)

## Lab environment and topology

Cisco Packet Tracer **9.0.1.0858**. This portfolio documents the implementation through sanitized transcripts, test results and screenshots. Simulation files are intentionally excluded from public distribution.

![Original Packet Tracer topology showing the core, access switches, routers and VLANs 10, 20, 30 and 40](diagrams/enterprise-network-topology-v0.1.png)

| Device | Model and connections | Implementation status |
|---|---|---|
| SW-CORE | Catalyst 3560-24PS, IOS 12.2(37)SE1, three access uplinks | Configured. Two uplinks have accepted v0.1 limitations. |
| SW-ADMIN | Catalyst 2960-24TT, IOS 15.0(2)SE4, PC0–PC2 | Configured and validated for Administration and management |
| SW-OPS | 2960-24TT, PC3–PC5 | Configuration pending |
| SW-IT | 2960-24TT, PC6–PC7, SRV-DHCP-DNS and SRV-WEB | Configuration pending |
| R1-EDGE and R2-ISP | 2911 routers, core to edge to ISP | Configuration pending |

## VLAN and IP addressing plan

| VLAN | Purpose | IPv4 network | Core SVI / gateway | Access status |
|---|---|---|---|---|
| 10 | Administration | 192.168.10.0/24 | 192.168.10.1 | SW-ADMIN Fa0/1–3 connected in VLAN 10 |
| 20 | Operations | 192.168.20.0/24 | 192.168.20.1 | SW-OPS pending |
| 30 | IT | 192.168.30.0/24 | 192.168.30.1 | SW-IT pending |
| 40 | Servers | 192.168.40.0/24 | 192.168.40.1 | Server access ports pending |
| 99 | Management | 192.168.99.0/24 | 192.168.99.1 | SW-ADMIN Vlan99 up/up at 192.168.99.11/24, gateway 192.168.99.1 |
| 999 | Native | None documented | No SVI configured | Matched on Administration uplink only |

## Implementation and validation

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
- **Accepted v0.1 scope limitation — Native VLAN mismatch.** CDP reports native VLAN 999 on SW-CORE Fa0/2 and Fa0/3 versus VLAN 1 on each peer Fa0/24.
- **Accepted v0.1 scope limitation — Spanning-tree inconsistency.** Both ports show `BKN*` and `*PVID_Inc` for VLAN 999. VLANs 10, 20, 30, 40 and 99 show forwarding on the core side. Remediation and retesting are deferred to a future lesson.

## Accepted v0.1 scope limitations and planned work

The two findings above remain unresolved. Pending access switches, routers, server configuration and additional connectivity tests are outside this release.

Configure SW-OPS and SW-IT, resolve the two uplink findings, and validate endpoint and server paths. Router configuration, DHCP, DNS, web services, OSPF, ACLs and Wireshark analysis remain outside the verified scope.

## Lessons Learned

- **Core switching and routing.** Check the native VLAN and spanning-tree state on both sides. A trunk can be up while a single VLAN is blocked.
- **Administration access.** Compare the allowed VLAN list with the active and forwarding lists before assessing reachability.
- **Endpoint troubleshooting.** Verify the gateway alongside the IP address and mask. Local traffic can succeed with no route off the subnet.

Every implementation phase must include a **Lessons Learned** section covering observations, evidence, limitations and the next verification step. Use the [phase template](documentation/phase-template.md).

## Security and privacy

This simulated lab uses private IPv4 addresses. The original project stays local. The repository excludes Packet Tracer project and activity files.
