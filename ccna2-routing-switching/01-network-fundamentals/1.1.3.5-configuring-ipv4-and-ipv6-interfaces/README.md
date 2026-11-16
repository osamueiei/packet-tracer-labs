# 1.1.3.5 – Configuring IPv4 and IPv6 Interfaces

**Lab ID:** 1.1.3.5 (Cisco activity file: 4.1.3.5)\
**Course:** CCNA 2 – Routing and Switching Essentials\
**Category:** Network Fundamentals\
**Tool:** Cisco Packet Tracer\
**Status:** Completed

### Overview

This lab configures router LAN interfaces and end devices in two separate address families, then verifies reachability to a dual-stack server across the Internet cloud.

- **IPv4 side:** R1 connects two `/25` LANs (PC1 via SW1, PC2 via SW2) and has a pre-addressed serial link `209.165.200.224/30` toward the Internet.
- **IPv6 side:** R2 connects two `/64` LANs (PC3 via SW3, PC4 via SW4) and has a pre-addressed serial link in `2001:DB8:C0DE:11::/64` toward the Internet.
- **Dual Stack Server:** `64.100.1.10` and `2001:DB8:100:1::A`, reachable from both sides.

All details come from screenshots of the running simulation. The `.pka` file is encrypted and was not inspected directly.

### Learning Objectives

The official activity instructions have not been captured. These objectives are derived from the activity title and the work performed.

- Assign IPv4 addresses and subnet masks to router interfaces and enable them
- Configure static IPv4 addressing and a default gateway on PCs
- Enable IPv6 unicast routing and assign global unicast and static link-local addresses to router interfaces
- Configure static IPv6 addressing on PCs, using the router's link-local address as the default gateway
- Verify interface status and end-to-end connectivity for both IPv4 and IPv6

### Network Topology

Topology view: [`01-network-topology-overview.png`](screenshot/01-network-topology-overview.png)

```text
PC1 ── SW1 ──┐ 172.16.20.0/25                       2001:DB8:C0DE:12::/64 ┌── SW3 ── PC3
             G0/0                                                      G0/0
             R1  S0/0/0 .225 ── Internet ── S0/0/1 :1  R2
             G0/1     209.165.200.224/30    2001:DB8:C0DE:11::/64      G0/1
PC2 ── SW2 ──┘ 172.16.20.128/25        │            2001:DB8:C0DE:13::/64 └── SW4 ── PC4
                                       │
                               Dual Stack Server
                         64.100.1.10 / 2001:DB8:100:1::A
```

R1 is IPv4-only, and R2 is IPv6-only in this activity. The serial links and the Internet cloud were preconfigured; this lab did not configure them.

### Addressing Table

**IPv4**

| Device | Interface | IPv4 Address | Subnet Mask | Default Gateway | Evidence |
|---|---|---|---|---|---|
| R1 | G0/0 | `172.16.20.1` | `255.255.255.128` (/25) | N/A | [02](screenshot/02-r1-ipv4-interface-configuration-and-verification.png) |
| R1 | G0/1 | `172.16.20.129` | `255.255.255.128` (/25) | N/A | [02](screenshot/02-r1-ipv4-interface-configuration-and-verification.png) |
| R1 | S0/0/0 | `209.165.200.225` | `/30` | N/A | [02](screenshot/02-r1-ipv4-interface-configuration-and-verification.png) (address), [01](screenshot/01-network-topology-overview.png) (prefix label) |
| PC1 | NIC | `172.16.20.10` | `255.255.255.128` (/25) | `172.16.20.1` | [03](screenshot/03-pc1-ipv4-configuration.png) |
| PC2 | NIC | `172.16.20.138` | `255.255.255.128` (/25) | `172.16.20.129` | [04](screenshot/04-pc2-ipv4-configuration.png) |
| Dual Stack Server | NIC | `64.100.1.10` | Not captured | Not captured | [01](screenshot/01-network-topology-overview.png) (label), ping replies in [05](screenshot/05-pc1-ipv4-connectivity-test.png) and [06](screenshot/06-pc2-ipv4-connectivity-test.png) |

**IPv6**

| Device | Interface | IPv6 Address / Prefix | Link-Local | Default Gateway | Evidence |
|---|---|---|---|---|---|
| R2 | G0/0 | `2001:DB8:C0DE:12::1/64` | `FE80::2` | N/A | [07](screenshot/07-r2-ipv6-interface-configuration-and-verification-redacted.png) |
| R2 | G0/1 | `2001:DB8:C0DE:13::1/64` | `FE80::2` | N/A | [07](screenshot/07-r2-ipv6-interface-configuration-and-verification-redacted.png) |
| R2 | S0/0/1 | `2001:DB8:C0DE:11::1/64` | `FE80::207:ECFF:FE03:4702` (EUI-64) | N/A | [07](screenshot/07-r2-ipv6-interface-configuration-and-verification-redacted.png) (address), [01](screenshot/01-network-topology-overview.png) (prefix label) |
| PC3 | NIC | `2001:DB8:C0DE:12::A/64` | `FE80::2E0:B0FF:FE66:2D40` | `FE80::2` | [08](screenshot/08-pc3-ipv6-configuration.png) |
| PC4 | NIC | `2001:DB8:C0DE:13::A/64` | `FE80::201:63FF:FE01:7390` | `FE80::2` | [09](screenshot/09-pc4-ipv6-configuration.png) |
| Dual Stack Server | NIC | `2001:DB8:100:1::A` | Not captured | Not captured | [01](screenshot/01-network-topology-overview.png) (label), ping replies in [10](screenshot/10-pc3-ipv6-connectivity-test.png) and [11](screenshot/11-pc4-ipv6-connectivity-test.png) |

The same link-local address `FE80::2` is configured on both R2 LAN interfaces. That is valid, because a link-local address only needs to be unique on its own link. It gives PC3 and PC4 an identical, predictable default gateway.

### Devices and Interfaces

| Device | Interface | Status (from `show` output) |
|---|---|---|
| R1 | G0/0, G0/1, S0/0/0 | up/up |
| R1 | S0/0/1, Vlan1 | administratively down/down |
| R2 | G0/0, G0/1, S0/0/1 | up/up |
| R2 | S0/0/0, Vlan1 | administratively down/down |

### Implementation Steps

**R1 – IPv4** ([02](screenshot/02-r1-ipv4-interface-configuration-and-verification.png))

```text
R1(config)#interface gigabitEthernet 0/0
R1(config-if)#ip address 172.16.20.1 255.255.255.128
R1(config-if)#no shutdown
R1(config)#interface gigabitEthernet 0/1
R1(config-if)#ip address 172.16.20.129 255.255.255.128
R1(config-if)#no shutdown
```

**PC1 and PC2:** static IPv4 address, mask, and default gateway set in *Desktop > IP Configuration* ([03](screenshot/03-pc1-ipv4-configuration.png), [04](screenshot/04-pc2-ipv4-configuration.png)).

**R2 – IPv6** ([07](screenshot/07-r2-ipv6-interface-configuration-and-verification-redacted.png))

```text
R2(config)#ipv6 unicast-routing
R2(config)#interface gigabitEthernet 0/0
R2(config-if)#ipv6 address 2001:DB8:C0DE:12::1/64
R2(config-if)#ipv6 address FE80::2 link-local
R2(config-if)#no shutdown
R2(config)#interface gigabitEthernet 0/1
R2(config-if)#ipv6 address 2001:DB8:C0DE:13::1/64
R2(config-if)#ipv6 address FE80::2 link-local
R2(config-if)#no shutdown
```

**PC3 and PC4:** static IPv6 address, `/64` prefix, and default gateway `FE80::2` set in *Desktop > IP Configuration* ([08](screenshot/08-pc3-ipv6-configuration.png), [09](screenshot/09-pc4-ipv6-configuration.png)).

### Verification and Testing

**Commands used**

| Command | Device | Purpose |
|---|---|---|
| `show ip interface brief` | R1 | Confirm IPv4 addresses and up/up status |
| `show ipv6 interface brief` | R2 | Confirm global unicast and link-local addresses and up/up status |
| `ping <address>` | PC1, PC2, PC3, PC4 | Test reachability to the gateway, the other LAN, and the server |

**IPv4 connectivity** ([05](screenshot/05-pc1-ipv4-connectivity-test.png), [06](screenshot/06-pc2-ipv4-connectivity-test.png))

| Source | Destination | Result | TTL |
|---|---|---|---|
| PC1 | `172.16.20.1` (R1 G0/0) | 4/4 received | 255 |
| PC1 | `172.16.20.138` (PC2) | 3/4 received; first request timed out | 127 |
| PC1 | `64.100.1.10` (server) | 3/4 received; first request timed out | 126 |
| PC2 | `172.16.20.10` (PC1) | 4/4 received | 127 |
| PC2 | `64.100.1.10` (server) | 4/4 received | 126 |

**IPv6 connectivity** ([10](screenshot/10-pc3-ipv6-connectivity-test.png), [11](screenshot/11-pc4-ipv6-connectivity-test.png))

| Source | Destination | Result | Hop limit |
|---|---|---|---|
| PC3 | `2001:DB8:C0DE:12::1` (R2 G0/0) | 4/4 received | 255 |
| PC3 | `2001:DB8:C0DE:13::A` (PC4) | 4/4 received | 127 |
| PC3 | `2001:DB8:100:1::A` (server) | 4/4 received | 126 |
| PC4 | `2001:DB8:C0DE:13::1` (R2 G0/1) | 4/4 received | 255 |
| PC4 | `2001:DB8:C0DE:12::A` (PC3) | 4/4 received | 127 |
| PC4 | `2001:DB8:100:1::A` (server) | 4/4 received | 126 |

Every tested destination replied. The TTL/hop-limit values match the topology:
- 255 is a reply from the directly connected router.
- 127 is one router hop.
- 126 is two router hops to the server.

### Screenshots / Evidence

All 11 screenshots are indexed in [`screenshot/README.md`](screenshot/README.md).

| No. | Screenshot | Shows |
|---|---|---|
| 01 | [`01-network-topology-overview.png`](screenshot/01-network-topology-overview.png) | Activity topology with IPv4/IPv6 network labels and server addresses |
| 02 | [`02-r1-ipv4-interface-configuration-and-verification.png`](screenshot/02-r1-ipv4-interface-configuration-and-verification.png) | R1 G0/0 and G0/1 IPv4 configuration, then `show ip interface brief` |
| 03 | [`03-pc1-ipv4-configuration.png`](screenshot/03-pc1-ipv4-configuration.png) | PC1 `172.16.20.10/25`, gateway `172.16.20.1` |
| 04 | [`04-pc2-ipv4-configuration.png`](screenshot/04-pc2-ipv4-configuration.png) | PC2 `172.16.20.138/25`, gateway `172.16.20.129` |
| 05 | [`05-pc1-ipv4-connectivity-test.png`](screenshot/05-pc1-ipv4-connectivity-test.png) | PC1 pings R1 G0/0, PC2, and the server |
| 06 | [`06-pc2-ipv4-connectivity-test.png`](screenshot/06-pc2-ipv4-connectivity-test.png) | PC2 pings PC1 and the server |
| 07 | [`07-r2-ipv6-interface-configuration-and-verification-redacted.png`](screenshot/07-r2-ipv6-interface-configuration-and-verification-redacted.png) | R2 `ipv6 unicast-routing`, G0/0 and G0/1 IPv6 configuration, then `show ipv6 interface brief` |
| 08 | [`08-pc3-ipv6-configuration.png`](screenshot/08-pc3-ipv6-configuration.png) | PC3 `2001:DB8:C0DE:12::A/64`, gateway `FE80::2` |
| 09 | [`09-pc4-ipv6-configuration.png`](screenshot/09-pc4-ipv6-configuration.png) | PC4 `2001:DB8:C0DE:13::A/64`, gateway `FE80::2` |
| 10 | [`10-pc3-ipv6-connectivity-test.png`](screenshot/10-pc3-ipv6-connectivity-test.png) | PC3 pings R2 G0/0, PC4, and the server |
| 11 | [`11-pc4-ipv6-connectivity-test.png`](screenshot/11-pc4-ipv6-connectivity-test.png) | PC4 pings R2 G0/1, PC3, and the server |

Screenshot 07 originally showed the enable password, typed by mistake at the `R2#` prompt and echoed in the resulting DNS lookup message. The published copy blacks out only those two occurrences. The unredacted original is kept privately outside the repository.

### Troubleshooting

- **First ping timed out (PC1 → PC2 and PC1 → server):** the first echo request was lost while ARP resolved the next-hop MAC address. All later requests succeeded, and PC2's later pings had no loss. No fault was present.
- **`Translating "..."...domain server` on R2:** the enable password was typed again at the privileged prompt. IOS treated the unknown word as a hostname and tried a DNS lookup. This is harmless, but it exposes the password on screen, so the published screenshot is redacted. `no ip domain-lookup` would prevent the lookup delay.

### Key Concepts Learned

- A `/25` mask (`255.255.255.128`) splits `172.16.20.0/24` into two subnets with 126 usable hosts each: `.1–.126` and `.129–.254`.
- IPv6 routing on a Cisco router requires `ipv6 unicast-routing`. Interfaces then accept global unicast addresses and optional static link-local addresses.
- Static link-local addresses such as `FE80::2` make the IPv6 default gateway easy to configure and identical on every LAN. Without one, the router uses an EUI-64 link-local address, as seen on R2 S0/0/1.
- IPv6 hosts normally use the router's link-local address, not its global address, as the default gateway.
- TTL/hop-limit values in ping replies reveal how many routers lie on the path.

### References

- Cisco Networking Academy Packet Tracer activity 4.1.3.5 – Configuring IPv4 and IPv6 Interfaces

### Lab Files

| Path | Contents |
|---|---|
| `source/` | Local copy of the Cisco activity file `4.1.3.5 Packet Tracer - Configuring IPv4 and IPv6 Interfaces.pka`. It is not published: `.pka` files are excluded by `.gitignore`, and redistribution permission has not been established. Obtain the activity through your Cisco Networking Academy course. |
| [`screenshot/`](screenshot/README.md) | 11 Packet Tracer screenshots and their index |

SHA-256 of the local `.pka`, recorded 2026-11-16 after the lab was performed (it may differ from the originally distributed file):

```text
4ecf074941fdfee415cd5ae7a848b698e527c37265e6927a0f3672af99b249b0
```
