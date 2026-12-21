# 9.2.3.6 – Implementing Static and Dynamic NAT

**Lab ID:** 9.2.3.6\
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

The three inside LANs (192.168.10.0/24, 192.168.20.0/24 and 192.168.30.0/24) use private addresses, so they cannot reach the Internet, and the Internet cannot reach the web server local.pka. In this lab, the edge router R2 runs two kinds of NAT at the same time:

- **Dynamic NAT with PAT (overload)**: every inside host shares one public address, 209.165.202.129.
- **Static NAT**: local.pka (192.168.20.254) always appears as 209.165.202.130, so outside hosts can reach it.

After the configuration, PC1 and PC3 could open cisco.pka's web page, and PC4 on the Internet could open local.pka's web page. The activity scored **8/8** items (section 9). Its instructions are in Spanish.

## 2. Objectives

From the activity (**Verified** [02](screenshot/02-activity-instructions.png)):

1. Configure dynamic NAT with PAT.
2. Configure static NAT.
3. Verify the NAT implementation.

![Activity instructions](screenshot/02-activity-instructions.png)

*02 – The activity instructions window (Spanish), captured before the configuration with `Completion: 0/8`.*

## 3. Network Topology

Topology view (**Verified**): [`01-network-topology.png`](screenshot/01-network-topology.png)

```text
                       192.168.20.0/24
 local.pka ── S2 ── Fa0/0 R2 S0/1/0 ── 209.165.200.224/27 ── ISP (Internet) ── PC4       209.165.201.14
 .254                    │      │                                         └─ cisco.pka 209.165.201.30
               S0/0/0 ───┘      └─── S0/0/1
            10.1.1.0/30                 10.2.2.0/30
                R1                          R3
 PC1 ── S1 ── Fa0/0                         Fa0/0 ── S3 ── PC3
 192.168.10.0/24                            192.168.30.0/24

               INSIDE (3 interfaces on R2)  │  OUTSIDE (S0/1/0)
```

| Link | Endpoint A | Endpoint B | Evidence |
|---|---|---|---|
| R1 – R2 serial | R1 S0/0/0 | R2 S0/0/0 | **Verified** [01](screenshot/01-network-topology.png); ports **Read** |
| R2 – R3 serial | R2 S0/0/1 | R3 S0/0/1 | **Verified** [01](screenshot/01-network-topology.png); ports **Read** |
| R2 – ISP serial | R2 S0/1/0 | ISP S0/0/0 (inside the Internet cloud) | **Verified** [01](screenshot/01-network-topology.png); ports **Read** |
| LAN 192.168.20.0/24 | R2 Fa0/0 | S2 Fa0/1 → local.pka | **Verified** [01](screenshot/01-network-topology.png); ports **Read** |
| LAN 192.168.10.0/24 | R1 Fa0/0 | S1 Fa0/1 → PC1 | **Verified** [01](screenshot/01-network-topology.png); ports **Read** |
| LAN 192.168.30.0/24 | R3 Fa0/0 | S3 Fa0/1 → PC3 | **Verified** [01](screenshot/01-network-topology.png); ports **Read** |

![Network topology](screenshot/01-network-topology.png)

*01 – Topology. R2 connects the three inside networks to the Internet. The note above local.pka reads "Inside: 192.168.20.254 / Outside: 209.165…"; the rest of the outside address is hidden by another label in the original activity.*

## 4. Addressing Table

| Device | Interface | IPv4 address | Default gateway | Evidence |
|---|---|---|---|---|
| R1 | Fa0/0 | 192.168.10.1/24 | N/A | **Read** |
| R1 | S0/0/0 | 10.1.1.1/30 | N/A | **Read** |
| R2 | Fa0/0 | 192.168.20.1/24 | N/A | **Read** |
| R2 | S0/0/0 | 10.1.1.2/30 | N/A | **Verified** [04](screenshot/04-r2-before-nat-running-config-and-translations.png) |
| R2 | S0/0/1 | 10.2.2.1/30 | N/A | **Verified** [04](screenshot/04-r2-before-nat-running-config-and-translations.png) |
| R2 | S0/1/0 | 209.165.200.225/27 | N/A | **Verified** [04](screenshot/04-r2-before-nat-running-config-and-translations.png) |
| R3 | Fa0/0 | 192.168.30.1/24 | N/A | **Read** |
| R3 | S0/0/1 | 10.2.2.2/30 | N/A | **Read** |
| ISP | S0/0/0 | 209.165.200.226/27 | N/A | **Read** |
| ISP | Fa0/0 | 209.165.201.1/28 | N/A | **Read** |
| ISP | Fa0/1 | 209.165.201.17/28 | N/A | **Read** |
| PC1 | NIC | 192.168.10.10/24 | 192.168.10.1 | Address **Verified** [06](screenshot/06-r2-nat-translations-static-and-pat.png); mask and gateway **Read** |
| PC3 | NIC | 192.168.30.10/24 | 192.168.30.1 | Address **Verified** [06](screenshot/06-r2-nat-translations-static-and-pat.png); mask and gateway **Read** |
| local.pka | NIC | 192.168.20.254/24 | 192.168.20.1 | Address **Verified** [01](screenshot/01-network-topology.png); mask and gateway **Read** |
| PC4 | NIC | 209.165.201.14/28 | 209.165.201.1 | Address **Verified** [06](screenshot/06-r2-nat-translations-static-and-pat.png); mask and gateway **Read** |
| cisco.pka | NIC | 209.165.201.30/28 | 209.165.201.17 | Address **Verified** [08](screenshot/08-after-nat-inside-hosts-ping-and-web-pc1-pc3.png); mask and gateway **Read** |

NAT values:

| Item | Value | Source |
|---|---|---|
| ACL | Standard named ACL `R2NAT`; permits, in order, 192.168.10.0/24, 192.168.20.0/24, 192.168.30.0/24 | **Instructions** |
| Pool | `R2POOL`, the first address of 209.165.202.128/30: 209.165.202.129, netmask 255.255.255.252 | **Instructions** |
| PAT | Enabled (`overload`) | **Instructions** ("habilitar PAT") |
| Static NAT | local.pka 192.168.20.254 ↔ 209.165.202.130, the second address of the /30 | **Instructions**; DNS answer **Verified** [09](screenshot/09-outside-pc4-to-local-pka-static-nat.png) |
| Inside interfaces | Fa0/0, S0/0/0, S0/0/1 | **Inferred** from the topology: every R2 interface that faces a private network |
| Outside interface | S0/1/0 | **Inferred** from the topology: the link to the ISP |

The /30 has only two usable addresses, .129 and .130 (.128 is the network address and .131 the broadcast address). The instructions give .129 to the pool and keep .130 for the static mapping. So the pool really holds **one** address, and PAT is what lets all inside hosts share it.

## 5. Starting State – Before NAT

| Test | Result | Evidence |
|---|---|---|
| PC1 and PC3 open `http://cisco.pka` | `Request Timeout` | **Verified** [03](screenshot/03-before-nat-web-tests-pc1-pc3-pc4.png) |
| PC4 opens `http://local.pka` | `Request Timeout` | **Verified** [03](screenshot/03-before-nat-web-tests-pc1-pc3-pc4.png) |
| `show ip nat translations` / `show ip nat statistics` on R2 | No output | **Verified** [04](screenshot/04-r2-before-nat-running-config-and-translations.png) |
| R2 running-config | No NAT commands | **Verified** [04](screenshot/04-r2-before-nat-running-config-and-translations.png) |

The routing was already in place: R2 has a default route to S0/1/0 and learns 192.168.10.0/24 and 192.168.30.0/24 by RIP, and ISP has a static route for 209.165.202.128/27 towards R2 (**Read**). ISP has no route to the private networks, so replies to the inside hosts were lost, and nothing on R2 owned 209.165.202.130 yet.

![Web tests before NAT](screenshot/03-before-nat-web-tests-pc1-pc3-pc4.png)

*03 – Composite: the browsers of PC1, PC3 and PC4 before NAT.*

![R2 before NAT](screenshot/04-r2-before-nat-running-config-and-translations.png)

*04 – R2 before NAT: the end of the running configuration with no NAT commands, and empty output for the two NAT commands.*

## 6. Configuration on R2

### Part 1 – Dynamic NAT with PAT

| Step (**Instructions**) | Command on R2 |
|---|---|
| 1. Named standard ACL R2NAT permits the three private networks, in order | `ip access-list standard R2NAT` + three `permit` lines |
| 2. Pool R2POOL with the first address of 209.165.202.128/30 | `ip nat pool R2POOL 209.165.202.129 209.165.202.129 netmask 255.255.255.252` |
| 3. Associate the ACL with the pool and enable PAT | `ip nat inside source list R2NAT pool R2POOL overload` |
| 4. Configure the NAT interfaces | `ip nat inside` on Fa0/0, S0/0/0, S0/0/1; `ip nat outside` on S0/1/0 |

### Part 2 – Static NAT

| Step (**Instructions**) | Command on R2 |
|---|---|
| Map local.pka's inside address to its outside address | `ip nat inside source static 192.168.20.254 209.165.202.130` |

**Verified**, [05](screenshot/05-r2-static-and-dynamic-nat-configuration.png)

```cisco
R2# configure terminal
R2(config)# ip access-list standard R2NAT
R2(config-std-nacl)# permit 192.168.10.0 0.0.0.255
R2(config-std-nacl)# permit 192.168.20.0 0.0.0.255
R2(config-std-nacl)# permit 192.168.30.0 0.0.0.255
R2(config-std-nacl)# exit
R2(config)# ip nat pool R2POOL 209.165.202.129 209.165.202.129 netmask 255.255.255.252
R2(config)# ip nat inside source list R2NAT pool R2POOL overload
R2(config)# ip nat inside source static 192.168.20.254 209.165.202.130
R2(config)# interface FastEthernet0/0
R2(config-if)# ip nat inside
R2(config-if)# interface Serial0/0/0
R2(config-if)# ip nat inside
R2(config-if)# interface Serial0/0/1
R2(config-if)# ip nat inside
R2(config-if)# interface Serial0/1/0
R2(config-if)# ip nat outside
R2(config-if)# end
R2# copy running-config startup-config
```

![R2 static and dynamic NAT configuration](screenshot/05-r2-static-and-dynamic-nat-configuration.png)

*05 – R2: the configuration commands, `show access-lists` and the NAT lines of the running configuration.*

Every line was accepted, and `copy running-config startup-config` returned `[OK]` (**Read**).

All three LAN-facing interfaces need `ip nat inside`. Traffic from PC1 enters R2 on S0/0/0 and traffic from PC3 on S0/0/1, so without those two commands their packets would leave untranslated even though the ACL permits them.

## 7. Part 3 – Verify the NAT Implementation

| # | Check | Result | Evidence |
|---|---|---|---|
| 1 | PC1 pings cisco.pka (209.165.201.30) | ✅ 4/4 | **Verified** [08](screenshot/08-after-nat-inside-hosts-ping-and-web-pc1-pc3.png) |
| 2 | PC3 pings cisco.pka | ✅ 4/4 | **Verified** [08](screenshot/08-after-nat-inside-hosts-ping-and-web-pc1-pc3.png) |
| 3 | PC1 opens `http://cisco.pka` (instructions 1a) | ✅ "Cisco.pka" page | **Verified** [08](screenshot/08-after-nat-inside-hosts-ping-and-web-pc1-pc3.png) |
| 4 | PC3 opens `http://cisco.pka` (instructions 1a) | ✅ "Cisco.pka" page | **Verified** [08](screenshot/08-after-nat-inside-hosts-ping-and-web-pc1-pc3.png) |
| 5 | PC4 opens `http://local.pka` (instructions 1b) | ✅ "local.pka" page | **Verified** [09](screenshot/09-outside-pc4-to-local-pka-static-nat.png) |
| 6 | PC4 resolves local.pka | ✅ 209.165.202.130 (DNS server 209.165.201.30) | **Verified** [09](screenshot/09-outside-pc4-to-local-pka-static-nat.png) |
| 7 | PC4 pings 209.165.202.130 | ✅ 4/4 | **Verified** [09](screenshot/09-outside-pc4-to-local-pka-static-nat.png) |
| 8 | `show ip nat translations` (instructions step 2) | ✅ static + PAT entries | **Verified** [06](screenshot/06-r2-nat-translations-static-and-pat.png) |

![Inside hosts after NAT](screenshot/08-after-nat-inside-hosts-ping-and-web-pc1-pc3.png)

*08 – Composite: pings from PC1 and PC3 to cisco.pka, then cisco.pka's web page in both browsers.*

![PC4 to local.pka](screenshot/09-outside-pc4-to-local-pka-static-nat.png)

*09 – Composite: PC4's browser shows local.pka's page; its Command Prompt shows `nslookup local.pka` → 209.165.202.130 and a successful ping to that address.*

## 8. NAT Translations and Statistics

Two outputs of `show ip nat translations` (**Verified** [06](screenshot/06-r2-nat-translations-static-and-pat.png)). The first was taken after the pings of PC1 and PC3; the second after the web tests and PC4's ping. Selected lines (PT runs the first two columns together, spaces added here):

```text
Pro  Inside global          Inside local          Outside local          Outside global
icmp 209.165.202.129:1      192.168.10.10:1       209.165.201.30:1       209.165.201.30:1
icmp 209.165.202.129:1024   192.168.30.10:1       209.165.201.30:1       209.165.201.30:1024
---  209.165.202.130        192.168.20.254        ---                    ---
icmp 209.165.202.130:1      192.168.20.254:1      209.165.201.14:1       209.165.201.14:1
tcp  209.165.202.129:1026   192.168.30.10:1026    209.165.201.30:80      209.165.201.30:80
tcp  209.165.202.129:1027   192.168.10.10:1027    209.165.201.30:80      209.165.201.30:80
tcp  209.165.202.130:80     192.168.20.254:80     209.165.201.14:1026    209.165.201.14:1026
```

What the table shows:

- **The static entry** (`---` protocol) is present permanently, even before any traffic. It maps 192.168.20.254 to 209.165.202.130 in both directions.
- **PAT entries.** PC1 and PC3 both appear as 209.165.202.129. R2 tells them apart by the port (for ICMP, the query ID).
- **Port changes.** PC1's pings used IDs 1–4 and kept them. PC3's pings also used IDs 1–4, which were already taken on 209.165.202.129, so R2 changed them to 1024–1027. The web sessions used source ports 1026 and 1027, which were free, so they were kept.
- **Outside-initiated traffic.** The last TCP line is PC4's web request: it arrived for 209.165.202.130:80 and was sent to 192.168.20.254:80. Only the static mapping makes that possible.

![R2 translations](screenshot/06-r2-nat-translations-static-and-pat.png)

*06 – R2: the two `show ip nat translations` outputs.*

`show ip nat statistics` (**Verified** [07](screenshot/07-r2-nat-statistics.png)):

```text
Total translations: 12 (1 static, 11 dynamic, 11 extended)
Outside Interfaces: Serial0/1/0
Inside Interfaces: FastEthernet0/0 , Serial0/0/0 , Serial0/0/1
Hits: 33  Misses: 15
Expired translations: 4
Dynamic mappings:
-- Inside Source
access-list R2NAT pool R2POOL refCount 6
 pool R2POOL: netmask 255.255.255.252
       start 209.165.202.129 end 209.165.202.129
       type generic, total addresses 1 , allocated 0 (0%), misses 0
```

The pool has one address and no pool misses, although two inside hosts used it at the same time. The "11 extended" entries are the ones that include ports.

![R2 statistics](screenshot/07-r2-nat-statistics.png)

*07 – R2: `show ip nat statistics` with three inside interfaces, one outside interface and the one-address pool.*

## 9. Activity Results

**Verified**, [10](screenshot/10-check-results.png):

| Component | Items | Score |
|---|---|---|
| ACL (R2NAT) | 1/1 | 1/1 |
| NAT (inside source list, inside source static, pool, NAT mode on Fa0/0, S0/0/0, S0/0/1, S0/1/0) | 7/7 | 7/7 |
| **Total** | **8/8** | **8/8** |

![Check Results](screenshot/10-check-results.png)

*10 – Check Results, Assessment Items: score 8/8, all items correct.*

## 10. Key Concepts Learned

| | Static NAT (local.pka) | Dynamic NAT with PAT (PC1, PC3) |
|---|---|---|
| Inside local | 192.168.20.254 | 192.168.10.10, 192.168.30.10 (any host permitted by R2NAT) |
| Inside global | 209.165.202.130, always | 209.165.202.129, shared, with a port per session |
| Entry is created by | The configuration | Traffic from an inside host |
| Entry lasts | Permanently | Until it times out |
| Who can start a connection | Inside or outside hosts | Inside hosts only |
| Command | `ip nat inside source static` | `ip nat inside source list … pool … overload` |

- **Running both on one router.** The two commands work side by side. R2 checks the static mapping first for 192.168.20.254, so the server always keeps 209.165.202.130 even though its network is also permitted by R2NAT. Both kinds share the same `ip nat inside` / `ip nat outside` interfaces.
- **Inside local vs inside global.** Inside local is the address the host really has (private). Inside global is how the Internet sees it (public). For local.pka the pair never changes; for the clients, the global address is shared and only the port tells sessions apart.
- **PAT and port numbers.** With `overload`, R2 records address **and** port. It keeps the host's original port when that is free on the global address, and picks another one when two hosts collide, as with PC3's pings (1 → 1024).
- **Why the server needs static NAT.** An outside host can only connect to an address that is already mapped. Dynamic and PAT entries are created by inside traffic and expire, so PC4 would have nothing to connect to, and DNS (local.pka → 209.165.202.130) needs an address that never changes.
- **Why the clients can share.** Clients start their own connections, so the entry is created when it is needed and the reply finds its way back by the port. One public address is enough for many clients, which saves public addresses: here the /30 serves a whole server and three LANs.
- **Pool netmask.** A pool's netmask defines the subnet the addresses belong to. With /30, only .129 and .130 are usable, so a one-address pool was the only choice once .130 was reserved for the server.

## 11. Limitations

- The activity instructions are in Spanish.
- The topology note for local.pka is partly hidden by another label ("Outside: 209.165…"). The outside address 209.165.202.130 comes from the instructions ("the second address is used for the static NAT") and was confirmed by the DNS answer on PC4.
- The instructions do not name the inside and outside interfaces; they were chosen from the topology and were accepted by the activity.
- The lab does not ask for tests before NAT, pings, or `show ip nat statistics`. They were added to show the difference and the PAT behaviour.
- `show ip nat statistics` reports `allocated 0 (0%)` for the pool while PAT entries were using its address.
- In Packet Tracer, long entries in `show ip nat translations` run the inside global and inside local columns together. Section 8 adds spaces.
- Screenshots 03, 08 and 09 are composites of separate windows, cropped at the bottom. Screenshots 06 and 07 are cropped from one R2 console capture. Screenshot 01 is cropped to the topology.

## 12. Screenshots / Evidence

| # | File | Shows |
|---|---|---|
| 01 | [`01-network-topology.png`](screenshot/01-network-topology.png) | Topology |
| 02 | [`02-activity-instructions.png`](screenshot/02-activity-instructions.png) | Activity instructions, `Completion: 0/8` |
| 03 | [`03-before-nat-web-tests-pc1-pc3-pc4.png`](screenshot/03-before-nat-web-tests-pc1-pc3-pc4.png) | Composite: failed web requests before NAT |
| 04 | [`04-r2-before-nat-running-config-and-translations.png`](screenshot/04-r2-before-nat-running-config-and-translations.png) | R2 running-config without NAT, empty NAT output |
| 05 | [`05-r2-static-and-dynamic-nat-configuration.png`](screenshot/05-r2-static-and-dynamic-nat-configuration.png) | R2 ACL, pool, PAT rule, static mapping and interfaces |
| 06 | [`06-r2-nat-translations-static-and-pat.png`](screenshot/06-r2-nat-translations-static-and-pat.png) | R2 translations: static entry and PAT entries with ports |
| 07 | [`07-r2-nat-statistics.png`](screenshot/07-r2-nat-statistics.png) | R2 NAT statistics |
| 08 | [`08-after-nat-inside-hosts-ping-and-web-pc1-pc3.png`](screenshot/08-after-nat-inside-hosts-ping-and-web-pc1-pc3.png) | Composite: PC1 and PC3 ping and browse cisco.pka |
| 09 | [`09-outside-pc4-to-local-pka-static-nat.png`](screenshot/09-outside-pc4-to-local-pka-static-nat.png) | Composite: PC4 reaches local.pka through static NAT |
| 10 | [`10-check-results.png`](screenshot/10-check-results.png) | Check Results 8/8 |

## 13. References

- Cisco Networking Academy Packet Tracer activity 9.2.3.6 – Implementing Static and Dynamic NAT

## 14. Lab Files

| Path | Contents |
|---|---|
| `source/` | Local copy of the Cisco activity file `9.2.3.6 Packet Tracer - Implementing Static and Dynamic NAT.pka`, saved with the configuration applied. It is not published: `.pka` files are excluded by `.gitignore`, and redistribution permission has not been established. Obtain the activity through your Cisco Networking Academy course. |
| [`screenshot/`](screenshot/) | 10 Packet Tracer screenshots |

SHA-256 of the local `.pka`, recorded 2026-12-21 after the lab was performed (it may differ from the originally distributed file):

```text
9e0c684e30d4c6fd919b2c9a84bf4831fa54b0646ace031fb9dc48cd796ae3c8
```
