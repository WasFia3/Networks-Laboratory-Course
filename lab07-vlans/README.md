# Lab 07 — Switching & Virtual LANs (VLANs)

Seven VLANs spread across three Layer 2 switches and one Layer 3
(multilayer) switch. Inter-VLAN routing is done in two ways:
**Router-on-a-Stick** (sub-interfaces on Router0 and Router1) and
**SVIs** on the multilayer switch. OSPF (area 0) connects everything.

Packet Tracer file: [lab7.pkt](lab7.pkt)

## Topology
![topology](images/topology.png)

### Who routes which VLAN
| Device             | Method              | VLANs (gateway = .1)                          |
|--------------------|---------------------|-----------------------------------------------|
| Router0            | Router-on-a-Stick   | 10 (192.39.10.0), 20 (192.39.20.0), 30 (192.39.30.0) |
| Router1            | Router-on-a-Stick   | 40 (192.39.40.0), 50 (192.39.50.0)            |
| Multilayer Switch0 | SVI                 | 60 (192.39.60.0), 70 (192.39.70.0)            |

### Links between routing devices
| Link                         | Network         | Addresses                    |
|------------------------------|-----------------|------------------------------|
| Router0 Se2/0 ↔ Router1 Se2/0 | 192.39.0.0/30  | R0 .1 (DCE) — R1 .2          |
| Router0 Fa1/0 ↔ MLS Fa0/1    | 192.39.0.4/30   | MLS .5 (routed port) — R0 .6 |

### PCs
| PC   | VLAN | IP          | Connected to       |
|------|------|-------------|--------------------|
| PC0  | 10   | 192.39.10.2 | Switch0 Fa2/1      |
| PC1  | 20   | 192.39.20.2 | Switch0 Fa3/1      |
| PC2  | 30   | 192.39.30.2 | Switch1 Fa2/1      |
| PC3  | 10   | 192.39.10.3 | Switch1 Fa3/1      |
| PC11 | 70   | 192.39.70.3 | Switch1 Fa6/1      |
| PC4  | 40   | 192.39.40.2 | Switch2 Fa2/1      |
| PC5  | 50   | 192.39.50.2 | Switch2 Fa3/1      |
| PC6  | 20   | 192.39.20.3 | Switch2 Fa6/1      |
| PC12 | 60   | 192.39.60.3 | Switch2 Fa7/1      |
| PC7  | 70   | 192.39.70.2 | MLS Fa0/3          |
| PC8  | 60   | 192.39.60.2 | MLS Fa0/4          |
| PC9  | 50   | 192.39.50.3 | MLS Fa0/5          |
| PC10 | 10   | 192.39.10.4 | MLS Fa0/6          |

Every PC's default gateway is the `.1` address of its VLAN.

## Configuration

### Router-on-a-Stick (Router0)
The physical interface only needs `no shutdown`. Each VLAN gets its own
sub-interface with an 802.1Q tag and the VLAN's gateway address:
```
interface Fa0/0
 no shutdown
interface Fa0/0.10
 encapsulation dot1Q 10
 ip address 192.39.10.1 255.255.255.0
interface Fa0/0.20
 encapsulation dot1Q 20
 ip address 192.39.20.1 255.255.255.0
interface Fa0/0.30
 encapsulation dot1Q 30
 ip address 192.39.30.1 255.255.255.0
```
Router1 does the same for VLANs 40 and 50.

### Layer 2 switches
All seven VLANs are created on every switch (a switch drops frames
tagged with a VLAN it doesn't know). PC ports are access ports, and
links to other switches and to the routers are trunks:
```
vlan 10
...                      ! VLANs 20–70 the same way
interface Fa2/1
 switchport access vlan 10
interface Fa1/1
 switchport mode trunk
```

### Multilayer switch (SVIs)
```
ip routing
interface Fa0/1
 no switchport                          ! routed port to Router0
 ip address 192.39.0.5 255.255.255.252
interface vlan 60
 ip address 192.39.60.1 255.255.255.0
interface vlan 70
 ip address 192.39.70.1 255.255.255.0
interface Fa0/2
 switchport trunk encapsulation dot1q   ! needed on a Layer 3 switch
 switchport mode trunk
```

### OSPF (process 1, area 0)
| Device  | Networks advertised                                        |
|---------|------------------------------------------------------------|
| Router0 | 192.39.0.0/30, 192.39.0.4/30, VLANs 10, 20, 30             |
| Router1 | 192.39.0.0/30, VLANs 40, 50                                |
| MLS     | 192.39.0.4/30, VLANs 60, 70                                |

Full configs: [configs/](configs/)

## Verification

VLANs created and ports assigned (Switch0, `show vlan brief`):
![show vlan](images/show-vlan.png)

Trunk ports (Switch0, `show interfaces trunk`):
![trunks](images/show-trunk.png)

Router0 sub-interfaces (`show ip interface brief`):
![router0 interfaces](images/router0-interfaces.png)

Multilayer switch routing table (`show ip route`): VLANs 60 and 70 are
directly connected through the SVIs, and the other VLANs are learned
through OSPF.
![mls routing table](images/mls-route.png)

MAC address table (Switch0, `show mac address-table dynamic`):
![mac table](images/mac-table.png)

## Connectivity tests

| Test        | From → To | Path type                            | Result               |
|-------------|-----------|--------------------------------------|----------------------|
| Same VLAN   | PC0 → PC3 | VLAN 10 ↔ VLAN 10, no routing        | 4/4, TTL=128         |
| Same router | PC0 → PC6 | VLAN 10 → VLAN 20 through Router0    | 3/4, TTL=127         |
| Two routers | PC0 → PC5 | VLAN 10 → VLAN 50 through R0 and R1  | 3/4, TTL=126         |
| SVI         | PC7 → PC8 | VLAN 70 → VLAN 60 inside the MLS     | 3/4, TTL=127         |

The TTL shows how many routing hops the packet crossed: 128 means none
(Layer 2 only), 127 means one router (or the MLS), and 126 means two.
The first lost ping in each routed test is ARP resolving the gateway's
MAC address.

![pc0 pings same vlan and same router](images/ping-pc0-1.png)
![pc0 pings same router and two routers](images/ping-pc0-2.png)
![svi ping](images/ping-svi.png)

## Additional analysis tasks

**1. PC8 → PC12** (both VLAN 60)

Same VLAN, so no routing at all. The frame is switched at Layer 2 over
the trunks, even though it passes through the multilayer switch.

Path: PC8 → MLS → SW0 → SW1 → SW2 → PC12

**2. PC7 → PC8** (VLAN 70 → VLAN 60)

Both VLANs are routed by the multilayer switch, so the packet goes up to
SVI 70, is routed internally to SVI 60, and comes back out. It never
leaves the MLS.

Path: PC7 → MLS → PC8

**3. PC9 → PC10** (VLAN 50 → VLAN 10)

Both PCs are plugged into the multilayer switch, but it has no SVI for
VLAN 50 or VLAN 10, so it only switches their frames. PC9's gateway is
Router1 and PC10's gateway is Router0, so the packet travels all the way
across the network and back.

Path: PC9 → MLS → SW0 → SW1 → SW2 → R1 → R0 → SW0 → MLS → PC10

**4. PC3 → PC11** (VLAN 10 → VLAN 70)

Both PCs are on Switch1, but VLAN 10 is routed by Router0 and VLAN 70 by
the multilayer switch. Router0 sends the packet to the MLS over the
routed link (192.39.0.4/30), and the MLS forwards it into VLAN 70.

Path: PC3 → SW1 → SW0 → R0 → MLS → SW0 → SW1 → PC11

Verified in Simulation mode (ICMP only). Request from PC9:
![simulation request](images/sim-pc9-pc10.png)

Reply from PC10, taking the same path back:
![simulation reply](images/sim-pc9-pc10-reply.png)

## Problems & fixes

- PC12's default gateway was set to its own address (192.39.60.3), so it could not reach other VLANs. I changed it to the VLAN 60 SVI, 192.39.60.1.

- In Simulation mode, my first try sent four PDUs at once between the wrong PCs. I deleted the scenario, reset the simulation, and sent a single PDU from PC9 to PC10. Later the simulation stopped with a "Buffer Full" message because it kept capturing events after the ping finished; clearing the event list fixes it.
