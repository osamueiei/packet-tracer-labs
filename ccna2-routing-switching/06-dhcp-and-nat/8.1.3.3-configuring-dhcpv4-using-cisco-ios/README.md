# 8.1.3.3 – Configuring DHCPv4 Using Cisco IOS

**Lab ID:** 8.1.3.3\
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

R2 (Cisco 1941) becomes the DHCP server for two LANs that it is not directly connected to: the R1 LAN (192.168.10.0/24) and the R3 LAN (192.168.30.0/24). R1 and R3 forward the clients' DHCP requests to R2 as relay agents. R2 is also a DHCP client itself: its G0/1 interface gets an address from the ISP.

Addressing and EIGRP were already configured on the routers; only the DHCP features were added. Both PCs received a lease from the correct pool, both can reach every other device, and the activity scored **100/100** (section 8).

The activity instructions in this `.pka` are in Spanish.

## 2. Objectives

From the activity instructions (**Instructions**):

1. Part 1 – Configure a router as a DHCP server.
2. Part 2 – Configure DHCP relay.
3. Part 3 – Configure a router as a DHCP client.
4. Part 4 – Verify DHCP and connectivity.

![Activity instructions](screenshot/02-activity-instructions.png)

*02 – The activity instructions window (Spanish): title, start of the addressing table, and `Completion: 0/100` in the starting state.*

## 3. Network Topology

Topology view (**Verified**): [`01-network-topology.png`](screenshot/01-network-topology.png)

```text
 DNS server ── S2 ── G0/0 R2 G0/1 ── Internet (ISP) ──┬── www.cisco.com
          192.168.20.0/24 ╱  ╲  209.165.200.224/27    └── www.publicsite.com
                  S0/0/0 ╱    ╲ S0/0/1
            10.1.1.0/30 ╱      ╲ 10.2.2.0/30
                      R1        R3
                      │ G0/0    │ G0/0
                      S1        S3
        192.168.10.0/24         192.168.30.0/24
                      │         │
                     PC1       PC2
```

| Link | Endpoint A | Endpoint B | Evidence |
|---|---|---|---|
| Serial | R2 S0/0/0 | R1 S0/0/0 | **Verified** [01](screenshot/01-network-topology.png); ports **Read** |
| Serial | R2 S0/0/1 | R3 S0/0/1 | **Verified** [01](screenshot/01-network-topology.png); ports **Read** |
| Ethernet | R1 G0/0 | S1 G0/1 (PC1 on F0/1) | **Verified** [01](screenshot/01-network-topology.png); ports **Read** |
| Ethernet | R3 G0/0 | S3 G0/1 (PC2 on F0/1) | **Verified** [01](screenshot/01-network-topology.png); ports **Read** |
| Ethernet | R2 G0/0 | S2 G0/1 (DNS server on F0/2) | **Verified** [01](screenshot/01-network-topology.png); ports **Read** |
| Ethernet | R2 G0/1 | ISP G0/1, through a switch inside the Internet cloud | **Read** |

![Network topology](screenshot/01-network-topology.png)

*01 – Topology before configuration: R2 in the center, the R1 and R3 LANs below, the DNS server on the left. The link from R2 to the Internet is red because G0/1 is still shut down.*

## 4. Addressing Table

From the activity instructions (**Instructions**), with the DHCP results added.

| Device | Interface | IPv4 Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| R1 | G0/0 | 192.168.10.1 | 255.255.255.0 | N/A |
| R1 | S0/0/0 | 10.1.1.1 | 255.255.255.252 | N/A |
| R2 | G0/0 | 192.168.20.1 | 255.255.255.0 | N/A |
| R2 | G0/1 | DHCP → 209.165.200.231 (**Verified** [07](screenshot/07-r2-g01-dhcp-client.png)) | DHCP | N/A |
| R2 | S0/0/0 | 10.1.1.2 | 255.255.255.252 | N/A |
| R2 | S0/0/1 | 10.2.2.2 | 255.255.255.252 | N/A |
| R3 | G0/0 | 192.168.30.1 | 255.255.255.0 | N/A |
| R3 | S0/0/1 | 10.2.2.1 | 255.255.255.252 (see note) | N/A |
| PC1 | NIC | DHCP → 192.168.10.12 (**Verified** [06](screenshot/06-pc1-pc2-ipconfig-all.png)) | 255.255.255.0 | 192.168.10.1 |
| PC2 | NIC | DHCP → 192.168.30.11 (**Verified** [06](screenshot/06-pc1-pc2-ipconfig-all.png)) | 255.255.255.0 | 192.168.30.1 |
| DNS server | NIC | 192.168.20.254 | 255.255.255.0 | 192.168.20.1 |

**Note:** the instructions list R3 S0/0/1 with mask 255.255.255.0. The device is configured with 255.255.255.252 (**Read**), which matches R2 on the same link, so the printed value is an error and the device was not changed.

## 5. DHCP Design

| Pool (on R2) | Network | Excluded | Default router | DNS server | Relay |
|---|---|---|---|---|---|
| `R1-LAN` | 192.168.10.0/24 | 192.168.10.1 – .10 | 192.168.10.1 | 192.168.20.254 | R1 G0/0 → 10.1.1.2 |
| `R3-LAN` | 192.168.30.0/24 | 192.168.30.1 – .10 | 192.168.30.1 | 192.168.20.254 | R3 G0/0 → 10.2.2.2 |

Pool names are case-sensitive. The instructions do not name the relay target; R2's directly connected serial address was used on each side.

## 6. Configuration

### Part 1 – R2 as DHCP server (**Verified**, [03](screenshot/03-r2-excluded-addresses-and-pools.png))

```cisco
R2> enable
R2# configure terminal
R2(config)# ip dhcp excluded-address 192.168.10.1 192.168.10.10
R2(config)# ip dhcp excluded-address 192.168.30.1 192.168.30.10
R2(config)# ip dhcp pool R1-LAN
R2(dhcp-config)# network 192.168.10.0 255.255.255.0
R2(dhcp-config)# default-router 192.168.10.1
R2(dhcp-config)# dns-server 192.168.20.254
R2(dhcp-config)# exit
R2(config)# ip dhcp pool R3-LAN
R2(dhcp-config)# network 192.168.30.0 255.255.255.0
R2(dhcp-config)# default-router 192.168.30.1
R2(dhcp-config)# dns-server 192.168.20.254
R2(dhcp-config)# end
```

![R2 exclusions and pools](screenshot/03-r2-excluded-addresses-and-pools.png)

*03 – R2: the two pools being configured, then `show running-config | section dhcp` with both exclusions and both pools.*

### Part 2 – R1 and R3 as relay agents (**Verified**, [04](screenshot/04-r1-helper-address.png), [05](screenshot/05-r3-helper-address.png))

```cisco
R1(config)# interface GigabitEthernet0/0
R1(config-if)# ip helper-address 10.1.1.2
```

```cisco
R3(config)# interface GigabitEthernet0/0
R3(config-if)# ip helper-address 10.2.2.2
```

The command goes on the **LAN interface that receives the clients' broadcasts**, not on the serial link toward the server.

![R1 relay](screenshot/04-r1-helper-address.png)

*04 – R1: `ip helper-address 10.1.1.2` on G0/0, confirmed by `show ip interface` ("Helper address is 10.1.1.2") and the running configuration.*

![R3 relay](screenshot/05-r3-helper-address.png)

*05 – R3: `ip helper-address 10.2.2.2` on G0/0, confirmed the same way.*

PC1 and PC2 were then switched from static to **DHCP** in Desktop > IP Configuration.

### Part 3 – R2 G0/1 as DHCP client (result **Verified**, [07](screenshot/07-r2-g01-dhcp-client.png); commands **Read**)

```cisco
R2(config)# interface GigabitEthernet0/1
R2(config-if)# ip address dhcp
R2(config-if)# no shutdown
```

Fast Forward Time was used, as the instructions suggest, until R2 had its address and an EIGRP adjacency with the ISP router.

### Save the configuration

```cisco
R1# copy running-config startup-config
R2# copy running-config startup-config
R3# copy running-config startup-config
```

Each returned `[OK]` (**Read**).

## 7. Verification

### PC leases (**Verified**, [06](screenshot/06-pc1-pc2-ipconfig-all.png))

| `ipconfig /all` | PC1 | PC2 |
|---|---|---|
| IPv4 address | 192.168.10.12 | 192.168.30.11 |
| Subnet mask | 255.255.255.0 | 255.255.255.0 |
| Default gateway | 192.168.10.1 | 192.168.30.1 |
| DHCP server | 10.1.1.2 | 10.2.2.2 |
| DNS server | 192.168.20.254 | 192.168.20.254 |

Each address comes from the pool of its own LAN and lies outside the excluded range. The DHCP server address is R2 in both cases, on a different network from the PC, so the relay works.

![PC1 and PC2 ipconfig /all](screenshot/06-pc1-pc2-ipconfig-all.png)

*06 – Composite of PC1 (left) and PC2 (right): `ipconfig /all` with the leased address, gateway, DHCP server and DNS server.*

### R2 as DHCP client (**Verified**, [07](screenshot/07-r2-g01-dhcp-client.png))

```text
R2#show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0     192.168.20.1    YES manual up                    up
GigabitEthernet0/1     209.165.200.231 YES DHCP   up                    up
Serial0/0/0            10.1.1.2        YES manual up                    up
Serial0/0/1            10.2.2.2        YES manual up                    up
```

The `DHCP` method on G0/1 confirms that the address was leased. R2 also formed an EIGRP adjacency with 209.165.200.225 and learned 209.165.202.128/27, the network of the two web servers (**Read**).

![R2 G0/1 as DHCP client](screenshot/07-r2-g01-dhcp-client.png)

*07 – R2: `ip address dhcp` on G0/1 in the running configuration and `show ip interface brief` with 209.165.200.231, method DHCP, up/up. An earlier `show ip dhcp pool` is visible above.*

### Bindings and pools on R2 (**Verified**, [08](screenshot/08-r2-dhcp-binding-and-pool.png))

```text
R2#show ip dhcp binding
IP address       Client-ID/              Lease expiration        Type
                 Hardware address
192.168.10.12    0002.4AA5.1470           --                     Automatic
192.168.30.11    0004.9A97.2535           --                     Automatic
```

The hardware addresses match the physical addresses of PC1 and PC2 in [06](screenshot/06-pc1-pc2-ipconfig-all.png). `show ip dhcp pool` reports one leased address in each pool.

![R2 bindings and pools](screenshot/08-r2-dhcp-binding-and-pool.png)

*08 – R2: `show ip dhcp binding` with both PCs, and `show ip dhcp pool` with one lease each in `R1-LAN` and `R3-LAN`.*

### Connectivity

| Target | From PC1 | From PC2 | Evidence |
|---|---|---|---|
| The other PC | ✅ 4/4 | ✅ 4/4 | **Verified** [09](screenshot/09-final-pings-pc1-pc2.png) |
| www.cisco.com (209.165.202.158) | ✅ 4/4 | ✅ 4/4 | **Verified** [09](screenshot/09-final-pings-pc1-pc2.png) |
| www.publicsite.com (209.165.202.157) | ✅ 4/4 | ✅ 4/4 | **Verified** [09](screenshot/09-final-pings-pc1-pc2.png) |
| DNS server 192.168.20.254 | ✅ 4/4 | ✅ 4/4 | **Read** |
| R1 G0/0 192.168.10.1 | ✅ 4/4 | ✅ 4/4 | **Read** |
| R2 G0/0 192.168.20.1 and G0/1 209.165.200.231 | ✅ 4/4 | ✅ 4/4 | **Read** |
| R3 G0/0 192.168.30.1 | ✅ 4/4 | ✅ 4/4 | **Read** |
| ISP 209.165.200.225 | ✅ 4/4 | ✅ 4/4 | **Read** |

On the first attempt PC1 lost one packet each to PC2, the DNS server and the two web servers, most likely while ARP was resolved; the repeat was 4/4. The web servers were pinged **by name**, so the DNS server address handed out by DHCP works too.

![Final pings](screenshot/09-final-pings-pc1-pc2.png)

*09 – Composite of PC1 (left) and PC2 (right): www.cisco.com, www.publicsite.com and the other PC all reply 4/4.*

## 8. Activity Results

**Verified**, [10](screenshot/10-check-results.png):

| Component | Items | Score |
|---|---|---|
| DHCPv4 Client Configuration | 7/7 | 40/40 |
| DHCPv4 Relay Configuration | 2/2 | 10/10 |
| DHCPv4 Server Configuration | 12/12 | 50/50 |
| **Total** | **21/21** | **100/100** |

![Check Results](screenshot/10-check-results.png)

*10 – Check Results, Assessment Items: score 100/100, 21/21 items correct.*

## 9. Screenshots / Evidence

| # | File | Shows |
|---|---|---|
| 01 | [`01-network-topology.png`](screenshot/01-network-topology.png) | Topology before configuration |
| 02 | [`02-activity-instructions.png`](screenshot/02-activity-instructions.png) | Activity instructions, `Completion: 0/100` |
| 03 | [`03-r2-excluded-addresses-and-pools.png`](screenshot/03-r2-excluded-addresses-and-pools.png) | R2 excluded addresses and both pools |
| 04 | [`04-r1-helper-address.png`](screenshot/04-r1-helper-address.png) | R1 relay on G0/0 |
| 05 | [`05-r3-helper-address.png`](screenshot/05-r3-helper-address.png) | R3 relay on G0/0 |
| 06 | [`06-pc1-pc2-ipconfig-all.png`](screenshot/06-pc1-pc2-ipconfig-all.png) | Composite: leases on PC1 and PC2 |
| 07 | [`07-r2-g01-dhcp-client.png`](screenshot/07-r2-g01-dhcp-client.png) | R2 G0/1 as DHCP client |
| 08 | [`08-r2-dhcp-binding-and-pool.png`](screenshot/08-r2-dhcp-binding-and-pool.png) | R2 bindings and pool usage |
| 09 | [`09-final-pings-pc1-pc2.png`](screenshot/09-final-pings-pc1-pc2.png) | Composite: final pings from both PCs |
| 10 | [`10-check-results.png`](screenshot/10-check-results.png) | Check Results 100/100 |

## 10. Key Concepts Learned

- **The DORA process.** A client gets its address in four messages: **D**iscover (client broadcast: "is there a DHCP server?"), **O**ffer (the server proposes an address), **R**equest (the client asks for that address) and **A**cknowledge (the server confirms the lease and its options, such as gateway and DNS).
- **Excluded addresses.** `ip dhcp excluded-address` keeps the server from leasing addresses that are used statically, such as the gateway (.1). It is a **global** command, not part of the pool. Here .1 to .10 are reserved in each LAN, so .11 is the first address that can be leased.
- **Why a relay is needed.** A Discover is sent to 255.255.255.255, and routers do not forward broadcasts. Without help, PC1's request would stop at R1 and never reach R2. `ip helper-address` makes R1 receive the broadcast and send it to R2 as a **unicast**.
- **How the server picks the pool.** The relay writes the address of its receiving interface into the request (the `giaddr` field). R2 sees 192.168.10.1 or 192.168.30.1 and chooses the pool whose `network` contains it.
- **One server for many LANs.** With relays, a single router can serve networks it is not connected to, as long as routing works in both directions. Here EIGRP provides the routes.
- **Reading `show ip dhcp binding`.** Each line is one active lease: the **IP address** leased, the **Client-ID/Hardware address** that identifies the client (compare it with the physical address in `ipconfig /all`), the **lease expiration** (Packet Tracer shows `--`), and the **type** (`Automatic` = assigned from a pool).
- **A router can be a client and a server.** R2 leases addresses to the LANs and gets its own G0/1 address from the ISP with `ip address dhcp`. In `show ip interface brief`, the Method column shows `DHCP` instead of `manual`.

## 11. Limitations

- The instructions give R3 S0/0/1 the mask 255.255.255.0; the device uses 255.255.255.252, which is correct for the link. The device was left unchanged.
- PC1 received 192.168.10.12, while the sample output in the instructions shows 192.168.10.11. The lease is valid: it comes from the correct pool, is outside the excluded range, and R2 reported no address conflict.
- `show ip dhcp pool` in Packet Tracer reports 2 excluded addresses per pool, not the 10 that are excluded in each LAN. The running configuration in screenshot 03 shows the actual ranges.
- Screenshots 06 and 09 are composites of two Command Prompt windows placed side by side; each window is an unedited capture. Screenshot 01 is cropped to the topology.
- Pings to the routers, the DNS server and the ISP were read from the Command Prompt and are not in the screenshots.

## 12. References

- Cisco Networking Academy Packet Tracer activity 8.1.3.3 – Configuring DHCPv4 Using Cisco IOS

## 13. Lab Files

| Path | Contents |
|---|---|
| `source/` | Local copy of the Cisco activity file `8.1.3.3 Packet Tracer - Configuring DHCPv4 Using Cisco IOS.pka`, saved with the configuration applied. It is not published: `.pka` files are excluded by `.gitignore`, and redistribution permission has not been established. Obtain the activity through your Cisco Networking Academy course. |
| [`screenshot/`](screenshot/) | 10 Packet Tracer screenshots |

SHA-256 of the local `.pka`, recorded 2026-12-20 after the lab was performed (it may differ from the originally distributed file):

```text
a5ed41031d2aab26a2c5b2647dd2bc80bfd7a277c9948257e17607e030f9061e
```
