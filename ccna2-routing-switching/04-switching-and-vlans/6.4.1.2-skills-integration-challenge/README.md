# 6.4.1.2 – Skills Integration Challenge

**Lab ID:** 6.4.1.2\
**Course:** CCNA 2 – Routing and Switching Essentials\
**Category:** Switching and VLANs\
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

This skills integration challenge combines **inter-VLAN routing** with **static routing**. Four PCs in VLANs 10, 20, 30 and 88 connect to switch S1. S1 connects to router R1 over a single link (router-on-a-stick). R1 connects to router HQ over a serial link, and HQ has two serial links to an ISP, behind which sits the Outside Host (209.165.200.30).

At the start, S1 already had its VLANs and access ports, and all serial and PC addresses were in place. The missing parts were:

- the S1 trunk to R1,
- the R1 subinterfaces and a default route,
- the HQ static routes to the VLANs and to the Outside Host, with a backup (floating) route.

After the configuration, every PC could ping the Outside Host, and Check Results showed **82/82 points, 25/25 items (100%)** ([14](screenshot/14-check-results-100-percent.png)).

The activity instructions in this `.pka` are in Spanish. The Outside Host is labelled `Host externo` in the topology.

## 2. Requirements

From the activity instructions (**Instructions**):

| # | Requirement | Device |
|---|---|---|
| 1 | Configure inter-VLAN routing on R1 from the Addressing Table. | R1 |
| 2 | Configure the trunk on S1. | S1 |
| 3 | Configure four directly connected static routes on HQ to reach VLANs 10, 20, 30 and 88. | HQ |
| 4 | Configure directly connected static routes on HQ to reach the Outside Host: the primary route through Serial0/1/0, and a backup route through Serial0/1/1 with an AD of 10. | HQ |
| 5 | Configure a directly connected default route on R1. | R1 |
| 6 | Verify that every PC can ping the Outside Host. | PC-A – PC-D |

## 3. Network Topology

Topology view (**Verified**): [`01-network-topology.png`](screenshot/01-network-topology.png)

```text
                                       S0/1/0 ── 172.17.45.248/30 ── S0/1/0
 PC-A ─ F0/11 ┐                  HQ ─┤                                   ├─ ISP ── ISP-2 ── Outside Host
 PC-B ─ F0/16 ┼ S1 G0/1 ═ G0/0 R1    S0/1/1 ── 172.17.45.252/30 ── S0/1/1                   209.165.200.30/27
 PC-C ─ F0/8  ┤   802.1Q trunk   │
 PC-D ─ F0/24 ┘                  S0/0/0 ── 172.31.1.0/24 ── S0/0/0 HQ
```

| Link | Endpoint A | Endpoint B | Evidence |
|---|---|---|---|
| Trunk | S1 G0/1 | R1 G0/0 | **Verified** [01](screenshot/01-network-topology.png); **Read** |
| Serial | R1 S0/0/0 | HQ S0/0/0 | **Verified** [01](screenshot/01-network-topology.png); **Read** |
| Serial (primary) | HQ S0/1/0 | ISP S0/1/0 | **Verified** [01](screenshot/01-network-topology.png); **Read** |
| Serial (backup) | HQ S0/1/1 | ISP S0/1/1 | **Verified** [01](screenshot/01-network-topology.png); **Read** |
| Access | S1 F0/11, F0/16, F0/8, F0/24 | PC-A, PC-B, PC-C, PC-D | **Read** |

ISP, ISP-2, the ISP switch and the Outside Host were preconfigured and were not changed. ISP already had a route back to `172.31.0.0/17` (**Read**).

## 4. Addressing Table

| Device | Interface | IPv4 Address | Subnet Mask | Default Gateway | VLAN | Evidence |
|---|---|---|---|---|---|---|
| R1 | S0/0/0 | 172.31.1.2 | 255.255.255.0 | N/A | N/A | **Verified** [08](screenshot/08-r1-show-ip-interface-brief.png) (preconfigured) |
| R1 | G0/0.10 | 172.31.10.1 | 255.255.255.0 | N/A | 10 | **Verified** [08](screenshot/08-r1-show-ip-interface-brief.png) |
| R1 | G0/0.20 | 172.31.20.1 | 255.255.255.0 | N/A | 20 | **Verified** [08](screenshot/08-r1-show-ip-interface-brief.png) |
| R1 | G0/0.30 | 172.31.30.1 | 255.255.255.0 | N/A | 30 | **Verified** [08](screenshot/08-r1-show-ip-interface-brief.png) |
| R1 | G0/0.88 | 172.31.88.1 | 255.255.255.0 | N/A | 88 | **Verified** [08](screenshot/08-r1-show-ip-interface-brief.png) |
| R1 | G0/0.99 | 172.31.99.1 | 255.255.255.0 | N/A | 99 | **Verified** [08](screenshot/08-r1-show-ip-interface-brief.png) |
| S1 | VLAN 88 | 172.31.88.33 | 255.255.255.0 | 172.31.88.1 | 88 | **Instructions**; **Read** (preconfigured) |
| PC-A | NIC | 172.31.10.21 | 255.255.255.0 | 172.31.10.1 | 10 | **Instructions**; **Read** |
| PC-B | NIC | 172.31.20.22 | 255.255.255.0 | 172.31.20.1 | 20 | **Instructions**; **Read** |
| PC-C | NIC | 172.31.30.23 | 255.255.255.0 | 172.31.30.1 | 30 | **Instructions**; **Read** |
| PC-D | NIC | 172.31.88.24 | 255.255.255.0 | 172.31.88.1 | 88 | **Instructions**; **Read** |
| HQ | S0/0/0 | 172.31.1.1 | 255.255.255.0 | N/A | N/A | **Verified** [11](screenshot/11-hq-show-ip-route.png) (preconfigured) |
| HQ | S0/1/0 | 172.17.45.250 | 255.255.255.252 | N/A | N/A | **Verified** [11](screenshot/11-hq-show-ip-route.png) (preconfigured) |
| HQ | S0/1/1 | 172.17.45.254 | 255.255.255.252 | N/A | N/A | **Verified** [11](screenshot/11-hq-show-ip-route.png) (preconfigured) |
| Outside Host | NIC | 209.165.200.30 | 255.255.255.224 | 209.165.200.1 | N/A | **Verified** [01](screenshot/01-network-topology.png) |

### VLAN Table

| VLAN | Name in the instructions | Name on S1 | Ports | Evidence |
|---|---|---|---|---|
| 10 | Ventas | `Sales` | F0/11 – 15 | **Verified** [05](screenshot/05-s1-show-vlan-brief.png) |
| 20 | Producción | `Production` | F0/16 – 20 | **Verified** [05](screenshot/05-s1-show-vlan-brief.png) |
| 30 | Marketing | `Marketing` | F0/5 – 10 | **Verified** [05](screenshot/05-s1-show-vlan-brief.png) |
| 88 | Administración | `Management` | F0/21 – 24 | **Verified** [05](screenshot/05-s1-show-vlan-brief.png) |
| 99 | Native (Nativo) | `Native` | G0/1 (native VLAN of the trunk) | **Verified** [05](screenshot/05-s1-show-vlan-brief.png), [06](screenshot/06-s1-show-interfaces-trunk.png) |

The VLANs, their original English names and the access ports were already configured on S1. The requirements do not ask to rename them, so they were left unchanged.

## 5. Implementation Steps

### Step 1 – Initial connectivity test (**Verified**, [03](screenshot/03-pc-a-ping-outside-host-initial-fail.png))

```text
C:\>ping 209.165.200.30
...
    Packets: Sent = 4, Received = 0, Lost = 4 (100% loss),
```

![PC-A ping to the Outside Host fails](screenshot/03-pc-a-ping-outside-host-initial-fail.png)

*03 – PC-A `ping 209.165.200.30` (Outside Host) before the configuration: 0 of 4 replies.*

### Step 2 – S1: trunk to R1 (Requirement 2) (**Verified**, [04](screenshot/04-s1-config-trunk.png))

Before the change, S1 G0/1 was in `dynamic auto` mode with native VLAN 1 (**Read**, visible at the top of [04](screenshot/04-s1-config-trunk.png)).

```cisco
S1# configure terminal
S1(config)# interface GigabitEthernet0/1
S1(config-if)# switchport mode trunk
S1(config-if)# switchport trunk native vlan 99
S1(config-if)# end
```

The VLAN table assigns VLAN 99 (Native) to G0/1, so it is set as the trunk's native VLAN. It must match the native subinterface on R1.

![S1 trunk configuration](screenshot/04-s1-config-trunk.png)

*04 – S1: G0/1 changed from `dynamic auto` to `switchport mode trunk` with `native vlan 99`.*

### Step 3 – R1: router-on-a-stick and default route (Requirements 1 and 5) (**Verified**, [07](screenshot/07-r1-config-subinterfaces-and-default-route.png))

```cisco
R1# configure terminal
R1(config)# interface GigabitEthernet0/0
R1(config-if)# no shutdown
R1(config-if)# interface GigabitEthernet0/0.10
R1(config-subif)# encapsulation dot1Q 10
R1(config-subif)# ip address 172.31.10.1 255.255.255.0
R1(config-subif)# interface GigabitEthernet0/0.20
R1(config-subif)# encapsulation dot1Q 20
R1(config-subif)# ip address 172.31.20.1 255.255.255.0
R1(config-subif)# interface GigabitEthernet0/0.30
R1(config-subif)# encapsulation dot1Q 30
R1(config-subif)# ip address 172.31.30.1 255.255.255.0
R1(config-subif)# interface GigabitEthernet0/0.88
R1(config-subif)# encapsulation dot1Q 88
R1(config-subif)# ip address 172.31.88.1 255.255.255.0
R1(config-subif)# interface GigabitEthernet0/0.99
R1(config-subif)# encapsulation dot1Q 99 native
R1(config-subif)# ip address 172.31.99.1 255.255.255.0
R1(config-subif)# exit
R1(config)# ip route 0.0.0.0 0.0.0.0 Serial0/0/0
R1(config)# end
```

- One subinterface per VLAN, each with the gateway address of its VLAN.
- `encapsulation dot1Q 99 native` makes G0/0.99 handle the untagged native-VLAN frames that S1 sends.
- **Directly connected default route:** the route points to the exit interface `Serial0/0/0` instead of a next-hop address. On a point-to-point serial link this is valid. The `%Default route without gateway…` message that IOS prints is an informational notice, not an error.

![R1 subinterfaces and default route](screenshot/07-r1-config-subinterfaces-and-default-route.png)

*07 – R1: G0/0 enabled, subinterfaces .10, .20, .30, .88 and .99 (native) configured, and the default route out Serial0/0/0; all subinterfaces come up.*

### Step 4 – HQ: static routes (Requirements 3 and 4) (**Verified**, [10](screenshot/10-hq-config-static-routes.png))

```cisco
HQ# configure terminal
HQ(config)# ip route 172.31.10.0 255.255.255.0 Serial0/0/0
HQ(config)# ip route 172.31.20.0 255.255.255.0 Serial0/0/0
HQ(config)# ip route 172.31.30.0 255.255.255.0 Serial0/0/0
HQ(config)# ip route 172.31.88.0 255.255.255.0 Serial0/0/0
HQ(config)# ip route 209.165.200.0 255.255.255.224 Serial0/1/0
HQ(config)# ip route 209.165.200.0 255.255.255.224 Serial0/1/1 10
HQ(config)# end
```

- **VLAN routes:** HQ reaches the four VLAN networks through R1, out Serial0/0/0. VLAN 99 is not in the list, as the requirements specify.
- **Outside Host network:** the host is 209.165.200.30/27, so the destination network is `209.165.200.0 255.255.255.224`.
- **Floating static route:** the backup route through Serial0/1/1 has an administrative distance of 10. A static route has AD 1 by default, so the primary route via Serial0/1/0 is preferred. The backup is only installed if the primary route is lost.

![HQ static route configuration](screenshot/10-hq-config-static-routes.png)

*10 – HQ: four static routes to the VLANs out Serial0/0/0, the primary route to 209.165.200.0/27 out Serial0/1/0, and the backup route out Serial0/1/1 with AD 10.*

### Step 5 – Save the configuration

```cisco
S1# copy running-config startup-config
R1# copy running-config startup-config
HQ# copy running-config startup-config
```

All three returned `[OK]` (**Read**).

## 6. Verification

### S1 – VLANs (**Verified**, [05](screenshot/05-s1-show-vlan-brief.png))

```text
S1#show vlan brief
VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Fa0/1, Fa0/2, Fa0/3, Fa0/4
                                                Gig0/2
10   Sales                            active    Fa0/11, Fa0/12, Fa0/13, Fa0/14
                                                Fa0/15
20   Production                       active    Fa0/16, Fa0/17, Fa0/18, Fa0/19
                                                Fa0/20
30   Marketing                        active    Fa0/5, Fa0/6, Fa0/7, Fa0/8
                                                Fa0/9, Fa0/10
88   Management                       active    Fa0/21, Fa0/22, Fa0/23, Fa0/24
99   Native                           active
```

G0/1 no longer appears in VLAN 1, because it is now trunking.

![S1 show vlan brief](screenshot/05-s1-show-vlan-brief.png)

*05 – S1 `show vlan brief`: VLANs 10, 20, 30, 88, 99 with their access ports; G0/1 is not listed because it is a trunk.*

### S1 – trunk (**Verified**, [06](screenshot/06-s1-show-interfaces-trunk.png))

```text
S1#show interfaces trunk
Port        Mode         Encapsulation  Status        Native vlan
Gig0/1      on           802.1q         trunking      99
...
Port        Vlans in spanning tree forwarding state and not pruned
Gig0/1      1,10,20,30,88,99
```

![S1 show interfaces trunk](screenshot/06-s1-show-interfaces-trunk.png)

*06 – S1 `show interfaces trunk`: G0/1 trunking with native VLAN 99, forwarding VLANs 1, 10, 20, 30, 88, 99.*

### R1 – interfaces (**Verified**, [08](screenshot/08-r1-show-ip-interface-brief.png))

```text
R1#show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0     unassigned      YES unset  up                    up
GigabitEthernet0/0.10  172.31.10.1     YES manual up                    up
GigabitEthernet0/0.20  172.31.20.1     YES manual up                    up
GigabitEthernet0/0.30  172.31.30.1     YES manual up                    up
GigabitEthernet0/0.88  172.31.88.1     YES manual up                    up
GigabitEthernet0/0.99  172.31.99.1     YES manual up                    up
GigabitEthernet0/1     unassigned      YES unset  administratively down down
Serial0/0/0            172.31.1.2      YES manual up                    up
```

![R1 show ip interface brief](screenshot/08-r1-show-ip-interface-brief.png)

*08 – R1 `show ip interface brief`: G0/0, all five subinterfaces and Serial0/0/0 up/up.*

### R1 – routing table (**Verified**, [09](screenshot/09-r1-show-ip-route.png))

```text
Gateway of last resort is 0.0.0.0 to network 0.0.0.0

C       172.31.1.0/24 is directly connected, Serial0/0/0
C       172.31.10.0/24 is directly connected, GigabitEthernet0/0.10
C       172.31.20.0/24 is directly connected, GigabitEthernet0/0.20
C       172.31.30.0/24 is directly connected, GigabitEthernet0/0.30
C       172.31.88.0/24 is directly connected, GigabitEthernet0/0.88
C       172.31.99.0/24 is directly connected, GigabitEthernet0/0.99
S*   0.0.0.0/0 is directly connected, Serial0/0/0
```

(The `L` local routes are omitted here; they are in the screenshot.) R1 routes between the VLANs through its connected routes and sends everything else to HQ through the default route.

![R1 show ip route](screenshot/09-r1-show-ip-route.png)

*09 – R1 `show ip route`: connected routes for every VLAN and the serial link, and the default route `S* 0.0.0.0/0` out Serial0/0/0.*

### HQ – interfaces and routing table (**Verified**, [11](screenshot/11-hq-show-ip-route.png))

```text
HQ#show ip route
...
S       172.31.10.0/24 is directly connected, Serial0/0/0
S       172.31.20.0/24 is directly connected, Serial0/0/0
S       172.31.30.0/24 is directly connected, Serial0/0/0
S       172.31.88.0/24 is directly connected, Serial0/0/0
     209.165.200.0/27 is subnetted, 1 subnets
S       209.165.200.0/27 is directly connected, Serial0/1/0
```

- All three HQ serial interfaces are up/up.
- Only the **primary** route to 209.165.200.0/27 (Serial0/1/0) is in the routing table. The backup route through Serial0/1/1 (AD 10) is configured ([10](screenshot/10-hq-config-static-routes.png)) but stays out of the table while the primary route is available. This is the expected behaviour of a floating static route.

![HQ show ip interface brief and show ip route](screenshot/11-hq-show-ip-route.png)

*11 – HQ `show ip interface brief` (S0/0/0, S0/1/0, S0/1/1 up/up) and `show ip route` with the four VLAN routes and the primary route to 209.165.200.0/27.*

### Connectivity to the Outside Host (Requirement 6)

| Source | Destination | Result | Evidence |
|---|---|---|---|
| PC-A (VLAN 10) | 209.165.200.30 | First attempt 3/4 (ARP), then 4/4, TTL 124 | **Verified** [12](screenshot/12-pc-a-ping-outside-host-success.png) |
| PC-B (VLAN 20) | 209.165.200.30 | 4/4, TTL 124 | **Read** |
| PC-C (VLAN 30) | 209.165.200.30 | 4/4, TTL 124 | **Read** |
| PC-D (VLAN 88) | 209.165.200.30 | 4/4, TTL 124 | **Verified** [13](screenshot/13-pc-d-ping-outside-host-success.png) |

TTL 124 = 128 − 4: the packets cross four routers (R1, HQ, ISP and ISP-2), which matches the topology (**Inferred**).

![PC-A ping to the Outside Host succeeds](screenshot/12-pc-a-ping-outside-host-success.png)

*12 – PC-A (VLAN 10): the initial failed ping, then 3/4 and 4/4 replies from 209.165.200.30 (TTL 124) after the configuration.*

![PC-D ping to the Outside Host succeeds](screenshot/13-pc-d-ping-outside-host-success.png)

*13 – PC-D (VLAN 88): 4/4 replies from the Outside Host (TTL 124).*

### Activity results (**Verified**, [14](screenshot/14-check-results-100-percent.png))

| Component | Items | Score |
|---|---|---|
| IPv4 Default Static Route Configuration | 1/1 | 8/8 |
| IPv4 Floating Static Route Configuration | 1/1 | 8/8 |
| IPv4 Static Route Configuration | 5/5 | 30/30 |
| Inter-VLAN Routing Configuration | 17/17 | 30/30 |
| Trunking Configuration | 1/1 | 6/6 |
| **Total** | **25/25** | **82/82 (100%)** |

![Check Results 100 percent](screenshot/14-check-results-100-percent.png)

*14 – Activity Results: "Congratulations… You completed the activity", Score 82/82, Item Count 25/25, with every HQ route and R1 subinterface item marked Correct.*

## 7. Screenshots / Evidence

| # | File | Shows |
|---|---|---|
| 01 | [`01-network-topology.png`](screenshot/01-network-topology.png) | Topology: PCs – S1 – R1 – HQ – ISP – Outside Host |
| 03 | [`03-pc-a-ping-outside-host-initial-fail.png`](screenshot/03-pc-a-ping-outside-host-initial-fail.png) | PC-A → Outside Host fails before configuration |
| 04 | [`04-s1-config-trunk.png`](screenshot/04-s1-config-trunk.png) | S1 trunk configuration |
| 05 | [`05-s1-show-vlan-brief.png`](screenshot/05-s1-show-vlan-brief.png) | S1 `show vlan brief` |
| 06 | [`06-s1-show-interfaces-trunk.png`](screenshot/06-s1-show-interfaces-trunk.png) | S1 `show interfaces trunk` |
| 07 | [`07-r1-config-subinterfaces-and-default-route.png`](screenshot/07-r1-config-subinterfaces-and-default-route.png) | R1 subinterfaces and default route |
| 08 | [`08-r1-show-ip-interface-brief.png`](screenshot/08-r1-show-ip-interface-brief.png) | R1 `show ip interface brief` |
| 09 | [`09-r1-show-ip-route.png`](screenshot/09-r1-show-ip-route.png) | R1 `show ip route` |
| 10 | [`10-hq-config-static-routes.png`](screenshot/10-hq-config-static-routes.png) | HQ static routes, including the floating route |
| 11 | [`11-hq-show-ip-route.png`](screenshot/11-hq-show-ip-route.png) | HQ `show ip interface brief` and `show ip route` |
| 12 | [`12-pc-a-ping-outside-host-success.png`](screenshot/12-pc-a-ping-outside-host-success.png) | PC-A → Outside Host succeeds |
| 13 | [`13-pc-d-ping-outside-host-success.png`](screenshot/13-pc-d-ping-outside-host-success.png) | PC-D → Outside Host succeeds |
| 14 | [`14-check-results-100-percent.png`](screenshot/14-check-results-100-percent.png) | Check Results: 82/82, 25/25 |

![Network topology](screenshot/01-network-topology.png)

*01 – Initial topology: PC-A to PC-D in VLANs 10, 20, 30, 88 on S1; the S1–R1 link is red because R1 G0/0 is shut down; HQ has two serial links to ISP, which leads to the Outside Host (209.165.200.30/27).*

## 8. Key Concepts Learned

- **Router-on-a-stick.** R1 routes between five VLANs through one physical interface, using one 802.1Q subinterface per VLAN. The native VLAN (99) is handled by a subinterface with `encapsulation dot1Q 99 native`, matching `switchport trunk native vlan 99` on S1.
- **Trunk mode.** A port left in `dynamic auto` does not form a trunk with a router, because the router does not negotiate DTP. The switch port must be set to `switchport mode trunk`.
- **Directly connected static routes.** A static route can point to an exit interface instead of a next-hop address. On point-to-point serial links this works without ARP, and the route appears as "directly connected" in the routing table.
- **Default route.** R1 is a stub router with one way out, so a single default route (`0.0.0.0/0`) out Serial0/0/0 replaces individual routes to every remote network.
- **Routing in both directions.** HQ needs routes back to every VLAN network. Without them, the Outside Host's replies would stop at HQ.
- **Floating static route.** Giving the backup route a higher administrative distance (10) than the primary route (1) keeps it out of the routing table while the primary route works. If Serial0/1/0 fails, the backup route through Serial0/1/1 takes over automatically.
- **TTL counts the routers.** Replies arrive with TTL 124 (128 − 4), confirming the path through R1, HQ, ISP and ISP-2.

## 9. Limitations

- The activity instructions window was not captured as a screenshot. The requirements and tables in Sections 2 and 4 are taken from the instructions text.
- The pings from PC-B and PC-C, and `copy running-config startup-config` on the three devices, were read from the CLI but not captured as screenshots.
- The backup route was not tested by shutting down Serial0/1/0, because the activity does not ask for it.

## 10. References

- Cisco Networking Academy Packet Tracer activity 6.4.1.2 – Skills Integration Challenge

## 11. Lab Files

| Path | Contents |
|---|---|
| `source/` | Local copy of the Cisco activity file `6.4.1.2 Packet Tracer - Skills Integration Challenge.pka`, saved with the configuration applied. It is not published: `.pka` files are excluded by `.gitignore`, and redistribution permission has not been established. Obtain the activity through your Cisco Networking Academy course. |
| [`screenshot/`](screenshot/) | 13 Packet Tracer screenshots |

SHA-256 of the local `.pka`, recorded 2026-12-18 after the lab was performed (it may differ from the originally distributed file):

```text
d42c7ba8d57422419819e16ba5e36ac975f12d0e3233a03647b3221de912b36d
```
