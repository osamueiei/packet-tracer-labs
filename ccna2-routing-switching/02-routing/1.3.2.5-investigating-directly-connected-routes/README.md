# 1.3.2.5 – Investigating Directly Connected Routes

**Lab ID:** 1.3.2.5 (Cisco activity file: 4.3.2.5)\
**Course:** CCNA 2 – Routing and Switching Essentials\
**Category:** Routing\
**Tool:** Cisco Packet Tracer\
**Status:** Completed

## 1. Lab Overview

**Activity:** Packet Tracer – Investigating Directly Connected Routes

This lab inspects the IPv4 and IPv6 routing tables of two routers, R1 and R2. Every active router interface adds routes to the routing table:

- a connected route (`C`) for the network the interface belongs to;
- a local route (`L`) for the interface's own address.

The lab reads these entries, compares them with the interface addressing, and confirms that hosts on different LANs can reach each other over IPv4 and IPv6.

This is an investigation-only activity. No configuration commands were captured; the routers and PCs were examined as provided. All details come from screenshots of the running simulation. The `.pka` file is encrypted and was not inspected directly.

## 2. Learning Objectives

The official activity instructions have not been captured. These objectives are derived from the activity title and the work performed.

- Display the IPv4 routing table and the routes for directly connected networks
- Interpret the routing table codes `C` (connected), `L` (local), and `S` (static)
- Relate connected and local routes to router interface addressing
- Display the IPv6 routing table and identify connected and local IPv6 routes
- Verify IPv4 and IPv6 connectivity between hosts on different LANs

## 3. Lab Environment

- **Software:** Cisco Packet Tracer (the version was not captured)
- **Devices:** two routers (R1, R2), four switches (SW1–SW4), and four PCs (PC1–PC4). Device models were not captured.

Topology view: [`01-network-topology-overview.png`](screenshot/01-network-topology-overview.png)

```text
PC1 ── SW1 ── G0/0 ┐                              ┌ G0/0 ── SW3 ── PC3
                   R1 S0/0/0 ───serial─── S0/0/0 R2
PC2 ── SW2 ── G0/1 ┘                              └ G0/1 ── SW4 ── PC4
```

The topology view shows interface labels but no IP addressing. All addresses below were read from router `show` output and PC `ipconfig` output.

**Router interface status** (from `show ip interface brief`)

| Device | Interface | IPv4 Address | Status / Protocol | Evidence |
|---|---|---|---|---|
| R1 | G0/0 | `172.31.21.254` | up / up | [03](screenshot/03-r1-ipv4-interface-status.png) |
| R1 | G0/1 | `172.31.23.254` | up / up | [03](screenshot/03-r1-ipv4-interface-status.png) |
| R1 | S0/0/0 | `209.165.200.225` | up / up | [03](screenshot/03-r1-ipv4-interface-status.png) |
| R1 | S0/0/1, Vlan1 | unassigned | administratively down / down | [03](screenshot/03-r1-ipv4-interface-status.png) |
| R2 | G0/0 | `172.31.24.254` | up / up | [05](screenshot/05-r2-ipv4-interface-status.png) |
| R2 | G0/1 | `172.31.25.254` | up / up | [05](screenshot/05-r2-ipv4-interface-status.png) |
| R2 | S0/0/0 | `209.165.200.226` | up / up | [05](screenshot/05-r2-ipv4-interface-status.png) |
| R2 | S0/0/1, Vlan1 | unassigned | administratively down / down | [05](screenshot/05-r2-ipv4-interface-status.png) |

**PC addressing** (from `ipconfig`)

| PC | IPv4 Address | Subnet Mask | IPv4 Gateway | IPv6 Address | IPv6 Gateway | Link-Local Address | Evidence |
|---|---|---|---|---|---|---|---|
| PC1 | `172.31.20.10` | `255.255.254.0` | `172.31.21.254` | `2001:DB8:C001:1::10` | `FE80::1` | `FE80::290:21FF:FE98:B18C` | [06](screenshot/06-pc1-ip-configuration.png) |
| PC2 | `172.31.22.10` | `255.255.254.0` | `172.31.23.254` | `2001:DB8:C001:2::10` | `FE80::1` | `FE80::2D0:D3FF:FE08:D65E` | [07](screenshot/07-pc2-ip-configuration.png) |
| PC3 | `172.31.24.10` | `255.255.255.0` | `172.31.24.254` | `2001:DB8:C001:3::10` | `FE80::2` | `FE80::2E0:B0FF:FE66:2D40` | [09](screenshot/09-pc3-ip-configuration.png) |
| PC4 | `172.31.25.10` | `255.255.255.0` | `172.31.25.254` | `2001:DB8:C001:4::10` | `FE80::2` | `FE80::201:63FF:FE01:7390` | [10](screenshot/10-pc4-ip-configuration.png) |

`ipconfig` in Packet Tracer does not display the IPv6 prefix length. Each PC address falls inside the `/64` connected network of its router interface (see Part 2). The PC2 screenshot also shows a mistyped `ip config` command, which returned `Invalid Command.` before the correct `ipconfig` was entered.

## 4. Part 1 — Investigate IPv4 Directly Connected Routes

**Commands used**

| Command | Device | Purpose | Evidence |
|---|---|---|---|
| `show ip route ?` | R1 | List the available `show ip route` options, including `connected` | [02](screenshot/02-r1-ipv4-routing-table-and-connected-routes.png) |
| `show ip route` | R1 | Display the complete IPv4 routing table | [02](screenshot/02-r1-ipv4-routing-table-and-connected-routes.png), [13](screenshot/13-r1-ipv4-routing-table.png) |
| `show ip route connected` | R1, R2 | Display only directly connected networks | [02](screenshot/02-r1-ipv4-routing-table-and-connected-routes.png), [04](screenshot/04-r2-ipv4-connected-routes.png) |
| `show ip interface brief` | R1, R2 | Confirm interface addresses and status | [03](screenshot/03-r1-ipv4-interface-status.png), [05](screenshot/05-r2-ipv4-interface-status.png) |

**R1 IPv4 routing table** ([02](screenshot/02-r1-ipv4-routing-table-and-connected-routes.png), [13](screenshot/13-r1-ipv4-routing-table.png))

```text
Gateway of last resort is 0.0.0.0 to network 0.0.0.0

     172.31.0.0/16 is variably subnetted, 4 subnets, 2 masks
C       172.31.20.0/23 is directly connected, GigabitEthernet0/0
L       172.31.21.254/32 is directly connected, GigabitEthernet0/0
C       172.31.22.0/23 is directly connected, GigabitEthernet0/1
L       172.31.23.254/32 is directly connected, GigabitEthernet0/1
     209.165.200.0/24 is variably subnetted, 2 subnets, 2 masks
C       209.165.200.224/30 is directly connected, Serial0/0/0
L       209.165.200.225/32 is directly connected, Serial0/0/0
S*   0.0.0.0/0 is directly connected, Serial0/0/0
```

**Directly connected IPv4 networks** (from `show ip route connected`)

| Router | Network | Interface | Local Route (interface address) | Evidence |
|---|---|---|---|---|
| R1 | `172.31.20.0/23` | G0/0 | `172.31.21.254/32` | [02](screenshot/02-r1-ipv4-routing-table-and-connected-routes.png) |
| R1 | `172.31.22.0/23` | G0/1 | `172.31.23.254/32` | [02](screenshot/02-r1-ipv4-routing-table-and-connected-routes.png) |
| R1 | `209.165.200.224/30` | S0/0/0 | `209.165.200.225/32` | [02](screenshot/02-r1-ipv4-routing-table-and-connected-routes.png) |
| R2 | `172.31.24.0/24` | G0/0 | Not captured | [04](screenshot/04-r2-ipv4-connected-routes.png) |
| R2 | `172.31.25.0/24` | G0/1 | Not captured | [04](screenshot/04-r2-ipv4-connected-routes.png) |
| R2 | `209.165.200.224/30` | S0/0/0 | Not captured | [04](screenshot/04-r2-ipv4-connected-routes.png) |

**Observations**

- R1 has three connected (`C`) networks and three local (`L`) `/32` routes, one pair for each active interface. `show ip route connected` lists only the three `C` entries.
- The R1 LANs use `/23` prefixes. Each R1 LAN interface uses the last usable address of its `/23`: `172.31.21.254` in `172.31.20.0/23` and `172.31.23.254` in `172.31.22.0/23`. This matches the PC1 and PC2 mask `255.255.254.0` and their default gateways.
- The R2 LANs use `/24` prefixes, which matches the PC3 and PC4 mask `255.255.255.0`.
- Both routers have `209.165.200.224/30` connected on S0/0/0. R1 uses `.225` and R2 uses `.226`.
- R1 also has a static default route, `S* 0.0.0.0/0`, pointing out Serial0/0/0. It is a static route (code `S`, with `*` marking the candidate default). IOS shows "is directly connected" for it because the route specifies an exit interface. It is not a connected route.
- Only `show ip route connected` was captured on R2. R2's local routes and any R2 IPv4 static route are not verified.

## 5. Part 2 — Investigate IPv6 Directly Connected Routes

**Commands used**

| Command | Device | Purpose | Evidence |
|---|---|---|---|
| `show ipv6 route` | R1, R2 | Display the complete IPv6 routing table | [14](screenshot/14-r1-ipv6-routing-table.png), [18](screenshot/18-r1-r2-ipv6-routing-tables.png) |

`show ipv6 route connected` was also tried on R1, but this Packet Tracer IOS rejected it. IOS treated `connected` as a hostname, tried a DNS lookup (`Translating "connected"...domain server (255.255.255.255)`), and then returned `% Invalid input detected` ([14](screenshot/14-r1-ipv6-routing-table.png)). The full `show ipv6 route` output was used instead.

**IPv6 routing tables** ([14](screenshot/14-r1-ipv6-routing-table.png), [18](screenshot/18-r1-r2-ipv6-routing-tables.png))

Both routers report `IPv6 Routing Table - 8 entries`.

| Router | Code | Prefix | Interface | Meaning |
|---|---|---|---|---|
| R1 | `S` | `::/0 [1/0]` | Serial0/0/0 | Static default route |
| R1 | `C` | `2001:DB8:C001:1::/64` | G0/0 | Connected network |
| R1 | `L` | `2001:DB8:C001:1::1/128` | G0/0 | Interface address |
| R1 | `C` | `2001:DB8:C001:2::/64` | G0/1 | Connected network |
| R1 | `L` | `2001:DB8:C001:2::1/128` | G0/1 | Interface address |
| R1 | `C` | `2001:DB8:C001:ACE::/64` | S0/0/0 | Connected network |
| R1 | `L` | `2001:DB8:C001:ACE::1/128` | S0/0/0 | Interface address |
| R1 | `L` | `FF00::/8` | Null0 | Multicast range |
| R2 | `S` | `::/0 [1/0]` | Serial0/0/0 | Static default route |
| R2 | `C` | `2001:DB8:C001:3::/64` | G0/0 | Connected network |
| R2 | `L` | `2001:DB8:C001:3::1/128` | G0/0 | Interface address |
| R2 | `C` | `2001:DB8:C001:4::/64` | G0/1 | Connected network |
| R2 | `L` | `2001:DB8:C001:4::1/128` | G0/1 | Interface address |
| R2 | `C` | `2001:DB8:C001:ACE::/64` | S0/0/0 | Connected network |
| R2 | `L` | `2001:DB8:C001:ACE::2/128` | S0/0/0 | Interface address |
| R2 | `L` | `FF00::/8` | Null0 | Multicast range |

**IPv6 interface addresses** (from the local `/128` routes above)

| Router | G0/0 | G0/1 | S0/0/0 |
|---|---|---|---|
| R1 | `2001:DB8:C001:1::1` | `2001:DB8:C001:2::1` | `2001:DB8:C001:ACE::1` |
| R2 | `2001:DB8:C001:3::1` | `2001:DB8:C001:4::1` | `2001:DB8:C001:ACE::2` |

**Observations**

- Each active IPv6 interface adds a connected `/64` route and a local `/128` route, which is the same pattern seen for IPv4.
- The serial link uses the shared network `2001:DB8:C001:ACE::/64`. R1 uses `::1` and R2 uses `::2`.
- Each router has a static IPv6 default route `::/0` out Serial0/0/0.
- The `L FF00::/8 via Null0` entry covers the IPv6 multicast range. It is not tied to any interface address.
- The router link-local addresses were not captured. The PCs use `FE80::1` (PC1, PC2) and `FE80::2` (PC3, PC4) as their IPv6 default gateways ([06](screenshot/06-pc1-ip-configuration.png), [07](screenshot/07-pc2-ip-configuration.png), [09](screenshot/09-pc3-ip-configuration.png), [10](screenshot/10-pc4-ip-configuration.png)). That these are the R1 and R2 LAN link-local addresses is inferred from the PC settings; it was not verified on the routers.

## 6. Connectivity Verification

All captured pings succeeded. Only screenshot 08 shows the source device, because it includes the PC2 window title. The other ping screenshots show only the Command Prompt, so their source is not shown. The likely source location below is inferred from the reply TTL only: PCs start at 128, so 127 means one router hop and 126 means two router hops.

**IPv4**

| Screenshot | Source | Destination | Result | TTL |
|---|---|---|---|---|
| [08](screenshot/08-pc2-ipv4-ping-to-pc1.png) | PC2 (verified) | `172.31.20.10` (PC1) | Sent 4, Received 4, Lost 0 (0% loss) | 127 |
| [11](screenshot/11-ipv4-ping-to-pc4.png) | Not shown; TTL indicates a host one hop away, behind R2 | `172.31.25.10` (PC4) | Sent 4, Received 3, Lost 1 (25% loss); first request timed out | 127 |
| [12](screenshot/12-ipv4-ping-to-pc3.png) | Not shown; TTL indicates a host two hops away, behind R1 | `172.31.24.10` (PC3) | Sent 4, Received 4, Lost 0 (0% loss) | 126 |

**IPv6**

| Screenshot | Source | Destination | Result | TTL (hop limit) |
|---|---|---|---|---|
| [15](screenshot/15-ipv6-ping-to-pc1.png) | Not shown; TTL indicates a host one hop away, behind R1 | `2001:DB8:C001:1::10` (PC1) | Sent 4, Received 4, Lost 0 (0% loss) | 127 |
| [16](screenshot/16-ipv6-ping-to-pc4.png) | Not shown; TTL indicates a host one hop away, behind R2 | `2001:DB8:C001:4::10` (PC4) | Sent 4, Received 4, Lost 0 (0% loss) | 127 |
| [17](screenshot/17-ipv6-ping-to-pc3.png) | Not shown; TTL indicates a host two hops away, behind R1 | `2001:DB8:C001:3::10` (PC3) | Sent 4, Received 4, Lost 0 (0% loss) | 126 |

**Notes**

- The first request to PC4 (screenshot 11) timed out, and the remaining three replied. A likely cause is ARP resolution on the first packet *(inferred)*. No ARP tables were captured, so this cause is not verified.
- The successful two-hop pings (screenshots 12 and 17) show traffic crossing the serial link between R1 and R2 in both address families.
- Not every PC pair was tested. Only the pings listed above were captured.

## 7. Key Concepts

- **Directly connected network:** a network attached to an active router interface that has an address in that network. The router learns it automatically, without static routes or a routing protocol. In this lab, both routers learn their LANs and the shared serial network this way.
- **Connected route (`C`):** the routing table entry for a directly connected network, such as `172.31.20.0/23` or `2001:DB8:C001:1::/64`. It tells the router which interface leads to that network.
- **Local route (`L`):** a host route for the router's own interface address. It is `/32` in IPv4 (`172.31.21.254/32`) and `/128` in IPv6 (`2001:DB8:C001:1::1/128`). It marks traffic addressed to the router itself.
- **Routing table:** the router's list of known destinations. Here it holds `C` and `L` entries for every active interface, plus a static default route (`S*` for IPv4, `S ::/0` for IPv6) out Serial0/0/0. `show ip route connected` filters the IPv4 table down to the `C` entries.
- **IPv4 and IPv6 connectivity:** R1 and R2 carry both address families on the same interfaces, and each family has its own routing table. Successful pings across the serial link in both families show that each family forwards traffic independently. In the IPv6 ping output, Packet Tracer labels the hop limit as `TTL`.

## 8. Screenshots

![Network topology overview](screenshot/01-network-topology-overview.png)

*01 – Activity topology: R1 and R2 joined by a serial link, each with two switched LANs.*

![R1 IPv4 routing table and connected routes](screenshot/02-r1-ipv4-routing-table-and-connected-routes.png)

*02 – R1 `show ip route ?`, `show ip route`, and `show ip route connected`.*

![R1 IPv4 interface status](screenshot/03-r1-ipv4-interface-status.png)

*03 – R1 `show ip interface brief`: G0/0, G0/1, and S0/0/0 up/up.*

![R2 IPv4 connected routes](screenshot/04-r2-ipv4-connected-routes.png)

*04 – R2 `show ip route connected`: `172.31.24.0/24`, `172.31.25.0/24`, `209.165.200.224/30`.*

![R2 IPv4 interface status](screenshot/05-r2-ipv4-interface-status.png)

*05 – R2 `show ip interface brief`: G0/0, G0/1, and S0/0/0 up/up.*

![PC1 IP configuration](screenshot/06-pc1-ip-configuration.png)

*06 – PC1 `ipconfig`: IPv4 and IPv6 addresses and gateways.*

![PC2 IP configuration](screenshot/07-pc2-ip-configuration.png)

*07 – PC2 `ipconfig`, after a mistyped `ip config` command.*

![PC2 IPv4 ping to PC1](screenshot/08-pc2-ipv4-ping-to-pc1.png)

*08 – PC2 pings PC1 `172.31.20.10`: 4/4 received.*

![PC3 IP configuration](screenshot/09-pc3-ip-configuration.png)

*09 – PC3 `ipconfig`: IPv4 and IPv6 addresses and gateways.*

![PC4 IP configuration](screenshot/10-pc4-ip-configuration.png)

*10 – PC4 `ipconfig`: IPv4 and IPv6 addresses and gateways.*

![IPv4 ping to PC4](screenshot/11-ipv4-ping-to-pc4.png)

*11 – IPv4 ping to PC4 `172.31.25.10`: 3/4 received (source not shown).*

![IPv4 ping to PC3](screenshot/12-ipv4-ping-to-pc3.png)

*12 – IPv4 ping to PC3 `172.31.24.10`: 4/4 received (source not shown).*

![R1 IPv4 routing table](screenshot/13-r1-ipv4-routing-table.png)

*13 – R1 `show ip route`.*

![R1 IPv6 routing table](screenshot/14-r1-ipv6-routing-table.png)

*14 – R1 rejected `show ipv6 route connected`, then ran `show ipv6 route` (8 entries).*

![IPv6 ping to PC1](screenshot/15-ipv6-ping-to-pc1.png)

*15 – IPv6 ping to PC1 `2001:DB8:C001:1::10`: 4/4 received (source not shown).*

![IPv6 ping to PC4](screenshot/16-ipv6-ping-to-pc4.png)

*16 – IPv6 ping to PC4 `2001:DB8:C001:4::10`: 4/4 received (source not shown).*

![IPv6 ping to PC3](screenshot/17-ipv6-ping-to-pc3.png)

*17 – IPv6 ping to PC3 `2001:DB8:C001:3::10`: 4/4 received (source not shown).*

![R1 and R2 IPv6 routing tables](screenshot/18-r1-r2-ipv6-routing-tables.png)

*18 – R1 and R2 `show ipv6 route` side by side.*

## 9. Conclusion

The routing tables confirmed how directly connected routes are created. Each active interface (G0/0, G0/1, and S0/0/0) added two entries per address family:

- a connected route for its network;
- a local host route for its own address (`/32` in IPv4, `/128` in IPv6).

This was verified on R1 for IPv4 and on both routers for IPv6. Only R2's IPv4 connected routes were captured. The interfaces that were administratively down (S0/0/1 and Vlan1) added no routes. `show ip route connected` isolated the `C` entries for IPv4. This Packet Tracer IOS did not accept the equivalent IPv6 command, so the full `show ipv6 route` output was used. Both routers also had a static default route out Serial0/0/0 in each address family. R2's IPv4 default route was not captured.

Every captured IPv4 and IPv6 ping succeeded, including pings that crossed the serial link between the two routers. Only the PC2 → PC1 test shows its source device. The other sources are inferred from TTL values.

## References

- Cisco Networking Academy Packet Tracer activity 4.3.2.5 – Investigating Directly Connected Routes

## Lab Files

| Path | Contents |
|---|---|
| `source/` | Local copy of the Cisco activity file `4.3.2.5 Packet Tracer - Investigating Directly Connected Routes.pka`. It is not published: `.pka` files are excluded by `.gitignore`, and redistribution permission has not been established. Obtain the activity through your Cisco Networking Academy course. |
| [`screenshot/`](screenshot/) | 18 Packet Tracer screenshots |

SHA-256 of the local `.pka`, recorded 2026-12-04 after the lab was performed (it may differ from the originally distributed file):

```text
125f667575373d7a48ace86e2524103f72907dd6a55d0ba13ff370af5e8fb1e9
```
