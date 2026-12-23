# TR-001 — Missing Endpoint Default Gateway

## Issue Summary
Endpoints successfully communicated within their local VLAN but failed to reach destinations in other VLANs.

## Observed Symptoms
- Successful communication between Administration PCs.
- Successful ping to the local VLAN gateway (192.168.10.1).
- Failed ping to the core management interface (192.168.99.1).
- Failed ping to the Administration switch management interface (192.168.99.11).

## Diagnostic Process
1. Verified VLAN creation and access port assignments.
2. Verified 802.1Q trunk operation.
3. Confirmed spanning tree forwarding status.
4. Verified core switch routing table and SVI operational status.
5. Reviewed endpoint IPv4 configuration.

## Root Cause
Default gateways were omitted during the initial static IPv4 configuration of PCs and servers.

## Corrective Action
Configured each affected endpoint with the default gateway for its VLAN.

| VLAN | Default Gateway |
|---|---|
| 10 | 192.168.10.1 |
| 20 | 192.168.20.1 |
| 30 | 192.168.30.1 |
| 40 | 192.168.40.1 |

## Validation
- Intra-VLAN connectivity: Passed.
- Local gateway connectivity: Passed.

After the gateway settings were corrected, the user confirmed that connectivity retests succeeded. No separate server-specific result was reported.

## Supporting Evidence

The [ping transcript](../screenshots/TR-001/ping-results.md) records packet counts from both screenshots.

- [Before gateway configuration](../screenshots/TR-001/Screenshot%202026-12-22%20193424.png) — All four pings to each management interface timed out.
- [After gateway configuration](../screenshots/TR-001/Screenshot%202026-12-22%20193442.png) — Both the core switch (`192.168.99.1`) and the Administration switch (`192.168.99.11`) replied to all four pings, with 0% packet loss.

## Lessons Learned
Successful local subnet communication does not guarantee connectivity to remote subnets. Endpoint addressing, subnet masks, and default gateways should be verified before investigating more complex routing or switching issues.

## Preventive Action
Include default gateway verification in the endpoint deployment and network validation checklists.

## Status
Resolved — Verified.
