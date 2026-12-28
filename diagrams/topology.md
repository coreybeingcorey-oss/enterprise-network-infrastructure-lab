# Physical topology · v0.2

The original v0.1 screenshot records the baseline link indicators. The diagram below reflects v0.2.

![Original labeled topology with Administration, Operations, IT and server networks](enterprise-network-topology-v0.1.png)

## Mermaid diagram

Reconstructed from the Packet Tracer screenshot. Lines show cabling, not verified connectivity. [CDP](../documentation/evidence/v0.2/SW-CORE-Update.txt) confirms all three access uplinks.

```mermaid
flowchart TB
    ISP["R2-ISP · 2911"] --- EDGE["R1-EDGE · 2911"]
    EDGE --- CORE["SW-CORE · 3560-24PS"]
    CORE ---|Fa0/1 to Fa0/24| ADMIN["SW-ADMIN · 2960-24TT"]
    CORE ---|Fa0/2 to Fa0/24| OPS["SW-OPS · 2960-24TT"]
    CORE ---|Fa0/3 to Fa0/24| IT["SW-IT · 2960-24TT"]
    ADMIN --- A["Administration VLAN 10 · PC0 · PC1 · PC2"]
    OPS --- O["Operations VLAN 20 · PC3 · PC4 · PC5"]
    IT --- I["IT VLAN 30 · PC6 · PC7"]
    IT --- D["SRV-DHCP-DNS · VLAN 40"]
    IT --- W["SRV-WEB · VLAN 40"]
    classDef pending fill:#fff1cc,color:#422d00,stroke:#976500
    class ISP,EDGE pending
```

Amber routers await configuration. Each PC group represents individual connections. Server labels describe intended services. The [access layer table](../documentation/v0.2.md#access-layer) lists validated ports and management IPs.

[Return to the addressing plan](../README.md#vlan-and-ip-addressing-plan)
