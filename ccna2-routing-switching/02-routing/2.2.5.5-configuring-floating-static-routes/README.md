# 2.2.5.5 – Configuring Floating Static Routes

**Lab ID:** 2.2.5.5\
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

Edge_Router connects the LAN of PC-A to the Internet through two ISPs. Serial0/0/0 goes to ISP1, the primary path, and Serial0/0/1 goes to ISP2, the backup path. The activity configures a **floating static route**: a backup default route with a higher administrative distance (AD) than the primary default route. The router keeps it out of the routing table while the primary route is available, and installs it only when the primary route fails.

The lab does this twice:

- **IPv4:** primary `0.0.0.0/0` out Serial0/0/0 (AD 1), floating route out Serial0/0/1 (AD 5)
- **IPv6:** primary `::/0` via `2001:DB8:A:1::1` (AD 1, preconfigured in the activity), floating route via `2001:DB8:A:2::1` (AD 5)

Each failover test shuts down Serial0/0/0, checks the routing table and a `tracert` from PC-A to the Web Server, and then restores Serial0/0/0 with `no shutdown`.

All details come from screenshots of the running simulation and from the activity instructions. In Packet Tracer the router window is titled `Router_perimetral`, and its configured hostname is `Edge_Router`. The `.pka` file is encrypted and was not inspected directly.

## 2. Learning Objectives

From the activity instructions (**Instructions**):

- Part 1: Configure an IPv4 Floating Static Route
- Part 2: Test Failover to the IPv4 Floating Static Route
- Part 3: Configure and Test Failover for an IPv6 Floating Static Route

## 3. Network Topology

**Not verified:** no screenshot of the Packet Tracer topology view was captured.

The diagram below is **Inferred**. The Edge_Router addresses come from `show running-config` ([03](screenshot/03-ipv4-floating-static-route-config.png), [18](screenshot/18-final-running-config.png)). The ISP and Web Server addresses come from the routing tables and `tracert` output. The ISP1/ISP2 names and the primary/backup roles come from the instructions.

```text
                                        Serial0/0/0  10.10.10.0/30, 2001:DB8:A:1::/64
                                   ┌─────────────────────── ISP1 (10.10.10.1, 2001:DB8:A:1::1)  primary ──┐
PC-A ── G0/0 Edge_Router ──────────┤                                                                       ├── Internet ── Web Server
   192.168.10.0/24                 └─────────────────────── ISP2 (10.10.10.5, 2001:DB8:A:2::1)  backup ───┘            198.0.0.10
   2001:DB8:1:10::/64                   Serial0/0/1  10.10.10.4/30, 2001:DB8:A:2::/64                                 2001:DB8:F:F::10

        G0/1: 192.168.11.0/24, 2001:DB8:1:11::/64 (second LAN; no host on it was used in this lab)
```

The links between ISP1, ISP2, and the Web Server are not visible in any screenshot.

## 4. IPv4 and IPv6 Addressing Information

**Edge_Router** (**Verified**, `show running-config` [18](screenshot/18-final-running-config.png); status from `show ip interface brief` [14](screenshot/14-final-ipv4-interface-status.png) and `show ipv6 interface brief` [15](screenshot/15-final-ipv6-interface-status.png))

| Interface | IPv4 Address / Mask | IPv6 Address / Prefix | Link-Local | Final Status |
|---|---|---|---|---|
| G0/0 | `192.168.10.1 255.255.255.0` | `2001:DB8:1:10::1/64` | `FE80::E` | up/up |
| G0/1 | `192.168.11.1 255.255.255.0` | `2001:DB8:1:11::1/64` | `FE80::E` | up/up |
| S0/0/0 | `10.10.10.2 255.255.255.252` | `2001:DB8:A:1::2/64` | `FE80::E` | up/up |
| S0/0/1 | `10.10.10.6 255.255.255.252` | `2001:DB8:A:2::2/64` | `FE80::E` | up/up |
| Vlan1 | unassigned | unassigned | – | administratively down/down |

**Remote addresses** (**Verified** in routing tables and `tracert` output; device roles from the **Instructions**)

| Device | Role | IPv4 Address | IPv6 Address | Evidence |
|---|---|---|---|---|
| ISP1 | Primary next hop | `10.10.10.1` | `2001:DB8:A:1::1` | [02](screenshot/02-pc-a-primary-route-tracert.png), [09](screenshot/09-ipv6-primary-route-active.png), [13](screenshot/13-ipv6-primary-route-restored-tracert.png) |
| ISP2 | Backup next hop | `10.10.10.5` | `2001:DB8:A:2::1` | [06](screenshot/06-ipv4-backup-route-tracert.png), [10](screenshot/10-ipv6-failover-routing-table.png), [11](screenshot/11-ipv6-backup-route-tracert.png) |
| Web Server | `tracert` destination | `198.0.0.10` | `2001:DB8:F:F::10` | [02](screenshot/02-pc-a-primary-route-tracert.png), [11](screenshot/11-ipv6-backup-route-tracert.png) |

**PC-A** (**Inferred**): the first `tracert` hop is `192.168.10.1` for IPv4 and `2001:DB8:1:10::1` for IPv6, which are the Edge_Router G0/0 addresses. PC-A's own IP configuration was not captured (**Not verified**).

## 5. Lab Background

Every route source has an **administrative distance (AD)**. When a router learns more than one route to the same prefix, it installs only the route with the lowest AD. A static route has a default AD of 1, whether it uses an exit interface or a next-hop address.

A **floating static route** is a static route configured with a higher AD than the primary route. The backup route stays in the configuration but "floats" above the primary route and is not installed in the routing table. When the primary route is removed, for example because its exit interface goes down, the router installs the floating route. When the primary route returns, it replaces the floating route again, because AD 1 is lower than AD 5.

The AD must be **higher** than the primary route's AD. If the backup also had AD 1, both default routes would have equal cost and the router would use both paths, so the second link would no longer be a standby backup.

## 6. Lab Tasks

### Part 1 – Configure an IPv4 Floating Static Route

| Step | Task (**Instructions**) | Evidence |
|---|---|---|
| 1a | Configure a directly connected static default route to ISP1 out Serial0/0/0 | **Verified** [01](screenshot/01-ipv4-primary-default-route.png) |
| 1b | Display the routing table and confirm the default route | **Verified** [01](screenshot/01-ipv4-primary-default-route.png) (Gateway of last resort set; `S*` line scrolled out of view), [04](screenshot/04-ipv4-primary-route-active.png) (`S*` line shown) |
| 1c | `tracert` from PC-A to the Web Server: path through `192.168.10.1` and `10.10.10.1` | **Verified** [02](screenshot/02-pc-a-primary-route-tracert.png) |
| 2b | Configure a directly connected floating static default route out Serial0/0/1 with AD 5 | **Verified** in the running configuration [03](screenshot/03-ipv4-floating-static-route-config.png). Entry of the command was not captured. |
| 2c | Check both routes in `show running-config` | **Verified** [03](screenshot/03-ipv4-floating-static-route-config.png) |
| 2d | Check whether the floating route is in the routing table | **Verified** [04](screenshot/04-ipv4-primary-route-active.png): only the Serial0/0/0 default route is installed |

**Part 1 questions** (**Instructions**)

| Question | Answer |
|---|---|
| What command is used to trace a path from a PC to a destination? | `tracert` ([02](screenshot/02-pc-a-primary-route-tracert.png)) |
| What is the administrative distance of a static route? | 1. This is the default for a static route, whether it uses an exit interface or a next-hop address. |
| Is the IPv4 floating static route visible in the routing table? Explain. | No. [04](screenshot/04-ipv4-primary-route-active.png) shows only `S* 0.0.0.0/0 is directly connected, Serial0/0/0`. The router installs only the best route for a prefix; the AD 5 backup appears only when the AD 1 primary route goes down. |

### Part 2 – Test Failover to the IPv4 Floating Static Route

| Step | Task (**Instructions**) | Evidence |
|---|---|---|
| a | Shut down Serial0/0/0, the exit interface of the primary route | **Inferred** from [05](screenshot/05-ipv4-failover-routing-table.png): the Serial0/0/0 connected routes are gone. The `shutdown` command itself was not captured for this test. |
| b | Verify that the floating route is in the routing table | **Verified** [05](screenshot/05-ipv4-failover-routing-table.png): `S* 0.0.0.0/0 is directly connected, Serial0/0/1` |
| c | `tracert` from PC-A: path through `10.10.10.5` | **Verified** [06](screenshot/06-ipv4-backup-route-tracert.png) |
| d | Restore Serial0/0/0 with `no shutdown` | **Verified** result only, [07](screenshot/07-ipv4-primary-route-restored-tracert.png): `%LINEPROTO-5-UPDOWN: Line protocol on Interface Serial0/0/0, changed state to up`. The `no shutdown` command was not captured. |
| e | `tracert` again: path through `10.10.10.1` | **Verified** [07](screenshot/07-ipv4-primary-route-restored-tracert.png) |

**Did the backup route work?** Yes. With Serial0/0/0 down, the second hop changed from `10.10.10.1` (ISP1) to `10.10.10.5` (ISP2), and the trace still reached `198.0.0.10` ([06](screenshot/06-ipv4-backup-route-tracert.png)).

### Part 3 – Configure and Test Failover for an IPv6 Floating Static Route

| Step | Task (**Instructions**) | Evidence |
|---|---|---|
| 1a | Configure an IPv6 floating static default route to ISP2 (`2001:DB8:A:2::1`) with AD 5. The route to ISP1 is already configured in the activity. | **Verified** in the running configuration [08](screenshot/08-ipv6-floating-static-route-config.png). Entry of the command was not captured. |
| 1b | Check both IPv6 default routes in `show running-config` | **Verified** [08](screenshot/08-ipv6-floating-static-route-config.png) |
| – | Primary IPv6 route active before failover (not a numbered step) | **Verified** [09](screenshot/09-ipv6-primary-route-active.png): `S ::/0 [1/0] via 2001:DB8:A:1::1` |
| 2a | Shut down Serial0/0/0 | **Verified** [10](screenshot/10-ipv6-failover-routing-table.png) |
| 2b | Verify that the IPv6 floating route is in the routing table | **Verified** [10](screenshot/10-ipv6-failover-routing-table.png): `S ::/0 [5/0] via 2001:DB8:A:2::1` |
| 2c | `tracert` from PC-A: path through `2001:DB8:A:2::1` | **Verified** [11](screenshot/11-ipv6-backup-route-tracert.png) |
| 2d | Restore Serial0/0/0 with `no shutdown` | **Verified** result only, [12](screenshot/12-ipv6-serial0-0-0-line-protocol-up.png): Serial0/0/0 line protocol changed to up. The `no shutdown` command was not captured. |
| 2e | `tracert` again: path through `2001:DB8:A:1::1` | **Verified** [13](screenshot/13-ipv6-primary-route-restored-tracert.png) |

The screenshots cannot show who configured the primary IPv6 route. The statement that it was preconfigured comes from the **Instructions**.

## 7. Configuration Commands

**Part 1, Step 1 – IPv4 primary static default route** (**Verified**, [01](screenshot/01-ipv4-primary-default-route.png))

```text
Edge_Router#configure terminal
Edge_Router(config)#ip route 0.0.0.0 0.0.0.0 Serial0/0/0
%Default route without gateway, if not a point-to-point interface, may impact performance
Edge_Router(config)#end
```

The warning appears because the route uses only an exit interface. Serial0/0/0 is a point-to-point link, so the router does not need a next-hop address to forward on it.

**Part 1, Step 2 – IPv4 floating static default route** (**Verified** in `show running-config`, [03](screenshot/03-ipv4-floating-static-route-config.png))

```text
ip route 0.0.0.0 0.0.0.0 Serial0/0/0
ip route 0.0.0.0 0.0.0.0 Serial0/0/1 5
```

The trailing `5` sets the AD of the backup route. The primary route has no AD value, so it uses the static default of 1.

**Part 2 – IPv4 failover test** (**Instructions**; only the results are shown in [05](screenshot/05-ipv4-failover-routing-table.png) and [07](screenshot/07-ipv4-primary-route-restored-tracert.png))

```text
Edge_Router(config)#interface serial 0/0/0
Edge_Router(config-if)#shutdown
...
Edge_Router(config)#interface serial 0/0/0
Edge_Router(config-if)#no shutdown
```

**Part 3, Step 1 – IPv6 floating static default route** (**Verified** in `show running-config`, [08](screenshot/08-ipv6-floating-static-route-config.png))

```text
ipv6 route ::/0 2001:DB8:A:1::1
ipv6 route ::/0 2001:DB8:A:2::1 5
```

The first line is the preconfigured primary route to ISP1 (**Instructions**). The second line is the floating route to ISP2 with AD 5, configured with:

```text
Edge_Router(config)#ipv6 route ::/0 2001:DB8:A:2::1 5
```

**Part 3, Step 2 – IPv6 failover test** (shutdown **Verified**, [10](screenshot/10-ipv6-failover-routing-table.png))

```text
Edge_Router#configure terminal
Edge_Router(config)#interface serial 0/0/0
Edge_Router(config-if)#shutdown
Edge_Router(config-if)#end
%LINK-5-CHANGED: Interface Serial0/0/0, changed state to administratively down
%LINEPROTO-5-UPDOWN: Line protocol on Interface Serial0/0/0, changed state to down
```

Serial0/0/0 was then restored with `no shutdown`. Only the result is shown ([12](screenshot/12-ipv6-serial0-0-0-line-protocol-up.png)):

```text
%LINEPROTO-5-UPDOWN: Line protocol on Interface Serial0/0/0, changed state to up
```

**Saving the configuration** (**Verified**, [19](screenshot/19-save-configuration.png))

```text
Edge_Router#copy running-config startup-config
Destination filename [startup-config]?
Building configuration...
[OK]
```

## 8. Verification Commands

| Command | Device | Result | Evidence |
|---|---|---|---|
| `show ip route` | Edge_Router | IPv4 routing table and the active default route | [01](screenshot/01-ipv4-primary-default-route.png), [04](screenshot/04-ipv4-primary-route-active.png), [05](screenshot/05-ipv4-failover-routing-table.png), [16](screenshot/16-final-ipv4-routing-table.png) |
| `show ipv6 route` | Edge_Router | IPv6 routing table and the active `::/0` route | [09](screenshot/09-ipv6-primary-route-active.png), [10](screenshot/10-ipv6-failover-routing-table.png), [12](screenshot/12-ipv6-serial0-0-0-line-protocol-up.png), [17](screenshot/17-final-ipv6-routing-table.png) |
| `show running-config` | Edge_Router | Both IPv4 and both IPv6 default routes | [03](screenshot/03-ipv4-floating-static-route-config.png), [08](screenshot/08-ipv6-floating-static-route-config.png), [18](screenshot/18-final-running-config.png) |
| `show ip interface brief` | Edge_Router | Final IPv4 interface status | [14](screenshot/14-final-ipv4-interface-status.png) |
| `show ipv6 interface brief` | Edge_Router | Final IPv6 interface status | [15](screenshot/15-final-ipv6-interface-status.png) |
| `tracert` | PC-A | Path to the Web Server through ISP1 or ISP2 | [02](screenshot/02-pc-a-primary-route-tracert.png), [06](screenshot/06-ipv4-backup-route-tracert.png), [07](screenshot/07-ipv4-primary-route-restored-tracert.png), [11](screenshot/11-ipv6-backup-route-tracert.png), [13](screenshot/13-ipv6-primary-route-restored-tracert.png) |

**IPv4 default route in each state**

| State | Default route entry | `10.0.0.0/8` subnets | Evidence |
|---|---|---|---|
| Primary only | `S* 0.0.0.0/0 is directly connected, Serial0/0/0` | Not visible (scrolled) | [01](screenshot/01-ipv4-primary-default-route.png) |
| Primary + floating configured | `S* 0.0.0.0/0 is directly connected, Serial0/0/0` | 4 | [04](screenshot/04-ipv4-primary-route-active.png) |
| Serial0/0/0 shut down | `S* 0.0.0.0/0 is directly connected, Serial0/0/1` | 2 | [05](screenshot/05-ipv4-failover-routing-table.png) |
| Final (Serial0/0/0 restored) | `S* 0.0.0.0/0 is directly connected, Serial0/0/0` | 4 | [16](screenshot/16-final-ipv4-routing-table.png) |

In [01](screenshot/01-ipv4-primary-default-route.png) the `S*` line is below the visible area, but `Gateway of last resort is 0.0.0.0 to network 0.0.0.0` confirms that a default route was installed (**Inferred**).

**IPv6 default route in each state**

| State | Default route entry | Table size | Evidence |
|---|---|---|---|
| Primary + floating configured | `S ::/0 [1/0] via 2001:DB8:A:1::1` | 10 entries | [09](screenshot/09-ipv6-primary-route-active.png) |
| Serial0/0/0 shut down | `S ::/0 [5/0] via 2001:DB8:A:2::1` | 8 entries | [10](screenshot/10-ipv6-failover-routing-table.png), [12](screenshot/12-ipv6-serial0-0-0-line-protocol-up.png) |
| Final (Serial0/0/0 restored) | `S ::/0 [1/0] via 2001:DB8:A:1::1` | 10 entries | [17](screenshot/17-final-ipv6-routing-table.png) |

**Final IPv6 routing table – 10 entries** ([17](screenshot/17-final-ipv6-routing-table.png))

```text
S   ::/0 [1/0]
     via 2001:DB8:A:1::1
C   2001:DB8:1:10::/64 [0/0]
     via GigabitEthernet0/0, directly connected
L   2001:DB8:1:10::1/128 [0/0]
     via GigabitEthernet0/0, receive
C   2001:DB8:1:11::/64 [0/0]
     via GigabitEthernet0/1, directly connected
L   2001:DB8:1:11::1/128 [0/0]
     via GigabitEthernet0/1, receive
C   2001:DB8:A:1::/64 [0/0]
     via Serial0/0/0, directly connected
L   2001:DB8:A:1::2/128 [0/0]
     via Serial0/0/0, receive
C   2001:DB8:A:2::/64 [0/0]
     via Serial0/0/1, directly connected
L   2001:DB8:A:2::2/128 [0/0]
     via Serial0/0/1, receive
L   FF00::/8 [0/0]
     via Null0, receive
```

**Final IPv4 routing table** ([16](screenshot/16-final-ipv4-routing-table.png))

```text
Gateway of last resort is 0.0.0.0 to network 0.0.0.0

     10.0.0.0/8 is variably subnetted, 4 subnets, 2 masks
C       10.10.10.0/30 is directly connected, Serial0/0/0
L       10.10.10.2/32 is directly connected, Serial0/0/0
C       10.10.10.4/30 is directly connected, Serial0/0/1
L       10.10.10.6/32 is directly connected, Serial0/0/1
     192.168.10.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.10.0/24 is directly connected, GigabitEthernet0/0
L       192.168.10.1/32 is directly connected, GigabitEthernet0/0
     192.168.11.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.11.0/24 is directly connected, GigabitEthernet0/1
L       192.168.11.1/32 is directly connected, GigabitEthernet0/1
S*   0.0.0.0/0 is directly connected, Serial0/0/0
```

## 9. Connectivity and Failover Testing

All traces ran from PC-A to the Web Server and completed (`Trace complete.`).

| # | Protocol | Router state | Hop 1 | Hop 2 (ISP) | Hop 3 (destination) | Evidence |
|---|---|---|---|---|---|---|
| 1 | IPv4 | Primary active | `192.168.10.1` | `10.10.10.1` (ISP1) | `198.0.0.10` | [02](screenshot/02-pc-a-primary-route-tracert.png) |
| 2 | IPv4 | Serial0/0/0 down | `192.168.10.1` | `10.10.10.5` (ISP2) | `198.0.0.10` | [06](screenshot/06-ipv4-backup-route-tracert.png) |
| 3 | IPv4 | Serial0/0/0 restored | `192.168.10.1` | `10.10.10.1` (ISP1) | `198.0.0.10` | [07](screenshot/07-ipv4-primary-route-restored-tracert.png) |
| 4 | IPv6 | Serial0/0/0 down | `2001:DB8:1:10::1` | `2001:DB8:A:2::1` (ISP2) | `2001:DB8:F:F::10` | [11](screenshot/11-ipv6-backup-route-tracert.png) |
| 5 | IPv6 | Serial0/0/0 restored | `2001:DB8:1:10::1` | `2001:DB8:A:1::1` (ISP1) | `2001:DB8:F:F::10` | [13](screenshot/13-ipv6-primary-route-restored-tracert.png) |

- The only hop that changes is hop 2, the ISP. This shows that the path change happens at Edge_Router, where the default route is selected.
- Some IPv4 traces show `*` (no reply) for one or two probes at hop 3, but the third probe answered and each trace completed.
- No IPv6 `tracert` was captured before the first failover test (primary state). The primary IPv6 path is shown by the routing table in [09](screenshot/09-ipv6-primary-route-active.png) and by trace 5 after restoration.

## 10. Screenshot Evidence

### Part 1 – IPv4 Primary Route

![IPv4 primary default route](screenshot/01-ipv4-primary-default-route.png)

*01 – `ip route 0.0.0.0 0.0.0.0 Serial0/0/0` and `show ip route`. Gateway of last resort is set; the `S*` line is scrolled out of view.*

![PC-A tracert through ISP1](screenshot/02-pc-a-primary-route-tracert.png)

*02 – PC-A `tracert 198.0.0.10` through `192.168.10.1` and `10.10.10.1` (ISP1).*

### Part 1 – IPv4 Floating Route Configuration

![IPv4 floating static route in running-config](screenshot/03-ipv4-floating-static-route-config.png)

*03 – `show running-config` with both IPv4 default routes, including `ip route 0.0.0.0 0.0.0.0 Serial0/0/1 5`.*

![IPv4 primary route active](screenshot/04-ipv4-primary-route-active.png)

*04 – `show ip route` after the floating route was configured: only `S* 0.0.0.0/0 ... Serial0/0/0` is installed.*

### Part 2 – IPv4 Failover

![IPv4 failover routing table](screenshot/05-ipv4-failover-routing-table.png)

*05 – Serial0/0/0 down: `S* 0.0.0.0/0 is directly connected, Serial0/0/1`; the Serial0/0/0 connected routes are gone.*

![PC-A tracert through ISP2](screenshot/06-ipv4-backup-route-tracert.png)

*06 – The first trace (ISP1) and the trace during failover through `10.10.10.5` (ISP2).*

### Part 2 – IPv4 Primary Route Restoration

![IPv4 primary route restored](screenshot/07-ipv4-primary-route-restored-tracert.png)

*07 – Left: Serial0/0/0 line protocol changes to up (the routing table above it is still from the failover state). Right: the third trace goes through `10.10.10.1` (ISP1) again.*

### Part 3 – IPv6 Floating Route Configuration

![IPv6 floating static route in running-config](screenshot/08-ipv6-floating-static-route-config.png)

*08 – `show running-config` with `ipv6 route ::/0 2001:DB8:A:1::1` and `ipv6 route ::/0 2001:DB8:A:2::1 5` highlighted.*

![IPv6 primary route active](screenshot/09-ipv6-primary-route-active.png)

*09 – `show ipv6 route` (10 entries): `S ::/0 [1/0] via 2001:DB8:A:1::1`; the AD 5 route is not installed.*

### Part 3 – IPv6 Failover

![IPv6 failover routing table](screenshot/10-ipv6-failover-routing-table.png)

*10 – `shutdown` on Serial0/0/0, then `show ipv6 route` (8 entries): `S ::/0 [5/0] via 2001:DB8:A:2::1`.*

![PC-A IPv6 tracert through ISP2](screenshot/11-ipv6-backup-route-tracert.png)

*11 – `tracert 2001:db8:f:f::10` through `2001:DB8:A:2::1` (ISP2).*

### Part 3 – IPv6 Primary Route Restoration

![Serial0/0/0 line protocol up](screenshot/12-ipv6-serial0-0-0-line-protocol-up.png)

*12 – The failover routing table, followed by Serial0/0/0 line protocol changing to up after it was re-enabled.*

![PC-A IPv6 tracert through ISP1](screenshot/13-ipv6-primary-route-restored-tracert.png)

*13 – `tracert 2001:db8:f:f::10` through `2001:DB8:A:1::1` (ISP1) again.*

### Final Verification and Saved Configuration

![Final IPv4 interface status](screenshot/14-final-ipv4-interface-status.png)

*14 – `show ip interface brief`: G0/0, G0/1, S0/0/0, and S0/0/1 up/up. The IPv6 table above it is the same failover-state output as in 12.*

![Final IPv6 interface status](screenshot/15-final-ipv6-interface-status.png)

*15 – `show ipv6 interface brief`: all four interfaces up/up with link-local `FE80::E`.*

![Final IPv4 routing table](screenshot/16-final-ipv4-routing-table.png)

*16 – Final `show ip route`: `S* 0.0.0.0/0 is directly connected, Serial0/0/0`.*

![Final IPv6 routing table](screenshot/17-final-ipv6-routing-table.png)

*17 – Final `show ipv6 route` (10 entries): `S ::/0 [1/0] via 2001:DB8:A:1::1`.*

![Final running configuration](screenshot/18-final-running-config.png)

*18 – Final `show running-config`: interfaces, both IPv4 default routes, and both IPv6 default routes.*

![Save configuration](screenshot/19-save-configuration.png)

*19 – `copy running-config startup-config` returns `[OK]`.*

## 11. Results and Observations

**Primary and backup paths**

| | Primary path | Backup path |
|---|---|---|
| ISP | ISP1 | ISP2 |
| Exit interface | Serial0/0/0 | Serial0/0/1 |
| IPv4 route | `ip route 0.0.0.0 0.0.0.0 Serial0/0/0` | `ip route 0.0.0.0 0.0.0.0 Serial0/0/1 5` |
| IPv6 route | `ipv6 route ::/0 2001:DB8:A:1::1` | `ipv6 route ::/0 2001:DB8:A:2::1 5` |
| Administrative distance | 1 (default) | 5 |
| In routing table | While Serial0/0/0 is up | Only while Serial0/0/0 is down |

**Observations**

- With both routes configured, each routing table showed only the AD 1 route ([04](screenshot/04-ipv4-primary-route-active.png), [09](screenshot/09-ipv6-primary-route-active.png)). The floating routes existed only in the running configuration.
- Shutting down Serial0/0/0 removed its connected routes and the primary default routes. The router then installed the floating routes. In IPv6 the change is visible as `[5/0]` ([10](screenshot/10-ipv6-failover-routing-table.png)). IPv4 `show ip route` does not show the AD for a directly connected static route, so the change is visible only in the exit interface: Serial0/0/1 ([05](screenshot/05-ipv4-failover-routing-table.png)).
- `tracert` confirmed the routing table: hop 2 moved from ISP1 to ISP2 during each failover test, and back to ISP1 after restoration.
- After `no shutdown`, the primary routes returned without any further configuration, because the AD 1 routes are preferred again ([16](screenshot/16-final-ipv4-routing-table.png), [17](screenshot/17-final-ipv6-routing-table.png)).
- As in the previous IPv6 lab, the IPv6 default route is shown with code `S`, not `S*`, and there is no "Gateway of last resort" line.
- The lab finished with Serial0/0/0 up/up ([14](screenshot/14-final-ipv4-interface-status.png), [15](screenshot/15-final-ipv6-interface-status.png)), primary routes active, and the configuration saved ([19](screenshot/19-save-configuration.png)).

**Missing or limited evidence**

- No screenshot of the topology view was captured, so Section 3 is reconstructed.
- The entry of `ip route 0.0.0.0 0.0.0.0 Serial0/0/1 5` and `ipv6 route ::/0 2001:DB8:A:2::1 5` was not captured; both are verified only in `show running-config`.
- The `shutdown` command for the IPv4 test (Part 2) was not captured; only its result is shown.
- The `no shutdown` command was not captured in either test; only the `%LINEPROTO ... up` message and the later traces and tables show it.
- The IPv4 routing table directly after restoration (Part 2) was not captured; the primary route is shown in the final table [16](screenshot/16-final-ipv4-routing-table.png), taken after the IPv6 tests.
- No IPv6 `tracert` was captured with the primary route active before the failover test.
- PC-A's IP configuration was not captured.
- Screenshots 12 and 14 repeat the same failover-state IPv6 routing table; 14 is kept for the `show ip interface brief` output below it.

## 12. References

- Cisco Networking Academy Packet Tracer activity 2.2.5.5 – Configuring Floating Static Routes
- 2.2.5.5 Packet Tracer – Configuring Floating Static Routes – Instructions Answers: <https://itexamanswers.net/2-2-5-5-packet-tracer-configuring-floating-static-routes-instructions-answers.html>. Accessed 2026-12-06; it provides the Objectives, Background, and Part/Step tasks used above.

## 13. Lab Files

| Path | Contents |
|---|---|
| `source/` | Local copy of the Cisco activity file `2.2.5.5 Packet Tracer - Configuring Floating Static Routes.pka`. It is not published: `.pka` files are excluded by `.gitignore`, and redistribution permission has not been established. Obtain the activity through your Cisco Networking Academy course. |
| [`screenshot/`](screenshot/) | 19 Packet Tracer screenshots |

SHA-256 of the local `.pka`, recorded 2026-12-06 after the lab was performed (it may differ from the originally distributed file):

```text
7b6e1b72793178638eb3ba13a2dc32a0f10980c4c98d65ae97240e56de78ec67
```
