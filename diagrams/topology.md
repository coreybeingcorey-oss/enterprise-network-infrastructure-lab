# Physical topology · v0.1

![Original labeled topology with Administration, Operations, IT and server networks](enterprise-network-topology-v0.1.png)

## Mermaid diagram

Reconstructed from the Packet Tracer screenshot. Lines show cabling, not verified connectivity. Only the Administration uplink has a confirmed remote device name and port.

```mermaid
flowchart TB
    ISP["R2-ISP · 2911"] --- EDGE["R1-EDGE · 2911"]
    EDGE --- CORE["SW-CORE · 3560-24PS"]
    CORE ---|Fa0/1 to Fa0/24| ADMIN["SW-ADMIN · 2960-24TT"]
    CORE --- OPS["SW-OPS · 2960-24TT"]
    CORE --- IT["SW-IT · 2960-24TT"]
    ADMIN --- A["Administration VLAN 10 · PC0 · PC1 · PC2"]
    OPS --- O["Operations VLAN 20 · PC3 · PC4 · PC5"]
    IT --- I["IT VLAN 30 · PC6 · PC7"]
    IT --- D["SRV-DHCP-DNS · VLAN 40"]
    IT --- W["SRV-WEB · VLAN 40"]
    classDef pending fill:#fff1cc,color:#422d00,stroke:#976500
    class ISP,EDGE,OPS,IT pending
```

VLAN labels show the intended design. Only the Administration access assignments have been validated. Amber devices await configuration. Each PC group represents individual switch connections. The server labels identify intended roles only. The screenshot shows red router links and amber indicators on the Operations and IT paths. Confirm the exact Fa0/2 and Fa0/3 peer mapping before the next lesson.

[Return to the addressing plan](../README.md#vlan-and-ip-addressing-plan)
