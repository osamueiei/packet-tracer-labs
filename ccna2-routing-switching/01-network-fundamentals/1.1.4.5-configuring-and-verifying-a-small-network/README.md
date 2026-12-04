# 1.1.4.5 – Configuring and Verifying a Small Network

**Lab ID:** 1.1.4.5 (Cisco activity file: 4.1.4.5)\
**Course:** CCNA 2 – Routing and Switching Essentials\
**Category:** Network Fundamentals\
**Tool:** Cisco Packet Tracer\
**Status:** Completed

### Overview

This lab configures a small routed network and then uses IOS `show` commands to gather interface and routing information.

- **RTA** routes between two directly connected LANs: `10.10.10.0/24` (SW1, PC1) and `10.10.20.0/24` (SW2, PC2).
- **Part 1** applies RTA basic settings and LAN addressing, configures PC1 and PC2, tests connectivity, and gives SW1 a management address and default gateway.
- **Part 2** compares `show ip interface brief`, `show interfaces`, and `show ip interface`, reads the routing table, and observes how the table changes when an interface is shut down and re-enabled.

All results come from screenshots of the running simulation. The `.pka` file is encrypted and was not inspected directly.

### Learning Objectives

From the official activity instructions:

- Part 1: Configure Devices and Verify Connectivity
- Part 2: Gather Information with Show Commands

### Network Topology

Topology view: [`01-network-topology-overview.png`](screenshot/01-network-topology-overview.png)

```text
              10.10.10.0/24
         G0/0 .1 ──── SW1 (.2) ──── PC1 (.10)
        /
     RTA
        \
         G0/1 .1 ──── SW2 (.2) ──── PC2 (.10)
              10.10.20.0/24
```

Which SW1 ports connect to RTA and PC1 was not captured. SW1 shows `FastEthernet0/1` and `GigabitEthernet0/1` up ([08](screenshot/08-sw1-show-ip-interface-brief.png)).

### Addressing Table

| Device | Interface | IPv4 Address | Subnet Mask | Default Gateway | Evidence |
|---|---|---|---|---|---|
| RTA | G0/0 | `10.10.10.1` | `255.255.255.0` | N/A | [02](screenshot/02-rta-basic-settings-and-interface-configuration-redacted.png), [03](screenshot/03-rta-show-ip-interface-brief.png) |
| RTA | G0/1 | `10.10.20.1` | `255.255.255.0` | N/A | [02](screenshot/02-rta-basic-settings-and-interface-configuration-redacted.png), [03](screenshot/03-rta-show-ip-interface-brief.png) |
| SW1 | VLAN 1 | `10.10.10.2` | `255.255.255.0` | `10.10.10.1` | [07](screenshot/07-sw1-management-interface-configuration.png), [08](screenshot/08-sw1-show-ip-interface-brief.png), [09](screenshot/09-sw1-default-gateway-verification.png) |
| SW2 | VLAN 1 | `10.10.20.2` | `255.255.255.0` | `10.10.20.1` | Not verified (activity instructions and topology label [01](screenshot/01-network-topology-overview.png) only) |
| PC1 | NIC | `10.10.10.10` | `255.255.255.0` | `10.10.10.1` | [04](screenshot/04-pc1-ipv4-configuration.png) |
| PC2 | NIC | `10.10.20.10` | `255.255.255.0` | `10.10.20.1` | [05](screenshot/05-pc2-ipv4-configuration.png) |

SW2 is not configured in this activity, and no screenshot shows its configuration.

### Devices and Interfaces

| Device | Interface | Status (from `show` output) | Evidence |
|---|---|---|---|
| RTA | G0/0 | up/up; description `Link to SW1 - LAN 10.10.10.0/24`; MAC `0004.9ae8.b901` | [03](screenshot/03-rta-show-ip-interface-brief.png), [11](screenshot/11-rta-show-interfaces-g0-0.png) |
| RTA | G0/1 | up/up | [03](screenshot/03-rta-show-ip-interface-brief.png) |
| RTA | Vlan1 | administratively down/down | [03](screenshot/03-rta-show-ip-interface-brief.png) |
| SW1 | Vlan1 | up/up | [08](screenshot/08-sw1-show-ip-interface-brief.png) |
| SW1 | Fa0/1, Gi0/1 | up/up | [08](screenshot/08-sw1-show-ip-interface-brief.png) |
| SW1 | Fa0/2–Fa0/24, Gi0/2 | down/down | [08](screenshot/08-sw1-show-ip-interface-brief.png) |

### Implementation Steps

**RTA – basic settings and LAN interfaces** ([02](screenshot/02-rta-basic-settings-and-interface-configuration-redacted.png))

Line passwords and enable secret configured per the activity. Their values are omitted here and blacked out in the screenshot.

```text
RTA(config)#hostname RTA
RTA(config)#no ip domain-lookup
RTA(config)#banner motd #Authorized Access Only - RTA#
RTA(config)#enable secret <omitted>
RTA(config)#line console 0
RTA(config-line)# password <omitted>
RTA(config-line)# login
RTA(config)#line vty 0 15
RTA(config-line)# password <omitted>
RTA(config-line)# login
RTA(config)#interface gigabitEthernet 0/0
RTA(config-if)# description Link to SW1 - LAN 10.10.10.0/24
RTA(config-if)# ip address 10.10.10.1 255.255.255.0
RTA(config-if)# no shutdown
RTA(config)#interface gigabitEthernet 0/1
RTA(config-if)# description Link to SW2 - LAN 10.10.20.0/24
RTA(config-if)# ip address 10.10.20.1 255.255.255.0
RTA(config-if)# no shutdown
RTA#copy running-config startup-config
[OK]
```

The MOTD banner was configured, as shown in screenshot 02, but the new banner was not captured on screen. The login in the same screenshot shows the banner `This is RTA router`, which was already present before the new banner was configured.

**PC1 and PC2:** static IPv4 address, mask, and default gateway set in *Desktop > IP Configuration* ([04](screenshot/04-pc1-ipv4-configuration.png), [05](screenshot/05-pc2-ipv4-configuration.png)).

**SW1 – management interface** ([07](screenshot/07-sw1-management-interface-configuration.png))

```text
SW1(config)#hostname SW1
SW1(config)#no ip domain-lookup
SW1(config)#interface vlan 1
SW1(config-if)# ip address 10.10.10.2 255.255.255.0
SW1(config-if)# no shutdown
SW1(config)#ip default-gateway 10.10.10.1
SW1#copy running-config startup-config
[OK]
```

**RTA – G0/0 shutdown test** ([14](screenshot/14-rta-g0-0-shutdown-routing-table.png), [16](screenshot/16-rta-g0-0-no-shutdown-routing-table.png))

```text
RTA(config)#interface gigabitEthernet 0/0
RTA(config-if)# shutdown
RTA(config-if)# end
RTA#show ip route
...
RTA(config)#interface gigabitEthernet 0/0
RTA(config-if)# no shutdown
RTA(config-if)# end
RTA#show ip route
```

### Verification and Testing

**Commands used**

| Command | Device | Purpose |
|---|---|---|
| `show ip interface brief` | RTA, SW1 | Interface IP addresses and up/down status |
| `show running-config \| include default-gateway` | SW1 | Confirm the default gateway |
| `show interfaces gigabitEthernet 0/0` | RTA | Layer 1/2 detail: status, MAC, description, counters |
| `show ip interface gigabitEthernet 0/0` | RTA | Layer 3 detail: address/prefix, broadcast address, IP features |
| `show ip route`, `show ip route connected` | RTA | Routing table contents |
| `ping <address>` | PC1, PC2, RTA | Reachability tests |

**Connectivity**

| Source | Destination | Result | TTL | Evidence |
|---|---|---|---|---|
| PC1 | `10.10.20.1` (RTA G0/1) | Sent 4, Received 4, Lost 0 (0% loss) | 255 | [06](screenshot/06-pc1-connectivity-test.png) |
| PC1 | `10.10.20.10` (PC2) | Sent 4, Received 4, Lost 0 (0% loss) | 127 | [06](screenshot/06-pc1-connectivity-test.png) |
| PC2 | `10.10.10.2` (SW1), first attempt | Sent 4, Received 2, Lost 2 (50% loss); first two requests timed out | 254 | [10](screenshot/10-pc2-ping-sw1-management-address.png) |
| PC2 | `10.10.10.2` (SW1), retry | Sent 4, Received 4, Lost 0 (0% loss) | 254 | [10](screenshot/10-pc2-ping-sw1-management-address.png) |
| RTA | `10.10.10.10` (PC1), G0/0 shut down | Success rate 0 percent (0/5) | N/A | [15](screenshot/15-rta-ping-pc1-failed-and-interface-brief.png) |

The TTL values match the topology:
- 255 is a reply from a router interface; IOS starts at 255.
- 127 is PC2's reply (PC start value 128) after one router hop.
- 254 is SW1's reply (IOS start value 255) after one router hop.

**Part 2 Step 1 – interface show commands**

| Question | Answer | Evidence |
|---|---|---|
| Which commands show port status? | All three: `show ip interface brief` (Status/Protocol columns), `show interfaces` and `show ip interface` (`is up, line protocol is up`) | [03](screenshot/03-rta-show-ip-interface-brief.png), [11](screenshot/11-rta-show-interfaces-g0-0.png), [12](screenshot/12-rta-show-ip-interface-g0-0.png) |
| Which shows only the IP address, without the mask? | `show ip interface brief` | [03](screenshot/03-rta-show-ip-interface-brief.png) |
| Which shows the interface description? | `show interfaces` (`Description: Link to SW1 - LAN 10.10.10.0/24`) | [11](screenshot/11-rta-show-interfaces-g0-0.png) |
| Which shows the IP broadcast address? | `show ip interface` (`Broadcast address is 255.255.255.255`) | [12](screenshot/12-rta-show-ip-interface-g0-0.png) |
| Which shows the MAC address? | `show interfaces` (`address is 0004.9ae8.b901`) | [11](screenshot/11-rta-show-interfaces-g0-0.png) |

**Part 2 Step 2 – routing table**

| Question | Answer | Evidence |
|---|---|---|
| How many networks does the router know? | 4 routes: `10.0.0.0/8 is variably subnetted, 4 subnets, 2 masks`. These are 2 connected networks (`10.10.10.0/24`, `10.10.20.0/24`, which are also the only entries in `show ip route connected`) and 2 local `/32` routes | [13](screenshot/13-rta-show-ip-route-and-connected.png) |
| What does `L` mean? | Local (codes legend: `L - local`) | [13](screenshot/13-rta-show-ip-route-and-connected.png) |
| What does the `/32` prefix indicate? | A host route for one address: the router's own interface address (`10.10.10.1/32` on G0/0, `10.10.20.1/32` on G0/1) | [13](screenshot/13-rta-show-ip-route-and-connected.png) |

**Part 2 Step 3 – effect of shutting down G0/0**

| Question | Answer | Evidence |
|---|---|---|
| After shutting down G0/0, how many networks remain? | 2 subnets, both on G0/1: `C 10.10.20.0/24` and `L 10.10.20.1/32` | [14](screenshot/14-rta-g0-0-shutdown-routing-table.png) |
| Does a ping to PC1 succeed? | No. `Success rate is 0 percent (0/5)` | [15](screenshot/15-rta-ping-pc1-failed-and-interface-brief.png) |
| What is the G0/0 status? | `administratively down` / `down` | [15](screenshot/15-rta-ping-pc1-failed-and-interface-brief.png) |
| Does the routing table repopulate after `no shutdown`? | Yes. G0/0 changes state to up, and the table returns to 4 subnets | [16](screenshot/16-rta-g0-0-no-shutdown-routing-table.png) |
| What does this imply about routes in the table? | Connected and local routes are installed only while their interface is up/up. They are removed when the interface goes down and restored when it comes back up | [13](screenshot/13-rta-show-ip-route-and-connected.png), [14](screenshot/14-rta-g0-0-shutdown-routing-table.png), [16](screenshot/16-rta-g0-0-no-shutdown-routing-table.png) |

### Screenshots / Evidence

All 16 screenshots are indexed in [`screenshot/README.md`](screenshot/README.md).

| No. | Screenshot | Shows |
|---|---|---|
| 01 | [`01-network-topology-overview.png`](screenshot/01-network-topology-overview.png) | Activity topology with network and host address labels |
| 02 | [`02-rta-basic-settings-and-interface-configuration-redacted.png`](screenshot/02-rta-basic-settings-and-interface-configuration-redacted.png) | RTA login, basic settings, G0/0 and G0/1 configuration, and save |
| 03 | [`03-rta-show-ip-interface-brief.png`](screenshot/03-rta-show-ip-interface-brief.png) | RTA G0/0 `10.10.10.1` and G0/1 `10.10.20.1` up/up |
| 04 | [`04-pc1-ipv4-configuration.png`](screenshot/04-pc1-ipv4-configuration.png) | PC1 `10.10.10.10/24`, gateway `10.10.10.1` |
| 05 | [`05-pc2-ipv4-configuration.png`](screenshot/05-pc2-ipv4-configuration.png) | PC2 `10.10.20.10/24`, gateway `10.10.20.1` |
| 06 | [`06-pc1-connectivity-test.png`](screenshot/06-pc1-connectivity-test.png) | PC1 pings RTA G0/1 and PC2 |
| 07 | [`07-sw1-management-interface-configuration.png`](screenshot/07-sw1-management-interface-configuration.png) | SW1 VLAN 1 `10.10.10.2/24`, default gateway `10.10.10.1`, save |
| 08 | [`08-sw1-show-ip-interface-brief.png`](screenshot/08-sw1-show-ip-interface-brief.png) | SW1 Vlan1 `10.10.10.2` up/up |
| 09 | [`09-sw1-default-gateway-verification.png`](screenshot/09-sw1-default-gateway-verification.png) | `ip default-gateway 10.10.10.1` in the running configuration |
| 10 | [`10-pc2-ping-sw1-management-address.png`](screenshot/10-pc2-ping-sw1-management-address.png) | PC2 pings SW1: 2/4, then 4/4 on retry |
| 11 | [`11-rta-show-interfaces-g0-0.png`](screenshot/11-rta-show-interfaces-g0-0.png) | G0/0 status, MAC address, description |
| 12 | [`12-rta-show-ip-interface-g0-0.png`](screenshot/12-rta-show-ip-interface-g0-0.png) | G0/0 address/prefix and broadcast address |
| 13 | [`13-rta-show-ip-route-and-connected.png`](screenshot/13-rta-show-ip-route-and-connected.png) | Full routing table and connected routes |
| 14 | [`14-rta-g0-0-shutdown-routing-table.png`](screenshot/14-rta-g0-0-shutdown-routing-table.png) | G0/0 shut down; routing table reduced to G0/1 routes |
| 15 | [`15-rta-ping-pc1-failed-and-interface-brief.png`](screenshot/15-rta-ping-pc1-failed-and-interface-brief.png) | Failed ping to PC1; G0/0 administratively down |
| 16 | [`16-rta-g0-0-no-shutdown-routing-table.png`](screenshot/16-rta-g0-0-no-shutdown-routing-table.png) | G0/0 re-enabled; routing table restored |

Screenshot 02 originally showed the line passwords and enable secret in plain text. The published copy blacks out only those values. The unredacted original is kept privately outside the repository.

### Troubleshooting

- **PC2 → SW1 (`10.10.10.2`) first attempt lost 2 of 4 requests:** the first two echo requests timed out, and the remaining two replied with TTL 254. An immediate retry received 4/4 with no configuration change in between ([10](screenshot/10-pc2-ping-sw1-management-address.png)). The likely cause is ARP resolution on both segments on the path, first by RTA for SW1 and then by SW1 for its gateway *(inferred)*. The screenshots do not show ARP tables, so this cause is not verified.
- **Enable secret warning on RTA:** after the `enable secret` command, IOS printed `The enable secret you have chosen is the same as your enable password. This is not recommended. Re-enter the enable secret.` The screenshots do not show a re-entered secret or `show running-config`, so the final enable secret state is not verified ([02](screenshot/02-rta-basic-settings-and-interface-configuration-redacted.png)).
- **New MOTD banner not shown:** the banner command is in screenshot 02, but no later login was captured, so the new banner was never shown on screen.

### Key Concepts Learned

- `show ip interface brief` gives a one-line summary of each interface's address and status. `show interfaces` adds Layer 1/2 detail (MAC address, description, counters). `show ip interface` adds Layer 3 detail (prefix, broadcast address, IP features).
- Each configured and active router interface creates two routes: a connected (`C`) route for the network and a local (`L`) `/32` host route for the interface's own address.
- Connected and local routes depend on interface state. Shutting an interface removes its routes, and the networks behind it become unreachable.
- A Layer 2 switch needs a VLAN 1 address and an `ip default-gateway` to be managed remotely from another subnet.
- Ping TTL values show the sender's starting TTL and the number of router hops.

### References

- Cisco Networking Academy Packet Tracer activity 4.1.4.5 – Configuring and Verifying a Small Network

### Lab Files

| Path | Contents |
|---|---|
| `source/` | Local copy of the Cisco activity file `4.1.4.5 Packet Tracer - Configuring and Verifying a Small Network.pka`. It is not published: `.pka` files are excluded by `.gitignore`, and redistribution permission has not been established. Obtain the activity through your Cisco Networking Academy course. |
| [`screenshot/`](screenshot/README.md) | 16 Packet Tracer screenshots and their index |

SHA-256 of the local `.pka`, recorded 2026-12-04 after the lab was performed (it may differ from the originally distributed file):

```text
4675b766b9d5dd3c95a9acc0461779dc491f0bc8b35241e13e793b61722ef48a
```
