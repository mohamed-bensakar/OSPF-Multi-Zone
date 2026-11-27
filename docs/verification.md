# Verification Guide

These are the results the configuration is designed to produce. Run each test in Packet Tracer to confirm it. The first ping may time out while ARP resolves.

## Connectivity Tests

| # | From | To | Expected | Path |
|:-:|---|---|---|---|
| 1 | PC7 | 192.168.1.1 | Success | Local gateway |
| 2 | PC3 | 192.168.5.2 (PC4) | Success | Within area 1 |
| 3 | PC5 | 192.168.2.2 (PC6) | Success | Within area 2 |
| 4 | PC3 | 192.168.1.2 (PC7) | Success | Area 1 to area 0 |
| 5 | PC5 | 192.168.1.2 (PC7) | Success | Area 2 to area 0 |
| 6 | PC3 | 192.168.2.2 (PC6) | Success | Area 1 to area 2 through the backbone |

Use `tracert 192.168.2.2` on PC3 to see the path through Router6, Router4 and Router5.

## OSPF Checks

| Device | Command | Look for |
|---|---|---|
| Router4 | `show ip ospf neighbor` | Two neighbors in FULL state |
| Router4 | `show ip route ospf` | `O IA` routes to 192.168.2.0 through 192.168.5.0 |
| Router6 | `show ip route ospf` | `O IA` routes to 192.168.2.0 and 192.168.3.0 |
| Router5 | `show ip route ospf` | `O IA` routes to 192.168.4.0 and 192.168.5.0 |
| Router5, Router6 | `show ip ospf` | Reported as an area border router |
| Any router | `show ip protocols` | Router ID and advertised networks |
