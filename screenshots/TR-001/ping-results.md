# TR-001 ping results

These packet counts were transcribed from the two screenshots supplied by the user. Each ping used 32 bytes of data.

## Before gateway configuration

All four requests to each destination timed out.

| Destination | Sent | Received | Lost |
|---|---:|---:|---:|
| `192.168.99.11` | 4 | 0 | 4 (100%) |
| `192.168.99.1` | 4 | 0 | 4 (100%) |

## After gateway configuration

Both destinations replied to every request in under 1 ms.

| Destination | Sent | Received | Lost | Reply TTL |
|---|---:|---:|---:|---:|
| `192.168.99.1` | 4 | 4 | 0 (0%) | 255 |
| `192.168.99.11` | 4 | 4 | 0 (0%) | 254 |
