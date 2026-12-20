# 9.2.1.4 – Configuring Static NAT

**Lab ID:** 9.2.1.4\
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

Server1 has a private address, 172.16.16.1, so hosts on the Internet cannot reach it. In this lab, R1 is configured with static NAT that permanently maps Server1 to the public address 64.100.50.1.

Before NAT, PC1 and L1 could not open Server1's web page. After NAT, both could ping 64.100.50.1 and open the page. The activity scored **100/100** (section 9).

## 2. Objectives

From the activity (**Verified** [02](screenshot/02-activity-instructions.png)):

1. Test access without NAT.
2. Configure static NAT.
3. Test access with NAT.

![Activity instructions](screenshot/02-activity-instructions.png)

*02 – The activity instructions window, `Completion: 0/100` in the starting state.*

## 3. Network Topology

Topology view (**Verified**): [`01-network-topology.png`](screenshot/01-network-topology.png)

```text
 PC1 10.0.37.205 ─────┐
                      ├── Internet ──(S0/0/0) R1 (G0/0)── S1 ── Server1 172.16.16.1
 L1 192.168.95.108 ───┘      209.165.128.128/29    172.16.16.0/28

             OUTSIDE                     │        INSIDE
```

| Link | Endpoint A | Endpoint B | Evidence |
|---|---|---|---|
| WAN (serial) | R1 S0/0/0 | Internet router S0/0/0 | **Verified** [01](screenshot/01-network-topology.png); ports **Read** |
| LAN | R1 G0/0 | S1 G0/1 | **Verified** [01](screenshot/01-network-topology.png); ports **Read** |
| Server | S1 F0/1 | Server1 NIC | **Verified** [01](screenshot/01-network-topology.png); ports **Read** |

![Network topology](screenshot/01-network-topology.png)

*01 – Topology. The label under Server1 gives its inside and outside addresses.*

## 4. Addressing Table

| Device | Interface | IPv4 address | Default gateway | Evidence |
|---|---|---|---|---|
| R1 | G0/0 | 172.16.16.14/28 | N/A | **Verified** [05](screenshot/05-r1-static-nat-configuration.png) |
| R1 | S0/0/0 | 209.165.128.130/29 | N/A | **Verified** [05](screenshot/05-r1-static-nat-configuration.png) |
| Internet router | S0/0/0 | 209.165.128.129/29 | N/A | **Read** |
| Server1 | NIC | 172.16.16.1/28 | 172.16.16.14 | **Verified** [01](screenshot/01-network-topology.png); mask and gateway **Read** |
| PC1 | NIC | 10.0.37.205/24 | 10.0.37.1 | **Verified** [08](screenshot/08-after-nat-pings-pc1-l1.png) |
| L1 | NIC | 192.168.95.108/24 | 192.168.95.1 | **Verified** [08](screenshot/08-after-nat-pings-pc1-l1.png) |

Static NAT mapping (**Verified** [01](screenshot/01-network-topology.png)):

| Inside local | Inside global |
|---|---|
| 172.16.16.1 | 64.100.50.1 |

## 5. Part 1 – Test Access Without NAT

| Test | Expected | Result | Evidence |
|---|---|---|---|
| PC1 opens `http://172.16.16.1` | Fail | `Request Timeout` | **Verified** [03](screenshot/03-before-nat-tests-pc1-l1.png) |
| L1 opens `http://172.16.16.1` | Fail | `Request Timeout` | **Verified** [03](screenshot/03-before-nat-tests-pc1-l1.png) |
| PC1 pings R1 S0/0/0 (209.165.128.130) | Succeed | 4/4 replies | **Verified** [03](screenshot/03-before-nat-tests-pc1-l1.png) |

The ping shows that the path to R1 works. The web page fails because the Internet router has no route to the private network 172.16.16.0/28 (**Read**).

![Tests before NAT](screenshot/03-before-nat-tests-pc1-l1.png)

*03 – Composite: PC1's browser, L1's browser, and PC1's ping to R1 S0/0/0.*

R1 before the configuration:

- The running configuration had no NAT commands (**Read**).
- The routing table had only the connected networks 172.16.16.0/28 and 209.165.128.128/29. There were no entries for 10.0.37.0 or 192.168.95.0 (**Verified** [04](screenshot/04-r1-before-nat-routes-and-translations.png)).
- `show ip nat translations` was empty (**Verified** [04](screenshot/04-r1-before-nat-routes-and-translations.png)).

![R1 before NAT](screenshot/04-r1-before-nat-routes-and-translations.png)

*04 – R1 before NAT: the routing table, and empty output for `show ip nat translations` and `show ip nat statistics`.*

## 6. Part 2 – Configure Static NAT

| Requirement (**Instructions**) | Command on R1 |
|---|---|
| Map Server1's inside address to its outside address | `ip nat inside source static 172.16.16.1 64.100.50.1` |
| Configure the correct inside interface | `interface G0/0`, `ip nat inside` |
| Configure the correct outside interface | `interface S0/0/0`, `ip nat outside` |

**Verified**, [05](screenshot/05-r1-static-nat-configuration.png)

```cisco
R1# configure terminal
R1(config)# ip nat inside source static 172.16.16.1 64.100.50.1
R1(config)# interface GigabitEthernet0/0
R1(config-if)# ip nat inside
R1(config-if)# interface Serial0/0/0
R1(config-if)# ip nat outside
R1(config-if)# end
```

![R1 static NAT configuration](screenshot/05-r1-static-nat-configuration.png)

*05 – R1: the static NAT commands, then the running configuration with `ip nat inside` on G0/0, `ip nat outside` on S0/0/0 and the static mapping.*

The configuration was saved with `copy running-config startup-config`, which returned `[OK]` (**Read**).

## 7. Part 3 – Test Access With NAT

| # | Check | Result | Evidence |
|---|---|---|---|
| 1 | PC1 pings 64.100.50.1 | ✅ 3/4, then 4/4 | **Verified** [08](screenshot/08-after-nat-pings-pc1-l1.png) |
| 2 | L1 pings 64.100.50.1 | ✅ 4/4 | **Verified** [08](screenshot/08-after-nat-pings-pc1-l1.png) |
| 3 | PC1 opens `http://64.100.50.1` | ✅ "Welcome to Server1!" | **Verified** [09](screenshot/09-after-nat-web-page-pc1-l1.png) |
| 4 | L1 opens `http://64.100.50.1` | ✅ "Welcome to Server1!" | **Verified** [09](screenshot/09-after-nat-web-page-pc1-l1.png) |
| 5 | Static entry present before any traffic | ✅ 64.100.50.1 ↔ 172.16.16.1 | **Verified** [06](screenshot/06-r1-show-ip-nat-translations.png) |
| 6 | Entries added by the tests | ✅ 12 ICMP and 2 TCP port 80 | **Verified** [06](screenshot/06-r1-show-ip-nat-translations.png) |
| 7 | Inside and outside interfaces | ✅ G0/0 inside, S0/0/0 outside | **Verified** [07](screenshot/07-r1-show-ip-nat-statistics.png) |

PC1's first ping lost one packet. It was the first packet sent to Server1, so the most likely cause is ARP resolution.

![Pings after NAT](screenshot/08-after-nat-pings-pc1-l1.png)

*08 – Composite: PC1 and L1 ping Server1 at its public address.*

![Web page after NAT](screenshot/09-after-nat-web-page-pc1-l1.png)

*09 – Composite: PC1 and L1 open Server1's web page at `http://64.100.50.1`.*

## 8. NAT Translations and Statistics

Before traffic:

```text
R1#show ip nat translations
Pro  Inside global     Inside local       Outside local      Outside global
---  64.100.50.1       172.16.16.1        ---                ---
```

After the pings and web requests, the table had 15 entries. Two examples, with spacing added between the last two columns:

```text
Pro  Inside global     Inside local       Outside local         Outside global
tcp  64.100.50.1:80    172.16.16.1:80     209.165.128.129:1024  209.165.128.129:1024
---  64.100.50.1       172.16.16.1        ---                   ---
```

- The line with `---` in the protocol column is the static mapping itself. It exists even with no traffic.
- The `icmp` and `tcp` lines are individual conversations that use the mapping.
- The outside address is 209.165.128.129 for both PC1 and L1, because the Internet router translates both to its own S0/0/0 address with PAT (**Read**). R1 never sees 10.0.37.205 or 192.168.95.108, so it needs no route to them.

![R1 NAT translations](screenshot/06-r1-show-ip-nat-translations.png)

*06 – R1 `show ip nat translations` before traffic (one entry) and after the tests (15 entries).*

![R1 NAT statistics](screenshot/07-r1-show-ip-nat-statistics.png)

*07 – R1 `show ip nat statistics`: 15 translations (1 static, 14 dynamic), S0/0/0 outside and G0/0 inside.*

## 9. Activity Results

**Verified**, [10](screenshot/10-check-results.png):

| Component | Items | Score |
|---|---|---|
| NAT Interface Configuration | 2/2 | 50/50 |
| Static NAT Configuration | 1/1 | 50/50 |
| **Total** | **3/3** | **100/100** |

![Check Results](screenshot/10-check-results.png)

*10 – Check Results, Assessment Items: score 100/100, 3/3 items correct.*

## 10. Key Concepts Learned

- **Static NAT is one-to-one and permanent.** One inside local address is always mapped to one inside global address. The entry is created by the configuration, not by traffic, and it does not expire.
- **Inside local and inside global are the same host.** 172.16.16.1 is Server1's address inside the network; 64.100.50.1 is how the outside sees it. Server1 itself is configured only with its private address.
- **Why `ip nat inside` and `ip nat outside` are both required.** The static command says *what* to translate. The interface commands say *where*. R1 translates only traffic that passes between an inside and an outside interface, so without both labels the mapping is never used.
- **Translation works in both directions.** For a request from outside, R1 changes the destination from 64.100.50.1 to 172.16.16.1. For the reply, it changes the source from 172.16.16.1 to 64.100.50.1.
- **Why servers use static NAT.** An outside client must know the address before it connects, so the address must not change. With dynamic NAT or PAT, an entry normally appears only after the inside host sends traffic first, so outside clients could not start a connection.
- **The public address must be routed to the NAT router.** 64.100.50.1 is not on any R1 interface. It works because the Internet router has a static route for 64.100.50.0/24 toward R1 (**Read**).
- **Static NAT is not a firewall.** This mapping covers every port of Server1, not only HTTP. An ACL would be needed to limit access.

## 11. Limitations

- The instructions do not print the NAT addresses; they say "Refer to the Topology". The addresses were taken from the label under Server1.
- The heading of Part 1, Step 1 mentions Simulation Mode, but the task is a web browser test. It was done in Realtime.
- In Packet Tracer, long entries in `show ip nat translations` run the outside local and outside global columns together.
- Screenshots 03, 08 and 09 are composites of separate windows; 03 and 09 are cropped at the bottom. Screenshot 01 is cropped to the topology, where some labels overlap in the original activity.

## 12. Screenshots / Evidence

| # | File | Shows |
|---|---|---|
| 01 | [`01-network-topology.png`](screenshot/01-network-topology.png) | Topology and Server1's inside and outside addresses |
| 02 | [`02-activity-instructions.png`](screenshot/02-activity-instructions.png) | Activity instructions, `Completion: 0/100` |
| 03 | [`03-before-nat-tests-pc1-l1.png`](screenshot/03-before-nat-tests-pc1-l1.png) | Composite: failed web requests and PC1's ping to R1 |
| 04 | [`04-r1-before-nat-routes-and-translations.png`](screenshot/04-r1-before-nat-routes-and-translations.png) | R1 routing table and empty NAT table |
| 05 | [`05-r1-static-nat-configuration.png`](screenshot/05-r1-static-nat-configuration.png) | R1 static NAT and interface configuration |
| 06 | [`06-r1-show-ip-nat-translations.png`](screenshot/06-r1-show-ip-nat-translations.png) | R1 translations before and after traffic |
| 07 | [`07-r1-show-ip-nat-statistics.png`](screenshot/07-r1-show-ip-nat-statistics.png) | R1 NAT statistics |
| 08 | [`08-after-nat-pings-pc1-l1.png`](screenshot/08-after-nat-pings-pc1-l1.png) | Composite: pings to 64.100.50.1 |
| 09 | [`09-after-nat-web-page-pc1-l1.png`](screenshot/09-after-nat-web-page-pc1-l1.png) | Composite: Server1's web page on PC1 and L1 |
| 10 | [`10-check-results.png`](screenshot/10-check-results.png) | Check Results 100/100 |

## 13. References

- Cisco Networking Academy Packet Tracer activity 9.2.1.4 – Configuring Static NAT

## 14. Lab Files

| Path | Contents |
|---|---|
| `source/` | Local copy of the Cisco activity file `9.2.1.4 Packet Tracer - Configuring Static NAT.pka`, saved with the configuration applied. It is not published: `.pka` files are excluded by `.gitignore`, and redistribution permission has not been established. Obtain the activity through your Cisco Networking Academy course. |
| [`screenshot/`](screenshot/) | 10 Packet Tracer screenshots |

SHA-256 of the local `.pka`, recorded 2026-12-20 after the lab was performed (it may differ from the originally distributed file):

```text
63da1af3aeb139efd6b696fd90ec4b690faccf87c25976bc83422a8d0ba146db
```
