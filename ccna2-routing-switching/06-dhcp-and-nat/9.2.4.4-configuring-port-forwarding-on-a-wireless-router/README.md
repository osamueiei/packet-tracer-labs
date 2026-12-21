# 9.2.4.4 – Configuring Port Forwarding on a Wireless Router

**Lab ID:** 9.2.4.4\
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

ServidorA hosts a game web page in a home network behind the wireless router LA. LA gives the whole home network one public address, 209.165.134.1, so a friend on the Internet (PCA) cannot reach the server: LA does not know where to send a request that arrives from outside.

In this lab, LA is configured through its web interface to forward TCP port 80 on its Internet address to ServidorA (192.168.0.2). After that, PCA opened `http://209.165.134.1` and saw the game server page. The activity scored **100/100** (section 9). Its instructions are in Spanish.

## 2. Objectives

From the activity (**Verified** [02](screenshot/02-activity-instructions.png)):

1. Configure port forwarding.
2. Verify remote connectivity to ServidorA.

![Activity instructions](screenshot/02-activity-instructions.png)

*02 – The activity instructions window (Spanish) with the addressing table, captured before the configuration with `Completion: 0/100`.*

## 3. Network Topology

Topology view (**Verified**): [`01-network-topology.png`](screenshot/01-network-topology.png)

```text
 Friend's home              "Internet" cloud                      Your home
                                                                  ┌── Computadora portátilA (wireless) 192.168.0.100
 PCA ── Switch0 ── G0/1 RA G0/0 ── Switch1 ── Internet port  LA ──┤
 192.168.0.100     192.168.0.1   209.165.134.2      209.165.134.1 └── Ethernet 1 ── ServidorA 192.168.0.2
 192.168.0.0/24          209.165.134.0/30                         192.168.0.0/24
```

RA and the two switches sit inside the "Internet" cloud (**Read**).

| Link | Endpoint A | Endpoint B | Evidence |
|---|---|---|---|
| LA WAN | LA Internet port | Switch1 Fa0/1 → RA G0/0 | **Verified** [01](screenshot/01-network-topology.png); ports **Read** |
| LA LAN, wired | LA Ethernet 1 | ServidorA Fa0 | **Verified** [01](screenshot/01-network-topology.png); ports **Read** |
| LA LAN, wireless | LA Wireless | Computadora portátilA Wireless0 | **Verified** [01](screenshot/01-network-topology.png); ports **Read** |
| Friend's LAN | RA G0/1 | Switch0 Fa0/1 → PCA Fa0 | **Verified** [01](screenshot/01-network-topology.png); ports **Read** |

![Network topology](screenshot/01-network-topology.png)

*01 – Topology: PCA on the left, the Internet cloud, LA with ServidorA and the laptop on the right.*

## 4. Addressing Table

| Device | Interface | IPv4 address | Default gateway | Evidence |
|---|---|---|---|---|
| LA | Internet | 209.165.134.1/30 (DHCP from RA) | 209.165.134.2 | **Verified** [04](screenshot/04-la-status-internet-ip.png) |
| LA | LAN | 192.168.0.1/24 | N/A | **Verified** [02](screenshot/02-activity-instructions.png) |
| ServidorA | NIC | 192.168.0.2/24 | Not read | Address **Verified** [05](screenshot/05-la-single-port-forwarding-http.png) (To IP Address); mask **Read** |
| Computadora portátilA | Wireless0 | 192.168.0.100/24 | Not read | **Read** |
| RA | G0/0 | 209.165.134.2/30 | N/A | **Read** |
| RA | G0/1 | 192.168.0.1/24 | N/A | **Read** |
| PCA | NIC | 192.168.0.100/24 (DHCP from RA) | 192.168.0.1 | **Verified** [07](screenshot/07-pca-ipconfig-and-direct-private-ip-test.png) |

RA, the "Internet" router, was already configured (**Read**):

- DHCP pool `Linksys` for 209.165.134.0/30 (gives LA 209.165.134.1) and pool `PCA` for 192.168.0.0/24 (gives PCA 192.168.0.100).
- PAT for the friend's LAN: `ip nat inside source list 101 interface GigabitEthernet0/0 overload`. PCA's requests therefore reach LA from 209.165.134.2.
- A default route out of G0/0.

Port forwarding settings on LA:

| Item | Value | Source |
|---|---|---|
| Login | `http://192.168.0.1` from the laptop's browser, user `admin`, password `cisco123` | **Instructions** |
| Page | Applications & Gaming → Single Port Forwarding | **Verified** [05](screenshot/05-la-single-port-forwarding-http.png) |
| Application Name | HTTP (TCP, external port 80 → internal port 80) | **Verified** [05](screenshot/05-la-single-port-forwarding-http.png); ports and protocol **Verified** [08](screenshot/08-check-results.png) |
| To IP Address | 192.168.0.2 (ServidorA) | **Verified** [05](screenshot/05-la-single-port-forwarding-http.png) |
| Enabled | Checked | **Verified** [05](screenshot/05-la-single-port-forwarding-http.png) |
| Save | Save Settings | **Instructions** |

## 5. Starting State – Before Port Forwarding

| Test | Result | Evidence |
|---|---|---|
| PCA opens `http://209.165.134.1` | `Request Timeout` | **Verified** [03](screenshot/03-before-port-forwarding-pca-browser-fail.png) |

LA had its Internet address (**Read**, later **Verified** [04](screenshot/04-la-status-internet-ip.png)) and the path to it was in place. The request reached LA, but LA had no rule for TCP port 80 arriving from the Internet, so nothing answered (**Inferred**).

![Before port forwarding](screenshot/03-before-port-forwarding-pca-browser-fail.png)

*03 – PCA's browser before port forwarding.*

## 6. Part 1 – Configure Port Forwarding

Configured in LA's web interface from Computadora portátilA's browser (**Instructions**):

1. Browse to `http://192.168.0.1` and log in as `admin` / `cisco123`.
2. Status → Router: the Internet IP address is 209.165.134.1 (**Verified** [04](screenshot/04-la-status-internet-ip.png)). This is the address the friend must use.
3. Applications & Gaming → Single Port Forwarding. On the first row: Application Name **HTTP**, To IP Address **192.168.0.2**, **Enabled** checked (**Verified** [05](screenshot/05-la-single-port-forwarding-http.png)).
4. Save Settings.

![LA status](screenshot/04-la-status-internet-ip.png)

*04 – LA's Status → Router page: Internet IP address 209.165.134.1, mask 255.255.255.252, gateway 209.165.134.2, obtained by DHCP.*

![LA single port forwarding](screenshot/05-la-single-port-forwarding-http.png)

*05 – LA's Single Port Forwarding page: HTTP forwarded to 192.168.0.2, Enabled.*

## 7. Part 2 – Verify Remote Connectivity to ServidorA

| # | Check | Result | Evidence |
|---|---|---|---|
| 1 | PCA has an address | ✅ 192.168.0.100/24, gateway 192.168.0.1 | **Verified** [07](screenshot/07-pca-ipconfig-and-direct-private-ip-test.png) |
| 2 | PCA opens `http://209.165.134.1` | ✅ "Game Server Lobby – You may now play!" | **Verified** [06](screenshot/06-after-port-forwarding-pca-game-page.png) |
| 3 | PCA opens ServidorA's private address `http://192.168.0.2` | ❌ `Request Timeout` | **Verified** [07](screenshot/07-pca-ipconfig-and-direct-private-ip-test.png); reason **Inferred** (see below) |

![After port forwarding](screenshot/06-after-port-forwarding-pca-game-page.png)

*06 – PCA's browser after port forwarding: the game server page, reached through LA's public address.*

![PCA ipconfig and private IP test](screenshot/07-pca-ipconfig-and-direct-private-ip-test.png)

*07 – Composite: PCA's `ipconfig` before (no address) and after DHCP, and the failed request to 192.168.0.2.*

About check 3: a private address is not routed on the Internet, so an outside host can never reach ServidorA as 192.168.0.2. In this topology the test cannot show that cleanly, because PCA's own LAN is also 192.168.0.0/24: PCA treats 192.168.0.2 as a local address and looks for it on its own switch, where no such host exists (**Inferred** from the addressing). The result is the same, but the reason is the overlap, not LA.

## 8. How the Request Reaches ServidorA

**Inferred** from the settings and the successful test:

| Step | Source | Destination | Done by |
|---|---|---|---|
| PCA sends the request | 192.168.0.100:port | 209.165.134.1:80 | PCA |
| RA translates the friend's address | 209.165.134.2:port | 209.165.134.1:80 | RA (PAT) |
| LA forwards port 80 inside | 209.165.134.2:port | **192.168.0.2:80** | LA (port forwarding) |
| ServidorA replies; LA and RA reverse both translations | | | LA, RA |

## 9. Activity Results

**Verified**, [08](screenshot/08-check-results.png):

| Component | Items | Score |
|---|---|---|
| Linksys Port Forwarding Configuration (LA → Single Port Forwarding: TCP 80 80 TCP 192.168.0.2 Enable) | 1/1 | 100/100 |
| **Total** | **1/1** | **100/100** |

![Check Results](screenshot/08-check-results.png)

*08 – Check Results, Assessment Items: score 100/100, 1/1 item correct.*

## 10. Key Concepts Learned

- **Port forwarding is static PAT.** A home router shares one public address among all its hosts (PAT). Port forwarding adds a fixed entry to that table: *public address + port → private address + port*. Here it is **209.165.134.1:80 (TCP) → 192.168.0.2:80**. On an IOS router the same rule would be `ip nat inside source static tcp 192.168.0.2 80 209.165.134.1 80`.
- **Why the server cannot be reached without it.** PAT entries are created only by traffic that starts inside. A request that starts outside arrives for 209.165.134.1:80, and without a matching entry LA does not know which of its inside hosts should get it, so it drops it. The server's real address, 192.168.0.2, is private and is never routed on the Internet.
- **What maps to what.** Outside hosts use LA's public address and the public port (209.165.134.1, TCP 80). LA changes the destination to the inside server's private address and port (192.168.0.2, TCP 80). Only that one port is forwarded: other ports on 209.165.134.1 still lead nowhere.
- **Public and private ports can differ.** Single Port Forwarding has separate External and Internal Port fields. For example, external 8080 could be sent to internal 80, so the server keeps its normal port while the public port changes.
- **The public address must be stable.** LA gets 209.165.134.1 by DHCP from the provider. If it changed, the friend's bookmark would break. A static address or dynamic DNS solves that in real homes.
- **Security trade-off.** An open port lets *anyone* on the Internet reach that service on the server, not just the friend. Any weakness in the web server becomes reachable from outside, and a compromised server is inside the home LAN, next to the other devices. Good practice: forward only the ports that are needed, only to the host that needs them, keep that host patched, disable the rule when it is not in use, and consider a DMZ/separate network for exposed servers.

## 11. Limitations

- The activity instructions are in Spanish. The first column of the addressing table is headed "El administrador" (the administrator), where "Dispositivo" (device) is meant; the values are not affected.
- PCA was set to static addressing with no IP address in the original activity, so it could not reach the Internet. It was switched to DHCP, as RA has a pool for it, and received 192.168.0.100/24. The instructions do not mention PCA's addressing; this change is not graded.
- The friend's LAN (RA, PCA) and the home LAN (LA) both use 192.168.0.0/24, and RA and LA both use 192.168.0.1. This is why the direct test to 192.168.0.2 from PCA cannot show NAT behaviour (section 7).
- The Single Port Forwarding page shows "---" for the ports and protocol of the predefined HTTP application; the values TCP 80 → 80 appear in Check Results.
- The laptop keeps its Spanish name, "Computadora portátilA".
- Screenshots 04 and 05 are full laptop-window captures of LA's web pages. Screenshots 03 and 06 are cropped at the bottom. Screenshot 07 is a composite of two PCA windows. Screenshot 01 is cropped to the topology.

## 12. Screenshots / Evidence

| # | File | Shows |
|---|---|---|
| 01 | [`01-network-topology.png`](screenshot/01-network-topology.png) | Topology |
| 02 | [`02-activity-instructions.png`](screenshot/02-activity-instructions.png) | Activity instructions and addressing table, `Completion: 0/100` |
| 03 | [`03-before-port-forwarding-pca-browser-fail.png`](screenshot/03-before-port-forwarding-pca-browser-fail.png) | PCA's failed request to 209.165.134.1 |
| 04 | [`04-la-status-internet-ip.png`](screenshot/04-la-status-internet-ip.png) | LA Status → Router: Internet IP 209.165.134.1 |
| 05 | [`05-la-single-port-forwarding-http.png`](screenshot/05-la-single-port-forwarding-http.png) | LA Single Port Forwarding: HTTP → 192.168.0.2, Enabled |
| 06 | [`06-after-port-forwarding-pca-game-page.png`](screenshot/06-after-port-forwarding-pca-game-page.png) | PCA reaches the game server through 209.165.134.1 |
| 07 | [`07-pca-ipconfig-and-direct-private-ip-test.png`](screenshot/07-pca-ipconfig-and-direct-private-ip-test.png) | Composite: PCA addressing and the private-address test |
| 08 | [`08-check-results.png`](screenshot/08-check-results.png) | Check Results 100/100 |

## 13. References

- Cisco Networking Academy Packet Tracer activity 9.2.4.4 – Configuring Port Forwarding on a Wireless Router

## 14. Lab Files

| Path | Contents |
|---|---|
| `source/` | Local copy of the Cisco activity file `9.2.4.4 Packet Tracer - Configuring Port Forwarding on a Wireless Router.pka`, saved with the configuration applied. It is not published: `.pka` files are excluded by `.gitignore`, and redistribution permission has not been established. Obtain the activity through your Cisco Networking Academy course. |
| [`screenshot/`](screenshot/) | 8 Packet Tracer screenshots |

SHA-256 of the local `.pka`, recorded 2026-12-21 after the lab was performed (it may differ from the originally distributed file):

```text
6c4a3179ab6a6b9c49b3ae8da6f610a56f8a088e8bfd365d22227797ae479733
```
