# 6.3.3.8 – Inter-VLAN Routing Challenge

**Lab ID:** 6.3.3.8\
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

This is a challenge activity: the instructions list requirements, not commands. Switch S1 connects PC1 (VLAN 10), PC2 (VLAN 20) and PC3 (VLAN 30), and its G0/1 uplink connects to router R1 G0/1. R1 G0/0 connects to an "HQ" cloud, behind which sits the `cisco.pka` server (172.17.50.254).

At the start, S1 had no VLANs and no management address, and R1 G0/1 was shut down with no subinterfaces. R1 G0/0 (172.17.25.2/30) and a default route out G0/0 were already configured.

The configuration added:

- **S1:** five named VLANs, access ports by range, a G0/1 trunk with native VLAN 88 and a restricted allowed list, a VLAN 99 management address with a default gateway, and unused ports shut down.
- **R1:** router-on-a-stick, with one 802.1Q subinterface per VLAN on G0/1, including a native subinterface for VLAN 88.

Afterwards R1, S1, all PCs and the `cisco.pka` server could reach each other, and the activity scored **100/100**.

The activity instructions in this `.pka` are in Spanish.

## 2. Requirements

From the activity instructions (**Instructions**; partly visible in [02](screenshot/02-activity-instructions.png)):

1. Assign the R1 and S1 addressing from the Addressing Table.
2. Create, name and assign the VLANs on S1 from the VLAN and Port Assignment Table. The ports must be in access mode.
3. Configure S1 as a trunk and allow only the VLANs in the VLAN and Port Assignment Table.
4. Configure the default gateway on S1.
5. Disable all ports that are not assigned to a VLAN.
6. Configure inter-VLAN routing on R1 from the Addressing Table.
7. Verify connectivity: R1, S1 and all PCs must be able to ping each other and the `cisco.pka` server.

## 3. Network Topology

Topology view (**Verified**): [`01-network-topology.png`](screenshot/01-network-topology.png)

```text
   PC1 ── Fa0/11 ┐
   PC2 ── Fa0/18 ┼ S1 G0/1 ══ 802.1Q trunk ══ G0/1 R1 G0/0 ── HQ (cloud) ── cisco.pka
   PC3 ── Fa0/6  ┘                                 172.17.25.2/30             172.17.50.254
```

| Link | Endpoint A | Endpoint B | Evidence |
|---|---|---|---|
| Trunk | S1 G0/1 | R1 G0/1 | **Verified** [01](screenshot/01-network-topology.png); **Read** |
| Access (VLAN 10) | S1 Fa0/11 | PC1 | **Verified** [01](screenshot/01-network-topology.png); **Read** |
| Access (VLAN 20) | S1 Fa0/18 | PC2 | **Verified** [01](screenshot/01-network-topology.png); **Read** |
| Access (VLAN 30) | S1 Fa0/6 | PC3 | **Verified** [01](screenshot/01-network-topology.png); **Read** |
| WAN | R1 G0/0 | HQ cloud | **Verified** [01](screenshot/01-network-topology.png) |

The HQ cloud is a cluster that holds the provider equipment in front of `cisco.pka`. It was not configured in this activity.

## 4. Addressing Table

| Device | Interface | IPv4 Address | Subnet Mask | Default Gateway | Evidence |
|---|---|---|---|---|---|
| R1 | G0/0 | 172.17.25.2 | 255.255.255.252 | N/A | **Verified** [02](screenshot/02-activity-instructions.png), [09](screenshot/09-r1-show-ip-interface-brief.png) (preconfigured) |
| R1 | G0/1.10 | 172.17.10.1 | 255.255.255.0 | N/A | **Verified** [02](screenshot/02-activity-instructions.png), [09](screenshot/09-r1-show-ip-interface-brief.png) |
| R1 | G0/1.20 | 172.17.20.1 | 255.255.255.0 | N/A | **Verified** [02](screenshot/02-activity-instructions.png), [09](screenshot/09-r1-show-ip-interface-brief.png) |
| R1 | G0/1.30 | 172.17.30.1 | 255.255.255.0 | N/A | **Verified** [02](screenshot/02-activity-instructions.png), [09](screenshot/09-r1-show-ip-interface-brief.png) |
| R1 | G0/1.88 | 172.17.88.1 | 255.255.255.0 | N/A | **Verified** [02](screenshot/02-activity-instructions.png), [09](screenshot/09-r1-show-ip-interface-brief.png) |
| R1 | G0/1.99 | 172.17.99.1 | 255.255.255.0 | N/A | **Verified** [02](screenshot/02-activity-instructions.png), [09](screenshot/09-r1-show-ip-interface-brief.png) |
| S1 | VLAN 99 | 172.17.99.10 | 255.255.255.0 | 172.17.99.1 | **Verified** [02](screenshot/02-activity-instructions.png), [05](screenshot/05-s1-config-trunk-unused-ports-and-svi.png) |
| PC1 | NIC | 172.17.10.21 | 255.255.255.0 | 172.17.10.1 | **Verified** [02](screenshot/02-activity-instructions.png); **Read** (preconfigured) |
| PC2 | NIC | 172.17.20.22 | 255.255.255.0 | 172.17.20.1 | **Verified** [02](screenshot/02-activity-instructions.png); **Read** (preconfigured) |
| PC3 | NIC | 172.17.30.23 | 255.255.255.0 | 172.17.30.1 | **Verified** [02](screenshot/02-activity-instructions.png); **Read** (preconfigured) |
| cisco.pka | NIC | 172.17.50.254 | 255.255.255.0 | – | **Verified** [01](screenshot/01-network-topology.png) |

### VLAN and Port Assignment

| VLAN | Name in the instructions | Name configured | Ports |
|---|---|---|---|
| 10 | Faculty/Staff | `Faculty/Staff` | Fa0/11 – 17 |
| 20 | Estudiantes | `Students` | Fa0/18 – 24 |
| 30 | Invitado (Predeterminada) | `Guest(Default)` | Fa0/6 – 10 |
| 88 | Native (Nativo) | `Native` | G0/1 (native VLAN of the trunk) |
| 99 | Administración | `Management` | VLAN 99 (S1 SVI) |

The instructions translate the VLAN names into Spanish. In Packet Tracer, the IOS `name` command takes a single word, so `Invitado (Predeterminada)` and `Native (Nativo)` are rejected at the space, and `Administración` is stored without the "ó" (**Read**). The original Cisco (English) names were configured instead, and the activity scored 100/100 with them ([02](screenshot/02-activity-instructions.png)).

## 5. Implementation Steps

### Step 1 – Initial connectivity test (**Verified**, [03](screenshot/03-pc1-to-pc3-ping-initial-fail.png))

```text
C:\>ping 172.17.30.23
...
    Packets: Sent = 4, Received = 0, Lost = 4 (100% loss),
```

![PC1 to PC3 ping fails before configuration](screenshot/03-pc1-to-pc3-ping-initial-fail.png)

*03 – PC1 `ping 172.17.30.23` (PC3) before the configuration: 0 of 4 replies.*

### Step 2 – S1: VLANs and access ports (**Verified**, [04](screenshot/04-s1-config-vlans-and-access-ports.png))

```cisco
S1# configure terminal
S1(config)# vlan 10
S1(config-vlan)# name Faculty/Staff
S1(config-vlan)# vlan 20
S1(config-vlan)# name Students
S1(config-vlan)# vlan 30
S1(config-vlan)# name Guest(Default)
S1(config-vlan)# vlan 88
S1(config-vlan)# name Native
S1(config-vlan)# vlan 99
S1(config-vlan)# name Management
S1(config-vlan)# interface range FastEthernet0/11 - 17
S1(config-if-range)# switchport mode access
S1(config-if-range)# switchport access vlan 10
S1(config-if-range)# interface range FastEthernet0/18 - 24
S1(config-if-range)# switchport mode access
S1(config-if-range)# switchport access vlan 20
S1(config-if-range)# interface range FastEthernet0/6 - 10
S1(config-if-range)# switchport mode access
S1(config-if-range)# switchport access vlan 30
S1(config-if-range)# end
```

![S1 VLAN and access port configuration](screenshot/04-s1-config-vlans-and-access-ports.png)

*04 – S1: VLANs 10, 20, 30, 88, 99 created and named; Fa0/11–17, Fa0/18–24 and Fa0/6–10 set as access ports in VLANs 10, 20, 30.*

### Step 3 – S1: trunk, unused ports and management (**Verified**, [05](screenshot/05-s1-config-trunk-unused-ports-and-svi.png))

```cisco
S1# configure terminal
S1(config)# interface GigabitEthernet0/1
S1(config-if)# switchport mode trunk
S1(config-if)# switchport trunk native vlan 88
S1(config-if)# switchport trunk allowed vlan 10,20,30,88,99
S1(config-if)# interface range FastEthernet0/1 - 5
S1(config-if-range)# shutdown
S1(config-if-range)# interface GigabitEthernet0/2
S1(config-if)# shutdown
S1(config-if)# interface vlan 99
S1(config-if)# ip address 172.17.99.10 255.255.255.0
S1(config-if)# no shutdown
S1(config-if)# exit
S1(config)# ip default-gateway 172.17.99.1
S1(config)# end
```

- **Trunk:** `switchport trunk allowed vlan` limits the trunk to the five VLANs in the table, as the requirements ask. The native VLAN 88 must match R1's native subinterface.
- **Unused ports:** Fa0/6 – Fa0/24 are all in one of the three access ranges and G0/1 is the trunk. Only Fa0/1 – 5 and G0/2 are left without a VLAN, so those six ports are shut down.
- **Management:** the switch uses `ip default-gateway` (not a route) to reach other networks from its VLAN 99 address. It points to R1's VLAN 99 subinterface.

![S1 trunk, unused ports and SVI configuration](screenshot/05-s1-config-trunk-unused-ports-and-svi.png)

*05 – S1: G0/1 trunk (native 88, allowed 10,20,30,88,99), Fa0/1–5 and G0/2 administratively down, VLAN 99 SVI and default gateway; Vlan99 comes up.*

### Step 4 – R1: router-on-a-stick (**Verified**, [08](screenshot/08-r1-config-subinterfaces.png))

```cisco
R1# configure terminal
R1(config)# interface GigabitEthernet0/1
R1(config-if)# no shutdown
R1(config-if)# interface GigabitEthernet0/1.10
R1(config-subif)# encapsulation dot1Q 10
R1(config-subif)# ip address 172.17.10.1 255.255.255.0
R1(config-subif)# interface GigabitEthernet0/1.20
R1(config-subif)# encapsulation dot1Q 20
R1(config-subif)# ip address 172.17.20.1 255.255.255.0
R1(config-subif)# interface GigabitEthernet0/1.30
R1(config-subif)# encapsulation dot1Q 30
R1(config-subif)# ip address 172.17.30.1 255.255.255.0
R1(config-subif)# interface GigabitEthernet0/1.88
R1(config-subif)# encapsulation dot1Q 88 native
R1(config-subif)# ip address 172.17.88.1 255.255.255.0
R1(config-subif)# interface GigabitEthernet0/1.99
R1(config-subif)# encapsulation dot1Q 99
R1(config-subif)# ip address 172.17.99.1 255.255.255.0
R1(config-subif)# end
```

`encapsulation dot1Q 88 native` makes G0/1.88 handle **untagged** frames, which is how S1 sends native-VLAN traffic on the trunk. Without the `native` keyword, R1 would expect VLAN 88 frames to be tagged, and the native VLAN would not match.

![R1 subinterface configuration](screenshot/08-r1-config-subinterfaces.png)

*08 – R1: `no shutdown` on G0/1 and subinterfaces .10, .20, .30, .88 (native) and .99; all of them come up.*

### Step 5 – Save the configuration

```cisco
S1# copy running-config startup-config
R1# copy running-config startup-config
```

Both returned `[OK]` (S1 **Verified** in [12](screenshot/12-s1-ping-r1-and-server.png); R1 **Read**).

## 6. Verification

### S1 – VLANs (**Verified**, [06](screenshot/06-s1-show-vlan-brief.png))

```text
S1#show vlan brief
VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Fa0/1, Fa0/2, Fa0/3, Fa0/4
                                                Fa0/5, Gig0/2
10   Faculty/Staff                    active    Fa0/11, Fa0/12, Fa0/13, Fa0/14
                                                Fa0/15, Fa0/16, Fa0/17
20   Students                         active    Fa0/18, Fa0/19, Fa0/20, Fa0/21
                                                Fa0/22, Fa0/23, Fa0/24
30   Guest(Default)                   active    Fa0/6, Fa0/7, Fa0/8, Fa0/9
                                                Fa0/10
88   Native                           active
99   Management                       active
```

Only the six shut-down ports remain in VLAN 1, and G0/1 is not listed because it is trunking.

![S1 show vlan brief](screenshot/06-s1-show-vlan-brief.png)

*06 – S1 `show vlan brief`: all five VLANs with their names and access ports.*

### S1 – trunk (**Verified**, [07](screenshot/07-s1-show-interfaces-trunk.png))

```text
S1#show interfaces trunk
Port        Mode         Encapsulation  Status        Native vlan
Gig0/1      on           802.1q         trunking      88

Port        Vlans allowed on trunk
Gig0/1      10,20,30,88,99
...
Port        Vlans in spanning tree forwarding state and not pruned
Gig0/1      10,20,30,88,99
```

![S1 show interfaces trunk](screenshot/07-s1-show-interfaces-trunk.png)

*07 – S1 `show interfaces trunk`: G0/1 trunking with native VLAN 88, allowing and forwarding only VLANs 10, 20, 30, 88, 99.*

### R1 – interfaces (**Verified**, [09](screenshot/09-r1-show-ip-interface-brief.png))

```text
R1#show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0     172.17.25.2     YES manual up                    up
GigabitEthernet0/1     unassigned      YES unset  up                    up
GigabitEthernet0/1.10  172.17.10.1     YES manual up                    up
GigabitEthernet0/1.20  172.17.20.1     YES manual up                    up
GigabitEthernet0/1.30  172.17.30.1     YES manual up                    up
GigabitEthernet0/1.88  172.17.88.1     YES manual up                    up
GigabitEthernet0/1.99  172.17.99.1     YES manual up                    up
Vlan1                  unassigned      YES unset  administratively down down
```

![R1 show ip interface brief](screenshot/09-r1-show-ip-interface-brief.png)

*09 – R1 `show ip interface brief`: G0/0, G0/1 and all five subinterfaces up/up with the addresses from the table.*

### R1 – routing table (**Verified**, [10](screenshot/10-r1-show-ip-route.png))

```text
Gateway of last resort is 0.0.0.0 to network 0.0.0.0

     172.17.0.0/16 is variably subnetted, 12 subnets, 3 masks
C       172.17.10.0/24 is directly connected, GigabitEthernet0/1.10
C       172.17.20.0/24 is directly connected, GigabitEthernet0/1.20
C       172.17.25.0/30 is directly connected, GigabitEthernet0/0
C       172.17.30.0/24 is directly connected, GigabitEthernet0/1.30
C       172.17.88.0/24 is directly connected, GigabitEthernet0/1.88
C       172.17.99.0/24 is directly connected, GigabitEthernet0/1.99
S*   0.0.0.0/0 is directly connected, GigabitEthernet0/0
```

(The `L` local routes are omitted here; they are in the screenshot.) Every VLAN network is a connected route, and the preconfigured default route sends traffic for `cisco.pka` (172.17.50.0/24) out G0/0 toward HQ.

![R1 show ip route](screenshot/10-r1-show-ip-route.png)

*10 – R1 `show ip route`: connected routes for VLANs 10, 20, 30, 88, 99 and the WAN link, plus the default route out G0/0.*

### Connectivity

| Source | Destination | Result | Evidence |
|---|---|---|---|
| PC1 | PC2 `172.17.20.22` | 4/4, TTL 127 | **Verified** [11](screenshot/11-pc1-ping-pc2-pc3-s1-server.png) |
| PC1 | PC3 `172.17.30.23` | 4/4, TTL 127 | **Verified** [11](screenshot/11-pc1-ping-pc2-pc3-s1-server.png) |
| PC1 | S1 `172.17.99.10` | 4/4, TTL 254 | **Verified** [11](screenshot/11-pc1-ping-pc2-pc3-s1-server.png) |
| PC1 | cisco.pka `172.17.50.254` | 4/4, TTL 126 | **Verified** [11](screenshot/11-pc1-ping-pc2-pc3-s1-server.png) |
| S1 | R1 `172.17.99.1` | 5/5 | **Verified** [12](screenshot/12-s1-ping-r1-and-server.png) |
| S1 | cisco.pka `172.17.50.254` | 5/5 | **Verified** [12](screenshot/12-s1-ping-r1-and-server.png) |
| PC2 | PC3 `172.17.30.23` | 4/4 | **Read** |
| PC2 | cisco.pka `172.17.50.254` | 3/4 (first request lost to ARP) | **Read** |
| PC3 | cisco.pka `172.17.50.254` | 3/4 (first request lost to ARP) | **Read** |
| PC3 | S1 `172.17.99.10` | 4/4 | **Read** |

- The first ping to each new destination lost one to three requests while ARP was resolved along the path. Repeated pings were 100% ([11](screenshot/11-pc1-ping-pc2-pc3-s1-server.png), [12](screenshot/12-s1-ping-r1-and-server.png)).
- **TTL values** (**Inferred**): 127 to another PC = one router (R1). 126 to `cisco.pka` = two routers (R1 and the router inside HQ). S1 answers with TTL 254 because IOS starts at 255, and R1 is one hop away.

![PC1 pings PC2, PC3, S1 and cisco.pka](screenshot/11-pc1-ping-pc2-pc3-s1-server.png)

*11 – PC1 pings PC2, PC3, S1 and `cisco.pka`: 4/4 replies each.*

![S1 pings R1 and cisco.pka](screenshot/12-s1-ping-r1-and-server.png)

*12 – S1 pings its gateway R1 and `cisco.pka` (5/5 after ARP warm-up), then `copy running-config startup-config` returns `[OK]`.*

### Activity results (**Verified**, [02](screenshot/02-activity-instructions.png))

| Check | Result |
|---|---|
| Completion counter in the instructions window | **100/100** (100%) |

![Activity instructions](screenshot/02-activity-instructions.png)

*02 – The activity instructions window (Spanish) with the Addressing Table and the VLAN and Port Assignment Table; the status bar shows `Completion: 100/100`.*

## 7. Screenshots / Evidence

| # | File | Shows |
|---|---|---|
| 01 | [`01-network-topology.png`](screenshot/01-network-topology.png) | Topology: PC1–PC3 on S1, S1–R1 trunk, R1 to HQ and `cisco.pka` |
| 02 | [`02-activity-instructions.png`](screenshot/02-activity-instructions.png) | Instructions, tables and `Completion: 100/100` |
| 03 | [`03-pc1-to-pc3-ping-initial-fail.png`](screenshot/03-pc1-to-pc3-ping-initial-fail.png) | PC1 → PC3 fails before configuration |
| 04 | [`04-s1-config-vlans-and-access-ports.png`](screenshot/04-s1-config-vlans-and-access-ports.png) | S1 VLANs, names and access ports |
| 05 | [`05-s1-config-trunk-unused-ports-and-svi.png`](screenshot/05-s1-config-trunk-unused-ports-and-svi.png) | S1 trunk, unused ports, VLAN 99 SVI, default gateway |
| 06 | [`06-s1-show-vlan-brief.png`](screenshot/06-s1-show-vlan-brief.png) | S1 `show vlan brief` |
| 07 | [`07-s1-show-interfaces-trunk.png`](screenshot/07-s1-show-interfaces-trunk.png) | S1 `show interfaces trunk` |
| 08 | [`08-r1-config-subinterfaces.png`](screenshot/08-r1-config-subinterfaces.png) | R1 subinterfaces |
| 09 | [`09-r1-show-ip-interface-brief.png`](screenshot/09-r1-show-ip-interface-brief.png) | R1 `show ip interface brief` |
| 10 | [`10-r1-show-ip-route.png`](screenshot/10-r1-show-ip-route.png) | R1 `show ip route` |
| 11 | [`11-pc1-ping-pc2-pc3-s1-server.png`](screenshot/11-pc1-ping-pc2-pc3-s1-server.png) | PC1 pings PC2, PC3, S1, `cisco.pka` |
| 12 | [`12-s1-ping-r1-and-server.png`](screenshot/12-s1-ping-r1-and-server.png) | S1 pings R1 and `cisco.pka`; config saved |

![Network topology](screenshot/01-network-topology.png)

*01 – Initial topology: PC1, PC2, PC3 in VLANs 10, 20, 30 on S1; the S1–R1 link is red because R1 G0/1 is shut down; R1 G0/0 leads through the HQ cloud to `cisco.pka`.*

## 8. Troubleshooting Notes

- **VLAN names with spaces or accents.** The Spanish names in the instructions cannot be entered in Packet Tracer as written: `name` accepts one word, and non-ASCII characters are dropped. The English names that the activity was originally written with were used, and the score confirmed them (100/100).
- **First pings partly lost.** Each first ping to a new destination lost some requests while ARP resolved on every hop. This is normal and not a fault; repeated pings were 100%.

## 9. Key Concepts Learned

- **Router-on-a-stick with several VLANs.** One physical router port (G0/1) serves five VLANs through five 802.1Q subinterfaces. Each subinterface is the default gateway of its VLAN.
- **Native VLAN on both ends.** The switch trunk sends native VLAN 88 untagged, so the router subinterface for VLAN 88 needs `encapsulation dot1Q 88 native`. Both ends must agree on the native VLAN.
- **Restricting the trunk.** `switchport trunk allowed vlan` limits which VLANs cross the trunk. It is good practice to allow only the VLANs that are in use.
- **Switch management needs a gateway.** A Layer 2 switch has no routing table. Its SVI address is reachable from other networks only when `ip default-gateway` points to the router.
- **Disable unused ports.** Shutting down ports that are not assigned to a VLAN stops unknown devices from joining the default VLAN.
- **A default route reaches the outside.** R1 knows the VLAN networks as connected routes, and its default route sends everything else (here `cisco.pka`) toward HQ.
- **TTL counts the routers.** TTL 127 (one router) between PCs and TTL 126 (two routers) to the server match the path through R1 and HQ.

## 10. Limitations

- The Check Results window itself was not captured. The `Completion: 100/100` counter in [02](screenshot/02-activity-instructions.png) is the recorded score.
- The pings from PC2 and PC3, and R1's `copy running-config startup-config`, were read from the CLI but not captured as screenshots.

## 11. References

- Cisco Networking Academy Packet Tracer activity 6.3.3.8 – Inter-VLAN Routing Challenge

## 12. Lab Files

| Path | Contents |
|---|---|
| `source/` | Local copy of the Cisco activity file `6.3.3.8 Packet Tracer - Inter-VLAN Routing Challenge.pka`, saved with the configuration applied. It is not published: `.pka` files are excluded by `.gitignore`, and redistribution permission has not been established. Obtain the activity through your Cisco Networking Academy course. |
| [`screenshot/`](screenshot/) | 12 Packet Tracer screenshots |

SHA-256 of the local `.pka`, recorded 2026-12-18 after the lab was performed (it may differ from the originally distributed file):

```text
5923635cf568ad3143fc4420419b601913b0554a2a22de90f824ce9d4e0f0920
```
