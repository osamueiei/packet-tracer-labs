# 6.3.3.6 – Configuring Router-on-a-Stick Inter-VLAN Routing

**Lab ID:** 6.3.3.6\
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

PC1 (VLAN 10) and PC3 (VLAN 30) are connected to switch S1, and S1 is connected to router R1 by a single link. At the start, S1 has no VLANs and R1 has no configuration, so PC1 cannot reach PC3. The task is to create the VLANs on S1, configure **router-on-a-stick** on R1 (one 802.1Q subinterface per VLAN on the single physical link), make the S1 uplink to R1 a trunk, and confirm that PC1 and PC3 can now reach each other.

After the configuration, PC1 pinged PC3 successfully, and the activity scored **60/60 (100%)**.

The activity instructions in this `.pka` are in Spanish.

## 2. Objectives

From the activity instructions (**Verified**, [02](screenshot/02-activity-instructions.png)):

1. Test connectivity without inter-VLAN routing.
2. Add VLANs to a switch.
3. Configure subinterfaces.
4. Test connectivity with inter-VLAN routing.

## 3. Network Topology

Topology view (**Verified**): [`01-network-topology.png`](screenshot/01-network-topology.png)

```text
                 R1 (1941)
                 G0/0
                   │  802.1Q trunk (VLAN 10, 30)
                 G0/1
   PC1 ── F0/11 ── S1 (2960) ── F0/6 ── PC3
   VLAN 10                              VLAN 30
   172.17.10.0/24                       172.17.30.0/24
```

| Link | Endpoint A | Endpoint B | Evidence |
|---|---|---|---|
| Trunk | R1 G0/0 | S1 G0/1 | **Verified** [01](screenshot/01-network-topology.png); **Read** |
| Access (VLAN 10) | S1 F0/11 | PC1 | **Verified** [01](screenshot/01-network-topology.png); **Read** |
| Access (VLAN 30) | S1 F0/6 | PC3 | **Verified** [01](screenshot/01-network-topology.png); **Read** |

In the initial topology view, the R1–S1 link shows a red indicator: R1 G0/0 is shut down.

## 4. Addressing Table

| Device | Interface | IPv4 Address | Subnet Mask | Default Gateway | Evidence |
|---|---|---|---|---|---|
| R1 | G0/0.10 | 172.17.10.1 | 255.255.255.0 | N/A | **Verified** [02](screenshot/02-activity-instructions.png), [08](screenshot/08-r1-show-ip-interface-brief.png) |
| R1 | G0/0.30 | 172.17.30.1 | 255.255.255.0 | N/A | **Verified** [02](screenshot/02-activity-instructions.png), [08](screenshot/08-r1-show-ip-interface-brief.png) |
| PC1 | NIC | 172.17.10.10 | 255.255.255.0 | 172.17.10.1 | **Verified** [02](screenshot/02-activity-instructions.png); **Read** |
| PC3 | NIC | 172.17.30.10 | 255.255.255.0 | 172.17.30.1 | **Verified** [02](screenshot/02-activity-instructions.png); **Read**; ping target in [03](screenshot/03-pc1-to-pc3-ping-initial-fail.png), [10](screenshot/10-pc1-to-pc3-ping-success.png) |

The addressing table in the instructions labels the second PC as `PC2`, but the device in the topology and in the activity steps is **PC3**. Its settings match the `PC2` row. The PC settings were already correct and were not changed.

## 5. Implementation Steps

### Part 1 – Test connectivity without inter-VLAN routing

**Step 1 – Ping from PC1 to PC3** (**Verified**, [03](screenshot/03-pc1-to-pc3-ping-initial-fail.png))

```text
C:\>ping 172.17.30.10
...
Ping statistics for 172.17.30.10:
    Packets: Sent = 4, Received = 0, Lost = 4 (100% loss),
```

![PC1 to PC3 ping fails before configuration](screenshot/03-pc1-to-pc3-ping-initial-fail.png)

*03 – PC1 `ping 172.17.30.10` (PC3) before any configuration: 0 of 4 replies.*

PC1 and PC3 are in different networks, and R1 is not configured, so the ping fails as the instructions expect.

### Part 2 – Add VLANs to S1 (and Part 4, Step 2 – enable the trunk)

**S1 configuration** (**Verified**, [04](screenshot/04-s1-config-vlans-and-trunk.png))

```cisco
S1> enable
S1# configure terminal
S1(config)# vlan 10
S1(config-vlan)# vlan 30
S1(config-vlan)# interface FastEthernet0/11
S1(config-if)# switchport mode access
S1(config-if)# switchport access vlan 10
S1(config-if)# interface FastEthernet0/6
S1(config-if)# switchport mode access
S1(config-if)# switchport access vlan 30
S1(config-if)# interface GigabitEthernet0/1
S1(config-if)# switchport mode trunk
S1(config-if)# end
```

- PC1 (F0/11) goes into VLAN 10 and PC3 (F0/6) into VLAN 30.
- G0/1, the port to R1, becomes an 802.1Q trunk so that it can carry both VLANs to the router. The instructions place this command in Part 4, Step 2. It was entered together with the VLAN configuration so that all S1 changes are in one block; the result is the same.

![S1 VLAN and trunk configuration](screenshot/04-s1-config-vlans-and-trunk.png)

*04 – S1: `vlan 10`, `vlan 30`, access ports F0/11 and F0/6, and `switchport mode trunk` on G0/1.*

### Part 3 – Configure subinterfaces on R1

**R1 configuration** (**Verified**, [07](screenshot/07-r1-config-subinterfaces.png))

```cisco
R1> enable
R1# configure terminal
R1(config)# interface GigabitEthernet0/0
R1(config-if)# no shutdown
R1(config-if)# interface GigabitEthernet0/0.10
R1(config-subif)# encapsulation dot1Q 10
R1(config-subif)# ip address 172.17.10.1 255.255.255.0
R1(config-subif)# interface GigabitEthernet0/0.30
R1(config-subif)# encapsulation dot1Q 30
R1(config-subif)# ip address 172.17.30.1 255.255.255.0
R1(config-subif)# end
```

- `encapsulation dot1Q <vlan>` must come **before** `ip address` on a subinterface. It tells the subinterface which 802.1Q VLAN tag it handles.
- Each subinterface address is the default gateway of the hosts in that VLAN.
- The subinterfaces only work when the **physical** interface G0/0 is up, so G0/0 needs `no shutdown`. The physical interface itself has no IP address.

Right after `end`, IOS reports G0/0 and both subinterfaces changing state to up ([07](screenshot/07-r1-config-subinterfaces.png)).

![R1 subinterface configuration](screenshot/07-r1-config-subinterfaces.png)

*07 – R1: `no shutdown` on G0/0 and the two 802.1Q subinterfaces G0/0.10 and G0/0.30, followed by the interfaces coming up.*

### Save the configuration

```cisco
R1# copy running-config startup-config
S1# copy running-config startup-config
```

Both returned `[OK]` (**Read**).

## 6. Verification

### S1 – VLANs (**Verified**, [05](screenshot/05-s1-show-vlan-brief.png))

```text
S1#show vlan brief
VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Fa0/1, Fa0/2, Fa0/3, Fa0/4
                                                ...
                                                Fa0/23, Fa0/24, Gig0/2
10   VLAN0010                         active    Fa0/11
30   VLAN0030                         active    Fa0/6
```

VLAN 10 holds Fa0/11 (PC1) and VLAN 30 holds Fa0/6 (PC3). Gig0/1 is no longer listed: an active trunk port does not appear in the Ports column of `show vlan brief`.

![S1 show vlan brief](screenshot/05-s1-show-vlan-brief.png)

*05 – S1 `show vlan brief`: VLAN 10 on Fa0/11, VLAN 30 on Fa0/6, and Gig0/1 gone from VLAN 1 because it is trunking.*

### S1 – trunk (**Verified**, [06](screenshot/06-s1-show-interfaces-trunk.png))

```text
S1#show interfaces trunk
Port        Mode         Encapsulation  Status        Native vlan
Gig0/1      on           802.1q         trunking      1

Port        Vlans allowed on trunk
Gig0/1      1-1005

Port        Vlans allowed and active in management domain
Gig0/1      1,10,30

Port        Vlans in spanning tree forwarding state and not pruned
Gig0/1      1,10,30
```

![S1 show interfaces trunk](screenshot/06-s1-show-interfaces-trunk.png)

*06 – S1 `show interfaces trunk`: Gig0/1 trunking (802.1Q) and forwarding VLANs 1, 10, 30. Above it, the earlier `show vlan brief` still lists Gig0/1 in VLAN 1 because the link to R1 was not up yet.*

### R1 – interfaces (**Verified**, [08](screenshot/08-r1-show-ip-interface-brief.png))

```text
R1#show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0     unassigned      YES unset  up                    up
GigabitEthernet0/0.10  172.17.10.1     YES manual up                    up
GigabitEthernet0/0.30  172.17.30.1     YES manual up                    up
GigabitEthernet0/1     unassigned      YES unset  administratively down down
Vlan1                  unassigned      YES unset  administratively down down
```

![R1 show ip interface brief](screenshot/08-r1-show-ip-interface-brief.png)

*08 – R1 `show ip interface brief`: G0/0, G0/0.10 and G0/0.30 up/up with the gateway addresses.*

### R1 – routing table (**Verified**, [09](screenshot/09-r1-show-ip-route.png))

```text
     172.17.0.0/16 is variably subnetted, 4 subnets, 2 masks
C       172.17.10.0/24 is directly connected, GigabitEthernet0/0.10
L       172.17.10.1/32 is directly connected, GigabitEthernet0/0.10
C       172.17.30.0/24 is directly connected, GigabitEthernet0/0.30
L       172.17.30.1/32 is directly connected, GigabitEthernet0/0.30
```

Both VLAN networks are directly connected routes, one on each subinterface. No routing protocol or static route is needed: R1 routes between its own connected networks.

![R1 show ip route](screenshot/09-r1-show-ip-route.png)

*09 – R1 `show ip route`: connected routes for 172.17.10.0/24 on G0/0.10 and 172.17.30.0/24 on G0/0.30.*

### Part 4 – Connectivity with inter-VLAN routing (**Verified**, [10](screenshot/10-pc1-to-pc3-ping-success.png))

| Test from PC1 | Result |
|---|---|
| `ping 172.17.30.10` (PC3), first attempt after configuration | Sent 4, Received 3, Lost 1 (25% loss), TTL 127 |
| `ping 172.17.30.10` (PC3), repeated | Sent 4, Received 4, Lost 0 (0% loss), TTL 127 |

- The first request timed out while ARP was being resolved (PC1 → R1, then R1 → PC3). All later requests succeeded.
- TTL 127 means one router on the path (128 − 1): the traffic is routed by R1 between VLAN 10 and VLAN 30 (**Inferred**).

![PC1 to PC3 ping succeeds](screenshot/10-pc1-to-pc3-ping-success.png)

*10 – PC1 → PC3: the initial failed ping, then 3/4 and 4/4 replies (TTL 127) after the configuration.*

### Activity results

| Check | Result | Evidence |
|---|---|---|
| Completion counter in the instructions window | **60/60** points (100%) | **Verified** [02](screenshot/02-activity-instructions.png) |
| Check Results window | 100% | Seen in Packet Tracer; not captured as a screenshot |

![Activity instructions](screenshot/02-activity-instructions.png)

*02 – The activity instructions window (Spanish) with the addressing table and objectives; the status bar shows `Completion: 60/60`.*

## 7. Activity Questions

The instructions ask four questions. Answers based on the configuration and output above:

| Step | Question | Answer |
|---|---|---|
| Part 1, Step 2b | Which process failed, and why? | **ARP.** PC3 is in another network, so PC1 sends the ping to its default gateway `172.17.10.1`. R1 had no address configured and G0/0 was shut down, so nobody answered PC1's ARP request for the gateway, and the ICMP echo never left PC1 (**Inferred**). |
| Part 2, Step 3 | Why did the pings still fail after the VLANs were added? | The VLANs separate PC1 and PC3 into two networks, but there was still no router configured to route between them: R1 had no subinterfaces, and G0/0 was down. |
| Part 4, Step 2a | Which VLAN is G0/1 assigned to? | **VLAN 1** (the default VLAN) before it is made a trunk. This is visible in the `show vlan brief` output in [06](screenshot/06-s1-show-interfaces-trunk.png). |
| Part 4, Step 2c | How can `show vlan` show that the interface is a trunk? | A trunk port is **not listed** under any VLAN in the Ports column. After the trunk came up, Gig0/1 disappeared from VLAN 1 ([05](screenshot/05-s1-show-vlan-brief.png)). |

The Simulation-mode steps (Part 1, Step 2 and Part 4, Step 3) only observe the traffic and change no configuration. They were not recorded.

## 8. Screenshots / Evidence

| # | File | Shows |
|---|---|---|
| 01 | [`01-network-topology.png`](screenshot/01-network-topology.png) | Topology: R1 G0/0 – S1 G0/1, PC1 on F0/11 (VLAN 10), PC3 on F0/6 (VLAN 30) |
| 02 | [`02-activity-instructions.png`](screenshot/02-activity-instructions.png) | Activity instructions and `Completion: 60/60` |
| 03 | [`03-pc1-to-pc3-ping-initial-fail.png`](screenshot/03-pc1-to-pc3-ping-initial-fail.png) | PC1 → PC3 ping fails before configuration |
| 04 | [`04-s1-config-vlans-and-trunk.png`](screenshot/04-s1-config-vlans-and-trunk.png) | S1 VLAN, access port and trunk commands |
| 05 | [`05-s1-show-vlan-brief.png`](screenshot/05-s1-show-vlan-brief.png) | S1 `show vlan brief` |
| 06 | [`06-s1-show-interfaces-trunk.png`](screenshot/06-s1-show-interfaces-trunk.png) | S1 `show interfaces trunk` |
| 07 | [`07-r1-config-subinterfaces.png`](screenshot/07-r1-config-subinterfaces.png) | R1 `no shutdown` and subinterface commands |
| 08 | [`08-r1-show-ip-interface-brief.png`](screenshot/08-r1-show-ip-interface-brief.png) | R1 `show ip interface brief` |
| 09 | [`09-r1-show-ip-route.png`](screenshot/09-r1-show-ip-route.png) | R1 `show ip route` |
| 10 | [`10-pc1-to-pc3-ping-success.png`](screenshot/10-pc1-to-pc3-ping-success.png) | PC1 → PC3 ping succeeds |

![Network topology](screenshot/01-network-topology.png)

*01 – Initial topology: R1 above S1, PC1 in VLAN 10 (172.17.10.0/24) and PC3 in VLAN 30 (172.17.30.0/24); the R1–S1 link is red because G0/0 is shut down.*

## 9. Key Concepts Learned

- **Router-on-a-stick.** One physical router interface can route between several VLANs. It is split into logical **subinterfaces**, one per VLAN, and each subinterface is the default gateway for its VLAN.
- **802.1Q subinterfaces.** `encapsulation dot1Q <vlan-id>` links a subinterface to a VLAN tag and must be entered before the IP address. Frames leaving the subinterface are tagged with that VLAN; tagged frames arriving on the physical interface are delivered to the matching subinterface.
- **The physical interface controls the subinterfaces.** Subinterfaces stay down until the parent interface is enabled with `no shutdown`. The parent interface needs no IP address.
- **The switch port to the router must be a trunk.** An access port carries only one VLAN untagged. A trunk carries all VLANs with 802.1Q tags, so the router can tell VLAN 10 frames from VLAN 30 frames.
- **Connected routes are enough.** Every VLAN network is directly connected to R1 through a subinterface, so R1 can route between them without static routes or a routing protocol.
- **`show vlan brief` hides trunk ports.** A port missing from every VLAN is a sign that it is trunking; `show interfaces trunk` confirms it.
- **TTL shows the routed hop.** Replies from PC3 arrive with TTL 127 instead of 128, which confirms that one router forwarded the traffic.

## 10. Limitations

- The Check Results window was seen at 100% but not captured as a screenshot. The `Completion: 60/60` counter in [02](screenshot/02-activity-instructions.png) is the recorded evidence.
- The Simulation-mode observations (Part 1, Step 2 and Part 4, Step 3) were not recorded.
- `copy running-config startup-config` on R1 and S1 was read from the CLI but not captured as a screenshot.

## 11. References

- Cisco Networking Academy Packet Tracer activity 6.3.3.6 – Configuring Router-on-a-Stick Inter-VLAN Routing

## 12. Lab Files

| Path | Contents |
|---|---|
| `source/` | Local copy of the Cisco activity file `6.3.3.6 Packet Tracer - Configuring Router-on-a-Stick Inter-VLAN Routing.pka`, saved with the configuration applied. It is not published: `.pka` files are excluded by `.gitignore`, and redistribution permission has not been established. Obtain the activity through your Cisco Networking Academy course. |
| [`screenshot/`](screenshot/) | 10 Packet Tracer screenshots |

SHA-256 of the local `.pka`, recorded 2026-12-18 after the lab was performed (it may differ from the originally distributed file):

```text
23f33aa1990a685e61966d7c2f3d00fde1e5bcf32e0f4068f904db7ade71b00a
```
