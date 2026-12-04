# 2.2.2.4 – Configuring IPv4 Static and Default Routes

## 1. Lab Information

**Lab ID:** 2.2.2.4 (Cisco activity file: 6.2.2.4)\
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

## 2. Lab Overview

This lab connects three routers in a chain, R1 – R2 – R3, and gives each router a LAN. Routers know only their directly connected networks by default, so static routing is required for end-to-end reachability. The lab uses a different kind of static route on each router:

- **R1:** recursive static routes (next-hop IP address)
- **R2:** directly attached static routes (exit interface)
- **R3:** a default static route (exit interface)

The routing tables and PC-to-PC pings confirm the result. All details come from screenshots of the running simulation. The `.pka` file is encrypted and was not inspected directly.

## 3. Learning Objectives

Activity parts (**Instructions**; the instruction text was not captured):

- Part 1: Examine the Network
- Part 2: Configure Static and Default Routes
- Part 3: Verify Connectivity

Skills demonstrated by the captured work:

- Configure recursive static routes with a next-hop address
- Configure directly attached static routes with an exit interface
- Configure a default static route
- Read `C`, `L`, `S`, and `S*` entries with `show ip route`, `show ip route static`, and `show ip route connected`
- Verify end-to-end IPv4 connectivity between three LANs

## 4. Lab Environment

- **Software:** Cisco Packet Tracer (the version was not captured)
- **Devices:** three routers (R1, R2, R3), one switch per LAN, and three PCs (PC1, PC2, PC3). Device models were not captured. The switch names are partly hidden in the topology view, so they are not named here.
- **Links:** two serial WAN links (R1–R2 and R2–R3) and three Ethernet LANs

## 5. Network Topology

Topology view: [`01-network-topology.png`](screenshot/01-network-topology.png)

```text
                       PC2 ── Switch ── G0/0 R2
                              172.31.0.0/24
                                 S0/0/0 │  │ S0/0/1
              172.31.1.192/30  ┌────────┘  └────────┐  172.31.1.196/30
                          S0/0/0                  S0/0/1
PC1 ── Switch ── G0/0 R1                                  R3 G0/0 ── Switch ── PC3
     172.31.1.0/25                                          172.31.1.128/26
```

The topology view labels the three LAN prefixes. The two serial-link labels are partly covered by other labels. The serial prefixes `172.31.1.192/30` and `172.31.1.196/30` are taken from the routing tables (screenshots 05, 06, and 12–14).

## 6. IPv4 Addressing Table

The router addresses come from the local (`L`) `/32` routes, and the prefix lengths come from the connected (`C`) routes. The PC values come from the IP Configuration windows.

| Device | Interface | IPv4 Address | Subnet Mask | Default Gateway | Status | Evidence |
|---|---|---|---|---|---|---|
| R1 | G0/0 | `172.31.1.1` | `255.255.255.128` (/25) | N/A | Verified | [03](screenshot/03-r1-recursive-static-routes-and-routing-table.png), [12](screenshot/12-r1-final-routing-table.png) |
| R1 | S0/0/0 | `172.31.1.194` | `255.255.255.252` (/30) | N/A | Verified | [03](screenshot/03-r1-recursive-static-routes-and-routing-table.png), [12](screenshot/12-r1-final-routing-table.png) |
| R2 | G0/0 | `172.31.0.1` | `255.255.255.0` (/24) | N/A | Verified | [05](screenshot/05-r2-connected-static-and-full-routing-table.png), [13](screenshot/13-r2-final-routing-table.png) |
| R2 | S0/0/0 | `172.31.1.193` | `255.255.255.252` (/30) | N/A | Verified | [05](screenshot/05-r2-connected-static-and-full-routing-table.png), [13](screenshot/13-r2-final-routing-table.png) |
| R2 | S0/0/1 | `172.31.1.197` | `255.255.255.252` (/30) | N/A | Verified | [05](screenshot/05-r2-connected-static-and-full-routing-table.png), [13](screenshot/13-r2-final-routing-table.png) |
| R3 | G0/0 | `172.31.1.129` | `255.255.255.192` (/26) | N/A | Verified | [06](screenshot/06-r3-default-route-and-routing-table.png), [14](screenshot/14-r3-final-routing-table.png) |
| R3 | S0/0/1 | `172.31.1.198` | `255.255.255.252` (/30) | N/A | Verified | [06](screenshot/06-r3-default-route-and-routing-table.png), [14](screenshot/14-r3-final-routing-table.png) |
| PC1 | NIC (FastEthernet0) | `172.31.1.126` | `255.255.255.128` | `172.31.1.1` | Verified | [02](screenshot/02-pc1-pc2-pc3-ip-configuration.png) |
| PC2 | NIC (FastEthernet0) | `172.31.0.254` | `255.255.255.0` | `172.31.0.1` | Verified | [02](screenshot/02-pc1-pc2-pc3-ip-configuration.png) |
| PC3 | NIC (FastEthernet0) | `172.31.1.190` | `255.255.255.192` | `172.31.1.129` | Verified | [02](screenshot/02-pc1-pc2-pc3-ip-configuration.png) |

**Networks**

| Network | Location |
|---|---|
| `172.31.1.0/25` | R1 LAN (PC1) |
| `172.31.0.0/24` | R2 LAN (PC2) |
| `172.31.1.128/26` | R3 LAN (PC3) |
| `172.31.1.192/30` | R1 S0/0/0 – R2 S0/0/0 |
| `172.31.1.196/30` | R2 S0/0/1 – R3 S0/0/1 |

## 7. Part 1 – Examine the Network

- The topology and the PC addressing were reviewed ([01](screenshot/01-network-topology.png), [02](screenshot/02-pc1-pc2-pc3-ip-configuration.png)). Each PC has a static IPv4 address, mask, and default gateway that match its LAN. The IPv6 fields on the PCs are empty apart from automatically generated link-local addresses.
- **Not verified:** no connectivity test from before the static routes were configured, and no `show ip interface brief` output, was captured.
- **Inferred:** every router interface listed in Section 6 was up/up when its routing table was captured, because IOS installs `C` and `L` routes only for interfaces that are up.

## 8. Part 2 – Configure Static and Default Routes

### Step 1: Configure Recursive Static Routes on R1

**Verified** ([03](screenshot/03-r1-recursive-static-routes-and-routing-table.png))

```text
R1(config)#ip route 172.31.0.0 255.255.255.0 172.31.1.193
R1(config)#ip route 172.31.1.196 255.255.255.252 172.31.1.193
R1(config)#ip route 172.31.1.128 255.255.255.192 172.31.1.193
R1(config)#end
%SYS-5-CONFIG_I: Configured from console by console
```

Each route names only a next-hop address, `172.31.1.193` (R2 S0/0/0). To forward a packet, R1 must perform a second lookup: it finds the next hop inside its connected network `172.31.1.192/30` and resolves the exit interface Serial0/0/0. This second lookup is what makes the route recursive.

### Step 2: Configure Directly Attached Static Routes on R2

**Verified** ([04](screenshot/04-r2-directly-attached-static-routes.png))

```text
R2(config)#ip route 172.31.1.0 255.255.255.128 Serial0/0/0
%Default route without gateway, if not a point-to-point interface, may impact performance
R2(config)#ip route 172.31.1.128 255.255.255.192 Serial0/0/1
%Default route without gateway, if not a point-to-point interface, may impact performance
R2(config)#end
%SYS-5-CONFIG_I: Configured from console by console
```

Each route names only an exit interface, so no recursive lookup is needed. After each command, Packet Tracer printed the warning shown above. The routes were still installed ([05](screenshot/05-r2-connected-static-and-full-routing-table.png)). On a point-to-point serial link, an exit-interface route works as intended. The warning matters mainly on multi-access interfaces such as Ethernet.

R2 has no static route for `172.31.1.192/30` or `172.31.1.196/30`, and none is needed: both are directly connected to R2.

### Step 3: Configure a Default Route on R3

**Verified** ([06](screenshot/06-r3-default-route-and-routing-table.png))

```text
R3(config)#ip route 0.0.0.0 0.0.0.0 Serial0/0/1
R3(config)#end
%SYS-5-CONFIG_I: Configured from console by console
```

R3 is a stub router: it has only one path out, through R2. A single default route therefore covers every non-local destination. The routing table then reports `Gateway of last resort is 0.0.0.0 to network 0.0.0.0`.

### Step 4: Fully Specified Static Routes

**Instructions:** this step documents fully specified route commands. It does not configure them in Packet Tracer.

**Not verified:** no screenshot shows this step or its answers. None of the routing tables contain a fully specified route, so these routes were not configured.

The commands below are **inferred**. They are the fully specified equivalents of the routes configured in Steps 1–3, built from the verified addressing (exit interface plus next-hop address). They were not entered, and they may not match the exact questions in the activity.

```text
R1: ip route 172.31.0.0 255.255.255.0 Serial0/0/0 172.31.1.193
R1: ip route 172.31.1.128 255.255.255.192 Serial0/0/0 172.31.1.193
R1: ip route 172.31.1.196 255.255.255.252 Serial0/0/0 172.31.1.193
R2: ip route 172.31.1.0 255.255.255.128 Serial0/0/0 172.31.1.194
R2: ip route 172.31.1.128 255.255.255.192 Serial0/0/1 172.31.1.198
R3: ip route 0.0.0.0 0.0.0.0 Serial0/0/1 172.31.1.197
```

### Step 5: Verify Static Route Configurations

**Commands used** (**Verified**)

| Command | Device | Purpose | Evidence |
|---|---|---|---|
| `show ip route` | R1, R2, R3 | Full routing table | [03](screenshot/03-r1-recursive-static-routes-and-routing-table.png), [05](screenshot/05-r2-connected-static-and-full-routing-table.png), [06](screenshot/06-r3-default-route-and-routing-table.png), [12](screenshot/12-r1-final-routing-table.png)–[14](screenshot/14-r3-final-routing-table.png) |
| `show ip route static` | R1, R2, R3 | Static routes only | [03](screenshot/03-r1-recursive-static-routes-and-routing-table.png), [05](screenshot/05-r2-connected-static-and-full-routing-table.png), [12](screenshot/12-r1-final-routing-table.png)–[14](screenshot/14-r3-final-routing-table.png) |
| `show ip route connected` | R2 | Connected networks only | [05](screenshot/05-r2-connected-static-and-full-routing-table.png), [13](screenshot/13-r2-final-routing-table.png) |

**Not verified:** `copy running-config startup-config` was not captured on any router, so it is not known whether the configurations were saved to NVRAM.

## 9. Part 3 – Verify Connectivity

**Final connectivity tests** (**Verified**, [09](screenshot/09-pc1-final-connectivity.png)–[11](screenshot/11-pc3-final-connectivity.png))

| Source | Destination | Result | TTL | Evidence |
|---|---|---|---|---|
| PC1 | `172.31.0.254` (PC2) | Sent 4, Received 4, Lost 0 (0% loss) | 126 | [09](screenshot/09-pc1-final-connectivity.png) |
| PC1 | `172.31.1.190` (PC3) | Sent 4, Received 4, Lost 0 (0% loss) | 125 | [09](screenshot/09-pc1-final-connectivity.png) |
| PC2 | `172.31.1.126` (PC1) | Sent 4, Received 4, Lost 0 (0% loss) | 126 | [10](screenshot/10-pc2-final-connectivity.png) |
| PC2 | `172.31.1.190` (PC3) | Sent 4, Received 4, Lost 0 (0% loss) | 126 | [10](screenshot/10-pc2-final-connectivity.png) |
| PC3 | `172.31.1.126` (PC1) | Sent 4, Received 4, Lost 0 (0% loss) | 125 | [11](screenshot/11-pc3-final-connectivity.png) |
| PC3 | `172.31.0.254` (PC2) | Sent 4, Received 4, Lost 0 (0% loss) | 126 | [11](screenshot/11-pc3-final-connectivity.png) |

**Earlier PC1 tests** (**Verified**, [07](screenshot/07-pc1-ping-pc2-and-pc3-first-test.png), [08](screenshot/08-pc1-ping-pc2-and-pc3-repeat-test.png))

| Screenshot | Destination | Result | TTL |
|---|---|---|---|
| 07 | `172.31.0.254` (PC2) | Sent 4, Received 3, Lost 1 (25% loss); first request timed out | 126 |
| 07 | `172.31.1.190` (PC3) | Sent 4, Received 3, Lost 1 (25% loss); first request timed out | 125 |
| 08 | `172.31.0.254` (PC2) | Sent 4, Received 4, Lost 0 (0% loss) | 126 |
| 08 | `172.31.1.190` (PC3) | Sent 4, Received 4, Lost 0 (0% loss) | 125 |

The TTL values match the topology. A PC starts at TTL 128 and each router subtracts 1:

- 126 means two routers: PC1↔PC2 through R1 and R2, and PC2↔PC3 through R2 and R3.
- 125 means three routers: PC1↔PC3 through R1, R2, and R3.

**Evidence timeline note**

- Screenshot 07 (captured at 20:56) predates the R1 configuration session in screenshot 03 (20:58). Screenshots 07 and 08 (20:59) both predate the R2 and R3 sessions in screenshots 04 and 06 (21:21–21:23).
- PC1 nevertheless reached PC3 in screenshot 07 with TTL 125, which requires routes on all three routers in both directions. **Inferred:** the static routes were already present when screenshot 07 was taken, so the captured configuration sessions likely re-entered routes that already existed. IOS accepts an identical static route without an error.
- Screenshots 07 and 08 therefore **do not** show the network before static routing, nor a state where R1 was configured but the return routes were missing. Neither state was captured.
- The single timeout at the start of each ping in screenshot 07 is consistent with ARP resolution on the first packet (**Inferred**; no ARP tables were captured).

## 10. Routing Table Analysis

**R1** ([03](screenshot/03-r1-recursive-static-routes-and-routing-table.png), [12](screenshot/12-r1-final-routing-table.png))

```text
Gateway of last resort is not set

     172.31.0.0/16 is variably subnetted, 7 subnets, 5 masks
S       172.31.0.0/24 [1/0] via 172.31.1.193
C       172.31.1.0/25 is directly connected, GigabitEthernet0/0
L       172.31.1.1/32 is directly connected, GigabitEthernet0/0
S       172.31.1.128/26 [1/0] via 172.31.1.193
C       172.31.1.192/30 is directly connected, Serial0/0/0
L       172.31.1.194/32 is directly connected, Serial0/0/0
S       172.31.1.196/30 [1/0] via 172.31.1.193
```

**R2** ([05](screenshot/05-r2-connected-static-and-full-routing-table.png), [13](screenshot/13-r2-final-routing-table.png))

```text
Gateway of last resort is not set

     172.31.0.0/16 is variably subnetted, 8 subnets, 5 masks
C       172.31.0.0/24 is directly connected, GigabitEthernet0/0
L       172.31.0.1/32 is directly connected, GigabitEthernet0/0
S       172.31.1.0/25 is directly connected, Serial0/0/0
S       172.31.1.128/26 is directly connected, Serial0/0/1
C       172.31.1.192/30 is directly connected, Serial0/0/0
L       172.31.1.193/32 is directly connected, Serial0/0/0
C       172.31.1.196/30 is directly connected, Serial0/0/1
L       172.31.1.197/32 is directly connected, Serial0/0/1
```

**R3** ([06](screenshot/06-r3-default-route-and-routing-table.png), [14](screenshot/14-r3-final-routing-table.png))

```text
Gateway of last resort is 0.0.0.0 to network 0.0.0.0

     172.31.0.0/16 is variably subnetted, 4 subnets, 3 masks
C       172.31.1.128/26 is directly connected, GigabitEthernet0/0
L       172.31.1.129/32 is directly connected, GigabitEthernet0/0
C       172.31.1.196/30 is directly connected, Serial0/0/1
L       172.31.1.198/32 is directly connected, Serial0/0/1
S*   0.0.0.0/0 is directly connected, Serial0/0/1
```

**Observations**

- Every router reaches all five networks. Each router's connected and static routes together cover `172.31.1.0/25`, `172.31.0.0/24`, `172.31.1.128/26`, `172.31.1.192/30`, and `172.31.1.196/30`. On R3, the default route covers everything that is not directly connected.
- The recursive routes on R1 appear as `[1/0] via 172.31.1.193`: administrative distance 1, metric 0, and a next-hop address.
- The exit-interface routes on R2 and R3 appear as `is directly connected, Serial0/0/x`. They keep the `S` code, so they are static routes, not connected routes.
- R1 and R2 report `Gateway of last resort is not set`. Only R3 has a default route.
- `show ip route static` lists 3 routes on R1, 2 on R2, and only the `S*` default on R3 ([12](screenshot/12-r1-final-routing-table.png)–[14](screenshot/14-r3-final-routing-table.png)).
- `show ip route connected` on R2 lists exactly its three `C` networks ([05](screenshot/05-r2-connected-static-and-full-routing-table.png)). In screenshot 05, this command was run at the user-mode prompt `R2>`, before `enable`.

**Routing table codes**

| Code | Meaning | Example in this lab |
|---|---|---|
| `C` | Connected: a network on an active interface | `C 172.31.1.0/25` on R1 G0/0 |
| `L` | Local: a `/32` host route for the router's own interface address | `L 172.31.1.1/32` on R1 |
| `S` | Static: a manually configured route | `S 172.31.0.0/24 [1/0] via 172.31.1.193` on R1 |
| `S*` | Static route that is the candidate default (gateway of last resort) | `S* 0.0.0.0/0` on R3 |

## 11. Key Networking Concepts

- **Recursive static route:** a route that specifies a next-hop IP address. The router performs a second lookup to find the exit interface toward that next hop. R1 uses this type.
- **Directly attached static route:** a route that specifies an exit interface. A single lookup is enough. On point-to-point serial links the next hop is implicit, as on R2.
- **Fully specified static route:** a route that specifies both an exit interface and a next-hop address. It avoids the recursive lookup and is recommended on multi-access interfaces. In this lab it was documented but not configured.
- **Default static route (`0.0.0.0/0`):** a route that matches any destination without a more specific entry. It suits stub networks such as R3's LAN and becomes the gateway of last resort.
- **Administrative distance:** static routes have an AD of 1, shown as `[1/0]` in R1's table. Connected routes have an AD of 0.
- **Return routes:** a ping succeeds only if both the forward path and the return path are routed. All three routers need routes to every remote LAN, or a default route.

## 12. Screenshots

### Part 1 – Examine the Network

![Network topology](screenshot/01-network-topology.png)

*01 – Activity topology: three routers in a chain, each with a switched LAN, and LAN prefix labels.*

![PC1, PC2, and PC3 IP configuration](screenshot/02-pc1-pc2-pc3-ip-configuration.png)

*02 – PC1, PC2, and PC3 static IPv4 addresses, masks, and default gateways.*

### Part 2 – Configure Static and Default Routes

![R1 recursive static routes and routing table](screenshot/03-r1-recursive-static-routes-and-routing-table.png)

*03 – R1 recursive static routes via `172.31.1.193`, then `show ip route static` and `show ip route`.*

![R2 directly attached static routes](screenshot/04-r2-directly-attached-static-routes.png)

*04 – R2 exit-interface static routes for `172.31.1.0/25` (S0/0/0) and `172.31.1.128/26` (S0/0/1).*

![R2 connected, static, and full routing table](screenshot/05-r2-connected-static-and-full-routing-table.png)

*05 – R2 `show ip route connected`, `show ip route static`, and `show ip route`.*

![R3 default route and routing table](screenshot/06-r3-default-route-and-routing-table.png)

*06 – R3 default route out Serial0/0/1 and `show ip route` with the gateway of last resort set.*

### Part 3 – Verify Connectivity

![PC1 ping to PC2 and PC3, first test](screenshot/07-pc1-ping-pc2-and-pc3-first-test.png)

*07 – PC1 pings PC2 and PC3: 3/4 each, first request timed out.*

![PC1 ping to PC2 and PC3, repeat test](screenshot/08-pc1-ping-pc2-and-pc3-repeat-test.png)

*08 – PC1 repeats the pings: 4/4 each.*

![PC1 final connectivity](screenshot/09-pc1-final-connectivity.png)

*09 – PC1 final pings to PC2 and PC3: 4/4 each.*

![PC2 final connectivity](screenshot/10-pc2-final-connectivity.png)

*10 – PC2 pings PC1 and PC3: 4/4 each.*

![PC3 final connectivity](screenshot/11-pc3-final-connectivity.png)

*11 – PC3 pings PC1 and PC2: 4/4 each.*

### Final Routing Tables

![R1 final routing table](screenshot/12-r1-final-routing-table.png)

*12 – R1 `show ip route` and `show ip route static`.*

![R2 final routing table](screenshot/13-r2-final-routing-table.png)

*13 – R2 `show ip route`, `show ip route connected`, and `show ip route static`.*

![R3 final routing table](screenshot/14-r3-final-routing-table.png)

*14 – R3 `show ip route` and `show ip route static`.*

## 13. Conclusion

Three kinds of static routing were configured and verified:

- **R1:** recursive routes through next hop `172.31.1.193`
- **R2:** directly attached routes out Serial0/0/0 and Serial0/0/1
- **R3:** a default route out Serial0/0/1, which set the gateway of last resort

The final routing tables show every router with a path to all five networks. All six PC-to-PC ping directions succeeded with 0% loss, and the TTL values match the number of routers on each path.

The fully specified routes were documentation only. They were not configured, and no screenshot of the answers was captured. The pre-routing failure state, the R1-only state, and the saving of the configurations were also not captured.

## 14. References

- Cisco Networking Academy Packet Tracer activity 6.2.2.4 – Configuring IPv4 Static and Default Routes
- Original Cisco Networking Academy lab instructions (PDF): <https://contenthub.netacad.com/legacy/RSE/5.02/hu/course/files/6.2.2.4%20Packet%20Tracer%20-%20Configuring%20IPv4%20Static%20and%20Default%20Routes%20Instructions.pdf>
- Activity instructions reference: <https://itexamanswers.net/2-2-2-4-packet-tracer-configuring-ipv4-static-and-default-routes-instructions-answers.html>

## 15. Lab Files

| Path | Contents |
|---|---|
| `source/` | Local copy of the Cisco activity file `6.2.2.4 Packet Tracer - Configuring IPv4 Static and Default Routes.pka`. It is not published: `.pka` files are excluded by `.gitignore`, and redistribution permission has not been established. Obtain the activity through your Cisco Networking Academy course. |
| [`screenshot/`](screenshot/) | 14 Packet Tracer screenshots |

SHA-256 of the local `.pka`, recorded 2026-12-04 after the lab was performed (it may differ from the originally distributed file):

```text
013ab4751dc613b6e798c322bb6cea566cabd9815162f696ae9acc149be3d980
```
