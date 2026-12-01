# Lab 02 — Static Routing in Cisco Packet Tracer

Two separate LANs connected through two routers over a serial link,
with static routes so the PCs can reach each other. A sniffer between
Router0 and Switch0 captures the traffic.

Packet Tracer file: [lab2.pkt](lab2.pkt) (Packet Tracer 9.0)

## Topology
![topology](images/topology.png)

```
PC0 ─ Switch0 ─ Sniffer0 ─ Router0 ══serial══ Router1 ─ Switch1 ─ PC1
```

| Device  | Interface | IP Address      | Gateway    | Network             |
|---------|-----------|-----------------|------------|---------------------|
| PC0     | Fa0       | 192.39.0.2 /24  | 192.39.0.1 | LAN A               |
| Router0 | Fa0/0     | 192.39.0.1 /24  | —          | LAN A gateway       |
| Router0 | Se2/0     | 192.39.2.1 /24  | —          | Serial link (DCE)   |
| Router1 | Se2/0     | 192.39.2.2 /24  | —          | Serial link (DTE)   |
| Router1 | Fa0/0     | 192.39.1.1 /24  | —          | LAN B gateway       |
| PC1     | Fa0       | 192.39.1.2 /24  | 192.39.1.1 | LAN B               |

## Key configuration
Router0:
```
interface Serial2/0
 ip address 192.39.2.1 255.255.255.0
 clock rate 2000000          ! Router0 is the DCE end of the serial cable
ip route 192.39.1.0 255.255.255.0 192.39.2.2
```

Router1:
```
interface Serial2/0
 ip address 192.39.2.2 255.255.255.0
ip route 192.39.0.0 255.255.255.0 192.39.2.1
```

Router0 is also secured with a console password, an `enable secret`
(MD5-hashed, not the plain-text `enable password`), and a VTY (Telnet)
password.

Full configs (passwords removed) are in [configs/](configs/).

## Verification
- `show ip route` → `C` for directly connected networks, `S` for the static route
- `show ip interface brief` → Fa0/0 and Se2/0 up/up on both routers
- `ping 192.39.1.2` from PC0 ✅

![ping](images/ping.png)
![routing table](images/routing-table.png)
![sniffer](images/sniffer-icmp.png)

## Observations

- **Why can the first ping time out?**
  > Because of ARP, the protocol that maps an IP address to a MAC address.
  > PC0 must first learn the gateway's MAC address, and Router1 must learn
  > PC1's, before the packet can be delivered. After that the addresses are
  > cached, so the next pings work immediately. In my screenshot all 4
  > replies arrived because the ARP caches were already filled from earlier
  > pings.

- **The reply came from PC1, so why is its source MAC Router0's?**
  > IP addresses stay the same end-to-end (PC1 → PC0), but MAC addresses
  > only matter on the current link. Each router rewrites the Ethernet
  > header when it forwards a packet. Router0 was the last hop before PC0,
  > so the frame on this link carries Router0's MAC as the source and
  > PC0's MAC as the destination.

- **Why does only the DCE end need `clock rate`?**
  > A serial link needs one side to provide the clock signal. In real
  > networks the provider's equipment does this, but in a back-to-back lab
  > the router on the DCE end of the cable must provide it. The DTE side
  > just synchronizes to that clock, so `clock rate` is only needed on
  > Router0's Se2/0.

## Problems & fixes
- When testing the sniffer, I first ran `ping 192.39.1.2` from PC1
  itself, so it was pinging its own address. The sniffer captured
  nothing, and the TTL stayed at 128, which showed the packet never
  passed through a router. I fixed it by pinging PC1 (192.39.1.2) from
  PC0, and the replies came back with TTL=126 and showed up in the
  sniffer.