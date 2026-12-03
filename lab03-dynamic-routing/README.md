# Lab 03 — Dynamic Routing: RIPv2 & EIGRP

Three routers connected in a triangle of serial links, with five LANs
(including a wireless one) behind them. The same topology is configured
twice: once with **RIPv2** and once with **EIGRP**, then compared, and
tested with a link failure.

Packet Tracer files:
- [EXP03_RIPv2.pkt](EXP03_RIPv2.pkt) — RIPv2 version
- [EXP03_EIGRP.pkt](EXP03_EIGRP.pkt) — EIGRP version (AS 1)

## Topology
![topology](images/topology.png)

```
              Router1 ── Sniffer0 ── PC0
             /       \
   (10.39.10.0/30)  (10.39.10.4/30)
           /           \
     Router0 ───────── Router2 ── Switch1 ── PC1, PC2
        |   (10.39.10.8/30)  \
     Switch0                  PC3
     ├─ Printer0
     └─ BZU-Wifi (AP) ~~ Laptop0, Tablet PC0
```

### LANs
| Network         | Router / Gateway        | Devices                                   |
|-----------------|-------------------------|-------------------------------------------|
| 192.39.0.0/24   | Router0 Fa0/0 192.39.0.1 | Printer0 .2, Laptop0 .3, Tablet PC0 .4 (Wi-Fi: BZU-Wifi) |
| 192.39.1.0/24   | Router1 Fa0/0 192.39.1.1 | PC0 .2 (through Sniffer0)                 |
| 192.39.2.0/24   | Router2 Fa0/0 192.39.2.1 | PC1 .2, PC2 .3 (through Switch1)          |
| 192.39.3.0/24   | Router2 Fa1/0 192.39.3.1 | PC3 .2 (crossover cable, direct to router) |

### Serial links (/30)
| Link            | Network          | Ends                                              |
|-----------------|------------------|---------------------------------------------------|
| Router0 ↔ Router1 | 10.39.10.0/30  | R0 Se2/0 .2 (DCE) — R1 Se2/0 .1                   |
| Router1 ↔ Router2 | 10.39.10.4/30  | R2 Se3/0 .5 (DCE) — R1 Se3/0 .6                   |
| Router0 ↔ Router2 | 10.39.10.8/30  | R0 Se3/0 .10 (DCE) — R2 Se2/0 .9                  |

`clock rate 2000000` is set on every DCE end.

## Routing configuration

### RIPv2
Router0:
```
router rip
 version 2
 network 10.0.0.0
 network 192.39.0.0
 no auto-summary
```
Router1 and Router2 use the same commands with their own LANs
(`192.39.1.0` on Router1, `192.39.2.0` and `192.39.3.0` on Router2).
RIP only takes classful networks, so `network 10.0.0.0` covers all
three serial links.

### EIGRP (AS 1)
Router0:
```
router eigrp 1
 network 192.39.0.0
 network 10.39.10.0 0.0.0.3
 network 10.39.10.8 0.0.0.3
 no auto-summary
```
Router1 and Router2 are configured the same way. Unlike RIP, EIGRP takes
a wildcard mask, so each /30 link is advertised exactly. All three
routers use the same AS number (1), which is required for them to
become neighbors.

`no auto-summary` is used in both, so the 10.39.10.x subnets are
advertised as they are instead of being summarized to 10.0.0.0/8.

Full configs: [configs/](configs/)

## Verification

### Connectivity
Ping from Laptop0 (wireless, 192.39.0.3) to PC0 (192.39.1.2): first
request timed out, then 3/3 replies with **TTL=126**, so the packet
crossed two routers (Router0 → Router1) and took the direct link.

![ping](images/RIP/ping-laptop-to-pc0.png)

### RIPv2 — Router0 routing table
| Network         | Learned via                          | [AD/metric] |
|-----------------|--------------------------------------|-------------|
| 192.39.1.0/24   | 10.39.10.1 (Router1), Se2/0          | R [120/1]   |
| 192.39.2.0/24   | 10.39.10.9 (Router2), Se3/0          | R [120/1]   |
| 192.39.3.0/24   | 10.39.10.9 (Router2), Se3/0          | R [120/1]   |
| 10.39.10.4/30   | **both** 10.39.10.1 and 10.39.10.9   | R [120/1]   |

![rip routing table](images/RIP/rip-show-ip-route.png)

`show ip protocols` on Router1: RIP sending and receiving version 2,
updates every 30 seconds, auto-summarization not in effect, and updates
received from 10.39.10.2 (Router0) and 10.39.10.5 (Router2).

![rip protocols](images/RIP/rip-show-ip-protocols.png)

### EIGRP — Router0 routing table
| Network         | Learned via                          | [AD/metric]      |
|-----------------|--------------------------------------|------------------|
| 192.39.1.0/24   | 10.39.10.1 (Router1), Se2/0          | D [90/2195456]   |
| 192.39.2.0/24   | 10.39.10.9 (Router2), Se3/0          | D [90/2172416]   |
| 192.39.3.0/24   | 10.39.10.9 (Router2), Se3/0          | D [90/2172416]   |
| 10.39.10.4/30   | **both** 10.39.10.1 and 10.39.10.9   | D [90/2681856]   |

![eigrp routing table](images/EIGRP/eigrp-show-ip-route.png)

`show ip protocols` on Router1: EIGRP AS 1, auto-summarization not in
effect, neighbors 10.39.10.2 (Router0) and 10.39.10.5 (Router2),
administrative distance internal 90 / external 170.

![eigrp protocols](images/EIGRP/eigrp-show-ip-protocols.png)

## Sniffer capture
Sniffer0 sits between Router1 and PC0, capturing incoming packets on
Port0 (the Router1 side), with filters for ICMP, RIP and EIGRP only.

| Field        | ICMP (ping)                   | RIPv2 update             | EIGRP packet             |
|--------------|-------------------------------|--------------------------|--------------------------|
| Source MAC   | 0001.64E3.8632 (Router1 Fa0/0) | 0001.64E3.8632 (Router1) | 0001.64E3.8632 (Router1) |
| Dest MAC     | 0001.6374.51D4 (PC0)          | 0100.5E00.0009 (multicast) | 0100.5E00.000A (multicast) |
| Source IP    | 192.39.0.3 (Laptop0)          | 192.39.1.1 (Router1)     | 192.39.1.1 (Router1)     |
| Dest IP      | 192.39.1.2 (PC0)              | 224.0.0.9                | 224.0.0.10               |
| TTL          | 126                           | 255                      | 255                      |
| Protocol     | ICMP type 8 (Echo Request)    | UDP port 520, RIP v2, command 2 (response) | IP protocol 88 (0x58), opcode 5 (Hello), AS 1 |

ICMP:
![icmp ethernet and ip](images/RIP/sniffer-icmp-1.png)
![icmp header](images/RIP/sniffer-icmp-2.png)

RIPv2:
![rip ethernet and ip](images/RIP/sniffer-rip-1.png)
![rip udp header](images/RIP/sniffer-rip-2.png)

EIGRP:
![eigrp ethernet and ip](images/EIGRP/sniffer-eigrp-1.png)
![eigrp header](images/EIGRP/sniffer-eigrp-2.png)

## Link failure exercise (EIGRP)
Shut down the Router0 ↔ Router2 link with `shutdown` on Router0's
Serial3/0. Router0 immediately logged that its EIGRP neighbor
10.39.10.9 was down, and its routing table changed:

| Network         | Before                              | After                               |
|-----------------|-------------------------------------|-------------------------------------|
| 10.39.10.8/30   | C (directly connected, Se3/0)       | removed                             |
| 10.39.10.4/30   | two paths, [90/2681856]             | only via 10.39.10.1, [90/2681856]   |
| 192.39.2.0/24   | via 10.39.10.9, [90/2172416]        | via 10.39.10.1, [90/2684416]        |
| 192.39.3.0/24   | via 10.39.10.9, [90/2172416]        | via 10.39.10.1, [90/2684416]        |
| 192.39.1.0/24   | via 10.39.10.1, [90/2195456]        | unchanged                           |

![routing table after failure](images/EIGRP/link-failure-route.png)

## Observations

- What do `R [120/1]` and `D [90/...]` mean in the routing table?

> The letter shows where the route came from: R for RIP and D for EIGRP. The first number is the administrative distance, which is how much the router trusts that source (lower is better), so EIGRP (90) is preferred over RIP (120). The second number is the metric: for RIP it is the hop count, so [120/1] means one router away, while for EIGRP it is a composite value calculated from bandwidth and delay, like 2172416.

- Why does Router0 have two routes to 10.39.10.4/30?

> 10.39.10.4/30 is the link between Router1 and Router2, so it is not directly connected to Router0. Router0 can reach it through Router1 or through Router2, and both paths have the same cost (1 hop in RIP and 2681856 in EIGRP). Because they are equal, the router keeps both in the routing table and load-balances between them.

- After the link failure, which routes changed, and how did the router find new paths?

> When I shut down Serial3/0 on Router0, the router detected it right away and EIGRP reported that neighbor 10.39.10.9 (Router2) was down. The directly connected network 10.39.10.8/30 disappeared, and 10.39.10.4/30 was left with only one path through Router1. The routes to Router2's LANs (192.39.2.0 and 192.39.3.0) moved to go through Router1, and their metric went up from 2172416 to 2684416 because the new path is longer. The route to 192.39.1.0 did not change because it already went through Router1.

- RIPv2 vs EIGRP: what was different in how they reacted?

> I ran the link failure test on EIGRP. It re-converged within seconds because it keeps neighbor relationships using Hello packets every 5 seconds and already knows the topology, so it can switch to another path quickly. RIP only sends its whole routing table every 30 seconds, and from `show ip protocols` its timers are 180 seconds before a route is marked invalid and 240 before it is flushed, so it can be much slower to notice a route that is gone. RIP also only counts hops, while EIGRP takes bandwidth and delay into account, which is why EIGRP gave different metrics to paths that RIP saw as equal.

## Problems & fixes

- Tablet PC0 was set to DHCP, but there is no DHCP server in this network, so it never got an IP address. I fixed it by giving it a static IP (192.39.0.4/24) with gateway 192.39.0.1.

- Printer0 had an IP address but no default gateway, so it could not reply to devices in other networks. I set its gateway to 192.39.0.1.
