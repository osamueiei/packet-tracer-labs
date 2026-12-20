# 9.2.2.5 – Configuring Dynamic NAT

**Lab ID:** 9.2.2.5\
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

PC1, PC2 and L1 use private addresses, so they cannot reach Servidor1 on the Internet. In this lab, R2 is configured with dynamic NAT: hosts in 172.16.0.0/16 borrow a public address from a small pool when they send traffic.

After the configuration, all three hosts could open Servidor1's web page. The tests also showed the main limit of dynamic NAT: while PC1 and PC2 were using the pool, L1 was refused. The activity scored **100/100** (section 9). Its instructions are in Spanish.

## 2. Objectives

From the activity (**Verified** [02](screenshot/02-activity-instructions.png)):

1. Configure dynamic NAT.
2. Verify the NAT implementation.

![Activity instructions](screenshot/02-activity-instructions.png)

*02 – The activity instructions window (Spanish), captured before the configuration with `Completion: 0/100`.*

## 3. Network Topology

Topology view (**Verified**): [`01-network-topology.png`](screenshot/01-network-topology.png)

```text
 L1  172.16.11.1 ── S2 ──┐
                         R1 ──(S0/0/1) R2 (S0/0/0)── Internet (R3) ── Servidor1
 PC1 172.16.10.1 ─┐      │                                           209.165.201.5
                  S1 ────┘
 PC2 172.16.10.2 ─┘  172.16.1.0/30        209.165.76.192/27

                INSIDE               │             OUTSIDE
```

| Link | Endpoint A | Endpoint B | Evidence |
|---|---|---|---|
| Inside serial link | R2 S0/0/1 | R1 S0/0/1 | **Verified** [01](screenshot/01-network-topology.png); ports **Read** |
| Outside serial link | R2 S0/0/0 | R3 S0/0/0 (inside the Internet cloud) | **Verified** [01](screenshot/01-network-topology.png); ports **Read** |
| LAN 172.16.10.0/24 | R1 G0/0 | S1 G0/1 | **Verified** [01](screenshot/01-network-topology.png); ports **Read** |
| LAN 172.16.11.0/24 | R1 G0/1 | S2 G0/1 | **Verified** [01](screenshot/01-network-topology.png); ports **Read** |

![Network topology](screenshot/01-network-topology.png)

*01 – Topology with the three inside networks, R2 at the edge, and Servidor1 on the Internet.*

## 4. Addressing Table

| Device | Interface | IPv4 address | Default gateway | Evidence |
|---|---|---|---|---|
| R1 | G0/0 | 172.16.10.254/24 | N/A | **Read** |
| R1 | G0/1 | 172.16.11.254/24 | N/A | **Read** |
| R1 | S0/0/1 | 172.16.1.2/30 | N/A | **Read** |
| R2 | S0/0/1 | 172.16.1.1/30 | N/A | **Verified** [05](screenshot/05-r2-dynamic-nat-configuration.png) |
| R2 | S0/0/0 | 209.165.76.193/27 | N/A | **Verified** [05](screenshot/05-r2-dynamic-nat-configuration.png) |
| R3 | S0/0/0 | 209.165.76.194/27 | N/A | **Read** |
| PC1 | NIC | 172.16.10.1/24 | 172.16.10.254 | **Verified** [08](screenshot/08-after-nat-pings-pc1-pc2-l1.png) |
| PC2 | NIC | 172.16.10.2/24 | 172.16.10.254 | **Verified** [08](screenshot/08-after-nat-pings-pc1-pc2-l1.png) |
| L1 | NIC | 172.16.11.1/24 | 172.16.11.254 | **Verified** [08](screenshot/08-after-nat-pings-pc1-pc2-l1.png) |
| Servidor1 | NIC | 209.165.201.5/24 | 209.165.201.1 | **Verified** [01](screenshot/01-network-topology.png); mask and gateway **Read** |

NAT values:

| Item | Value | Source |
|---|---|---|
| ACL | 1, permits 172.16.0.0/16 (wildcard 0.0.255.255) | **Instructions** |
| Pool range | 209.165.76.196 – 209.165.76.199, netmask 255.255.255.252 | **Instructions** |
| Pool name | `R2POOL` | Chosen; the instructions give no name |

## 5. Starting State – Before NAT

| Test | Result | Evidence |
|---|---|---|
| PC1, PC2 and L1 open `http://209.165.201.5` | `Request Timeout` on all three | **Verified** [03](screenshot/03-before-nat-web-tests-pc1-pc2-l1.png) |
| `show ip nat translations` on R2 | Empty | **Verified** [04](screenshot/04-r2-before-nat-routes-and-translations.png) |

R2 already had a default route to the Internet and a static route to 172.16.0.0/16, so no route had to be added (**Verified** [04](screenshot/04-r2-before-nat-routes-and-translations.png)). The requests failed because R3 has no route back to the private network (**Read**).

![Web tests before NAT](screenshot/03-before-nat-web-tests-pc1-pc2-l1.png)

*03 – Composite: the browsers of PC1, PC2 and L1 before NAT.*

![R2 before NAT](screenshot/04-r2-before-nat-routes-and-translations.png)

*04 – R2 before NAT: the routing table, and empty output for the two NAT commands.*

## 6. Part 1 – Configure Dynamic NAT

| Step (**Instructions**) | Command on R2 |
|---|---|
| 1. ACL 1 permits any address in 172.16.0.0/16 | `access-list 1 permit 172.16.0.0 0.0.255.255` |
| 2. Pool with the four addresses of 209.165.76.196/30 | `ip nat pool R2POOL 209.165.76.196 209.165.76.199 netmask 255.255.255.252` |
| 3. Associate ACL 1 with the pool | `ip nat inside source list 1 pool R2POOL` |
| 4. Configure the NAT interfaces | `ip nat inside` on S0/0/1, `ip nat outside` on S0/0/0 |

**Verified**, [05](screenshot/05-r2-dynamic-nat-configuration.png)

```cisco
R2# configure terminal
R2(config)# access-list 1 permit 172.16.0.0 0.0.255.255
R2(config)# ip nat pool R2POOL 209.165.76.196 209.165.76.199 netmask 255.255.255.252
R2(config)# ip nat inside source list 1 pool R2POOL
R2(config)# interface Serial0/0/1
R2(config-if)# ip nat inside
R2(config-if)# interface Serial0/0/0
R2(config-if)# ip nat outside
R2(config-if)# end
```

![R2 dynamic NAT configuration](screenshot/05-r2-dynamic-nat-configuration.png)

*05 – R2: the dynamic NAT commands, then the same settings in the running configuration.*

The configuration was saved with `copy running-config startup-config`, which returned `[OK]` (**Read**).

### Question from the instructions

**What would happen if more than two devices tried to access the Internet?**

The third device would fail until a translation times out and its address returns to the pool.

The pool lists four addresses, but its netmask is 255.255.255.252 (/30). R2 treats 209.165.76.196 as the network address and 209.165.76.199 as the broadcast address, so only .197 and .198 are usable (**Inferred** from the addresses R2 assigned).

The test matches the question's "more than two": PC1 and PC2 held .197 and .198, and L1's ping got no replies (**Verified** [06](screenshot/06-r2-nat-translations-before-and-after-traffic.png), [08](screenshot/08-after-nat-pings-pc1-pc2-l1.png)). After the entries expired, L1 succeeded with .198 (**Verified** [07](screenshot/07-r2-nat-statistics-and-address-reuse.png), [08](screenshot/08-after-nat-pings-pc1-pc2-l1.png)).

## 7. Part 2 – Verify the NAT Implementation

| # | Check | Result | Evidence |
|---|---|---|---|
| 1 | NAT table after the configuration, before traffic | ✅ Empty | **Verified** [06](screenshot/06-r2-nat-translations-before-and-after-traffic.png) |
| 2 | PC1 pings 209.165.201.5 | ✅ 4/4, as 209.165.76.197 | **Verified** [08](screenshot/08-after-nat-pings-pc1-pc2-l1.png), [06](screenshot/06-r2-nat-translations-before-and-after-traffic.png) |
| 3 | PC2 pings 209.165.201.5 | ✅ 4/4, as 209.165.76.198 | **Verified** [08](screenshot/08-after-nat-pings-pc1-pc2-l1.png), [06](screenshot/06-r2-nat-translations-before-and-after-traffic.png) |
| 4 | L1 pings while PC1 and PC2 hold both addresses | ❌ 0/4, 4 pool misses | **Verified** [08](screenshot/08-after-nat-pings-pc1-pc2-l1.png), [06](screenshot/06-r2-nat-translations-before-and-after-traffic.png) |
| 5 | L1 pings R2 S0/0/1 (172.16.1.1) | ✅ 4/4, so L1's path is fine | **Verified** [08](screenshot/08-after-nat-pings-pc1-pc2-l1.png) |
| 6 | L1 pings again after the entries expired | ✅ 4/4, as 209.165.76.198 | **Verified** [08](screenshot/08-after-nat-pings-pc1-pc2-l1.png), [07](screenshot/07-r2-nat-statistics-and-address-reuse.png) |
| 7 | PC1, PC2 and L1 open `http://209.165.201.5` | ✅ "Welcome to Server1!" | **Verified** [09](screenshot/09-after-nat-web-page-pc1-pc2-l1.png) |

![Pings after NAT](screenshot/08-after-nat-pings-pc1-pc2-l1.png)

*08 – Composite: PC1 and PC2 succeed. L1 first fails because no address is free, then succeeds.*

![Web page after NAT](screenshot/09-after-nat-web-page-pc1-pc2-l1.png)

*09 – Composite: Servidor1's web page on PC1, PC2 and L1.*

## 8. NAT Translations and Statistics

After the pings from PC1 and PC2 (one of the four entries per host):

```text
R2#show ip nat translations
Pro  Inside global     Inside local       Outside local      Outside global
icmp 209.165.76.197:1  172.16.10.1:1      209.165.201.5:1    209.165.201.5:1
icmp 209.165.76.198:1  172.16.10.2:1      209.165.201.5:1    209.165.201.5:1
```

Each inside host has its own public address. The number after the colon is the same on both sides, because dynamic NAT changes only the address.

![R2 translations](screenshot/06-r2-nat-translations-before-and-after-traffic.png)

*06 – R2: the empty table before traffic, the entries of PC1 and PC2, and the statistics with `allocated 2 (50%), misses 4`.*

Later, the ping entries expired and the addresses were used again:

| Address | First used by | Then used by |
|---|---|---|
| 209.165.76.197 | PC1 | PC1 (web) |
| 209.165.76.198 | PC2 | L1 |

![R2 statistics and address reuse](screenshot/07-r2-nat-statistics-and-address-reuse.png)

*07 – R2, from top to bottom: the entries of PC1 and PC2, the empty table after they expired, and L1 using 209.165.76.198. The statistics show 8 expired translations.*

## 9. Activity Results

**Verified**, [10](screenshot/10-check-results.png):

| Component | Items | Score |
|---|---|---|
| Dynamic NAT Configuration | 3/3 | 70/70 |
| NAT Interface Configuration | 2/2 | 30/30 |
| **Total** | **5/5** | **100/100** |

![Check Results](screenshot/10-check-results.png)

*10 – Check Results, Assessment Items: score 100/100, 5/5 items correct.*

## 10. Key Concepts Learned

| | Static NAT | Dynamic NAT | PAT (overload) |
|---|---|---|---|
| Mapping | One-to-one, fixed | One-to-one, temporary | Many-to-one |
| Entry is created by | The configuration | Traffic from an inside host | Traffic from an inside host |
| What is changed | Address | Address | Address, and the port when needed |
| Hosts at the same time | One per mapping | One per pool address | Many per address |
| Typical use | Servers reached from outside | Hosts that need their own public address for a while | Most homes and offices |

- **The role of the ACL.** Here the ACL does not block traffic. It selects which inside addresses are translated. A host outside 172.16.0.0/16 would not get a pool address.
- **The pool.** It is the list of public addresses that R2 can lend. The first host to send traffic gets the first free address, so a host may have a different address next time.
- **When the pool runs out.** R2 drops the packets of the next host, which sees only timeouts. `misses` in `show ip nat statistics` shows that this happened.
- **Why entries appear only after traffic.** R2 does not know which hosts need an address until they send a packet through it. Outside hosts therefore cannot start a connection to an inside host that has no entry.
- **Why entries time out.** An address must be returned when it is no longer used. The ping entries expired quickly, while the web (TCP) entries stayed much longer (**Read**).
- **How PAT solves the problem.** Adding `overload` to the `ip nat inside source` command lets many hosts share one address by using different ports. With PAT, L1 would not have been refused.

## 11. Limitations

- The instructions give no name for the pool. `R2POOL` was used and was accepted by the activity.
- "Servidor1" is the Spanish device name; its web page says "Server1".
- The lab does not ask for a test before NAT. It was added to show the difference.
- `show ip nat statistics` reports `total addresses 4`, although only two addresses were assigned.
- The web entries had not expired after several minutes of simulated time. `clear ip nat translation *` was used once to free an address for PC2's web test. This command does not change the configuration.
- In Packet Tracer, long entries in `show ip nat translations` run the inside global and inside local columns together.
- Screenshots 03, 08 and 09 are composites of separate windows; 03 and 09 are cropped at the bottom. Screenshot 01 is cropped to the topology, where some labels overlap in the original activity.

## 12. Screenshots / Evidence

| # | File | Shows |
|---|---|---|
| 01 | [`01-network-topology.png`](screenshot/01-network-topology.png) | Topology |
| 02 | [`02-activity-instructions.png`](screenshot/02-activity-instructions.png) | Activity instructions, `Completion: 0/100` |
| 03 | [`03-before-nat-web-tests-pc1-pc2-l1.png`](screenshot/03-before-nat-web-tests-pc1-pc2-l1.png) | Composite: failed web requests before NAT |
| 04 | [`04-r2-before-nat-routes-and-translations.png`](screenshot/04-r2-before-nat-routes-and-translations.png) | R2 routing table and empty NAT table |
| 05 | [`05-r2-dynamic-nat-configuration.png`](screenshot/05-r2-dynamic-nat-configuration.png) | R2 ACL, pool, NAT rule and interfaces |
| 06 | [`06-r2-nat-translations-before-and-after-traffic.png`](screenshot/06-r2-nat-translations-before-and-after-traffic.png) | R2 translations before and after traffic, pool misses |
| 07 | [`07-r2-nat-statistics-and-address-reuse.png`](screenshot/07-r2-nat-statistics-and-address-reuse.png) | R2 statistics, expired entries and address reuse |
| 08 | [`08-after-nat-pings-pc1-pc2-l1.png`](screenshot/08-after-nat-pings-pc1-pc2-l1.png) | Composite: pings from PC1, PC2 and L1 |
| 09 | [`09-after-nat-web-page-pc1-pc2-l1.png`](screenshot/09-after-nat-web-page-pc1-pc2-l1.png) | Composite: Servidor1's web page on all three hosts |
| 10 | [`10-check-results.png`](screenshot/10-check-results.png) | Check Results 100/100 |

## 13. References

- Cisco Networking Academy Packet Tracer activity 9.2.2.5 – Configuring Dynamic NAT

## 14. Lab Files

| Path | Contents |
|---|---|
| `source/` | Local copy of the Cisco activity file `9.2.2.5 Packet Tracer - Configuring Dynamic NAT.pka`, saved with the configuration applied. It is not published: `.pka` files are excluded by `.gitignore`, and redistribution permission has not been established. Obtain the activity through your Cisco Networking Academy course. |
| [`screenshot/`](screenshot/) | 10 Packet Tracer screenshots |

SHA-256 of the local `.pka`, recorded 2026-12-20 after the lab was performed (it may differ from the originally distributed file):

```text
1612d89bdcec8cba512c539979c5f4eb0c0d28ec61f23096e63e9dcfe92a0435
```
