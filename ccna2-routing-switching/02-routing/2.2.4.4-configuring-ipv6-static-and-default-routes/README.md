# 2.2.4.4 – Configuring IPv6 Static and Default Routes

**Lab ID:** 2.2.4.4 (Cisco activity file: 6.2.4.4)\
**Course:** CCNA 2 – Routing and Switching Essentials\
**Category:** Routing\
**Tool:** Cisco Packet Tracer\
**Status:** Completed

Evidence labels used in this document:

| Label | Meaning |
|---|---|
| **Verified** | Shown directly in a screenshot |
| **Instructions** | Stated in the activity instructions; not shown in a screenshot |
| **Inferred** | Concluded from verified output, not shown directly |
| **Not verified** | No evidence was captured |

## 1. Overview

This lab is the IPv6 counterpart of the IPv4 static routing lab. It uses three routers in a chain, R1 – R2 – R3, and each router has an IPv6 LAN. After IPv6 unicast routing is enabled on every router, the activity uses four types of IPv6 static route:

- **R1:** recursive static routes (next-hop address)
- **R2:** one directly attached static route (exit interface) and one fully specified static route (exit interface and next-hop address)
- **R3:** a default route `::/0` using a next-hop address

The routing tables, the interface status, and PC-to-PC pings verify the result. All details come from screenshots of the running simulation. The `.pka` file is encrypted and was not inspected directly.

## 2. Learning Objectives

From the activity instructions (**Instructions**):

- Part 1: Examine the Network and Evaluate the Need for Static Routing
- Part 2: Configure IPv6 Static and Default Routes
- Part 3: Verify Connectivity

## 3. Network Topology

Topology view: [`01-network-topology.png`](screenshot/01-network-topology.png)

```text
                       PC2 ── Switch ── G0/0 R2
                            2001:DB8:1:2::/64
                                 S0/0/0 │  │ S0/0/1
        2001:DB8:1:A001::/64   ┌────────┘  └────────┐   2001:DB8:1:A002::/64
                          S0/0/0                  S0/0/1
PC1 ── Switch ── G0/0 R1                                  R3 G0/0 ── Switch ── PC3
   2001:DB8:1:1::/64                                        2001:DB8:1:3::/64
```

The topology view labels all five IPv6 prefixes. Some interface and device labels overlap in the view, so the router interface names above are taken from `show ipv6 interface brief` and the routing tables ([05](screenshot/05-r1-ipv6-routing-table.png), [07](screenshot/07-r2-ipv6-routing-table.png), [09](screenshot/09-r3-ipv6-routing-table.png), [11](screenshot/11-router-ipv6-interface-status.png)).

## 4. IPv6 Addressing Table

**Routers** (**Verified**, from `show ipv6 interface brief`, [11](screenshot/11-router-ipv6-interface-status.png); prefix lengths from the connected routes)

| Device | Interface | IPv6 Address / Prefix | Link-Local | Status |
|---|---|---|---|---|
| R1 | G0/0 | `2001:DB8:1:1::1/64` | `FE80::1` | up/up |
| R1 | S0/0/0 | `2001:DB8:1:A001::1/64` | `FE80::1` | up/up |
| R2 | G0/0 | `2001:DB8:1:2::1/64` | `FE80::2` | up/up |
| R2 | S0/0/0 | `2001:DB8:1:A001::2/64` | `FE80::2` | up/up |
| R2 | S0/0/1 | `2001:DB8:1:A002::1/64` | `FE80::2` | up/up |
| R3 | G0/0 | `2001:DB8:1:3::1/64` | `FE80::3` | up/up |
| R3 | S0/0/1 | `2001:DB8:1:A002::2/64` | `FE80::3` | up/up |

The unused interfaces are unassigned and administratively down/down: G0/1, S0/0/1, and Vlan1 on R1; G0/1 and Vlan1 on R2; G0/1, S0/0/0, and Vlan1 on R3.

**PCs** (**Verified**, [02](screenshot/02-pc-ipv6-configuration.png), [12](screenshot/12-pc-ipv6config-verification.png))

| PC | Interface | IPv6 Address / Prefix | Link-Local | Default Gateway |
|---|---|---|---|---|
| PC1 | FastEthernet0 | `2001:DB8:1:1::F/64` | `FE80::20A:F3FF:FE15:580C` | `FE80::1` |
| PC2 | FastEthernet0 | `2001:DB8:1:2::F/64` | `FE80::20A:41FF:FE22:5134` | `FE80::2` |
| PC3 | FastEthernet0 | `2001:DB8:1:3::F/64` | `FE80::201:96FF:FE70:41E4` | `FE80::3` |

The IPv4 fields on the PCs are empty, so this is an IPv6-only network. Each PC uses the link-local address of its router (`FE80::1`, `FE80::2`, or `FE80::3`) as its default gateway. Those router link-local addresses are verified in [11](screenshot/11-router-ipv6-interface-status.png).

## 5. Lab Tasks

### Part 1 – Examine the Network and Evaluate the Need for Static Routing

The answers below are **Inferred**: they are counted from the topology and the verified routing tables, not copied from an answer source.

| Question (**Instructions**) | Answer |
|---|---|
| How many networks are there in total? | 5: three LANs (`2001:DB8:1:1::/64`, `2001:DB8:1:2::/64`, `2001:DB8:1:3::/64`) and two serial links (`2001:DB8:1:A001::/64`, `2001:DB8:1:A002::/64`) |
| How many networks are directly connected to R1, R2, and R3? | R1: 2, R2: 3, R3: 2 (the `C` entries in [05](screenshot/05-r1-ipv6-routing-table.png), [07](screenshot/07-r2-ipv6-routing-table.png), [09](screenshot/09-r3-ipv6-routing-table.png)) |
| How many static routes does each router need to reach networks that are not directly connected? | R1: 3, R2: 2, R3: 2 individual routes, or 1 default route. R3 uses one default route in this lab. |
| Which command configures IPv6 static routes? | `ipv6 route` (global configuration mode) |

### Part 2 – Configure IPv6 Static and Default Routes

| Step | Task (**Instructions**) | Evidence |
|---|---|---|
| 1 | Enable IPv6 routing on all routers | **Verified** [03](screenshot/03-enable-ipv6-routing-on-all-routers.png) |
| 2 | Configure recursive static routes on R1 to every network that is not directly connected | **Verified** [04](screenshot/04-r1-recursive-static-routes.png), [05](screenshot/05-r1-ipv6-routing-table.png) |
| 3 | Configure a directly attached static route from R2 to the R1 LAN, and a fully specified static route from R2 to the R3 LAN | **Verified** [06](screenshot/06-r2-directly-attached-and-fully-specified-routes.png), [07](screenshot/07-r2-ipv6-routing-table.png) |
| 4 | Configure a recursive default route on R3 | **Verified** [08](screenshot/08-r3-ipv6-default-route.png), [09](screenshot/09-r3-ipv6-routing-table.png) |
| 5 | Verify static route configurations | **Verified** [05](screenshot/05-r1-ipv6-routing-table.png), [07](screenshot/07-r2-ipv6-routing-table.png), [09](screenshot/09-r3-ipv6-routing-table.png)–[12](screenshot/12-pc-ipv6config-verification.png) |

**Step 5 questions** (**Instructions**; answers **Verified** by the commands used in the screenshots)

| Question | Command | Evidence |
|---|---|---|
| Which command verifies a PC's IPv6 configuration from the command prompt? | `ipv6config` | [12](screenshot/12-pc-ipv6config-verification.png) |
| Which command displays the IPv6 addresses configured on a router's interfaces? | `show ipv6 interface brief` | [11](screenshot/11-router-ipv6-interface-status.png) |
| Which command displays the contents of the IPv6 routing table? | `show ipv6 route` | [05](screenshot/05-r1-ipv6-routing-table.png), [07](screenshot/07-r2-ipv6-routing-table.png), [09](screenshot/09-r3-ipv6-routing-table.png) |

### Part 3 – Verify Connectivity

See [Section 8](#8-connectivity-testing).

## 6. Configuration Commands

**Step 1 – Enable IPv6 routing on R1, R2, and R3** (**Verified**, [03](screenshot/03-enable-ipv6-routing-on-all-routers.png))

```text
R1(config)#ipv6 unicast-routing
R2(config)#ipv6 unicast-routing
R3(config)#ipv6 unicast-routing
```

Without this command a Cisco router does not forward IPv6 packets between interfaces, even when IPv6 addresses are configured.

**Step 2 – R1 recursive static routes** (**Verified**, [04](screenshot/04-r1-recursive-static-routes.png))

```text
R1(config)#ipv6 route 2001:DB8:1:2::/64 2001:DB8:1:A001::2
R1(config)#ipv6 route 2001:DB8:1:A002::/64 2001:DB8:1:A001::2
R1(config)#ipv6 route 2001:DB8:1:3::/64 2001:DB8:1:A001::2
```

All three routes use the next hop `2001:DB8:1:A001::2` (R2 S0/0/0). R1 resolves the exit interface through a second lookup of that address, which falls in its connected network `2001:DB8:1:A001::/64`.

**Step 3 – R2 directly attached and fully specified static routes** (**Verified**, [06](screenshot/06-r2-directly-attached-and-fully-specified-routes.png))

```text
R2(config)#ipv6 route 2001:DB8:1:1::/64 Serial0/0/0
R2(config)#ipv6 route 2001:DB8:1:3::/64 Serial0/0/1 2001:DB8:1:A002::2
```

- The first route is directly attached: it specifies only the exit interface.
- The second route is fully specified: it specifies the exit interface and the next hop `2001:DB8:1:A002::2` (R3 S0/0/1).
- In the screenshot, the second command wraps onto two lines because of the console width. The routing table shows it as a single route: `S 2001:DB8:1:3::/64 [1/0] via 2001:DB8:1:A002::2, Serial0/0/1` ([07](screenshot/07-r2-ipv6-routing-table.png)).

**Step 4 – R3 default route** (**Verified**, [08](screenshot/08-r3-ipv6-default-route.png))

```text
R3(config)#ipv6 route ::/0 2001:DB8:1:A002::1
```

This is a recursive default route through next hop `2001:DB8:1:A002::1` (R2 S0/0/1). It covers every destination that R3 does not have a more specific route for.

**Saving the configuration** (**Verified**, [14](screenshot/14-save-configuration-all-routers.png))

```text
R1#copy running-config startup-config
Destination filename [startup-config]?
Building configuration...
[OK]
```

The same command returned `[OK]` on R2 and R3.

## 7. Verification Commands

| Command | Device | Result | Evidence |
|---|---|---|---|
| `show ipv6 route` | R1, R2, R3 | Full IPv6 routing table | [05](screenshot/05-r1-ipv6-routing-table.png), [07](screenshot/07-r2-ipv6-routing-table.png), [09](screenshot/09-r3-ipv6-routing-table.png), [10](screenshot/10-r3-ipv6-routing-table-recheck.png) |
| `show ipv6 interface brief` | R1, R2, R3 | Interface status, link-local and global addresses | [11](screenshot/11-router-ipv6-interface-status.png) |
| `ipv6config` | PC1, PC2, PC3 | PC IPv6 address, link-local address, and gateway | [12](screenshot/12-pc-ipv6config-verification.png) |
| `show ipv6 route static` | R1, R2, R3 | **Not supported in this Packet Tracer IOS.** IOS treated `static` as a hostname (`Translating "static"...domain server (255.255.255.255)`) and returned `% Invalid input detected` | [05](screenshot/05-r1-ipv6-routing-table.png), [07](screenshot/07-r2-ipv6-routing-table.png), [09](screenshot/09-r3-ipv6-routing-table.png) |

**Not verified:** `show running-config` was not captured on any router.

**R1 IPv6 routing table – 8 entries** ([05](screenshot/05-r1-ipv6-routing-table.png))

```text
C   2001:DB8:1:1::/64 [0/0]
     via GigabitEthernet0/0, directly connected
L   2001:DB8:1:1::1/128 [0/0]
     via GigabitEthernet0/0, receive
S   2001:DB8:1:2::/64 [1/0]
     via 2001:DB8:1:A001::2
S   2001:DB8:1:3::/64 [1/0]
     via 2001:DB8:1:A001::2
C   2001:DB8:1:A001::/64 [0/0]
     via Serial0/0/0, directly connected
L   2001:DB8:1:A001::1/128 [0/0]
     via Serial0/0/0, receive
S   2001:DB8:1:A002::/64 [1/0]
     via 2001:DB8:1:A001::2
L   FF00::/8 [0/0]
     via Null0, receive
```

**R2 IPv6 routing table – 9 entries** ([07](screenshot/07-r2-ipv6-routing-table.png))

```text
S   2001:DB8:1:1::/64 [1/0]
     via Serial0/0/0, directly connected
C   2001:DB8:1:2::/64 [0/0]
     via GigabitEthernet0/0, directly connected
L   2001:DB8:1:2::1/128 [0/0]
     via GigabitEthernet0/0, receive
S   2001:DB8:1:3::/64 [1/0]
     via 2001:DB8:1:A002::2, Serial0/0/1
C   2001:DB8:1:A001::/64 [0/0]
     via Serial0/0/0, directly connected
L   2001:DB8:1:A001::2/128 [0/0]
     via Serial0/0/0, receive
C   2001:DB8:1:A002::/64 [0/0]
     via Serial0/0/1, directly connected
L   2001:DB8:1:A002::1/128 [0/0]
     via Serial0/0/1, receive
L   FF00::/8 [0/0]
     via Null0, receive
```

**R3 IPv6 routing table – 6 entries** ([09](screenshot/09-r3-ipv6-routing-table.png), [10](screenshot/10-r3-ipv6-routing-table-recheck.png))

```text
S   ::/0 [1/0]
     via 2001:DB8:1:A002::1
C   2001:DB8:1:3::/64 [0/0]
     via GigabitEthernet0/0, directly connected
L   2001:DB8:1:3::1/128 [0/0]
     via GigabitEthernet0/0, receive
C   2001:DB8:1:A002::/64 [0/0]
     via Serial0/0/1, directly connected
L   2001:DB8:1:A002::2/128 [0/0]
     via Serial0/0/1, receive
L   FF00::/8 [0/0]
     via Null0, receive
```

## 8. Connectivity Testing

**Verified** ([13](screenshot/13-pc1-pc2-pc3-connectivity-tests.png)). Each PC pinged the other two PCs.

| Source | Destination | Result | TTL (hop limit) | Round trip (min/max/avg) |
|---|---|---|---|---|
| PC1 | `2001:DB8:1:2::F` (PC2) | Sent 4, Received 4, Lost 0 (0% loss) | 126 | 1 / 1 / 1 ms |
| PC1 | `2001:DB8:1:3::F` (PC3) | Sent 4, Received 4, Lost 0 (0% loss) | 125 | 2 / 2 / 2 ms |
| PC2 | `2001:DB8:1:1::F` (PC1) | Sent 4, Received 4, Lost 0 (0% loss) | 126 | 1 / 13 / 4 ms |
| PC2 | `2001:DB8:1:3::F` (PC3) | Sent 4, Received 4, Lost 0 (0% loss) | 126 | 1 / 11 / 3 ms |
| PC3 | `2001:DB8:1:1::F` (PC1) | Sent 4, Received 4, Lost 0 (0% loss) | 125 | 15 / 19 / 17 ms |
| PC3 | `2001:DB8:1:2::F` (PC2) | Sent 4, Received 4, Lost 0 (0% loss) | 126 | 1 / 10 / 4 ms |

The hop-limit values match the topology. Packet Tracer shows the hop limit as `TTL`, a PC starts at 128, and each router subtracts 1:

- 126 means two routers: PC1↔PC2 and PC2↔PC3.
- 125 means three routers: PC1↔PC3.

**Scope of testing:** all six PC-to-PC directions were tested and succeeded. Pings to or from router interfaces were not captured. The instructions state that "every device should now be able to ping every other device", but this was verified only between the PCs.

## 9. Screenshot Evidence

### Network and PC Addressing

![Network topology](screenshot/01-network-topology.png)

*01 – Activity topology with the five IPv6 network prefixes.*

![PC1, PC2, and PC3 IPv6 configuration](screenshot/02-pc-ipv6-configuration.png)

*02 – PC1, PC2, and PC3 static IPv6 addresses (`/64`) and link-local default gateways.*

### Part 2 – Configuration

![Enable IPv6 routing on all routers](screenshot/03-enable-ipv6-routing-on-all-routers.png)

*03 – `ipv6 unicast-routing` entered on R1, R2, and R3.*

![R1 recursive static routes](screenshot/04-r1-recursive-static-routes.png)

*04 – R1 recursive static routes via `2001:DB8:1:A001::2`.*

![R1 IPv6 routing table](screenshot/05-r1-ipv6-routing-table.png)

*05 – R1 `show ipv6 route static` rejected, then `show ipv6 route` (8 entries).*

![R2 directly attached and fully specified routes](screenshot/06-r2-directly-attached-and-fully-specified-routes.png)

*06 – R2 directly attached route to the R1 LAN and fully specified route to the R3 LAN.*

![R2 IPv6 routing table](screenshot/07-r2-ipv6-routing-table.png)

*07 – R2 `show ipv6 route static` rejected, then `show ipv6 route` (9 entries).*

![R3 IPv6 default route](screenshot/08-r3-ipv6-default-route.png)

*08 – R3 default route `::/0` via `2001:DB8:1:A002::1`.*

![R3 IPv6 routing table](screenshot/09-r3-ipv6-routing-table.png)

*09 – R3 `show ipv6 route` (6 entries), then `show ipv6 route static` rejected.*

![R3 IPv6 routing table recheck](screenshot/10-r3-ipv6-routing-table-recheck.png)

*10 – R3 `show ipv6 route`, captured a second time; the output is identical.*

### Verification

![Router IPv6 interface status](screenshot/11-router-ipv6-interface-status.png)

*11 – R1, R2, and R3 `show ipv6 interface brief`.*

![PC ipv6config verification](screenshot/12-pc-ipv6config-verification.png)

*12 – PC1, PC2, and PC3 `ipv6config`.*

### Part 3 – Connectivity

![PC1, PC2, and PC3 connectivity tests](screenshot/13-pc1-pc2-pc3-connectivity-tests.png)

*13 – Each PC pings the other two: 4/4 in every test.*

### Saving the Configuration

![Save configuration on all routers](screenshot/14-save-configuration-all-routers.png)

*14 – `copy running-config startup-config` returns `[OK]` on R1, R2, and R3.*

## 10. Results and Observations

**Routing table codes**

| Code | Meaning | Example in this lab |
|---|---|---|
| `C` | Connected: the `/64` network on an active interface | `C 2001:DB8:1:1::/64` on R1 G0/0 |
| `L` | Local: a `/128` host route for the router's own address | `L 2001:DB8:1:1::1/128` on R1 |
| `S` | Static: a manually configured route, AD 1 (`[1/0]`) | `S 2001:DB8:1:2::/64 [1/0] via 2001:DB8:1:A001::2` on R1 |

**How each static route type appears in the table**

| Type | Router | Specifies | Routing table entry |
|---|---|---|---|
| Recursive | R1 | Next-hop address only | `via 2001:DB8:1:A001::2` |
| Directly attached | R2 | Exit interface only | `via Serial0/0/0, directly connected` |
| Fully specified | R2 | Exit interface and next-hop address | `via 2001:DB8:1:A002::2, Serial0/0/1` |
| Default (recursive) | R3 | `::/0` with a next-hop address | `S ::/0 [1/0] via 2001:DB8:1:A002::1` |

**Observations**

- Unlike IPv4, the IPv6 default route on R3 is shown with code `S`, not `S*`. IPv6 routing tables have no "Gateway of last resort" line.
- Each router reaches all five networks through `C` and `S` entries; on R3, the `::/0` default covers the remote networks.
- R2 needs no route to the `A001` or `A002` serial networks, because both are directly connected to R2.
- Every router has `L FF00::/8 via Null0`, which covers the IPv6 multicast range and is installed automatically.
- The serial interfaces use the same link-local address as the LAN interface on each router (`FE80::1` on R1, for example). This is valid, because a link-local address only has to be unique on its own link.
- All configured static routes were installed, all six PC-to-PC pings succeeded, and the configurations were saved on all three routers.

**Missing or limited evidence**

- No connectivity test from before the static routes were configured was captured.
- `show running-config` was not captured.
- No pings to or from router interfaces were captured.
- Screenshot 10 duplicates the R3 routing table in screenshot 09. It is kept as a second capture.

## 11. References

- Cisco Networking Academy Packet Tracer activity 6.2.4.4 – Configuring IPv6 Static and Default Routes
- Activity instructions reference: <https://itexamanswers.net/2-2-4-4-packet-tracer-configuring-ipv6-static-default-routes-instructions-answers.html>. Accessed 2026-12-04; it provides the Objectives, Part/Step tasks, and addressing table used above.

## 12. Lab Files

| Path | Contents |
|---|---|
| `source/` | Local copy of the Cisco activity file `6.2.4.4 Packet Tracer - Configuring IPv6 Static and Default Routes.pka`. It is not published: `.pka` files are excluded by `.gitignore`, and redistribution permission has not been established. Obtain the activity through your Cisco Networking Academy course. |
| [`screenshot/`](screenshot/) | 14 Packet Tracer screenshots |

SHA-256 of the local `.pka`, recorded 2026-12-04 after the lab was performed (it may differ from the originally distributed file):

```text
6b2a2c77b8dfece7c5e673bf5c1e5ed73f6d9fc76433611fa78ab5a997938e50
```
