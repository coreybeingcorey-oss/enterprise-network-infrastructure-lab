# v0.2 connectivity validation

Each endpoint used a /24 mask and its local .1 gateway. The table counts the final recorded series for each source and target. It excludes baseline traffic, the intermediate core check and separate switch-to-core checks.

| Source and evidence | Targets | Replies | Loss |
|---|---|---:|---:|
| [SW-CORE](evidence/v0.2/SW-CORE-Update.txt) | 192.168.99.11, 192.168.99.12, 192.168.99.13 | 3 × 5 = 15/15 | 0% |
| [PC3](evidence/v0.2/PC3-connectivity-validation.txt) · 192.168.20.10 | 192.168.20.1, 192.168.10.10, 192.168.30.11, 192.168.40.10, 192.168.40.11, 192.168.99.12 | 6 × 4 = 24/24 | 0% |
| [PC6](evidence/v0.2/PC6-connectivity-validation.txt) · 192.168.30.10 | 192.168.30.1, 192.168.20.10 | 2 × 4 = 8/8 | 0% |
| [SRV-DHCP-DNS](evidence/v0.2/SRV-DHCP-DNS-connectivity-validation.txt) · 192.168.40.10 | 192.168.40.1, 192.168.20.10 | 2 × 4 = 8/8 | 0% |
| **Final series** | **13 source–destination pairs** | **55/55** | **0%** |

The lab operator reported initial first-packet timeouts on PC3 followed by successful retests. The supplied PC3 capture shows only the six successful runs. Initial ARP resolution is plausible but unconfirmed without a packet capture. The IT target 192.168.30.11 differs from PC6 at 192.168.30.10.

## Linking endpoints to ports

The [SW-IT baseline](evidence/v0.2/SW-IT-baseline.txt) shows dynamic learning in VLAN 1 before reassignment. PC6's MAC-02 appears on Fa0/1. MAC-01 matches SRV-DHCP-DNS on Fa0/3 and MAC-10 matches 192.168.40.11 on Fa0/4. The [post-change switch output](evidence/v0.2/SW-IT-validation-after.txt) places the workstation and server ports in VLANs 30 and 40 respectively.

## Lessons Learned

Check both ends of a path. PC3 reached the server subnet and SRV-DHCP-DNS reached PC3. These ICMP results establish representative IP reachability only. DHCP leases, DNS resolution, HTTP responses and policy enforcement require separate tests.
