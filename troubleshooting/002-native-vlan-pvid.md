# TR-002 — Native VLAN mismatch and spanning-tree PVID inconsistency

**VLAN 999 forwarding restored · VLAN 1 finding open**

Cisco Packet Tracer · December 28, 2026

## Baseline

The [v0.1 core capture](../configurations/SW-CORE-validation.txt) logged native VLAN mismatches on Fa0/2 and Fa0/3. The [Operations](../documentation/evidence/v0.2/SW-OPS-baseline.txt) and [IT](../documentation/evidence/v0.2/SW-IT-baseline.txt) switches initially identified themselves as Switch. Their Fa0/24 trunks used native VLAN 1 while the core used 999. The access switches showed broken VLAN 1 states. The core showed broken VLAN 999 states. The two ends disagreed about the VLAN for untagged frames.

## Diagnosis and controlled recovery

[CDP, interface events, STP transitions and management pings](../documentation/evidence/v0.2/SW-CORE-Update.txt) establish the sequence below. CDP identified SW-ADMIN, SW-OPS and SW-IT on core Fa0/1, Fa0/2 and Fa0/3 respectively, each on remote Fa0/24.

The [SW-OPS](../documentation/evidence/v0.2/SW-OPS-validation-after.txt) and [SW-IT](../documentation/evidence/v0.2/SW-IT-validation-after.txt) uplinks were set to static trunk mode with native VLAN 999 and the same six allowed VLANs as the core. Despite alignment, the core forwarding list still omitted VLAN 999 on two trunks. SW-CORE was the VLAN 999 root bridge.

| Core observation for VLAN 999 | Fa0/1 | Fa0/2 | Fa0/3 | Management check |
|---|---|---|---|---|
| After alignment | FWD | BKN* | BKN* | Both affected ports flagged PVID_Inc |
| After shutdown and no shutdown on Fa0/2 | FWD | FWD | BKN* | SW-OPS returned 5/5 |
| After the same reset on Fa0/3 | FWD | FWD | FWD | All three access switches returned 5/5 each |

The final core trunk output includes VLANs 10, 20, 30, 40, 99 and 999 in the forwarding and unpruned list on all three links. Recovery followed the resets. The evidence does not establish why the inconsistent state persisted or identify an IOS or simulator defect.

## Residual finding

[Access-switch rechecks](../documentation/evidence/v0.2/SW-Re-checks.txt) still show VLAN 1 PVID inconsistencies on both Fa0/24 ports. VLAN 1 is intentionally excluded from the allowed list. Both ports show root forwarding for VLAN 999 and all six intended VLANs forwarding. The VLAN 1 finding remains an accepted v0.2 limitation pending investigation.

## Lessons Learned

Check native VLANs at both ends, then compare allowed, active and forwarding lists with per-VLAN STP output. A connected trunk alone cannot establish forwarding. Save the baseline, change one link at a time and immediately verify the affected VLAN and management path before touching the next link.
