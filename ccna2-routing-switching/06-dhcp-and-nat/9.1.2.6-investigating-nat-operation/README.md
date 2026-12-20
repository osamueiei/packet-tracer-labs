# 9.1.2.6 – Investigating NAT Operation

**Lab ID:** 9.1.2.6\
**Course:** CCNA 2 – Routing and Switching Essentials\
**Category:** DHCP and NAT\
**Tool:** Cisco Packet Tracer\
**Status:** Completed

Evidence labels used in this document:

| Label | Meaning |
|---|---|
| **Verified** | Shown directly in a screenshot |
| **Instructions** | Stated in the activity instructions; not shown in a screenshot |
| **Read** | Read from the live device (CLI output or device settings) while the lab was performed; not shown in a screenshot |
| **Inferred** | Concluded from verified output, not shown directly |

## 1. Overview

This lab follows HTTP requests through three NAT devices and records how the IP addresses change on the way. NAT was already configured on R2, R4 and the home router WRS, so this is an investigation, not a configuration exercise.

- **Part 1:** PC1 in the Central network opens `http://branchserver.pka` across the intranet. R2 changes the source address and R4 changes the destination address.
- **Part 2:** a home office PC opens `http://centralserver.pka` across the Internet. WRS changes the source address and R2 changes the destination address.
- **Part 3:** more HTTP and HTTPS traffic shows how the translation tables grow.

The activity has no automatic score (section 9). Its instructions are in Spanish.

## 2. Objectives

From the activity (**Instructions**):

1. Investigate NAT operation across the intranet.
2. Investigate NAT operation across the Internet.
3. Conduct further investigations.

![Activity instructions](screenshot/02-activity-instructions.png)

*02 – The activity instructions window (Spanish).*

## 3. Network Topology

Topology view (**Verified**): [`01-network-topology.png`](screenshot/01-network-topology.png)

```text
 Home Office                                      Central
 PC de escritorio ── WRS ── Módem ── Internet ─── R2 ── S3 ── CentralServer.pka
 doméstica                              │         │ ╲
                                        │         D1  D2
                                        │         │ ╳ │
 Branch                                 │         S1  S2
 BranchServer.pka ── S4 ── R4 ──────────┘         │    │
                           │                   PC1,PC2 PC3,PC4
                           └────── Intranet ───── R2
```

| NAT device | Inside | Outside | Evidence |
|---|---|---|---|
| R2 (2911) | G0/0 (D1), G0/1 (D2), G0/2 (S3) | S0/0/0 (Internet, PPP), S0/0/1.1 (intranet, Frame Relay) | **Verified** [03](screenshot/03-r2-r4-nat-configuration.png); links **Read** |
| R4 (1941) | G0/0 (S4) | S0/0/0 (Internet), S0/0/1.1 (intranet, Frame Relay) | **Verified** [03](screenshot/03-r2-r4-nat-configuration.png); links **Read** |
| WRS (home router) | LAN | Internet port | **Read** |

![Network topology](screenshot/01-network-topology.png)

*01 – The Home Office, Central and Branch networks, joined by the Internet and intranet clouds.*

## 4. Addressing Table

| Device | Interface | IPv4 address | Role in NAT | Evidence |
|---|---|---|---|---|
| PC1 | NIC | 10.2.0.5/24 (DHCP from D1) | Inside local at R2 | **Verified** [05](screenshot/05-part1-osi-model-r2-r4-branchserver.png); mask and source **Read** |
| CentralServer.pka | NIC | 10.10.10.2/24 | Inside local at R2 | **Verified** [03](screenshot/03-r2-r4-nat-configuration.png); mask **Read** |
| BranchServer.pka | NIC | 172.16.0.3 | Inside local at R4 | **Verified** [03](screenshot/03-r2-r4-nat-configuration.png) |
| PC de escritorio doméstica | NIC | 192.168.0.101 | Inside local at WRS | **Verified** [07](screenshot/07-part2-wrs-osi-model.png) |
| PC portátil doméstica | Wireless | 192.168.0.100 | Inside local at WRS | **Read** |
| R2 | S0/0/0 | 64.100.100.2/27 | Inside global for CentralServer.pka | **Verified** [03](screenshot/03-r2-r4-nat-configuration.png); interface **Read** |
| R2 | `R2Pool` | 64.100.100.3 – 64.100.100.31 | Inside global for the Central PCs | **Verified** [03](screenshot/03-r2-r4-nat-configuration.png) |
| R4 | S0/0/1.1 | 64.100.200.1/30 | Inside global for BranchServer.pka | **Verified** [03](screenshot/03-r2-r4-nat-configuration.png); interface **Read** |
| WRS | Internet | 64.104.223.2/30 | Inside global for the home devices | **Verified** [07](screenshot/07-part2-wrs-osi-model.png); mask **Read** |

Names (**Read**): `branchserver.pka` resolves to 64.100.200.1. The home PC sent its request for `centralserver.pka` to 64.100.100.2 (**Verified** [07](screenshot/07-part2-wrs-osi-model.png)).

## 5. Existing NAT Configuration

**Verified**, [03](screenshot/03-r2-r4-nat-configuration.png). These commands were already in the activity and were not changed.

```cisco
! R2
ip nat pool R2Pool 64.100.100.3 64.100.100.31 netmask 255.255.255.224
ip nat inside source list 1 pool R2Pool
ip nat inside source static tcp 10.10.10.2 80 64.100.100.2 80
ip nat inside source static tcp 10.10.10.2 25 64.100.100.2 25
ip nat inside source static tcp 10.10.10.2 443 64.100.100.2 443

! R4
ip nat inside source list 1 interface Serial0/0/0 overload
ip nat inside source static tcp 172.16.0.3 80 64.100.150.1 80
ip nat inside source static tcp 172.16.0.3 80 64.100.200.1 80
ip nat inside source static tcp 172.16.0.3 25 64.100.200.1 25
ip nat inside source static tcp 172.16.0.3 443 64.100.200.1 443
```

| Device | Type of NAT | Purpose |
|---|---|---|
| R2 | Dynamic NAT with a pool | Central PCs going out |
| R2, R4 | Static NAT with ports (port forwarding) | Outside hosts reaching the web and mail servers |
| R4 | PAT (`overload`) on S0/0/0 | Branch hosts going out |
| WRS | PAT on the Internet address | Home devices going out (**Read**) |

Access list 1 permits 10.0.0.0/8 on R2 and 172.16.0.0/24 on R4 (**Read**).

![R2 and R4 NAT configuration](screenshot/03-r2-r4-nat-configuration.png)

*03 – Composite of R2 (left) and R4 (right) before the HTTP requests: NAT configuration, statistics and translation tables. R2 has three static entries and one DNS entry of CentralServer.pka; R4 has four static entries.*

## 6. Part 1 – NAT Across the Intranet

PC1's browser requested `http://branchserver.pka` in Simulation mode with only HTTP shown. The path was PC1 → S1 → D1 → R2 → Intranet → R4 → S4 → BranchServer.pka (**Verified** [04](screenshot/04-part1-http-event-list.png)).

![Part 1 event list](screenshot/04-part1-http-event-list.png)

*04 – Event List with the PDU at BranchServer.pka.*

![Part 1 OSI model](screenshot/05-part1-osi-model-r2-r4-branchserver.png)

*05 – Composite of the PDU at R2, R4 and BranchServer.pka. Compare Layer 3 under In Layers and Out Layers.*

| Point | Source | Destination | What changed |
|---|---|---|---|
| Into R2 | 10.2.0.5 | 64.100.200.1 | – |
| Out of R2 | **64.100.100.3** | 64.100.200.1 | Source |
| Out of R4 | 64.100.100.3 | **172.16.0.3** | Destination |
| Out of BranchServer.pka (reply) | 172.16.0.3, port 80 | 64.100.100.3, port 1025 | Source and destination swapped |

**Step 2d – Source and destination at D1 or D2. Which devices do they belong to?**\
The PDU went through D1. Source **10.2.0.5** is PC1. Destination **64.100.200.1** is R4's intranet address, which represents BranchServer.pka. D1 does not use NAT, so these are the addresses seen entering R2 (**Inferred** from [05](screenshot/05-part1-osi-model-r2-r4-branchserver.png)).

**Step 2e – Source and destination in the packet leaving R2. Which devices?**\
Source **64.100.100.3** is the address R2 assigned to PC1. Destination **64.100.200.1** is still R4's address for BranchServer.pka (**Verified** [05](screenshot/05-part1-osi-model-r2-r4-branchserver.png)).

**Step 2f – Where did the address come from?**\
From `R2Pool`, 64.100.100.3 – 64.100.100.31. PC1 received the first address (**Verified** [03](screenshot/03-r2-r4-nat-configuration.png)).

**Step 2g – Source and destination in the packet leaving R4. Which devices?**\
Source **64.100.100.3** is PC1 as translated by R2. Destination **172.16.0.3** is the private address of BranchServer.pka (**Verified** [05](screenshot/05-part1-osi-model-r2-r4-branchserver.png)).

**Step 2h – Source and destination TCP ports in the segment leaving BranchServer.pka.**\
Source port **80** (HTTP), destination port **1025** (PC1's browser) (**Verified** [05](screenshot/05-part1-osi-model-r2-r4-branchserver.png)).

**Step 2i – Match the addresses and ports to `show ip nat translations`.** (**Verified** [06](screenshot/06-part1-nat-translations-r2-r4.png))

```text
     Pro  Inside global     Inside local       Outside local      Outside global
R2   tcp 64.100.100.3:1025  10.2.0.5:1025      64.100.200.1:80    64.100.200.1:80
R4   tcp 64.100.200.1:80    172.16.0.3:80      64.100.100.3:1025  64.100.100.3:1025
```

Both lines describe the same connection. PC1 is the inside host for R2 and BranchServer.pka is the inside host for R4, so the columns are mirrored.

![Part 1 NAT translations](screenshot/06-part1-nat-translations-r2-r4.png)

*06 – Composite of R2 (left) and R4 (right). The last line of each table is PC1's connection.*

**Step 2j – What do the inside local addresses have in common?**\
They are all private addresses (RFC 1918): 10.2.0.5 and 10.10.10.2 on R2, 172.16.0.3 on R4.

**Step 2k – Did any private address cross the intranet?**\
No. Between R2 and R4 the request carried only 64.100.100.3 and 64.100.200.1 (**Verified** [05](screenshot/05-part1-osi-model-r2-r4-branchserver.png)).

## 7. Part 2 – NAT Across the Internet

The browser of PC de escritorio doméstica requested `http://centralserver.pka`. The Event List showed PC → WRS → Módem → cable provider → ISP → R2 → S3 → CentralServer.pka (**Read**).

| Point | Source | Destination | What changed |
|---|---|---|---|
| Into WRS | 192.168.0.101 | 64.100.100.2 | – |
| Out of WRS | **64.104.223.2** | 64.100.100.2 | Source |
| Into R2 | 64.104.223.2 | 64.100.100.2 | – |
| Out of R2 | 64.104.223.2 | **10.10.10.2** | Destination |

**Step 1d – Addresses entering and leaving WRS. Which devices?** (**Verified** [07](screenshot/07-part2-wrs-osi-model.png))\
Inbound: source **192.168.0.101** is the home PC; destination **64.100.100.2** is R2's public address, which represents CentralServer.pka.\
Outbound: source **64.104.223.2** is the Internet port of WRS; the destination is unchanged.

![WRS OSI model](screenshot/07-part2-wrs-osi-model.png)

*07 – WRS replaces the home PC's private source address with its own Internet address.*

**Step 1e – Source and destination in the packet leaving R2. Which devices?** (**Verified** [08](screenshot/08-part2-r2-osi-model.png))\
Source **64.104.223.2** is WRS, standing in for the home PC. Destination **10.10.10.2** is the private address of CentralServer.pka.

![R2 OSI model, Part 2](screenshot/08-part2-r2-osi-model.png)

*08 – R2 receives the packet on S0/0/0 and replaces the destination address using the static entry for port 80.*

**Step 1f – Match the addresses and ports on R2.** (**Verified** [09](screenshot/09-part2-nat-translations-r2.png))

```text
Pro  Inside global     Inside local       Outside local      Outside global
tcp 64.100.100.2:80    10.10.10.2:80      64.104.223.2:1025  64.104.223.2:1025
```

R2 never sees 192.168.0.101; for R2 the client is WRS.

![Part 2 NAT translations](screenshot/09-part2-nat-translations-r2.png)

*09 – R2 after the Part 2 request (lower table). PC1's dynamic entry from Part 1 has expired; the static entries are still there.*

**Step 1g – Did all the web pages display in the browsers?**\
Yes. PC1 displayed the Branch Server page and the home PC displayed the Central Server page (**Verified** [10](screenshot/10-web-pages-and-nat-table-growth.png)).

## 8. Part 3 – Further Investigation

More pages were opened from PC1, the home PC and the home laptop, using HTTP and HTTPS.

![Web pages and NAT table growth](screenshot/10-web-pages-and-nat-table-growth.png)

*10 – Composite: both web pages, and R2's table with 13 and then 14 translations.*

**Do the NAT translation tables grow?**\
Yes. Each new connection adds an entry, and HTTPS entries use port 443. Dynamic entries are removed after a time; static entries stay.

| Moment | Total on R2 | Static | Dynamic | Evidence |
|---|---|---|---|---|
| Before the HTTP requests | 4 | 3 | 1 | **Verified** [03](screenshot/03-r2-r4-nat-configuration.png) |
| After Part 2 | 5 | 3 | 2 | **Verified** [09](screenshot/09-part2-nat-translations-r2.png) |
| After Part 3 | 14 | 3 | 11 | **Verified** [10](screenshot/10-web-pages-and-nat-table-growth.png) |

**Does WRS have a pool of addresses?**\
No. It has no NAT pool (**Read**). All home devices share 64.104.223.2 and are told apart by port number, which is PAT. Its table showed both home computers using local port 1025 to the same server (**Read**):

| Device | Inside local | Inside global |
|---|---|---|
| PC de escritorio doméstica | 192.168.0.101:1025 | 64.104.223.2:1025 |
| PC portátil doméstica | 192.168.0.100:1025 | 64.104.223.2:**1024** |

WRS gave the laptop a different port, so the replies could be returned to the right computer.

**Is this how the classroom computers connect to the Internet?**\
Most likely. Schools normally give computers private addresses and share one or a few public addresses through NAT or PAT. This was not checked for a real classroom. To check it, compare the address in `ipconfig` with the public address shown by a "what is my IP" website.

**Why does NAT use four columns of addresses and ports?**\
A connection has two ends, and each end can have one address as seen from the inside (local) and another as seen from the outside (global). The router needs both to translate packets going out and to reverse the change on the replies. The ports separate connections that share the same addresses.

## 9. Activity Results

There is no automatic result to show: the Completion field in the instructions window is blank. The instructions include a suggested table for an instructor to mark by hand (61 points for Part 1 and 39 for Part 2). All questions are answered in sections 6 – 8, but no grade has been given.

## 10. Key Concepts Learned

The four address types, using PC1's connection as seen by R2:

| Term | Meaning | Example on R2 |
|---|---|---|
| Inside local | The inside host's own address, usually private | 10.2.0.5:1025 |
| Inside global | The address that represents the inside host outside | 64.100.100.3:1025 |
| Outside local | The outside host's address as seen from the inside | 64.100.200.1:80 |
| Outside global | The outside host's address as seen on the outside | 64.100.200.1:80 |

- **Outside local and outside global are equal here** because R2 and R4 only translate inside addresses (`ip nat inside source`).
- **"Outside global" may not be the real host.** For R2, BranchServer.pka is 64.100.200.1. Its private address, 172.16.0.3, is known only behind R4.
- **Source or destination.** When an inside host sends to the outside, NAT changes the source address. When traffic comes in to an inside host, NAT changes the destination address.
- **Dynamic NAT (R2).** Each inside host gets its own address from the pool. PC1's port stayed 1025.
- **PAT (WRS).** Many hosts share one address. The router keeps the source port when it is free and changes it when another host is already using it.
- **Static NAT with ports.** A permanent entry such as 64.100.100.2:80 → 10.10.10.2:80 lets outside clients start a connection to an inside server.
- **How to read `show ip nat translations`:**
  - `Pro` is the protocol; the number after the colon is the port.
  - Read *Inside local → Inside global* to see how the inside host is translated.
  - Read the *Outside* columns to see who it is talking to.
  - `---` in the outside columns marks a static entry that is waiting for traffic.

## 11. Limitations

- The Central PCs had no IP address in the supplied activity. PC1 was set to DHCP and received 10.2.0.5 from the pool already configured on D1. No other setting was changed.
- The instructions write "Branserver.pka" in step 2h; this means BranchServer.pka.
- The DNS entries (UDP port 53) in R2's table come from CentralServer.pka, the DNS server of the Central PCs, when it looks up names on 64.100.8.8.
- The WRS table was read from the device and is not shown in a screenshot.
- Screenshots 03, 05, 06 and 10 are composites of separate windows. Screenshots 01, 05, 07 and 08 are cropped.

## 12. Screenshots / Evidence

| # | File | Shows |
|---|---|---|
| 01 | [`01-network-topology.png`](screenshot/01-network-topology.png) | Topology |
| 02 | [`02-activity-instructions.png`](screenshot/02-activity-instructions.png) | Activity instructions |
| 03 | [`03-r2-r4-nat-configuration.png`](screenshot/03-r2-r4-nat-configuration.png) | Composite: NAT configuration and initial tables on R2 and R4 |
| 04 | [`04-part1-http-event-list.png`](screenshot/04-part1-http-event-list.png) | Part 1 path in the Event List |
| 05 | [`05-part1-osi-model-r2-r4-branchserver.png`](screenshot/05-part1-osi-model-r2-r4-branchserver.png) | Composite: Part 1 PDU at R2, R4 and BranchServer.pka |
| 06 | [`06-part1-nat-translations-r2-r4.png`](screenshot/06-part1-nat-translations-r2-r4.png) | Composite: R2 and R4 tables after Part 1 |
| 07 | [`07-part2-wrs-osi-model.png`](screenshot/07-part2-wrs-osi-model.png) | Part 2 PDU at WRS |
| 08 | [`08-part2-r2-osi-model.png`](screenshot/08-part2-r2-osi-model.png) | Part 2 PDU at R2 |
| 09 | [`09-part2-nat-translations-r2.png`](screenshot/09-part2-nat-translations-r2.png) | R2 table after Part 2 |
| 10 | [`10-web-pages-and-nat-table-growth.png`](screenshot/10-web-pages-and-nat-table-growth.png) | Composite: both web pages and R2's table in Part 3 |

## 13. References

- Cisco Networking Academy Packet Tracer activity 9.1.2.6 – Investigating NAT Operation

## 14. Lab Files

| Path | Contents |
|---|---|
| `source/` | Local copy of the Cisco activity file `9.1.2.6 Packet Tracer - Investigating NAT Operation.pka`, saved after the lab with PC1 set to DHCP. It is not published: `.pka` files are excluded by `.gitignore`, and redistribution permission has not been established. Obtain the activity through your Cisco Networking Academy course. |
| [`screenshot/`](screenshot/) | 10 Packet Tracer screenshots |

SHA-256 of the local `.pka`, recorded 2026-12-20 after the lab was performed (it may differ from the originally distributed file):

```text
c973e295573b8ce5f33da0813a1a60a085a754076799ae47d72fcce781fbc2c4
```
