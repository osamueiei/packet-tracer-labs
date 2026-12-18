# 6.2.3.8 – Troubleshooting a VLAN Implementation - Scenario 2

**Lab ID:** 6.2.3.8\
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
| **Not verified** | No evidence was captured |

## 1. Overview

In this troubleshooting activity, three Cisco 2960 switches carry four VLANs. S1 is in the middle, and S2 and S3 each connect to S1 over a GigabitEthernet trunk. Each access switch has one PC in VLAN 10, one in VLAN 20, and one in VLAN 30. At the start, PCs in the same VLAN on different switches cannot reach each other. The task is to find the VLAN and trunk errors, correct them, and confirm that hosts in the same VLAN can communicate. The native VLAN for the whole topology is **VLAN 56**.

Four faults were found, all on the switches:

- **S1:** VLANs 10, 20, and 30 did not exist, and VLAN 56 had its default name `VLAN0056`.
- **S1:** both trunks (G0/1 and G0/2) used native VLAN 1 instead of 56.
- **S2:** the uplink G0/1 was a static access port, so the S2–S1 link was not trunking.
- **S3:** no access port was assigned to a VLAN. All of Fa0/1–24 were in VLAN 1.

The PC IP settings were all correct. After the corrections, all same-VLAN pings succeeded, a ping between different VLANs failed as expected, the switches could reach each other on the management VLAN, and the activity scored **70/70 (100%)**.

The activity instructions in this `.pka` are in Spanish. The VLAN names in the configuration (`Faculty/Staff`, `Students`, `Guest(Default)`, `Management&Native`) are in English and were used exactly as they appear on S2 and S3.

## 2. Objectives

From the activity instructions (**Instructions**):

1. Identify and correct the network errors.
2. Document the corrections made to the network.
3. Implement the solutions and test connectivity.

## 3. Network Topology

Topology view (**Verified**): [`01-network-topology.png`](screenshot/01-network-topology.png)

```text
                          S1
              G0/1 ┌──────┴──────┐ G0/2
                   │   trunks    │
              G0/1 │             │ G0/2
   PC1 ── F0/11 ┐  │             │  ┌ F0/11 ── PC4
   PC2 ── F0/18 ┼ S2             S3 ┼ F0/18 ── PC5
   PC3 ── F0/6  ┘                   └ F0/6  ── PC6
```

The cabling was confirmed from the live topology (**Read**):

| Link | Endpoint A | Endpoint B |
|---|---|---|
| Trunk | S1 G0/1 | S2 G0/1 |
| Trunk | S1 G0/2 | S3 G0/2 |
| Access | S2 F0/11 | PC1 |
| Access | S2 F0/18 | PC2 |
| Access | S2 F0/6 | PC3 |
| Access | S3 F0/11 | PC4 |
| Access | S3 F0/18 | PC5 |
| Access | S3 F0/6 | PC6 |

In the initial topology view, the S1–S2 and S1–S3 links show amber indicators. After the fixes, every link is green ([25](screenshot/25-network-topology-after-fix.png)).

## 4. Addressing Table

| Device | Interface | IPv4 Address | Subnet Mask | Default Gateway | Evidence |
|---|---|---|---|---|---|
| S1 | VLAN 56 | 192.168.56.11 | 255.255.255.0 | N/A | **Instructions**, **Read**; reachable on VLAN 56 after the fix ([23](screenshot/23-s1-ping-s2-s3-management-vlan.png)) |
| S2 | VLAN 56 | 192.168.56.12 | 255.255.255.0 | N/A | **Instructions**, **Read**; **Verified** as ping target in [23](screenshot/23-s1-ping-s2-s3-management-vlan.png) |
| S3 | VLAN 56 | 192.168.56.13 | 255.255.255.0 | N/A | **Instructions**, **Read**; **Verified** as ping target in [23](screenshot/23-s1-ping-s2-s3-management-vlan.png) |
| PC1 | NIC | 192.168.10.21 | 255.255.255.0 | 192.168.10.1 | **Instructions**, **Read** |
| PC2 | NIC | 192.168.20.22 | 255.255.255.0 | 192.168.20.1 | **Instructions**, **Read** |
| PC3 | NIC | 192.168.30.23 | 255.255.255.0 | 192.168.30.1 | **Instructions**, **Read** |
| PC4 | NIC | 192.168.10.24 | 255.255.255.0 | 192.168.10.1 | **Instructions**, **Read**; **Verified** as ping target in [19](screenshot/19-pc1-to-pc4-ping-success.png) |
| PC5 | NIC | 192.168.20.25 | 255.255.255.0 | 192.168.20.1 | **Instructions**, **Read**; **Verified** as ping target in [20](screenshot/20-pc2-to-pc5-ping-success.png) |
| PC6 | NIC | 192.168.30.26 | 255.255.255.0 | 192.168.30.1 | **Instructions**, **Read**; **Verified** as ping target in [21](screenshot/21-pc3-to-pc6-ping-success.png) |

The configured settings on all six PCs matched the table, so no PC addressing fault was found (**Read**). The gateways `192.168.x.1` do not exist in this topology: there is no router, so traffic between VLANs is not expected to work.

### VLAN and Port Assignment

From the activity instructions (**Verified**, [02](screenshot/02-activity-instructions.png)), applied to S2 and S3. The instructions give the names of VLAN 30 and VLAN 10 in Spanish (`Invitado(Predeterminado)`, `Cuerpo docente/Personal`). The table below uses the English names already configured on S2 and S3, and the activity scored 70/70 with them:

| Ports | VLAN number and name | Network |
|---|---|---|
| F0/1 – F0/5 | VLAN 56 – Management&Native | 192.168.56.0/24 |
| F0/6 – F0/10 | VLAN 30 – Guest(Default) | 192.168.30.0/24 |
| F0/11 – F0/17 | VLAN 10 – Faculty/Staff | 192.168.10.0/24 |
| F0/18 – F0/24 | VLAN 20 – Students | 192.168.20.0/24 |

## 5. Initial Problem

| Test | Result | Evidence |
|---|---|---|
| PC1 `ping 192.168.10.24` (PC4, same VLAN 10, different switch) | Sent 4, Received 0, Lost 4 (100% loss) | **Verified** [03](screenshot/03-pc1-to-pc4-ping-initial-fail.png) |

The two PCs are in the same subnet but on different access switches, so the frames have to cross both trunks through S1. A failure here points to a VLAN or trunk fault, not an addressing fault.

## 6. Troubleshooting Process

### Step 1 – S1: VLAN database (**Verified**, [04](screenshot/04-s1-show-vlan-brief-initial.png))

```text
S1#show vlan brief
VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Fa0/1, Fa0/2, Fa0/3, Fa0/4
                                                ...
56   VLAN0056                         active
1002 fddi-default                     active
...
```

VLANs 10, 20, and 30 are **missing** on S1. A switch only forwards frames for VLANs that exist in its own VLAN database, so S1 dropped all PC traffic arriving on the trunks. VLAN 56 exists, but only with the default name `VLAN0056`.

The same screenshot also shows repeated CDP messages: `%CDP-4-NATIVE_VLAN_MISMATCH: Native VLAN mismatch discovered on GigabitEthernet0/2 (1), with S3 GigabitEthernet0/2 (56).`

### Step 2 – S1: trunk status (**Verified**, [05](screenshot/05-s1-show-interfaces-trunk-initial.png))

```text
S1#show interfaces trunk
Port        Mode         Encapsulation  Status        Native vlan
Gig0/1      on           802.1q         trunking      1
Gig0/2      on           802.1q         trunking      1
...
Port        Vlans allowed and active in management domain
Gig0/1      1,56
Gig0/2      1,56

Port        Vlans in spanning tree forwarding state and not pruned
Gig0/1      1,56
Gig0/2      none
```

- Both trunks use **native VLAN 1**, but the topology's native VLAN is 56. S3 G0/2 uses 56, so the S1–S3 link has a native VLAN mismatch.
- On G0/2, no VLAN is forwarding: spanning tree blocked the port because of the mismatch (inconsistent port).
- Only VLANs 1 and 56 are active, which confirms that 10, 20, and 30 are missing (Step 1).

### Step 3 – S2: VLANs and trunk (**Verified**, [06](screenshot/06-s2-show-vlan-brief-initial.png), [07](screenshot/07-s2-show-interfaces-trunk-initial-empty.png), [08](screenshot/08-s2-gi0-1-switchport-static-access.png))

The S2 VLAN database and access ports are correct ([06](screenshot/06-s2-show-vlan-brief-initial.png)). But G0/1 and G0/2 are listed under VLAN 1, the place where access ports appear, not trunks.

`show interfaces trunk` returns **no output** ([07](screenshot/07-s2-show-interfaces-trunk-initial-empty.png)): S2 has no trunk at all.

```text
S2#show interfaces GigabitEthernet0/1 switchport
Name: Gig0/1
Switchport: Enabled
Administrative Mode: static access
Operational Mode: static access
...
Negotiation of Trunking: Off
Access Mode VLAN: 1 (default)
Trunking Native Mode VLAN: 56 (Management&Native)
```

G0/1, the uplink to S1, is configured with `switchport mode access`. The native VLAN is already set to 56, but that setting does nothing until the port becomes a trunk. S1 G0/1 is set to `mode trunk`, so the two ends disagree, and the link only carries untagged VLAN 1 traffic.

### Step 4 – S3: VLANs and trunk (**Verified**, [09](screenshot/09-s3-show-vlan-brief-initial.png), [10](screenshot/10-s3-show-interfaces-trunk-initial.png))

```text
S3#show vlan brief
VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Fa0/1, Fa0/2, Fa0/3, Fa0/4
                                                ... Fa0/21, Fa0/22, Fa0/23, Fa0/24
                                                Gig0/1
10   Faculty/Staff                    active
20   Students                         active
30   Guest(Default)                   active
56   Management&Native                active
```

All four VLANs exist with the correct names, but **no access port is assigned to them**. Fa0/1–24 are all still in VLAN 1. PC4, PC5, and PC6 are therefore in VLAN 1, not in VLANs 10, 20, and 30.

The S3 trunk G0/2 itself is correct ([10](screenshot/10-s3-show-interfaces-trunk-initial.png)): mode `on`, `802.1q`, native VLAN 56.

### Step 5 – Hosts

The IP address, mask, and default gateway of PC1 – PC6 all matched the addressing table (**Read**). No fault was found on the hosts.

## 7. Problems Found and Fixes

| # | Device | Problem | Evidence | Fix |
|---|---|---|---|---|
| 1 | S1 | VLANs 10, 20, 30 missing; VLAN 56 named `VLAN0056` | [04](screenshot/04-s1-show-vlan-brief-initial.png) | Create VLANs 10, 20, 30 and name all four VLANs as in the VLAN table ([11](screenshot/11-s1-fix-create-and-name-vlans.png)) |
| 2 | S1 | G0/1 and G0/2 use native VLAN 1 (mismatch with S3, which uses 56) | [04](screenshot/04-s1-show-vlan-brief-initial.png), [05](screenshot/05-s1-show-interfaces-trunk-initial.png) | `switchport trunk native vlan 56` on G0/1 – 2 ([12](screenshot/12-s1-fix-trunk-native-vlan-56.png)) |
| 3 | S2 | G0/1 (uplink to S1) is `switchport mode access`, so S2 has no trunk | [07](screenshot/07-s2-show-interfaces-trunk-initial-empty.png), [08](screenshot/08-s2-gi0-1-switchport-static-access.png) | `switchport mode trunk` and `switchport trunk native vlan 56` on G0/1 ([13](screenshot/13-s2-fix-gi0-1-trunk-mode.png)) |
| 4 | S3 | Fa0/1–24 all in VLAN 1; no port assigned to VLANs 56, 30, 10, 20 | [09](screenshot/09-s3-show-vlan-brief-initial.png) | Assign the port ranges to VLANs 56, 30, 10, 20 ([14](screenshot/14-s3-fix-assign-access-ports-to-vlans.png)) |

## 8. Configuration Corrections

All commands below are **Verified** in screenshots [11](screenshot/11-s1-fix-create-and-name-vlans.png) – [14](screenshot/14-s3-fix-assign-access-ports-to-vlans.png).

**S1 – create and name the VLANs** ([11](screenshot/11-s1-fix-create-and-name-vlans.png))

```cisco
S1# configure terminal
S1(config)# vlan 10
S1(config-vlan)# name Faculty/Staff
S1(config-vlan)# vlan 20
S1(config-vlan)# name Students
S1(config-vlan)# vlan 30
S1(config-vlan)# name Guest(Default)
S1(config-vlan)# vlan 56
S1(config-vlan)# name Management&Native
S1(config-vlan)# end
```

**S1 – set native VLAN 56 on both trunks** ([12](screenshot/12-s1-fix-trunk-native-vlan-56.png))

```cisco
S1# configure terminal
S1(config)# interface range GigabitEthernet0/1 - 2
S1(config-if-range)# switchport mode trunk
S1(config-if-range)# switchport trunk native vlan 56
S1(config-if-range)# end
```

`switchport mode trunk` was already configured. It was entered again only to keep the trunk settings together in one block.

**S2 – make G0/1 a trunk** ([13](screenshot/13-s2-fix-gi0-1-trunk-mode.png))

```cisco
S2# configure terminal
S2(config)# interface GigabitEthernet0/1
S2(config-if)# switchport mode trunk
S2(config-if)# switchport trunk native vlan 56
S2(config-if)# end
```

Right after the change, IOS logs G0/1 going down and up again, followed by `Line protocol on Interface Vlan56, changed state to up`: the S2 management SVI becomes active once VLAN 56 can reach the rest of the network.

**S3 – assign the access ports to VLANs** ([14](screenshot/14-s3-fix-assign-access-ports-to-vlans.png))

```cisco
S3# configure terminal
S3(config)# interface range FastEthernet0/1 - 5
S3(config-if-range)# switchport mode access
S3(config-if-range)# switchport access vlan 56
S3(config-if-range)# switchport trunk native vlan 56
S3(config-if-range)# interface range FastEthernet0/6 - 10
S3(config-if-range)# switchport access vlan 30
S3(config-if-range)# interface range FastEthernet0/11 - 17
S3(config-if-range)# switchport access vlan 10
S3(config-if-range)# interface range FastEthernet0/18 - 24
S3(config-if-range)# switchport access vlan 20
S3(config-if-range)# end
```

The ports were already in `switchport mode access`. `switchport trunk native vlan 56` on Fa0/1 – 5 copies the configuration found on the same ports of S2. It has no effect while the ports are in access mode.

**Save the configuration** (**Verified** on S1, [24](screenshot/24-s1-copy-running-config-startup-config.png); **Read** on S2 and S3)

```cisco
copy running-config startup-config
```

## 9. Verification

### VLANs and trunks after the fix

| Switch | Check | Initial | Final | Evidence |
|---|---|---|---|---|
| S1 | VLANs | 1, 56 (`VLAN0056`) | 1, 10, 20, 30, 56 with correct names | [04](screenshot/04-s1-show-vlan-brief-initial.png), [15](screenshot/15-s1-show-vlan-brief-after-fix.png) |
| S1 | G0/1 native VLAN / forwarding VLANs | 1 / 1, 56 | 56 / 1, 10, 20, 30, 56 | [05](screenshot/05-s1-show-interfaces-trunk-initial.png), [16](screenshot/16-s1-show-interfaces-trunk-after-fix.png) |
| S1 | G0/2 native VLAN / forwarding VLANs | 1 / none | 56 / 1, 10, 20, 30, 56 | [05](screenshot/05-s1-show-interfaces-trunk-initial.png), [16](screenshot/16-s1-show-interfaces-trunk-after-fix.png) |
| S2 | G0/1 | not trunking | trunking, native 56, forwarding 1, 10, 20, 30, 56 | [07](screenshot/07-s2-show-interfaces-trunk-initial-empty.png), [17](screenshot/17-s2-show-interfaces-trunk-after-fix.png) |
| S3 | Access ports | all in VLAN 1 | Fa0/1–5 → 56, Fa0/6–10 → 30, Fa0/11–17 → 10, Fa0/18–24 → 20 | [09](screenshot/09-s3-show-vlan-brief-initial.png), [18](screenshot/18-s3-show-vlan-brief-and-trunk-after-fix.png) |
| S3 | G0/2 forwarding VLANs | 10, 20, 30 | 1, 10, 20, 30, 56 | [10](screenshot/10-s3-show-interfaces-trunk-initial.png), [18](screenshot/18-s3-show-vlan-brief-and-trunk-after-fix.png) |

S1 has no access ports in use, so its Fa0/1–24 stay in VLAN 1 ([15](screenshot/15-s1-show-vlan-brief-after-fix.png)). The port assignment table applies to the access switches S2 and S3.

Screenshot [18](screenshot/18-s3-show-vlan-brief-and-trunk-after-fix.png) also shows the S3 log `%SPANTREE-2-UNBLOCK_CONSIST_PORT: Unblocking GigabitEthernet0/2 on VLAN0001` (and `VLAN0056`): spanning tree releases the port once the native VLANs match on both ends.

### Connectivity after the fix

| Test | Same VLAN? | Expected | Result | Evidence |
|---|---|---|---|---|
| PC1 → PC4 `192.168.10.24` | Yes (VLAN 10) | Success | Sent 4, Received 4, 0% loss | **Verified** [19](screenshot/19-pc1-to-pc4-ping-success.png) |
| PC2 → PC5 `192.168.20.25` | Yes (VLAN 20) | Success | Sent 4, Received 4, 0% loss | **Verified** [20](screenshot/20-pc2-to-pc5-ping-success.png) |
| PC3 → PC6 `192.168.30.26` | Yes (VLAN 30) | Success | Sent 4, Received 4, 0% loss | **Verified** [21](screenshot/21-pc3-to-pc6-ping-success.png) |
| PC1 → PC5 `192.168.20.25` | No (10 → 20) | Fail (no inter-VLAN routing) | Sent 4, Received 0, 100% loss | **Verified** [22](screenshot/22-pc1-to-pc5-different-vlan-ping-fail.png) |
| S1 → S2 `192.168.56.12` | Yes (VLAN 56) | Success | 5/5, 100 percent | **Verified** [23](screenshot/23-s1-ping-s2-s3-management-vlan.png) |
| S1 → S3 `192.168.56.13` | Yes (VLAN 56) | Success | 5/5, 100 percent | **Verified** [23](screenshot/23-s1-ping-s2-s3-management-vlan.png) |

- The PC1 → PC5 failure is the expected result. PC1 sends traffic for another subnet to its gateway `192.168.10.1`, and no device in this topology has that address. The lab does not include inter-VLAN routing.
- The first attempt of the S1 → S2 and S1 → S3 pings was 3/5 (`..!!!`) while ARP was being resolved (**Read**). The repeated pings in [23](screenshot/23-s1-ping-s2-s3-management-vlan.png) are 5/5.

### Activity results

| Check | Result | Evidence |
|---|---|---|
| Completion counter in the instructions window | **70/70** points (100%; the instructions put the Packet Tracer activity at 70 points) | **Verified** [02](screenshot/02-activity-instructions.png) |
| Check Results window | 100% | Seen in Packet Tracer; not captured as a screenshot |

## 10. Screenshots / Evidence

### Topology and Instructions

![Network topology](screenshot/01-network-topology.png)

*01 – Initial topology: S1 in the centre, S2 (PC1 – PC3) and S3 (PC4 – PC6), with port labels.*

![Activity instructions](screenshot/02-activity-instructions.png)

*02 – The activity instructions window (Spanish) with the addressing and VLAN tables; the status bar shows `Completion: 70/70`.*

### Initial State

![PC1 to PC4 ping fails](screenshot/03-pc1-to-pc4-ping-initial-fail.png)

*03 – PC1 `ping 192.168.10.24` (PC4, same VLAN): 0 of 4 replies.*

![S1 show vlan brief initial](screenshot/04-s1-show-vlan-brief-initial.png)

*04 – S1 `show vlan brief`: only VLAN 1 and `VLAN0056`; CDP reports a native VLAN mismatch with S3 (Fault 1).*

![S1 show interfaces trunk initial](screenshot/05-s1-show-interfaces-trunk-initial.png)

*05 – S1 `show interfaces trunk`: native VLAN 1 on G0/1 and G0/2, and no VLAN forwarding on G0/2 (Fault 2).*

![S2 show vlan brief initial](screenshot/06-s2-show-vlan-brief-initial.png)

*06 – S2 `show vlan brief`: VLANs and access ports correct, but G0/1 and G0/2 listed in VLAN 1.*

![S2 show interfaces trunk initial](screenshot/07-s2-show-interfaces-trunk-initial-empty.png)

*07 – S2 `show interfaces trunk`: no output, so S2 has no trunk (Fault 3).*

![S2 G0/1 static access](screenshot/08-s2-gi0-1-switchport-static-access.png)

*08 – S2 `show interfaces GigabitEthernet0/1 switchport`: administrative and operational mode `static access` (Fault 3).*

![S3 show vlan brief initial](screenshot/09-s3-show-vlan-brief-initial.png)

*09 – S3 `show vlan brief`: VLANs 10, 20, 30, 56 exist, but every port is in VLAN 1 (Fault 4).*

![S3 show interfaces trunk initial](screenshot/10-s3-show-interfaces-trunk-initial.png)

*10 – S3 `show interfaces trunk`: G0/2 trunking with native VLAN 56, forwarding only 10, 20, 30.*

### Fixes

![S1 create and name VLANs](screenshot/11-s1-fix-create-and-name-vlans.png)

*11 – S1: `vlan 10/20/30/56` and `name ...` commands (Fix 1).*

![S1 trunk native VLAN 56](screenshot/12-s1-fix-trunk-native-vlan-56.png)

*12 – S1: `interface range GigabitEthernet0/1 - 2`, `switchport trunk native vlan 56` (Fix 2).*

![S2 G0/1 trunk mode](screenshot/13-s2-fix-gi0-1-trunk-mode.png)

*13 – S2: G0/1 `switchport mode trunk` and `native vlan 56`; G0/1 and VLAN 56 come up (Fix 3).*

![S3 assign access ports](screenshot/14-s3-fix-assign-access-ports-to-vlans.png)

*14 – S3: `interface range` blocks assigning Fa0/1–24 to VLANs 56, 30, 10, 20 (Fix 4).*

### After the Fix

![S1 show vlan brief after fix](screenshot/15-s1-show-vlan-brief-after-fix.png)

*15 – S1 `show vlan brief`: VLANs 10, 20, 30, 56 with the correct names.*

![S1 show interfaces trunk after fix](screenshot/16-s1-show-interfaces-trunk-after-fix.png)

*16 – S1 `show interfaces trunk`: G0/1 and G0/2 native VLAN 56, forwarding 1, 10, 20, 30, 56.*

![S2 show interfaces trunk after fix](screenshot/17-s2-show-interfaces-trunk-after-fix.png)

*17 – S2 `show interfaces trunk`: G0/1 trunking, native VLAN 56.*

![S3 show vlan brief and trunk after fix](screenshot/18-s3-show-vlan-brief-and-trunk-after-fix.png)

*18 – S3 `show vlan brief` (ports in VLANs 56, 30, 10, 20) and `show interfaces trunk` (forwarding 1, 10, 20, 30, 56).*

### Connectivity Tests

![PC1 to PC4 ping success](screenshot/19-pc1-to-pc4-ping-success.png)

*19 – PC1 → PC4 (VLAN 10): 4 of 4 replies, below the two earlier failed attempts.*

![PC2 to PC5 ping success](screenshot/20-pc2-to-pc5-ping-success.png)

*20 – PC2 → PC5 (VLAN 20): 4 of 4 replies.*

![PC3 to PC6 ping success](screenshot/21-pc3-to-pc6-ping-success.png)

*21 – PC3 → PC6 (VLAN 30): 4 of 4 replies.*

![PC1 to PC5 different VLAN ping fails](screenshot/22-pc1-to-pc5-different-vlan-ping-fail.png)

*22 – PC1 → PC5 (VLAN 10 → VLAN 20): 0 of 4 replies, as expected without a router.*

![S1 ping S2 and S3 management VLAN](screenshot/23-s1-ping-s2-s3-management-vlan.png)

*23 – S1 pings S2 `192.168.56.12` and S3 `192.168.56.13` on VLAN 56: 5/5 each.*

### Final State

![S1 save configuration](screenshot/24-s1-copy-running-config-startup-config.png)

*24 – S1 `copy running-config startup-config`: `[OK]`.*

![Topology after fix](screenshot/25-network-topology-after-fix.png)

*25 – Topology after the fixes: all link indicators green.*

## 11. Lessons Learned

- **Test across the switches first.** A failed ping between two hosts in the same subnet on different switches points straight at VLANs and trunks, not at IP addressing.
- **Every switch in the path needs the VLAN.** S1 has no hosts, but it still has to have VLANs 10, 20, and 30 in its database to forward their tagged frames between S2 and S3.
- **`show interfaces trunk` shows what each trunk actually carries.** An empty output on S2 showed that it had no trunk at all. The last section of the output ("forwarding state and not pruned") showed which VLANs really cross each trunk.
- **The native VLAN must match on both ends.** A mismatch produces CDP `NATIVE_VLAN_MISMATCH` messages, and spanning tree can block the port. Here S1 G0/2 forwarded no VLANs at all until both ends used VLAN 56.
- **A trunk setting does nothing on an access port.** S2 G0/1 already had `switchport trunk native vlan 56`, but it was ignored until the port was changed to `switchport mode trunk`.
- **Creating a VLAN is not enough.** On S3 the VLANs existed with the right names, but no port was a member of them. `show vlan brief` shows both the VLAN list and the port membership, so check both.
- **Different VLANs stay separate without a router.** The failed PC1 → PC5 ping confirms that VLANs isolate traffic as intended.

## 12. Limitations / Missing Evidence

- The PC IP settings were read from each PC's configuration while the lab was performed; no IP Configuration screenshot was taken.
- `show running-config` was read on all three switches before the fix, but not captured as screenshots. The faults are shown with `show vlan brief`, `show interfaces trunk`, and `show interfaces ... switchport` instead.
- `copy running-config startup-config` on S2 and S3 was read from the CLI but not captured as a screenshot.
- The S2 CLI history in [13](screenshot/13-s2-fix-gi0-1-trunk-mode.png) also shows an earlier mistyped command (`show running-config interface GigabitEthernet0/1`, rejected with `% Invalid input`) from Step 3. It did not change the configuration.

## 13. References

- Cisco Networking Academy Packet Tracer activity 6.2.3.8 – Troubleshooting a VLAN Implementation - Scenario 2

## 14. Lab Files

| Path | Contents |
|---|---|
| `source/` | Local copy of the Cisco activity file `6.2.3.8 Packet Tracer - Troubleshooting a VLAN Implementation - Scenario 2.pka`, saved with the corrections applied. It is not published: `.pka` files are excluded by `.gitignore`, and redistribution permission has not been established. Obtain the activity through your Cisco Networking Academy course. |
| [`screenshot/`](screenshot/) | 25 Packet Tracer screenshots |

SHA-256 of the local `.pka`, recorded 2026-12-18 after the lab was performed (it may differ from the originally distributed file):

```text
ee0cf241e084a418ec13f947c7462b6001a862360acb6de4a4cf1134dea7093a
```
