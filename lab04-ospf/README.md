# Lab 04 — Dynamic Routing 2: OSPF (Link-State)

Four routers in a ring of serial links, running OSPF with multiple
areas. Router2 has six loopback networks that are summarized into one
route, and the path between two LANs is controlled by changing the
OSPF cost.

Packet Tracer file: [lab4.pkt](lab4.pkt)

## Topology
![topology](images/topology.png)

### Areas and router roles
| Router  | Areas      | Role                          |
|---------|------------|-------------------------------|
| Router0 | 0 and 3    | ABR (Area Border Router)      |
| Router1 | 0          | Internal backbone router      |
| Router2 | 0 and 1    | ABR, holds the loopbacks      |
| Router3 | 0 and 2    | ABR                           |

### Addressing
| Network           | Area | Ends                                              |
|-------------------|------|---------------------------------------------------|
| 192.39.0.0/30     | 0    | R1 Se3/0 .1 (DCE) — R2 Se2/0 .2                   |
| 192.39.0.4/30     | 0    | R0 Se2/0 .5 — R1 Se2/0 .6 (DCE)                   |
| 192.39.0.8/30     | 0    | R0 Se3/0 .9 (DCE) — R3 Se2/0 .10                  |
| 192.39.0.12/30    | 0    | R2 Se3/0 .13 — R3 Se3/0 .14 (DCE)                 |
| 192.39.2.128/25   | 3    | R0 Fa0/0 .129 — PC0 .130, PC1 .131                |
| 192.39.2.0/25     | 2    | R3 Fa0/0 .1 — PC2 .2, PC3 .3                      |
| 192.39.1.0/24     | 1    | R2 Fa0/0 .1 — PC4 .2, PC5 .3                      |
| 172.39.0.0/24 – 172.39.5.0/24 | 1 | Router2 Loopback0 – Loopback5 (.1)        |

## OSPF configuration (process 1)
Router0:
```
router ospf 1
 network 192.39.0.4 0.0.0.3 area 0
 network 192.39.0.8 0.0.0.3 area 0
 network 192.39.2.128 0.0.0.127 area 3
```

Router2 (loopbacks advertised as two summarized blocks):
```
interface loopback 0
 ip address 172.39.0.1 255.255.255.0
...                                   ! Loopback1 – Loopback5 the same way
router ospf 1
 network 192.39.0.0 0.0.0.3 area 0
 network 192.39.0.12 0.0.0.3 area 0
 network 192.39.1.0 0.0.0.255 area 1
 network 172.39.0.0 0.0.3.255 area 1  ! 172.39.0.0 – 172.39.3.0 (/22)
 network 172.39.4.0 0.0.1.255 area 1  ! 172.39.4.0 – 172.39.5.0 (/23)
```

Router1 and Router3 are configured the same way with their own links.
The wildcard mask is the inverse of the subnet mask: /30 → 0.0.0.3,
/25 → 0.0.0.127, /24 → 0.0.0.255.

Full configs: [configs/](configs/)

## Verification
`show ip protocols` on Router0 (before setting router IDs manually):
OSPF process 1, two areas on this router (0 and 3), and routing
information coming from the other three routers. Router0's router ID
was chosen automatically as 192.39.2.129, its highest interface address.

![ip protocols](images/show-ip-protocols.png)

## Route summarization (Router2)
The six loopback networks share their first 21 bits, so they are
summarized into one route on the ABR:
```
router ospf 1
 area 1 range 172.39.0.0 255.255.248.0
```
![router2 ospf and summary config](images/summary-config.png)

After summarization, the other routers see a single `172.39.0.0/21`
entry instead of six `/24` entries. Router3's routing table:

![router3 routing table after summarization](images/router3-route-summary.png)

## Changing the cost
Before the change, both paths from PC0 to PC4 cost the same
(64 + 64 through Router1, or 64 + 64 through Router3), so Router0 kept
both and load-balanced between them.

To make OSPF prefer Router0 → Router1 → Router2, the bandwidth of
Router0's Se2/0 was set to 20 Mbps, which lowers its cost from 64 to 5:
```
interface Serial2/0
 bandwidth 20000
```
Cost = 100 Mbps / 20 Mbps = 5, so the path through Router1 now costs
5 + 64 = 69 (+1 for the LAN), which is less than 128 through Router3.

## Router ID
No router IDs were set manually, so each router chose its own
automatically: the highest loopback IP if it has loopbacks, otherwise
the highest physical interface IP.

| Router  | Router ID    | Why                                   |
|---------|--------------|---------------------------------------|
| Router0 | 192.39.2.129 | highest interface IP (Fa0/0)          |
| Router1 | 192.39.0.6   | highest interface IP (Se2/0)          |
| Router2 | 172.39.5.1   | highest loopback IP (Loopback5)       |
| Router3 | 192.39.2.1   | highest interface IP (Fa0/0)          |

## Important questions

- Why are loopback interfaces needed in a router?

> A loopback is a virtual interface that stays up as long as the router is running, because it does not depend on any cable or physical port. This makes it a stable address for the router: it is used as the OSPF router ID, for remote management (Telnet/SSH), and for testing. In this lab, the six loopbacks on Router2 were also used to simulate six extra networks without adding more switches and PCs.

- What is the OSPF router ID, and why is it important?

> The router ID is a 32-bit number, written like an IP address, that uniquely identifies each router in OSPF. Routers use it to recognize their neighbors and to know who created each link-state advertisement in the database, so two routers with the same ID would cause routing problems. It is chosen in this order: a manually configured router-id first, then the highest loopback IP, then the highest physical interface IP. I saw this in my lab: Router2 got 172.39.5.1 from its loopbacks, while the other routers used their highest interface address.

## Problems & fixes

- Router0's Se3/0 and Router3's Se2/0 both had 192.39.0.9, so the two ends of the link had the same IP and Router0's routes through that link showed its own address as the next hop. I fixed it by changing Router3's Se2/0 to 192.39.0.10.

- PC2 had the mask 255.255.255.252 instead of 255.255.255.128 for its /25 network. I corrected the mask.

- PC5's default gateway was set to 192.39.1.2, which is PC4's address, so PC5 could not reach other networks. I changed it to the router's address, 192.39.1.1.
