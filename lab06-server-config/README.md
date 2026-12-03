# Lab 06 — DHCP, DNS, Email & Web Server Configuration

Two routers running OSPF connect three LANs. The network provides
the main services a real network needs: DHCP (from a server and from a
router), DNS, a web server hosting a copy of Ritaj, and an email server.

Packet Tracer file: [lab6.pkt](lab6.pkt)

## Topology
![topology](images/topology.png)

```
                 192.39.3.0/24 (serial)
   Router0 Se2/0 ───────────────── Se2/0 Router1
      │ Fa0/0                     Fa1/0 │      │ Fa0/0
192.39.0.0/24                  192.39.1.0/24  Sniffer0
      │                               │        │
   Switch0                        Switch1    Switch2  ── 192.39.2.0/24
   ├─ PC0 (DHCP)                  ├─ PC2 (DHCP)  ├─ PC3 (DHCP)
   ├─ PC1 (DHCP)                  └─ Server0     ├─ Server1 (Web)
   └─ Server3 (Email)                (DHCP)      └─ Server2 (DNS)
```

### Addressing
| Device            | Interface | IP Address        | Gateway     | DNS        |
|-------------------|-----------|-------------------|-------------|------------|
| Router0           | Fa0/0     | 192.39.0.1 /24    | —           | —          |
| Router0           | Se2/0     | 192.39.3.1 /24 (DCE) | —        | —          |
| Router1           | Se2/0     | 192.39.3.2 /24    | —           | —          |
| Router1           | Fa1/0     | 192.39.1.1 /24    | —           | —          |
| Router1           | Fa0/0     | 192.39.2.1 /24    | —           | —          |
| Server0 (DHCP)    | Fa0       | 192.39.1.2 /24    | 192.39.1.1  | 192.39.2.2 |
| Server1 (Web)     | Fa0       | 192.39.2.3 /24    | 192.39.2.1  | 192.39.2.2 |
| Server2 (DNS)     | Fa0       | 192.39.2.2 /24    | 192.39.2.1  | 192.39.2.2 |
| Server3 (Email)   | Fa0       | 192.39.0.2 /24    | 192.39.0.1  | 192.39.2.2 |
| PC0, PC1          | Fa0       | DHCP from Server0 (via relay on Router0) | | |
| PC2, PC3          | Fa0       | DHCP from Router1 | | |

The sniffer sits between Router1 Fa0/0 (Port0) and Switch2 (Port1).

## OSPF (process 1, area 0)
Router0:
```
router ospf 1
 network 192.39.0.0 0.0.0.255 area 0
 network 192.39.3.0 0.0.0.255 area 0
```
Router1:
```
router ospf 1
 network 192.39.1.0 0.0.0.255 area 0
 network 192.39.2.0 0.0.0.255 area 0
 network 192.39.3.0 0.0.0.255 area 0
```

Full configs: [configs/](configs/)

## DHCP

### Router1 as a DHCP server (LAN 192.39.1.0 and 192.39.2.0)
The first 10 addresses of each network are excluded, so they stay free
for the gateway and the servers.
```
ip dhcp excluded-address 192.39.1.1 192.39.1.10
ip dhcp pool LAN1
 network 192.39.1.0 255.255.255.0
 default-router 192.39.1.1
 dns-server 192.39.2.2
ip dhcp excluded-address 192.39.2.1 192.39.2.10
ip dhcp pool LAN2
 network 192.39.2.0 255.255.255.0
 default-router 192.39.2.1
 dns-server 192.39.2.2
service dhcp
```

### Server0 as a DHCP server for 192.39.0.0 (through a relay)
Pool1 on Server0: gateway 192.39.0.1, DNS 192.39.2.2, starting at
192.39.0.3 (.1 is the gateway and .2 is the email server).

![server0 dhcp](images/server0-dhcp.png)

Server0 is not on the 192.39.0.0 network, and DHCP Discover messages
are broadcasts that routers do not forward. So Router0 relays them to
Server0 with:
```
interface fa0/0
 ip helper-address 192.39.1.2
```

### Results
| PC  | Got its address from | IP          | Gateway     | DNS        |
|-----|----------------------|-------------|-------------|------------|
| PC0 | Server0 (relay)      | 192.39.0.4  | 192.39.0.1  | 192.39.2.2 |
| PC1 | Server0 (relay)      | 192.39.0.5  | 192.39.0.1  | 192.39.2.2 |
| PC2 | Router1              | 192.39.1.11 | 192.39.1.1  | 192.39.2.2 |
| PC3 | Router1              | 192.39.2.11 | 192.39.2.1  | 192.39.2.2 |

![pc0 dhcp](images/pc0-dhcp.png)
![pc1 dhcp](images/pc1-dhcp.png)
![pc2 dhcp](images/pc2-dhcp.png)
![pc3 dhcp](images/pc3-dhcp.png)

## Web server (Server1)
HTTP and HTTPS turned on, and the default `index.html` replaced with a
saved copy of the Ritaj portal page.

![web server](images/web-server.png)

## DNS server (Server2)
| Name                   | Type     | Value                  |
|------------------------|----------|------------------------|
| www.ritaj.birzeit.edu  | A        | 192.39.2.3 (web)       |
| ritaj.birzeit.edu      | CNAME    | www.ritaj.birzeit.edu  |
| student.birzeit.edu    | A        | 192.39.0.2 (email)     |
| pc0 / pc1 / pc2 / pc3  | A        | 192.39.0.4 / 0.5 / 1.11 / 2.11 |

![dns records](images/dns-records.png)

`nslookup` from PC0 shows both names resolve to the web server, and that
`ritaj.birzeit.edu` is an alias of `www.ritaj.birzeit.edu`:

![nslookup](images/dns-nslookup.png)

Pinging a PC by its name (`ping pc3`) from PC0: the name is resolved to
192.39.2.11 first, then the ping goes through. The first request timed
out while ARP was resolving, then 3/3 replies came back with TTL=126.

![ping by name](images/ping-by-name.png)

## Email server (Server3)
SMTP and POP3 turned on, domain `student.birzeit.edu`, and four users:
ahmed, tala, tareq and sameh (one per PC). Each PC's mail client uses
`student.birzeit.edu` as both the incoming and outgoing server.

![email server](images/email-server.png)

ahmed (PC0) sent an email to tala@student.birzeit.edu:

![compose](images/email-compose.png)

tala received it on PC1:

![received on pc1](images/email-received-pc1.png)

And an email from tala was received on PC0:

![received on pc0](images/email-received-pc0.png)

## Problems & fixes

- Server0 has a default DHCP pool (serverPool) for its own network, 192.39.1.0, the same network as PC2. At first PC2 got an address from it with no gateway and no DNS, instead of getting one from Router1. I set serverPool's gateway to 192.39.1.1, DNS to 192.39.2.2, and start address to 192.39.1.11, so PC2 gets correct settings either way.

- The DNS records for pc0 and pc1 pointed to old addresses, because DHCP gave the PCs different addresses after the file was reopened. I updated them to the PCs' current addresses (192.39.0.4 and 192.39.0.5).

- Router1 had a typo in one excluded-address line (192.3.1.10 instead of 192.39.1.10). I removed it.

- The Packet Tracer web browser showed a blank page for the Ritaj copy, even though the name resolved correctly (see nslookup above). The saved Ritaj page is a large modern page (about 80 KB of HTML with scripts and styles), which is more than Packet Tracer's simple browser can render.
