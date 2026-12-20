# 8.3.1.2 – Skills Integration Challenge

**Lab ID:** 8.3.1.2\
**Course:** CCNA 2 – Routing and Switching Essentials\
**Category:** DHCP and NAT\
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

This challenge combines VLANs, trunks, router-on-a-stick inter-VLAN routing and DHCPv4. Four PCs sit in four VLANs on switch S2. R1 (Cisco 2911) routes between the VLANs over one physical link, leases addresses to all four VLANs, and is itself a DHCP client of the ISP.

Only S2, R1 and the PCs needed configuration; S1 and S3 were already prepared. Every PC received an address from the pool of its own VLAN, all PCs can reach each other and `www.cisco.pka`, and the activity scored **100/100** (section 9).

The activity instructions in this `.pka` are in Spanish.

## 2. Objectives

From the scenario (**Instructions**): configure VLANs, trunks, a DHCP server, DHCP relay agents and a router as a DHCP client. The requirements themselves do not ask for a relay; see section 11.

![Activity instructions](screenshot/02-activity-instructions.png)

*02 – The activity instructions window (Spanish): title, start of the addressing table, and `Completion: 0/100` in the starting state.*

## 3. Network Topology

Topology view (**Verified**): [`01-network-topology.png`](screenshot/01-network-topology.png)

```text
                        R1 G0/1 ───── ISP ──┬── www.cisco.pka 209.165.201.10
                        │ G0/0              └── DNS server    209.165.201.14
                        │ (802.1Q)
      S3 ══ F0/3, F0/4 ══ S1
       ╲╲               ╱╱
   F0/1, F0/2      F0/1, F0/2
         ╲╲           ╱╱
      F0/3, F0/4   F0/1, F0/2
              ╲╲ ╱╱
                S2
     F0/5 │ F0/12 │ F0/15 │ F0/20
         PC1     PC2     PC3     PC4
       VLAN 10 VLAN 20 VLAN 30 VLAN 40
```

| Link | Endpoint A | Endpoint B | Evidence |
|---|---|---|---|
| Trunk to the router | R1 G0/0 | S1 G0/1 | **Verified** [01](screenshot/01-network-topology.png) |
| Trunks | S2 F0/1, F0/2 | S1 F0/1, F0/2 | **Verified** [01](screenshot/01-network-topology.png); ports **Read** |
| Trunks | S2 F0/3, F0/4 | S3 F0/1, F0/2 | **Verified** [01](screenshot/01-network-topology.png); ports **Read** |
| Trunks | S1 F0/3, F0/4 | S3 F0/3, F0/4 | **Verified** [01](screenshot/01-network-topology.png); ports **Read** |
| Access | S2 F0/5, F0/12, F0/15, F0/20 | PC1, PC2, PC3, PC4 | **Verified** [01](screenshot/01-network-topology.png); ports **Read** |
| WAN | R1 G0/1 | ISP G0/0, through a switch inside the ISP cloud | **Read** |

![Network topology](screenshot/01-network-topology.png)

*01 – Topology before configuration: the S1–S2–S3 switch triangle with double links, R1 above, the ISP cloud and both servers on the right. The R1–ISP link is red because G0/1 is still shut down.*

## 4. Addressing and VLAN Tables

### Addressing (**Instructions**, with the DHCP results added)

| Device | Interface | IPv4 Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| R1 | G0/0.10 | 172.31.10.1 | 255.255.255.224 | N/A |
| R1 | G0/0.20 | 172.31.20.1 | 255.255.255.240 | N/A |
| R1 | G0/0.30 | 172.31.30.1 | 255.255.255.128 | N/A |
| R1 | G0/0.40 | 172.31.40.1 | 255.255.255.192 | N/A |
| R1 | G0/1 | DHCP → 209.165.200.227 (**Verified** [08](screenshot/08-r1-g01-dhcp-client-and-routes.png)) | 255.255.255.224 | N/A |
| PC1 | NIC | DHCP → 172.31.10.12 | 255.255.255.224 | 172.31.10.1 |
| PC2 | NIC | DHCP → 172.31.20.12 | 255.255.255.240 | 172.31.20.1 |
| PC3 | NIC | DHCP → 172.31.30.12 | 255.255.255.128 | 172.31.30.1 |
| PC4 | NIC | DHCP → 172.31.40.11 | 255.255.255.192 | 172.31.40.1 |

PC values: **Verified** [10](screenshot/10-pc1-pc4-ipconfig-all.png).

### VLAN port assignments and DHCP pools (**Instructions**)

| S2 ports | VLAN | Name used | Name in the instructions | DHCP pool | Network |
|---|---|---|---|---|---|
| F0/5 – F0/9 | 10 | `Sales` | Sales | `VLAN_10` | 172.31.10.0/27 |
| F0/10 – F0/14 | 20 | `Production` | Producción | `VLAN_20` | 172.31.20.0/28 |
| F0/15 – F0/19 | 30 | `Marketing` | Marketing | `VLAN_30` | 172.31.30.0/25 |
| F0/20 – F0/24 | 40 | `HR` | RR. HH. | `VLAN_40` | 172.31.40.0/26 |

**VLAN names:** the instructions translate two names into Spanish. The English names were used because S1 and S3 already have them configured (**Read**), and the activity graded them as correct.

## 5. Requirements → Commands

| # | Device | Requirement (**Instructions**) | Commands | Evidence |
|---|---|---|---|---|
| 1 | S2 | Create the four VLANs with exact names | `vlan 10` / `name Sales` … | [03](screenshot/03-s2-vlans-trunks-access-ports.png), [04](screenshot/04-s2-show-vlan-brief.png) |
| 2 | S2 | Configure ports for trunking | `interface range F0/1 - 4`, `switchport mode trunk` | [03](screenshot/03-s2-vlans-trunks-access-ports.png), [05](screenshot/05-s2-show-interfaces-trunk.png) |
| 3 | S2 | All non-trunk ports are access ports, assigned to their VLANs | `switchport mode access`, `switchport access vlan …` | [03](screenshot/03-s2-vlans-trunks-access-ports.png), [04](screenshot/04-s2-show-vlan-brief.png) |
| 4 | R1 | Route between VLANs; subinterface number = VLAN number | `interface G0/0.10`, `encapsulation dot1Q 10`, `ip address …` | [06](screenshot/06-r1-subinterfaces.png) |
| 5 | R1 | Do not lease the first 10 addresses of each pool | `ip dhcp excluded-address …` | [07](screenshot/07-r1-excluded-addresses-and-pools.png) |
| 6 | R1 | One pool per VLAN with network, gateway and DNS 209.165.201.14 | `ip dhcp pool VLAN_10`, `network`, `default-router`, `dns-server` | [07](screenshot/07-r1-excluded-addresses-and-pools.png) |
| 7 | R1 | Get an address from the ISP by DHCP | `interface G0/1`, `ip address dhcp` | [08](screenshot/08-r1-g01-dhcp-client-and-routes.png) |
| 8 | PCs | Each PC has an address from the correct pool | IP Configuration → DHCP | [10](screenshot/10-pc1-pc4-ipconfig-all.png) |
| 9 | All | All devices can ping each other and `www.cisco.pka` | `ping` from each PC | [11](screenshot/11-final-pings-pc1-pc4.png) |

## 6. Configuration – S2

**Verified**, [03](screenshot/03-s2-vlans-trunks-access-ports.png)

```cisco
S2# configure terminal
S2(config)# vlan 10
S2(config-vlan)# name Sales
S2(config-vlan)# vlan 20
S2(config-vlan)# name Production
S2(config-vlan)# vlan 30
S2(config-vlan)# name Marketing
S2(config-vlan)# vlan 40
S2(config-vlan)# name HR
S2(config-vlan)# exit
S2(config)# interface range FastEthernet0/1 - 4
S2(config-if-range)# switchport mode trunk
S2(config-if-range)# interface range FastEthernet0/5 - 9
S2(config-if-range)# switchport mode access
S2(config-if-range)# switchport access vlan 10
S2(config-if-range)# interface range FastEthernet0/10 - 14
S2(config-if-range)# switchport mode access
S2(config-if-range)# switchport access vlan 20
S2(config-if-range)# interface range FastEthernet0/15 - 19
S2(config-if-range)# switchport mode access
S2(config-if-range)# switchport access vlan 30
S2(config-if-range)# interface range FastEthernet0/20 - 24
S2(config-if-range)# switchport mode access
S2(config-if-range)# switchport access vlan 40
S2(config-if-range)# interface range GigabitEthernet0/1 - 2
S2(config-if-range)# switchport mode access
S2(config-if-range)# end
```

G0/1 and G0/2 are unused. They were set to access mode because the instructions ask for it on every non-trunk port, and they stay in VLAN 1.

![S2 configuration](screenshot/03-s2-vlans-trunks-access-ports.png)

*03 – S2: the VLANs, the trunk range F0/1 – 4 and the access ranges. F0/3 and F0/4 briefly went down and up when they became static trunks.*

## 7. Configuration – R1

### Subinterfaces (**Verified**, [06](screenshot/06-r1-subinterfaces.png))

```cisco
R1# configure terminal
R1(config)# interface GigabitEthernet0/0
R1(config-if)# no shutdown
R1(config-if)# interface GigabitEthernet0/0.10
R1(config-subif)# encapsulation dot1Q 10
R1(config-subif)# ip address 172.31.10.1 255.255.255.224
R1(config-subif)# interface GigabitEthernet0/0.20
R1(config-subif)# encapsulation dot1Q 20
R1(config-subif)# ip address 172.31.20.1 255.255.255.240
R1(config-subif)# interface GigabitEthernet0/0.30
R1(config-subif)# encapsulation dot1Q 30
R1(config-subif)# ip address 172.31.30.1 255.255.255.128
R1(config-subif)# interface GigabitEthernet0/0.40
R1(config-subif)# encapsulation dot1Q 40
R1(config-subif)# ip address 172.31.40.1 255.255.255.192
R1(config-subif)# end
```

![R1 subinterfaces](screenshot/06-r1-subinterfaces.png)

*06 – R1: the four subinterfaces and `show ip interface brief` with all of them up/up. G0/1 is not configured yet.*

### DHCP server (**Verified**, [07](screenshot/07-r1-excluded-addresses-and-pools.png))

```cisco
R1# configure terminal
R1(config)# ip dhcp excluded-address 172.31.10.1 172.31.10.10
R1(config)# ip dhcp excluded-address 172.31.20.1 172.31.20.10
R1(config)# ip dhcp excluded-address 172.31.30.1 172.31.30.10
R1(config)# ip dhcp excluded-address 172.31.40.1 172.31.40.10
R1(config)# ip dhcp pool VLAN_10
R1(dhcp-config)# network 172.31.10.0 255.255.255.224
R1(dhcp-config)# default-router 172.31.10.1
R1(dhcp-config)# dns-server 209.165.201.14
R1(dhcp-config)# ip dhcp pool VLAN_20
R1(dhcp-config)# network 172.31.20.0 255.255.255.240
R1(dhcp-config)# default-router 172.31.20.1
R1(dhcp-config)# dns-server 209.165.201.14
R1(dhcp-config)# ip dhcp pool VLAN_30
R1(dhcp-config)# network 172.31.30.0 255.255.255.128
R1(dhcp-config)# default-router 172.31.30.1
R1(dhcp-config)# dns-server 209.165.201.14
R1(dhcp-config)# ip dhcp pool VLAN_40
R1(dhcp-config)# network 172.31.40.0 255.255.255.192
R1(dhcp-config)# default-router 172.31.40.1
R1(dhcp-config)# dns-server 209.165.201.14
R1(dhcp-config)# end
```

![R1 DHCP server](screenshot/07-r1-excluded-addresses-and-pools.png)

*07 – R1: the four exclusions and four pools, then `show running-config | section dhcp`.*

### DHCP client toward the ISP (**Verified**, [08](screenshot/08-r1-g01-dhcp-client-and-routes.png))

```cisco
R1# configure terminal
R1(config)# interface GigabitEthernet0/1
R1(config-if)# ip address dhcp
R1(config-if)# no shutdown
R1(config-if)# end
```

The default route `ip route 0.0.0.0 0.0.0.0 GigabitEthernet0/1` was already in the starting configuration (**Read**) and was not changed.

PC1 – PC4 were then switched to **DHCP** in Desktop > IP Configuration.

### Save the configuration

```cisco
S2# copy running-config startup-config
R1# copy running-config startup-config
```

Both returned `[OK]` (**Read**).

## 8. Verification

| # | Check | Result | Evidence |
|---|---|---|---|
| 1 | VLAN names and ports on S2 | ✅ VLANs 10, 20, 30, 40 active, five ports each | **Verified** [04](screenshot/04-s2-show-vlan-brief.png) |
| 2 | Trunks on S2 | ✅ F0/1 – F0/4 mode `on`, `trunking`, VLANs 1,10,20,30,40 active | **Verified** [05](screenshot/05-s2-show-interfaces-trunk.png) |
| 3 | R1 subinterfaces | ✅ All four up/up | **Verified** [06](screenshot/06-r1-subinterfaces.png) |
| 4 | R1 G0/1 lease | ✅ 209.165.200.227, method `DHCP`, up/up | **Verified** [08](screenshot/08-r1-g01-dhcp-client-and-routes.png) |
| 5 | R1 routing table | ✅ Four connected VLAN networks and the default route via G0/1 | **Verified** [08](screenshot/08-r1-g01-dhcp-client-and-routes.png) |
| 6 | DHCP bindings | ✅ One lease in each pool | **Verified** [09](screenshot/09-r1-dhcp-binding-and-pools.png) |
| 7 | PC address, mask, gateway, DNS | ✅ Correct for the VLAN of each PC | **Verified** [10](screenshot/10-pc1-pc4-ipconfig-all.png) |
| 8 | Every PC → the other three PCs | ✅ 4/4 | **Verified** [11](screenshot/11-final-pings-pc1-pc4.png) |
| 9 | Every PC → DNS server 209.165.201.14 | ✅ 4/4 | **Verified** [11](screenshot/11-final-pings-pc1-pc4.png) |
| 10 | Every PC → `www.cisco.pka` by name | ✅ 4/4, resolved to 209.165.201.10 | **Verified** [11](screenshot/11-final-pings-pc1-pc4.png) |
| 11 | Every PC → its gateway and R1 G0/1 | ✅ 4/4 | **Read** |

In the first round, some pings lost one to three packets, most likely while ARP was resolved. The final round in [11](screenshot/11-final-pings-pc1-pc4.png) was 4/4 everywhere.

### S2 VLANs and trunks

![S2 show vlan brief](screenshot/04-s2-show-vlan-brief.png)

*04 – S2 `show vlan brief`: the four VLANs with their ports. The trunk ports F0/1 – F0/4 are not listed, because they do not belong to a single VLAN.*

![S2 show interfaces trunk](screenshot/05-s2-show-interfaces-trunk.png)

*05 – S2 `show interfaces trunk`: F0/1 – F0/4 trunking with 802.1Q and native VLAN 1.*

### R1 client address, routes and leases

![R1 G0/1 and routes](screenshot/08-r1-g01-dhcp-client-and-routes.png)

*08 – R1: `ip address dhcp` on G0/1, the `%DHCP-6-ADDRESS_ASSIGN` message, `show ip interface brief` and `show ip route`.*

```text
R1#show ip dhcp binding
IP address       Client-ID/              Lease expiration        Type
                 Hardware address
172.31.10.12     0000.0C92.D758           --                     Automatic
172.31.20.12     0060.706D.2129           --                     Automatic
172.31.30.12     0030.F21A.5348           --                     Automatic
172.31.40.11     0002.1730.4277           --                     Automatic
```

The hardware addresses match the physical addresses of PC1 – PC4 in [10](screenshot/10-pc1-pc4-ipconfig-all.png).

![R1 bindings and pools](screenshot/09-r1-dhcp-binding-and-pools.png)

*09 – R1: `show ip dhcp binding` with the four PCs and `show ip dhcp pool` with one lease in each pool.*

### PCs

![PC1 to PC4 ipconfig](screenshot/10-pc1-pc4-ipconfig-all.png)

*10 – Composite of PC1 – PC4: `ipconfig /all` with the leased address, mask, gateway, DHCP server and DNS server.*

![Final pings](screenshot/11-final-pings-pc1-pc4.png)

*11 – Composite of PC1 – PC4: the DNS server, the other three PCs and `www.cisco.pka` all reply 4/4.*

## 9. Activity Results

**Verified**, [12](screenshot/12-check-results.png):

| Component | Items | Score |
|---|---|---|
| DHCPv4 Client Configuration | 24/24 | 27/27 |
| DHCPv4 Server Configuration | 24/24 | 44/44 |
| Inter-VLAN Routing Configuration | 13/13 | 13/13 |
| Switchport Access Configuration | 4/4 | 4/4 |
| Trunk Configuration | 4/4 | 4/4 |
| VLAN Configuration | 8/8 | 8/8 |
| **Total** | **77/77** | **100/100** |

The Completion counter rose as each part was finished (**Read**): 16 after S2, 29 after the R1 subinterfaces, 73 after the DHCP server, and 100 after R1 G0/1 and the PCs.

![Check Results](screenshot/12-check-results.png)

*12 – Check Results, Assessment Items: score 100/100, 77/77 items correct.*

## 10. Key Concepts Learned

- **VLANs.** A VLAN splits one switch into separate broadcast domains. PC1 – PC4 share S2 but cannot reach each other directly; traffic between them must be routed.
- **Access and trunk ports.** An access port carries one VLAN for an end device. A trunk carries many VLANs between switches or to a router, with an 802.1Q tag that identifies the VLAN of each frame. Frames of the native VLAN (here 1) are sent untagged.
- **VLANs are local to each switch here.** S1 and S3 use VTP transparent mode (**Read**), so the VLANs had to be created on S2 by hand.
- **Router-on-a-stick.** One physical interface serves all VLANs through subinterfaces. `encapsulation dot1Q <vlan>` links the subinterface to the VLAN; the number after the dot is only a label, but matching it to the VLAN keeps the configuration readable. `no shutdown` is needed on the physical interface.
- **How R1 picks the pool.** A Discover that arrives tagged with VLAN 10 enters G0/0.10 (172.31.10.1). R1 uses the pool whose `network` contains that address, `VLAN_10`.
- **Why no relay is needed.** `ip helper-address` is for a DHCP server on another network. R1 has an interface in every VLAN, so it receives each broadcast directly.
- **Excluded addresses and small subnets.** The exclusions take the same 10 addresses from every pool, whatever its size. VLAN 20 is a /28 with 14 usable addresses, so only .11 – .14 can be leased: four clients at most.
- **Subnet sizes.** Each VLAN has its own mask: /25 (126 hosts), /26 (62), /27 (30) and /28 (14). The mask must be the same on the subinterface and in the pool.
- **Server and client on one router.** R1 leases addresses on G0/0.x and gets its own G0/1 address from the ISP. The Method column of `show ip interface brief` shows `manual` for the first and `DHCP` for the second.

## 11. Limitations

- The instructions print the subinterfaces with a comma ("G0/0,10"); this means G0/0.10.
- The instructions do not name the trunk ports. F0/1 – F0/4 were used because they are S2's links to S1 and S3.
- The scenario mentions DHCP relay agents, but no requirement asks for one and R1 is directly connected to every VLAN, so `ip helper-address` was not configured.
- PC1, PC2 and PC3 received .12 and PC4 received .11. All addresses are outside the excluded ranges and come from the correct pools.
- `show ip dhcp pool` in Packet Tracer reports 4 excluded addresses per pool, not the 10 that are excluded in each network. The running configuration in screenshot 07 shows the actual ranges.
- Screenshots 10 and 11 are composites of four Command Prompt windows; each window is an unedited capture, cropped at the bottom. Screenshot 01 is cropped to the topology, where some labels overlap in the original activity.

## 12. Screenshots / Evidence

| # | File | Shows |
|---|---|---|
| 01 | [`01-network-topology.png`](screenshot/01-network-topology.png) | Topology before configuration |
| 02 | [`02-activity-instructions.png`](screenshot/02-activity-instructions.png) | Activity instructions, `Completion: 0/100` |
| 03 | [`03-s2-vlans-trunks-access-ports.png`](screenshot/03-s2-vlans-trunks-access-ports.png) | S2 VLANs, trunks and access ports |
| 04 | [`04-s2-show-vlan-brief.png`](screenshot/04-s2-show-vlan-brief.png) | S2 VLAN table |
| 05 | [`05-s2-show-interfaces-trunk.png`](screenshot/05-s2-show-interfaces-trunk.png) | S2 trunks |
| 06 | [`06-r1-subinterfaces.png`](screenshot/06-r1-subinterfaces.png) | R1 subinterfaces |
| 07 | [`07-r1-excluded-addresses-and-pools.png`](screenshot/07-r1-excluded-addresses-and-pools.png) | R1 exclusions and pools |
| 08 | [`08-r1-g01-dhcp-client-and-routes.png`](screenshot/08-r1-g01-dhcp-client-and-routes.png) | R1 G0/1 as DHCP client, routing table |
| 09 | [`09-r1-dhcp-binding-and-pools.png`](screenshot/09-r1-dhcp-binding-and-pools.png) | R1 bindings and pool usage |
| 10 | [`10-pc1-pc4-ipconfig-all.png`](screenshot/10-pc1-pc4-ipconfig-all.png) | Composite: leases on PC1 – PC4 |
| 11 | [`11-final-pings-pc1-pc4.png`](screenshot/11-final-pings-pc1-pc4.png) | Composite: final pings from PC1 – PC4 |
| 12 | [`12-check-results.png`](screenshot/12-check-results.png) | Check Results 100/100 |

## 13. References

- Cisco Networking Academy Packet Tracer activity 8.3.1.2 – Skills Integration Challenge

## 14. Lab Files

| Path | Contents |
|---|---|
| `source/` | Local copy of the Cisco activity file `8.3.1.2 Packet Tracer - Skills Integration Challenge.pka`, saved with the configuration applied. It is not published: `.pka` files are excluded by `.gitignore`, and redistribution permission has not been established. Obtain the activity through your Cisco Networking Academy course. |
| [`screenshot/`](screenshot/) | 12 Packet Tracer screenshots |

SHA-256 of the local `.pka`, recorded 2026-12-20 after the lab was performed (it may differ from the originally distributed file):

```text
359a5a45ca615e888c2e8d24db29e65a464ca56aa71fdb795dfa75a2c9305111
```
