# 1.1.2.9 – Documenting the Network

**Lab ID:** 1.1.2.9 (Cisco activity file: 4.1.2.9)\
**Course:** CCNA 2 – Routing and Switching Essentials\
**Category:** Network Fundamentals\
**Tool:** Cisco Packet Tracer\
**Status:** In Progress

### Lab Overview

This lab documents the existing Central site network by gathering addressing and neighbor information from each device. The Branch and Home Office sites appear in the activity topology but are outside the scope of this documentation.

The data was collected from the running Packet Tracer simulation with IOS `show` commands and `ipconfig` (see [Commands Used](#commands-used)). The `.pka` file is encrypted and was not inspected directly. Every value below is backed by a screenshot in [`screenshot/`](screenshot/README.md).

### Learning Objectives

The official activity instructions have not been captured. These objectives are derived from the activity title and the work performed.

- Identify the IP address and mask of each Layer 3 interface at the Central site
- Discover neighboring devices with CDP and record local and remote interfaces
- Distinguish routed ports, SVIs, trunks, and access ports on multilayer and access switches
- Build an addressing table and a device connection table from verified evidence
- State clearly which connections are confirmed and which are not

### Network Topology

Full activity view: [`01-network-topology-overview.png`](screenshot/01-network-topology-overview.png). Interface labels are not shown in that capture.

```text
                    Internet           Intranet
                       │ (Serial)         │ (Serial, Frame Relay)
                       └──────┐   ┌───────┘
CentralServer ── S3 ──Gi0/1─Gi0/2── R2
 10.10.10.2      10.10.10.254       │ Gi0/0          │ Gi0/1
                                    │ .245/30        │ .249/30
                              .246/30 Gi0/1    .250/30 Gi0/1
                                   D1 ──Gi0/2────Gi0/2── D2
                                   │  .254/30      .253/30 │
                                   │  VLAN 2 10.2.0.1      │ Fa0/24 10.3.0.1 (routed)
                                   │╲                    ╱│
                                   │  ╲ redundant links ╱  │
                                   │  ╱                ╲  │
                                   S1 10.2.0.2      S2 10.3.0.2
                                  ╱  ╲               ╱  ╲
                                PC1  PC2           PC3  PC4
```

Only the R2 Gi0/2 ↔ S3 Gi0/1 port pair is confirmed by CDP. All other port labels in the diagram come from matching subnets, and the physical links are *unverified* (see [Device Connection Documentation](#device-connection-documentation)).

| Network | Segment | Basis |
|---|---|---|
| `10.10.10.0/24` | R2 Gi0/2, S3 Vlan1, CentralServer | Configuration and CDP |
| `10.255.255.244/30` | R2 Gi0/0 ↔ D1 Gi0/1 | Configuration (subnet pairing) |
| `10.255.255.248/30` | R2 Gi0/1 ↔ D2 Gi0/1 | Configuration (subnet pairing) |
| `10.255.255.252/30` | D1 Gi0/2 ↔ D2 Gi0/2 | Configuration (subnet pairing) |
| `10.2.0.0/24` | D1 Vlan2, S1 Vlan2 | Configuration |
| `10.3.0.0/24` | D2 Fa0/24, S2 Vlan1 | Configuration |
| `64.100.100.0/30` | R2 S0/0/0 (PPP, PAP) | Configuration; far end not documented |
| `64.100.200.0/30` | R2 S0/0/1.1 (Frame Relay, DLCI 202) | Configuration; far end not documented |

### Addressing Scheme

Evidence column numbers refer to the [screenshot index](screenshot/README.md).

| Device | Interface | IP Address | Subnet Mask | Evidence |
|---|---|---|---|---|
| R2 | GigabitEthernet0/0 | `10.255.255.245` | `255.255.255.252` | [02](screenshot/02-r2-show-ip-interface-brief-redacted.png), [03](screenshot/03-r2-running-config-interfaces-ospf-redacted.png) |
| R2 | GigabitEthernet0/1 | `10.255.255.249` | `255.255.255.252` | [02](screenshot/02-r2-show-ip-interface-brief-redacted.png), [03](screenshot/03-r2-running-config-interfaces-ospf-redacted.png) |
| R2 | GigabitEthernet0/2 | `10.10.10.1` | `255.255.255.0` | [02](screenshot/02-r2-show-ip-interface-brief-redacted.png), [03](screenshot/03-r2-running-config-interfaces-ospf-redacted.png) |
| R2 | Serial0/0/0 | `64.100.100.1` | `255.255.255.252` | [02](screenshot/02-r2-show-ip-interface-brief-redacted.png), [03](screenshot/03-r2-running-config-interfaces-ospf-redacted.png) |
| R2 | Serial0/0/1.1 | `64.100.200.2` | `255.255.255.252` | [02](screenshot/02-r2-show-ip-interface-brief-redacted.png), [03](screenshot/03-r2-running-config-interfaces-ospf-redacted.png) |
| S3 | VLAN 1 | `10.10.10.254` | `255.255.255.0` | [05](screenshot/05-s3-show-ip-interface-brief.png), [28](screenshot/28-switch-running-config-vlan1-default-gateway.png) |
| CentralServer | FastEthernet0 | `10.10.10.2` | `255.255.255.0` | [31](screenshot/31-centralserver-ipconfig-all.png) |
| D1 | VLAN 2 | `10.2.0.1` | `255.255.255.0` | [08](screenshot/08-d1-show-ip-interface-brief.png), [11](screenshot/11-d1-running-config-interfaces-ospf.png) |
| D1 | GigabitEthernet0/1 | `10.255.255.246` | `255.255.255.252` | [08](screenshot/08-d1-show-ip-interface-brief.png), [11](screenshot/11-d1-running-config-interfaces-ospf.png) |
| D1 | GigabitEthernet0/2 | `10.255.255.254` | `255.255.255.252` | [08](screenshot/08-d1-show-ip-interface-brief.png), [11](screenshot/11-d1-running-config-interfaces-ospf.png) |
| D2 | FastEthernet0/24 | `10.3.0.1` | `255.255.255.0` | [12](screenshot/12-d2-show-ip-interface-brief.png), [14](screenshot/14-d2-running-config-interfaces-ospf.png) |
| D2 | GigabitEthernet0/1 | `10.255.255.250` | `255.255.255.252` | [12](screenshot/12-d2-show-ip-interface-brief.png), [14](screenshot/14-d2-running-config-interfaces-ospf.png) |
| D2 | GigabitEthernet0/2 | `10.255.255.253` | `255.255.255.252` | [12](screenshot/12-d2-show-ip-interface-brief.png), [14](screenshot/14-d2-running-config-interfaces-ospf.png) |
| S1 | VLAN 2 | `10.2.0.2` | `255.255.255.0` | [17](screenshot/17-s1-show-ip-interface-brief.png), [19](screenshot/19-switch-running-config-trunks-vlan2.png) |
| S2 | VLAN 1 | `10.3.0.2` | `255.255.255.0` | [21](screenshot/21-s2-show-ip-interface-brief.png), [23](screenshot/23-switch-running-config-vlan1-and-lines-redacted.png) |

**CentralServer details** ([31](screenshot/31-centralserver-ipconfig-all.png))

| Setting | Value |
|---|---|
| Default Gateway | `10.10.10.1` |
| DNS Server | `64.100.8.8` |
| MAC Address | `0060.4753.45E1` |

**Addressing notes**

- R2 Serial0/0/1 is a physical Frame Relay interface with `no ip address`. Its address belongs to the point-to-point subinterface Serial0/0/1.1.
- D1 Gi0/1 and Gi0/2, and D2 Fa0/24, Gi0/1, and Gi0/2, are routed ports (`no switchport`). D2 Fa0/24 is a routed port, not a Layer 2 access port.
- Layer 2 switchports have no IP addresses and are not listed.
- S3 uses `ip default-gateway 10.10.10.1` ([28](screenshot/28-switch-running-config-vlan1-default-gateway.png)). The default gateways of S1 and S2 were not captured.
- PC1–PC4 addressing is *pending*. No PC screenshots exist.

### Device Connection Documentation

**1. CDP-confirmed connections**

| Device | Local Interface | Connected Device | Remote Interface | Evidence |
|---|---|---|---|---|
| R2 | GigabitEthernet0/2 | S3 | GigabitEthernet0/1 | [04](screenshot/04-r2-cdp-neighbors-detail.png), [07](screenshot/07-s3-show-cdp-neighbors.png) |

Both ends report the same pairing.

**2. Configuration-based subnet pairings (Layer 3 adjacency only; physical link unverified)**

| Device | Local Interface | Connected Device | Remote Interface | Basis |
|---|---|---|---|---|
| R2 | G0/0 `10.255.255.245/30` | D1 | G0/1 `10.255.255.246/30` | Same /30 subnet |
| R2 | G0/1 `10.255.255.249/30` | D2 | G0/1 `10.255.255.250/30` | Same /30 subnet |
| D1 | G0/2 `10.255.255.254/30` | D2 | G0/2 `10.255.255.253/30` | Same /30 subnet |

Each /30 subnet has exactly two usable host addresses, so each pair of interfaces is addressed for the same point-to-point segment. That is a configuration fact, not proof of a cable between the two ports. Showing both interfaces up/up is not proof either. CDP is disabled on D1 ([10](screenshot/10-d1-cdp-not-enabled.png)), D2 CDP output was not captured, and the topology capture shows no port labels.

**3. Topology observations**

These are taken from the topology view ([01](screenshot/01-network-topology-overview.png)), which shows device links but no interface labels:

- S3 connects to CentralServer.
- D1 and D2 each have links to both S1 and S2 (redundant access-layer uplinks).
- S1 serves PC1 and PC2. S2 serves PC3 and PC4.
- R2 has serial links to the Internet and Intranet clouds.

Connected ports seen on each switch (far ends not identified):

| Device | Connected ports | Evidence |
|---|---|---|
| S3 | Fa0/1, Gig0/1 | [06](screenshot/06-s3-show-interfaces-status.png) |
| D1 | Fa0/23 (VLAN 1), Fa0/24 (trunk, native VLAN 2), Gig0/1, Gig0/2 (routed) | [09](screenshot/09-d1-show-interfaces-status.png) |
| D2 | Fa0/23 (VLAN 1), Fa0/24, Gig0/1, Gig0/2 (routed) | [13](screenshot/13-d2-show-interfaces-status.png) |
| S1 | Fa0/1, Fa0/5, Fa0/23 (VLAN 2), Gig0/1 (trunk) | [18](screenshot/18-s1-show-interfaces-status.png) |
| S2 | Fa0/3, Fa0/4, Fa0/23, Gig0/1 (VLAN 1) | [22](screenshot/22-s2-show-interfaces-status.png) |

Each access switch has two connected ports beyond the two PC ports. This matches the redundant D1/D2 uplinks shown in the topology.

**4. Unverified physical connections**

| Device | Local Interface | Connected Device | Remote Interface | Status |
|---|---|---|---|---|
| R2 | GigabitEthernet0/0 (by subnet) | D1 | GigabitEthernet0/1 (by subnet) | Physical link unverified |
| R2 | GigabitEthernet0/1 (by subnet) | D2 | GigabitEthernet0/1 (by subnet) | Physical link unverified |
| D1 | GigabitEthernet0/2 (by subnet) | D2 | GigabitEthernet0/2 (by subnet) | Physical link unverified |
| D1 | Pending verification | S1 | Pending verification | Pending verification |
| D1 | Pending verification | S2 | Pending verification | Pending verification |
| D2 | Pending verification | S1 | Pending verification | Pending verification |
| D2 | Pending verification (Fa0/24 shares `10.3.0.0/24` with S2) | S2 | Pending verification | Pending verification |
| S1 | Pending verification | PC1 | Pending verification | Pending verification |
| S1 | Pending verification | PC2 | Pending verification | Pending verification |
| S2 | Pending verification | PC3 | Pending verification | Pending verification |
| S2 | Pending verification | PC4 | Pending verification | Pending verification |
| S3 | Pending verification (Fa0/1 is the only other connected port) | CentralServer | FastEthernet0 | Pending verification |
| R2 | Serial0/0/0 or Serial0/0/1.1 | Internet / Intranet | Pending verification | Pending verification |

### Commands Used

| Command | Devices | Purpose |
|---|---|---|
| `enable` | R2 | Enter privileged EXEC mode |
| `show ip interface brief` | R2, S3, D1, D2, S1, S2 | Interface IP addresses and line/protocol status |
| `show interfaces status` | S3, D1, D2, S1, S2 | Switchport connection state, VLAN or `trunk`/`routed` role, duplex, and speed |
| `show running-config` | R2, D1, D2, S1, S2, S3 | Interface addressing, masks, switchport modes, WAN encapsulation, and OSPF configuration |
| `show cdp neighbors` | R2, S3, D1, S1, S2 | Directly connected Cisco neighbors with local and remote ports |
| `show cdp neighbors detail` | R2 | Neighbor management IP, platform, and IOS version |
| `show mac address-table` | D2, S1, S2, S3 | Dynamically learned MAC addresses per port (supporting evidence only) |
| `ipconfig`, `ipconfig /all` | CentralServer | IPv4 address, mask, gateway, DNS server, and MAC address |

Example output from S3, the only CDP-confirmed link:

```text
S3#show cdp neighbors
Device ID    Local Intrfce   Holdtme    Capability   Platform    Port ID
R2           Gig 0/1          156            R       C2900       Gig 0/2
```

### Evidence and Screenshots

- **Screenshot index:** [`screenshot/README.md`](screenshot/README.md) lists all 31 screenshots in capture order.
- **Evidence inventory:** [`docs/evidence/lab2-evidence-inventory.md`](../../../docs/evidence/lab2-evidence-inventory.md) records what each image proves, its verification status, the duplicate comparison, and the missing evidence.
- **Redactions:** three screenshots showed lab credentials. The published copies have only the password values blacked out ([02](screenshot/02-r2-show-ip-interface-brief-redacted.png), [03](screenshot/03-r2-running-config-interfaces-ospf-redacted.png), [23](screenshot/23-switch-running-config-vlan1-and-lines-redacted.png)). The unredacted originals are kept privately outside the repository and are not published.
- **Inferred devices:** screenshots named `switch` ([19](screenshot/19-switch-running-config-trunks-vlan2.png), [23](screenshot/23-switch-running-config-vlan1-and-lines-redacted.png), [28](screenshot/28-switch-running-config-vlan1-default-gateway.png)) show no prompt. Their devices (S1, S2, S3) are identified by unique management IPs and marked *(inferred)*.

### Key Findings

**Routing and Layer 3 design**

- R2, D1, and D2 run OSPF process 1 in area 0. R2 originates a default route (`default-information originate`), D1 redistributes connected routes, and D2 sets Fa0/24 as passive.
- R2 sets `ip ospf priority 255` on Gi0/0 and Gi0/1. D1 Gi0/1 and D2 Gi0/1 use priority 0, which makes them ineligible for DR/BDR. R2 is therefore intended to be the DR on those segments.
- R2 has two WAN links: S0/0/0 uses PPP with PAP authentication, and S0/0/1.1 is a Frame Relay point-to-point subinterface (DLCI 202). Both serial interfaces are passive in OSPF.
- D1 and D2 are multilayer switches with routed /30 interfaces addressed for R2 and for each other.

**Access layer**

- D1 serves `10.2.0.0/24` through SVI Vlan2. D1 Fa0/24 is an 802.1Q trunk with native VLAN 2. S1 manages through Vlan2 `10.2.0.2`, and its Gi0/1 and Gi0/2 are trunks with native VLAN 2. S1 access ports are in VLAN 2.
- D2 serves `10.3.0.0/24` through routed port Fa0/24, not an SVI. S2 manages through Vlan1 `10.3.0.2`, and all its ports are in VLAN 1.
- CDP returns no neighbors on S1 and S2, and is disabled on D1. CDP therefore confirms only one link: R2 ↔ S3.

**Supporting Layer 2 observations (not used as confirmation)**

- D1's Vlan2 MAC `00d0.ba19.0601` is learned on S1 Gig0/1 and on D2 Fa0/23 ([20](screenshot/20-s1-show-mac-address-table.png), [15](screenshot/15-d2-show-mac-address-table.png)). This suggests S1 Gig0/1 leads toward D1 *(inferred)*.
- S1 Gig0/1 learns `000c.8530.5318` and S2 Fa0/23 learns `000c.8530.5317`. These consecutive addresses suggest two ports on the same device *(inferred)*, but that device was not identified.
- S3 learns `0001.969a.1d03` on Gi0/1, the R2-facing port confirmed by CDP. It is likely R2 Gi0/2's MAC *(inferred)*.

### Known Limitations and Pending Verification

**Evidence quality**

- All 31 screenshots were opened and checked. All are readable.
- Addressing values were checked against both `show ip interface brief` and `show running-config` where both were captured.
- Screenshots 19, 23, and 28 show no device prompt. Their devices are identified by management IP *(inferred)*.
- Screenshots 26, 27, and 30 are second captures of 05, 06, and 07. Their SHA-256 hashes and image sizes differ, so all six are kept.
- Lab credentials are redacted in the published images and are not transcribed here, following the repository's documentation standard.

**Pending verification**

- Physical port mappings for every link except R2 Gi0/2 ↔ S3 Gi0/1. See [Unverified physical connections](#device-connection-documentation).
- Which R2 serial link connects to the Internet cloud and which to the Intranet cloud.
- PC1–PC4 IP configuration.
- Routing state (`show ip route`, `show ip ospf neighbor`) was not captured.
- The official activity instructions were not captured, so the required documentation tables are unconfirmed.

**Evidence needed to close the gaps:** D2 `show cdp neighbors`, D1 `show mac address-table`, PC1–PC4 `ipconfig`, and a topology capture with port labels shown (or link hover details).

### Completion Status

**Status: In Progress**

| Area | State |
|---|---|
| Documentation preparation | Complete. Addressing, connections, commands, evidence index, and inventory are written from the available evidence. |
| Technical verification | Incomplete. Only one physical link is confirmed, and the PC addressing and most port mappings are unverified. |
| Activity file distribution | Decided: the `.pka` is not published (see [Packet Tracer Activity File Availability](#packet-tracer-activity-file-availability)). The hash discrepancy is unresolved. |
| Remaining work | Capture the evidence listed under [Known Limitations and Pending Verification](#known-limitations-and-pending-verification), update the connection tables, and confirm the source file hash. |

### Packet Tracer Activity File Availability

The Packet Tracer activity file (`4.1.2.9 Packet Tracer - Documenting the Network.pka`) is **not included in this public repository**.

- The activity is distributed by Cisco Networking Academy as course material. This repository has no evidence of permission to redistribute it, so `*.pka` and `*.pkt` files are excluded by `.gitignore`.
- To run the lab, obtain the activity through an authorized source, such as your Cisco Networking Academy course.
- A local copy is kept in `source/` for the author's reference only. `source/.gitkeep` keeps the folder in Git.

**Source file hash: unresolved, pending user confirmation**

Two SHA-256 values exist for the local `.pka`, and neither can be independently verified as the original.

| Source | SHA-256 |
|---|---|
| Value recorded in an earlier version of this README | `3f1248e0b47fbd29b5e1d088eafa2503bb25f0c72014681f1e5d20d7664ed9cb` |
| Local file in `source/` (re-measured 2026-11-15, unchanged during documentation work) | `d05f464bb811d214f7f93c257684f9f30f610077af7fe6ccf0822e8d00146bc3` |

- No Git history, backup, or other local copy of this file was found.
- The topology screenshot's title bar shows the activity open from an earlier path (`ccna2-routing-switching\4.1.2.9 Packet Tracer - Documenting the Network\source\`). That suggests the file was opened in Packet Tracer before it reached its current location. Whether it was re-saved is unknown.
- To resolve: obtain a fresh copy of the activity through Cisco Networking Academy and compare its SHA-256 with both values.

### References

- Cisco Networking Academy Packet Tracer activity 4.1.2.9 – Documenting the Network
