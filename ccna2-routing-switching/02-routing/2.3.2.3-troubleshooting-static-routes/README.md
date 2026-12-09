# 2.3.2.3 – Troubleshooting Static Routes

**Lab ID:** 2.3.2.3\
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

In this troubleshooting activity, PC1 can reach its default gateway but cannot reach the Server in the R3 LAN. Three routers, R1 – R2 – R3, are connected in a chain with static routing. The task is to find the faulty static routes, correct them, and confirm that PC1 can reach the Server.

Two faults were found:

- **R2:** the two static routes to the R1 LAN and the Server LAN had their next-hop addresses swapped.
- **R3:** there was no static route back to the R1 LAN (`172.31.1.0/25`).

After both faults were corrected, PC1 pinged the Server and opened its web page, and the configurations were saved on all three routers.

All details come from screenshots of the running simulation. In the topology view the Server is labelled `Servidor`. The `.pka` file is encrypted and was not inspected directly.

## 2. Objectives

From the activity instructions (**Instructions**):

1. Locate the Problem.
2. Determine the Solution.
3. Implement the Solution.
4. Verify That the Issue Is Resolved.

## 3. Network Topology

Topology view (**Verified**): [`01-network-topology.png`](screenshot/01-network-topology.png)

```text
                         PC2 ── S2 ── G0/0 R2
                            172.31.0.0/24
                            S0/0/0 │    │ S0/0/1
              172.31.1.192/30  ┌───┘    └───┐  172.31.1.196/30
                          S0/0/0            S0/0/1
PC1 ── S1 ── G0/0 R1                            R3 G0/0 ── S3 ── Server
   172.31.1.0/25                                    172.31.1.128/26
```

In the topology view, the label of the R1–R2 link is partly hidden behind the R2–R3 label (`172.31.1.19…`). The full prefix `172.31.1.192/30` and the router interface names come from `show ip interface brief` and the routing tables ([02](screenshot/02-r1-interface-status-and-routing-table.png), [04](screenshot/04-r2-interface-status-and-routing-table-initial.png), [06](screenshot/06-r3-routing-table-initial.png)).

## 4. Addressing Table

| Device | Interface | IPv4 Address | Subnet Mask | Default Gateway | Evidence |
|---|---|---|---|---|---|
| R1 | G0/0 | 172.31.1.1 | 255.255.255.128 | N/A | **Verified** [02](screenshot/02-r1-interface-status-and-routing-table.png), [03](screenshot/03-r1-running-config.png) |
| R1 | S0/0/0 | 172.31.1.194 | 255.255.255.252 | N/A | **Verified** [02](screenshot/02-r1-interface-status-and-routing-table.png), [03](screenshot/03-r1-running-config.png) |
| R2 | G0/0 | 172.31.0.1 | 255.255.255.0 | N/A | **Verified** [04](screenshot/04-r2-interface-status-and-routing-table-initial.png), [05](screenshot/05-r2-running-config-initial.png) |
| R2 | S0/0/0 | 172.31.1.193 | 255.255.255.252 | N/A | **Verified** [04](screenshot/04-r2-interface-status-and-routing-table-initial.png), [05](screenshot/05-r2-running-config-initial.png) |
| R2 | S0/0/1 | 172.31.1.197 | 255.255.255.252 | N/A | **Verified** [04](screenshot/04-r2-interface-status-and-routing-table-initial.png), [05](screenshot/05-r2-running-config-initial.png) |
| R3 | G0/0 | 172.31.1.129 | 255.255.255.192 | N/A | **Verified** [07](screenshot/07-r3-running-config-initial.png) |
| R3 | S0/0/1 | 172.31.1.198 | 255.255.255.252 | N/A | **Verified** [07](screenshot/07-r3-running-config-initial.png) |
| PC1 | NIC | 172.31.1.126 | 255.255.255.128 | 172.31.1.1 | **Instructions** |
| PC2 | NIC | 172.31.0.254 | 255.255.255.0 | 172.31.0.1 | **Instructions** |
| Server | NIC | 172.31.1.190 | 255.255.255.192 | 172.31.1.129 | **Instructions**; the address `172.31.1.190` is **Verified** as the ping and web target in [08](screenshot/08-pc1-ping-tracert-before-and-after-fix.png), [09](screenshot/09-pc1-server-web-access.png) |

The PC and Server IP settings themselves were not captured (**Not verified**).

## 5. Initial Problem

PC1 can reach its default gateway, but not the Server.

| Test from PC1 | Result | Evidence |
|---|---|---|
| `ping 172.31.1.1` (default gateway) | 4/4 successful, 0% loss | **Instructions**: this ping is scrolled out of view in [08](screenshot/08-pc1-ping-tracert-before-and-after-fix.png). R1 `172.31.1.1` does reply as hop 1 of the `tracert` (**Verified**). |
| `ping 172.31.1.190` (Server) | Sent 4, Received 0, Lost 4 (100% loss) | **Verified** [08](screenshot/08-pc1-ping-tracert-before-and-after-fix.png) |
| `tracert 172.31.1.190` | `172.31.1.1` on every odd hop (1, 3, 5 … 29) and `Request timed out` on every even hop, up to the 30-hop limit | **Verified** [08](screenshot/08-pc1-ping-tracert-before-and-after-fix.png) |

The `tracert` pattern points to a **routing loop**: the packet keeps returning to R1 every second hop (see [Section 7](#7-root-cause-analysis)).

## 6. Troubleshooting Process

### Step 1 – Check the interfaces (layer 1 and 2)

| Router | Interfaces up/up | Evidence |
|---|---|---|
| R1 | G0/0, S0/0/0 | **Verified** [02](screenshot/02-r1-interface-status-and-routing-table.png) |
| R2 | G0/0, S0/0/0, S0/0/1 | **Verified** [04](screenshot/04-r2-interface-status-and-routing-table-initial.png) |
| R3 | G0/0, S0/0/1 | **Inferred**: `show ip interface brief` was not captured on R3, but both networks appear as `C` (connected) routes in [06](screenshot/06-r3-routing-table-initial.png), which happens only when the interface is up/up |

The unused interfaces (G0/1, the unused serial interface, and Vlan1) are administratively down on each router. They are not part of the topology. No interface fault was found, so the problem is in the routing.

### Step 2 – Check each routing table and static route configuration

**R1** (**Verified**, [02](screenshot/02-r1-interface-status-and-routing-table.png), [03](screenshot/03-r1-running-config.png)): correct, no change needed.

```cisco
ip route 172.31.0.0 255.255.255.0 Serial0/0/0
ip route 172.31.1.196 255.255.255.252 Serial0/0/0
ip route 172.31.1.128 255.255.255.192 Serial0/0/0
```

All three remote networks are reached through R2 on Serial0/0/0.

**R2** (**Verified**, [04](screenshot/04-r2-interface-status-and-routing-table-initial.png), [05](screenshot/05-r2-running-config-initial.png)): two incorrect next hops.

```cisco
ip route 172.31.1.0 255.255.255.128 172.31.1.198
ip route 172.31.1.128 255.255.255.192 172.31.1.194
```

```text
S       172.31.1.0/25 [1/0] via 172.31.1.198
S       172.31.1.128/26 [1/0] via 172.31.1.194
```

**R3** (**Verified**, [06](screenshot/06-r3-routing-table-initial.png), [07](screenshot/07-r3-running-config-initial.png)): one route missing.

```cisco
ip route 172.31.0.0 255.255.255.0 Serial0/0/1
ip route 172.31.1.192 255.255.255.252 Serial0/0/1
```

R3 has routes to the R2 LAN and the R1–R2 link, but none to the R1 LAN `172.31.1.0/25`, and no default route (`Gateway of last resort is not set`).

## 7. Root Cause Analysis

### R2 – swapped next-hop addresses

| Destination | Located behind | Correct next hop | Configured next hop |
|---|---|---|---|
| `172.31.1.0/25` (R1 LAN, PC1) | R1 | `172.31.1.194` (R1 S0/0/0) | `172.31.1.198` (R3 S0/0/1) ✗ |
| `172.31.1.128/26` (R3 LAN, Server) | R3 | `172.31.1.198` (R3 S0/0/1) | `172.31.1.194` (R1 S0/0/0) ✗ |

A next hop must be the neighbor router that is closer to the destination. R2 sent traffic for the R1 LAN to R3, and traffic for the Server LAN back to R1.

**Why the `tracert` loops** (**Inferred** from the verified configuration and `tracert`):

1. PC1 sends a packet for `172.31.1.190` to R1. R1 forwards it to R2, which is correct.
2. R2 matches `172.31.1.128/26 via 172.31.1.194` and sends it back to R1.
3. R1 sends it to R2 again, and the packet bounces between R1 and R2 until its TTL expires.

R1 answers on the odd hops. The even hops time out because R2's ICMP "time exceeded" reply to PC1 (`172.31.1.126`) follows R2's other wrong route, `172.31.1.0/25 via 172.31.1.198`, to R3. R3 has no route to `172.31.1.0/25`, so it drops the reply.

### R3 – missing route to the R1 LAN

R3 is directly connected to the Server LAN, so it can deliver traffic from PC1 to the Server. But the Server's replies to PC1 (`172.31.1.126`) reach R3, and R3 has no matching route and no default route. R3 drops them. Even with R2 corrected, a ping from PC1 would therefore still fail, because routing has to work in both directions. R3 needs a route to `172.31.1.0/25` through R2, out Serial0/0/1.

## 8. Configuration Corrections

The commands that were entered on R2 and R3 were not captured (**Not verified**). The result of each correction is **Verified** in the final routing tables ([10](screenshot/10-final-routing-tables.png)).

**R2 – remove the incorrect routes, then add the correct ones** (**Instructions**)

```cisco
R2(config)# no ip route 172.31.1.0 255.255.255.128 172.31.1.198
R2(config)# no ip route 172.31.1.128 255.255.255.192 172.31.1.194
R2(config)# ip route 172.31.1.0 255.255.255.128 172.31.1.194
R2(config)# ip route 172.31.1.128 255.255.255.192 172.31.1.198
```

**Why the old routes must be removed first:** an `ip route` command with a new next hop does **not** replace an existing route to the same prefix. IOS keeps both statements. Both have AD 1, so the router installs both and load-shares between the correct and the incorrect next hop. Some traffic would still follow the wrong path. Removing the incorrect statements with `no ip route` leaves only the correct route.

The final R2 table ([10](screenshot/10-final-routing-tables.png)) shows exactly one next hop for each prefix, so the incorrect routes were removed (**Inferred**).

**R3 – add the missing route to the R1 LAN** (**Instructions**)

```cisco
R3(config)# ip route 172.31.1.0 255.255.255.128 Serial0/0/1
```

This uses the exit interface, which matches the style of the existing routes on R3. Serial0/0/1 is a point-to-point link to R2.

**Save the configuration** (**Verified** on R1, R2, and R3, [11](screenshot/11-save-configurations.png))

```cisco
copy running-config startup-config
```

## 9. Verification

### Routing tables before and after

| Router | Route | Initial | Final | Evidence |
|---|---|---|---|---|
| R1 | all static routes | 7 subnets | 7 subnets, unchanged | [02](screenshot/02-r1-interface-status-and-routing-table.png), [10](screenshot/10-final-routing-tables.png) |
| R2 | `172.31.1.0/25` | `[1/0] via 172.31.1.198` | `[1/0] via 172.31.1.194` | [04](screenshot/04-r2-interface-status-and-routing-table-initial.png), [10](screenshot/10-final-routing-tables.png) |
| R2 | `172.31.1.128/26` | `[1/0] via 172.31.1.194` | `[1/0] via 172.31.1.198` | [04](screenshot/04-r2-interface-status-and-routing-table-initial.png), [10](screenshot/10-final-routing-tables.png) |
| R3 | `172.31.1.0/25` | missing (6 subnets) | `is directly connected, Serial0/0/1` (7 subnets) | [06](screenshot/06-r3-routing-table-initial.png), [10](screenshot/10-final-routing-tables.png) |

**Final R2 routing table** (**Verified**, [10](screenshot/10-final-routing-tables.png))

```text
     172.31.0.0/16 is variably subnetted, 8 subnets, 5 masks
C       172.31.0.0/24 is directly connected, GigabitEthernet0/0
L       172.31.0.1/32 is directly connected, GigabitEthernet0/0
S       172.31.1.0/25 [1/0] via 172.31.1.194
S       172.31.1.128/26 [1/0] via 172.31.1.198
C       172.31.1.192/30 is directly connected, Serial0/0/0
L       172.31.1.193/32 is directly connected, Serial0/0/0
C       172.31.1.196/30 is directly connected, Serial0/0/1
L       172.31.1.197/32 is directly connected, Serial0/0/1
```

**Final R3 routing table** (**Verified**, [10](screenshot/10-final-routing-tables.png))

```text
     172.31.0.0/16 is variably subnetted, 7 subnets, 5 masks
S       172.31.0.0/24 is directly connected, Serial0/0/1
S       172.31.1.0/25 is directly connected, Serial0/0/1
C       172.31.1.128/26 is directly connected, GigabitEthernet0/0
L       172.31.1.129/32 is directly connected, GigabitEthernet0/0
S       172.31.1.192/30 is directly connected, Serial0/0/1
C       172.31.1.196/30 is directly connected, Serial0/0/1
L       172.31.1.198/32 is directly connected, Serial0/0/1
```

### Connectivity after the corrections

| Test from PC1 | Result | Evidence |
|---|---|---|
| `ping 172.31.1.190` | Sent 4, Received 3, Lost 1 (25% loss); first request timed out, then 3 replies, TTL 125, 2/8/4 ms (min/max/avg) | **Verified** [08](screenshot/08-pc1-ping-tracert-before-and-after-fix.png) |
| Web browser `http://172.31.1.190` | Page "Troubleshooting Static Routes – Congratulations, you have completed this activity." | **Verified** [09](screenshot/09-pc1-server-web-access.png) |
| `tracert 172.31.1.190` after the fix | – | **Not verified** |

- TTL 125 means three routers on the path (128 − 3), which matches PC1 → R1 → R2 → R3 → Server (**Inferred**).
- The first lost request is typical while ARP entries are being resolved along a new path. The remaining replies all succeeded (**Inferred**).
- The web page is served by the Server, so it shows two-way connectivity between PC1 and the Server.

The successful ping is in the same console as the failed tests ([08](screenshot/08-pc1-ping-tracert-before-and-after-fix.png)). The screenshot does not show when the corrections were made. That they were made between the `tracert` and the second ping is **Inferred** from the output.

## 10. Screenshots / Evidence

### Topology

![Network topology](screenshot/01-network-topology.png)

*01 – Topology view: PC1 – R1 – R2 – R3 – Server, PC2 on R2, and the network prefixes.*

### Initial State

![R1 interface status and routing table](screenshot/02-r1-interface-status-and-routing-table.png)

*02 – R1 `show ip interface brief` (G0/0 and S0/0/0 up/up) and `show ip route` (7 subnets).*

![R1 running configuration](screenshot/03-r1-running-config.png)

*03 – R1 `show running-config`: interfaces and three correct static routes out Serial0/0/0.*

![R2 interface status and initial routing table](screenshot/04-r2-interface-status-and-routing-table-initial.png)

*04 – R2 `show ip interface brief` (G0/0, S0/0/0, S0/0/1 up/up) and `show ip route` with the incorrect next hops.*

![R2 initial running configuration](screenshot/05-r2-running-config-initial.png)

*05 – R2 `show running-config` with the two incorrect static routes.*

![R3 initial routing table](screenshot/06-r3-routing-table-initial.png)

*06 – R3 `show ip route` (6 subnets): no route to `172.31.1.0/25`.*

![R3 initial running configuration](screenshot/07-r3-running-config-initial.png)

*07 – R3 `show running-config`: two static routes, none to the R1 LAN.*

### Connectivity Tests

![PC1 ping and tracert before and after the fix](screenshot/08-pc1-ping-tracert-before-and-after-fix.png)

*08 – PC1: failed ping to the Server (0/4), looping `tracert`, and then a successful ping (3/4, TTL 125) after the corrections.*

![PC1 web access to the Server](screenshot/09-pc1-server-web-access.png)

*09 – PC1 web browser opens `http://172.31.1.190` and shows the completion page.*

### Final Verification

![Final routing tables on R1, R2, and R3](screenshot/10-final-routing-tables.png)

*10 – Final `show ip route` on R1, R2, and R3: corrected R2 next hops and the new R3 route to `172.31.1.0/25`.*

![Save configuration on R1, R2, and R3](screenshot/11-save-configurations.png)

*11 – Final routing tables again, and `copy running-config startup-config` returning `[OK]` on R1, R2, and R3.*

## 11. Lessons Learned

- **Check from the bottom up.** All the required interfaces were up/up, which ruled out layer 1 and 2 faults quickly and moved the search to the routing tables.
- **`tracert` exposes routing loops.** The same address repeating on alternate hops is the typical pattern of two routers forwarding a packet back and forth.
- **A next hop must be the neighbor toward the destination.** For each static route, check that the next-hop address belongs to the router on the side of the destination network.
- **Routing must work in both directions.** Correct forward routes are not enough if a router on the return path has no route back to the source. R3 was such a router.
- **Remove a wrong static route before adding the correct one.** Otherwise both routes are installed with the same AD, and traffic is load-shared over the wrong path as well.
- **Compare routing tables before and after.** Comparing the routing tables before and after (8 subnets on R2 both times; 6 → 7 on R3) confirms that the change did what was intended.

## 12. Limitations / Missing Evidence

- R3 `show ip interface brief` was not captured. R3 interface status is **Inferred** from its connected routes.
- The initial `ping 172.31.1.1` from PC1 is scrolled out of view in [08](screenshot/08-pc1-ping-tracert-before-and-after-fix.png); its 4/4 result is from the **Instructions**.
- No PC2 connectivity tests were captured.
- The IP configuration of PC1, PC2, and the Server was not captured.
- The correction commands on R2 (`no ip route` / `ip route`) and R3 (`ip route`) were not captured; only their results are shown in the final routing tables.
- `show running-config` was not captured on R2 or R3 after the corrections.
- No `tracert` was captured after the corrections.

## 13. References

- Cisco Networking Academy Packet Tracer activity 2.3.2.3 – Troubleshooting Static Routes

## 14. Lab Files

| Path | Contents |
|---|---|
| `source/` | Local copy of the Cisco activity file `2.3.2.3 Packet Tracer - Troubleshooting Static Routes.pka`. It is not published: `.pka` files are excluded by `.gitignore`, and redistribution permission has not been established. Obtain the activity through your Cisco Networking Academy course. |
| [`screenshot/`](screenshot/) | 11 Packet Tracer screenshots |

SHA-256 of the local `.pka`, recorded 2026-12-06 after the lab was performed (it may differ from the originally distributed file):

```text
02a13175ae0a3bc962b3813f5350505d68945f8049cace9724c20e6a1e759f5e
```
