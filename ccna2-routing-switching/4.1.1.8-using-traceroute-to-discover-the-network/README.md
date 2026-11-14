# 4.1.1.8 – Using Traceroute to Discover the Network

> **Course:** CCNA 2 – Routing and Switching Essentials
> **Tool:** Cisco Packet Tracer
> **Source file:** [`source/`](source/) (original `.pka`, unmodified, SHA-256 verified)
> **Evidence captured:** 2026-11-14, 16 screenshots in [`screenshots/`](screenshots/)
> **Status:** 🟡 **IN PROGRESS.** The end-to-end path has been traced, and the gateway router (hop 1) and one ISP router (hop 3) have been inspected. Hops 2 and 4 are unidentified, and the topology document, activity answers, and final assessment are outstanding.

### Evidence Status Labels

| Label | Meaning |
|-------|---------|
| **VERIFIED** | Evidence is visible and readable in a screenshot |
| **PARTIAL** | Evidence exists but does not fully demonstrate the required information |
| **PENDING** | Evidence has not been collected yet |
| **NEEDS REVIEW** | The available evidence is ambiguous |

Statements marked ***(inferred)*** are reasoned from verified output but were **not** directly confirmed on the device concerned.

### Contents

1. [Lab Overview](#1-lab-overview)
2. [Learning Objectives](#2-learning-objectives)
3. [Network Scenario](#3-network-scenario)
4. [Lab Requirements](#4-lab-requirements)
5. [Lab Procedure](#5-lab-procedure)
6. [Commands Used](#6-commands-used)
7. [Observed Results](#7-observed-results)
8. [Network Addressing Scheme](#8-network-addressing-scheme)
9. [Network Topology](#9-network-topology)
10. [Evidence and Screenshots](#10-evidence-and-screenshots)
11. [Activity Questions and Answers](#11-activity-questions-and-answers)
12. [Pending Tasks](#12-pending-tasks)
13. [Completion Status](#13-completion-status)

---

## 1. Lab Overview

This activity uses `tracert` and `traceroute` to discover the routed path from a branch PC to a remote server, then uses Telnet to log into routers along that path, identify them, and document the network.

| Item | Value | Status |
|------|-------|--------|
| Activity | 4.1.1.8 – Using Traceroute to Discover the Network | VERIFIED (filename; Packet Tracer title bar in screenshot 01) |
| Source host | Sales PC, 172.16.0.5 | VERIFIED ([02](screenshots/02-sales-pc-ipconfig.png)) |
| Destination | `b2server.pt.pka` → 128.107.64.254 | VERIFIED ([03](screenshots/03-sales-pc-nslookup-b2server.png)) |
| Path length | 5 hops from Sales PC | VERIFIED ([04](screenshots/04-sales-pc-tracert-b2server.png)) |
| Routing protocol on the ISP path | EIGRP AS 1 (seen on ISP-Tier3b) | VERIFIED ([12](screenshots/12-isp-tier3b-show-ip-protocols.png)) |

> **Source file limitation:** Packet Tracer `.pka` files are encrypted. This repository does not try to decrypt them, so every technical detail here comes from screenshots of the running activity.

---

## 2. Learning Objectives

> **PENDING:** the official objective wording from the Packet Tracer Instructions window has not been captured. The objectives below are **derived** from the activity title and the work performed.

- Resolve a server name to an IP address with `nslookup`
- Discover each Layer 3 hop to a destination with `tracert` (PC) and `traceroute` (IOS)
- Log into discovered hops with Telnet and identify them using `show` commands
- Relate traceroute hops to router interfaces and routing table entries
- Document a previously unknown network path

### Key Concept: How Traceroute Works

1. The source sends a probe with **TTL = 1**. The first router decrements it to 0, drops the packet, and returns **ICMP Time Exceeded**, which reveals its address.
2. The source repeats the probe with TTL = 2, 3, and so on, until the destination replies or the hop limit is reached.
3. The address reported for each hop is the router interface that **received** the probe (the ingress interface).

| Platform | Command | Probe | Trace ends when | Abort |
|----------|---------|-------|-----------------|-------|
| PC (Packet Tracer) | `tracert` | ICMP Echo Request | Destination sends Echo Reply | — |
| Cisco IOS | `traceroute` | UDP | Destination sends ICMP Port Unreachable | `Ctrl+Shift+6` |

| Output | Meaning |
|--------|---------|
| Hop number + address + times | That hop replied within the timeout |
| `*` | No reply within the timeout for that probe |
| Repeated `*` lines | The path breaks beyond the last responding hop |

---

## 3. Network Scenario

The Branch site's **Sales PC** needs to reach **b2server.pt.pka**, a server outside the Branch network. The routers between them are not shown individually in the main topology view: they sit behind the Internet cloud. The task is to discover and identify them.

### Discovered Path: Sales PC → b2server.pt.pka

| Hop | Address (from `tracert`) | Identified device | Evidence | Status |
|-----|--------------------------|-------------------|----------|--------|
| 1 | 172.16.0.1 | **R4** Gi0/0 (Branch default gateway) | Telnet prompt `R4>` and `show ip interface brief` ([05](screenshots/05-r4-traceroute-and-show-ip-interface-brief.png)) | VERIFIED |
| 2 | 64.100.150.2 | **Unknown.** It shares 64.100.150.0/30 with R4 S0/0/0 (64.100.150.1). *(inferred)* It is likely the same router as 64.104.222.1, the EIGRP neighbour ISP-Tier3b reaches via Gi0/1. | [04](screenshots/04-sales-pc-tracert-b2server.png), [07](screenshots/07-isp-tier3b-show-ip-route.png) | **PENDING** |
| 3 | 64.104.222.2 | **ISP-Tier3b** Gi0/1 | `ISP-Tier3b#` prompt ([07](screenshots/07-isp-tier3b-show-ip-route.png), [08](screenshots/08-isp-tier3b-traceroute-and-show-ip-interface-brief.png)); session to 64.104.222.2 closed from that prompt ([15](screenshots/15-sales-pc-ipconfig-after-telnet-exit.png)) | VERIFIED |
| 4 | 64.104.222.6 | **Unknown.** It is the ISP-Tier3b neighbour on 64.104.222.4/30 (Fa0/2) and the next hop to 128.107.64.0/24. | [09](screenshots/09-isp-tier3b-show-ip-route-128-107-64-254.png); Telnet attempt in [07](screenshots/07-isp-tier3b-show-ip-route.png), outcome not captured | **PENDING** |
| 5 | 128.107.64.254 | b2server.pt.pka (destination) | [03](screenshots/03-sales-pc-nslookup-b2server.png), [04](screenshots/04-sales-pc-tracert-b2server.png) | VERIFIED |

---

## 4. Lab Requirements

> Working requirements based on the activity title and the evidence collected. Confirm them against the Instructions window (PENDING).

| # | Requirement | Status |
|---|-------------|--------|
| R1 | Identify the source PC's addressing | VERIFIED |
| R2 | Resolve the destination server name | VERIFIED |
| R3 | Trace the path from the source PC to the destination | VERIFIED |
| R4 | Telnet to each hop and identify it (hostname, interfaces, routes) | PARTIAL: hops 1 and 3 done; hops 2 and 4 pending |
| R5 | Document interfaces and addressing of discovered devices | PARTIAL ([Section 8](#8-network-addressing-scheme)) |
| R6 | Produce a topology document for the discovered network | PENDING |
| R7 | Answer the activity questions | PENDING |
| R8 | Final Packet Tracer assessment (Check Results), if applicable | PENDING |

---

## 5. Lab Procedure

Steps actually performed, as shown in the screenshots:

| Step | Action | Evidence | Status |
|------|--------|----------|--------|
| 1 | Opened the activity and reviewed the logical topology | [01](screenshots/01-network-topology-overview.png) | VERIFIED |
| 2 | On Sales PC → Desktop → Command Prompt, ran `ipconfig` | [02](screenshots/02-sales-pc-ipconfig.png) | VERIFIED |
| 3 | Resolved the server with `nslookup b2server.pt.pka` | [03](screenshots/03-sales-pc-nslookup-b2server.png) | VERIFIED |
| 4 | Traced the path with `tracert b2server.pt.pka` | [04](screenshots/04-sales-pc-tracert-b2server.png) | VERIFIED |
| 5 | Ran `telnet 172.16.0.1` (hop 1), logged in, ran `enable` | [05](screenshots/05-r4-traceroute-and-show-ip-interface-brief.png) | VERIFIED |
| 6 | On R4: `traceroute 128.107.64.254`, `show ip interface brief`, `show running-config` | [05](screenshots/05-r4-traceroute-and-show-ip-interface-brief.png), [06](screenshots/06-r4-show-running-config-partial.png) | VERIFIED / PARTIAL (config truncated) |
| 7 | Telnetted from R4 to hop 3 (64.104.222.2), reaching ISP-Tier3b | Prompt in [07](screenshots/07-isp-tier3b-show-ip-route.png); closure message in [15](screenshots/15-sales-pc-ipconfig-after-telnet-exit.png). The `telnet` command itself is not shown. | VERIFIED |
| 8 | On ISP-Tier3b: `show ip route`, `traceroute`, `show ip interface brief`, `show ip route 128.107.64.254`, `show ip protocols`, `show ip route connected` | [07](screenshots/07-isp-tier3b-show-ip-route.png)–[09](screenshots/09-isp-tier3b-show-ip-route-128-107-64-254.png), [12](screenshots/12-isp-tier3b-show-ip-protocols.png)–[14](screenshots/14-isp-tier3b-show-ip-route-connected.png) | VERIFIED |
| 9 | Viewed interface sections of a running-config (hostname not visible) | [10](screenshots/10-router-running-config-fastethernet-interfaces.png), [11](screenshots/11-router-running-config-gigabitethernet-interfaces.png) | PARTIAL |
| 10 | From ISP-Tier3b, attempted `telnet 64.104.222.6` (hop 4) | [07](screenshots/07-isp-tier3b-show-ip-route.png): banner only, outcome not shown | PARTIAL |
| 11 | Exited both Telnet sessions; re-ran `ipconfig`, `nslookup`, `tracert` | [15](screenshots/15-sales-pc-ipconfig-after-telnet-exit.png), [16](screenshots/16-sales-pc-nslookup-and-tracert-b2server-repeat.png) | VERIFIED |
| — | Telnet to hop 2 (64.100.150.2) | No evidence | PENDING |

---

## 6. Commands Used

Only commands visible in the screenshots are listed.

### Sales PC (Command Prompt)

| Command | Purpose | Screenshot |
|---------|---------|------------|
| `ipconfig` | Show IPv4 address, mask, and default gateway | 02, 15 |
| `nslookup b2server.pt.pka` | Resolve the server name via DNS | 03, 16 |
| `tracert b2server.pt.pka` | Discover every hop to the server | 04, 16 |
| `telnet 172.16.0.1` | Remote login to the hop 1 router | 05 |

### Cisco IOS (R4 and ISP-Tier3b)

| Command | Purpose | Device(s) | Screenshot |
|---------|---------|-----------|------------|
| `enable` (`en`) | Enter privileged EXEC mode | R4 | 05 |
| `traceroute 128.107.64.254` | Trace the path from the router's own position | R4, ISP-Tier3b | 05, 08 |
| `show ip interface brief` | Interface addresses and up/down status | R4, ISP-Tier3b | 05, 08, 13 |
| `show running-config` | Current configuration | R4 (partial); hostname not visible for 10/11 | 06, 10, 11 |
| `show ip route` | Full routing table | ISP-Tier3b | 07, 08 |
| `show ip route 128.107.64.254` | Route used to reach the server | ISP-Tier3b | 09 |
| `show ip route connected` | Directly connected networks only | ISP-Tier3b | 14 |
| `show ip protocols` | Routing protocol settings and neighbours | ISP-Tier3b | 12 |
| `telnet 64.104.222.6` | Attempted login to hop 4 | ISP-Tier3b | 07 (outcome not shown) |
| `exit` | Close the Telnet session | ISP-Tier3b, R4 | 15 |

---

## 7. Observed Results

### 7.1 Traceroute From Three Vantage Points — VERIFIED

| Source | Command | Hops reported | Screenshot |
|--------|---------|---------------|------------|
| Sales PC | `tracert b2server.pt.pka` | 172.16.0.1 → 64.100.150.2 → 64.104.222.2 → 64.104.222.6 → 128.107.64.254 | 04, 16 |
| R4 | `traceroute 128.107.64.254` | 64.100.150.2 → 64.104.222.2 → 64.104.222.6 → 128.107.64.254 | 05 |
| ISP-Tier3b | `traceroute 128.107.64.254` | 64.104.222.6 → 128.107.64.254 | 08 |

**Analysis:**

- The three traces agree. Each one starts at the next hop downstream of the device it runs on, which confirms a single consistent path.
- In screenshot 04, the first probe to hop 5 shows `*`, while the other two probes succeed. The repeat trace in screenshot 16 shows no timeout, so this was a transient loss and not a path fault.
- All round-trip times are 0–11 ms, which is expected in a simulated network.

### 7.2 Routing Observations on ISP-Tier3b — VERIFIED

| Observation | Screenshot |
|-------------|------------|
| The routing protocol is **EIGRP AS 1** (internal AD 90, external AD 170) | 12 |
| EIGRP neighbours (information sources): 64.104.222.1 and 64.104.222.6 | 12 |
| Gateway of last resort is 64.104.222.1 (`D*EX 0.0.0.0/0`, an EIGRP external default route) | 07, 08 |
| 128.107.64.0/24 is learned via 64.104.222.6 on Fa0/2 (metric 28416, 1 hop) | 09 |
| 64.100.150.0/30 (R4 ↔ hop 2 link) is learned via 64.104.222.1 on Gi0/1 | 07 |
| Automatic summarisation is in effect (64.0.0.0/8 and 128.107.0.0/16 summaries to Null0) | 07, 12 |
| Connected networks: 64.100.8.0/24, 64.104.222.0/30, 64.104.222.4/30, 128.107.46.0/24 | 14 |

### 7.3 Command Output (transcribed)

Command output transcribed from the screenshots. **The screenshots are authoritative.** If a transcription disagrees with an image, the image is correct. Lines that wrapped in the Packet Tracer window are joined, omitted content is marked `[omitted: …]`, and Telnet passwords and encrypted password strings are deliberately not recorded.

<details>
<summary><b>Sales PC – <code>ipconfig</code></b> (screenshot 02; repeated in 15) — VERIFIED</summary>

```text
C:\>ipconfig

FastEthernet0 Connection:(default port)

   Connection-specific DNS Suffix..:
   Link-local IPv6 Address.........: ::
   IPv6 Address....................: ::
   IPv4 Address....................: 172.16.0.5
   Subnet Mask.....................: 255.255.255.0
   Default Gateway.................: ::
                                     172.16.0.1

[omitted: Bluetooth Connection, all values 0.0.0.0 / ::]
```
</details>

<details>
<summary><b>Sales PC – <code>nslookup</code></b> (screenshot 03; repeated in 16) — VERIFIED</summary>

```text
C:\>nslookup b2server.pt.pka

Server: [172.16.0.3]
Address:  172.16.0.3

Non-authoritative answer:
Name:   b2server.pt.pka
Address:   128.107.64.254
```
</details>

<details>
<summary><b>Sales PC – <code>tracert</code></b> (screenshots 04 and 16) — VERIFIED</summary>

Screenshot 04:

```text
C:\>tracert b2server.pt.pka

Tracing route to 128.107.64.254 over a maximum of 30 hops:

  1   0 ms      0 ms      0 ms      172.16.0.1
  2   1 ms      1 ms      1 ms      64.100.150.2
  3   0 ms      1 ms      1 ms      64.104.222.2
  4   1 ms      0 ms      1 ms      64.104.222.6
  5   *         1 ms      0 ms      128.107.64.254

Trace complete.
```

Screenshot 16 (repeat):

```text
  1   0 ms      0 ms      0 ms      172.16.0.1
  2   0 ms      1 ms      1 ms      64.100.150.2
  3   1 ms      1 ms      0 ms      64.104.222.2
  4   0 ms      0 ms      3 ms      64.104.222.6
  5   1 ms      0 ms      0 ms      128.107.64.254

Trace complete.
```
</details>

<details>
<summary><b>R4 – Telnet, <code>traceroute</code>, <code>show ip interface brief</code></b> (screenshot 05) — VERIFIED</summary>

```text
C:\>telnet 172.16.0.1
Trying 172.16.0.1 ...OpenWarning - Unauthorized Access Prohibited

User Access Verification

[omitted: password prompts]
R4>en
[omitted: password prompts]
R4#traceroute 128.107.64.254
Type escape sequence to abort.
Tracing the route to 128.107.64.254

  1   64.100.150.2    0 msec    3 msec    11 msec
  2   64.104.222.2    0 msec    0 msec    0 msec
  3   64.104.222.6    1 msec    0 msec    0 msec
  4   128.107.64.254  0 msec    0 msec    4 msec
R4#show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0     172.16.0.1      YES manual up                    up
GigabitEthernet0/1     unassigned      YES unset  administratively down down
Serial0/0/0            64.100.150.1    YES manual up                    up
Serial0/0/1            unassigned      YES unset  up                    up
Serial0/0/1.1          64.100.200.1    YES manual up                    up
Vlan1                  unassigned      YES unset  administratively down down
```
</details>

<details>
<summary><b>R4 – <code>show running-config</code>, first page only</b> (screenshot 06) — PARTIAL</summary>

The output stops at `--More--`. The rest of the configuration was not captured.

```text
R4#show running-config
Building configuration...

Current configuration : 1920 bytes
!
version 15.1
no service timestamps log datetime msec
no service timestamps debug datetime msec
service password-encryption
!
hostname R4
!
[omitted: enable password line (encrypted string not recorded)]
!
ip dhcp excluded-address 172.16.0.1
ip dhcp excluded-address 172.16.0.2
ip dhcp excluded-address 172.16.0.3
ip dhcp excluded-address 172.16.0.4
!
 --More--
```
</details>

<details>
<summary><b>ISP-Tier3b – <code>traceroute</code></b> (screenshot 08) — VERIFIED</summary>

```text
ISP-Tier3b#traceroute 128.107.64.254
Type escape sequence to abort.
Tracing the route to 128.107.64.254

  1   64.104.222.6    0 msec    0 msec    0 msec
  2   128.107.64.254  0 msec    0 msec    0 msec
```
</details>

<details>
<summary><b>ISP-Tier3b – <code>show ip interface brief</code></b> (screenshot 13; also 08) — VERIFIED</summary>

```text
ISP-Tier3b#show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
FastEthernet0/1        128.107.46.1    YES manual up                    up
FastEthernet0/2        64.104.222.5    YES manual up                    up
[omitted: FastEthernet0/3 – FastEthernet0/24, all "unassigned YES unset down down"]
GigabitEthernet0/1     64.104.222.2    YES manual up                    up
GigabitEthernet0/2     64.100.8.1      YES manual up                    up
Vlan1                  unassigned      YES unset  administratively down down
```
</details>

<details>
<summary><b>ISP-Tier3b – <code>show ip route</code></b> (screenshot 07; also 08) — VERIFIED</summary>

```text
ISP-Tier3b#show ip route
[omitted: route code legend]

Gateway of last resort is 64.104.222.1 to network 0.0.0.0

     64.0.0.0/8 is variably subnetted, 8 subnets, 3 masks
D       64.0.0.0/8 is a summary, 00:19:17, Null0
C       64.100.8.0/24 is directly connected, GigabitEthernet0/2
D       64.100.100.0/30 [90/2170112] via 64.104.222.1, 00:19:16, GigabitEthernet0/1
D       64.100.150.0/30 [90/2170112] via 64.104.222.1, 00:19:16, GigabitEthernet0/1
D EX    64.100.200.0/30 [170/6778112] via 64.104.222.1, 00:19:16, GigabitEthernet0/1
C       64.104.222.0/30 is directly connected, GigabitEthernet0/1
C       64.104.222.4/30 is directly connected, FastEthernet0/2
D       64.104.223.0/30 [90/3072] via 64.104.222.1, 00:19:16, GigabitEthernet0/1
     128.107.0.0/16 is variably subnetted, 3 subnets, 2 masks
D       128.107.0.0/16 is a summary, 00:19:17, Null0
C       128.107.46.0/24 is directly connected, FastEthernet0/1
D       128.107.64.0/24 [90/28416] via 64.104.222.6, 00:19:16, FastEthernet0/2
D*EX 0.0.0.0/0 [170/6778112] via 64.104.222.1, 00:19:16, GigabitEthernet0/1
```
</details>

<details>
<summary><b>ISP-Tier3b – <code>show ip route 128.107.64.254</code></b> (screenshot 09) — VERIFIED</summary>

```text
ISP-Tier3b#show ip route 128.107.64.254
Routing entry for 128.107.64.0/24
Known via "eigrp 1", distance 90, metric 28416, type internal
  Redistributing via eigrp 1
  Last update from 64.104.222.6 on FastEthernet0/2, 00:30:01 ago
  Routing Descriptor Blocks:
  * 64.104.222.6, from 64.104.222.6, 00:30:01 ago, via FastEthernet0/2
      Route metric is 28416, traffic share count is 1
      Total delay is 110 microseconds, minimum bandwidth is 100000 Kbit
      Reliability 255/255, minimum MTU 1500 bytes
      Loading 1/255, Hops 1
```
</details>

<details>
<summary><b>ISP-Tier3b – <code>show ip protocols</code></b> (screenshot 12) — VERIFIED</summary>

```text
ISP-Tier3b#show ip protocols

Routing Protocol is "eigrp  1 "
  Outgoing update filter list for all interfaces is not set
  Incoming update filter list for all interfaces is not set
  Default networks flagged in outgoing updates
  Default networks accepted from incoming updates
  EIGRP metric weight K1=1, K2=0, K3=1, K4=0, K5=0
  EIGRP maximum hopcount 100
  EIGRP maximum metric variance 1
Redistributing: eigrp 1
  Automatic network summarization is in effect
  Automatic address summarization:
    64.0.0.0/8 for FastEthernet0/1
      Summarizing with metric 2816
    128.107.0.0/16 for GigabitEthernet0/1, GigabitEthernet0/2, FastEthernet0/2
      Summarizing with metric 28160
  Maximum path: 4
  Routing for Networks:
     64.104.222.0/30
     64.100.8.0/24
     128.107.0.0
     64.104.222.4/30
  Routing Information Sources:
    Gateway         Distance      Last Update
    64.104.222.1    90            0
    64.104.222.6    90            0
  Distance: internal 90 external 170
```
</details>

<details>
<summary><b>ISP-Tier3b – <code>show ip route connected</code></b> (screenshot 14) — VERIFIED</summary>

```text
ISP-Tier3b# show ip route connected
 C   64.100.8.0/24  is directly connected, GigabitEthernet0/2
 C   64.104.222.0/30  is directly connected, GigabitEthernet0/1
 C   64.104.222.4/30  is directly connected, FastEthernet0/2
 C   128.107.46.0/24  is directly connected, FastEthernet0/1
```
</details>

<details>
<summary><b>Running-config interface excerpts, hostname not visible</b> (screenshots 10, 11) — PARTIAL</summary>

The addresses match ISP-Tier3b (screenshots 13 and 14), but no prompt or hostname appears in these images.

```text
interface FastEthernet0/1
 no switchport
 ip address 128.107.46.1 255.255.255.0
 duplex auto
 speed auto
!
interface FastEthernet0/2
 no switchport
 ip address 64.104.222.5 255.255.255.252
 duplex auto
 speed auto
```

```text
interface GigabitEthernet0/1
 no switchport
 ip address 64.104.222.2 255.255.255.252
 duplex auto
 speed auto
!
interface GigabitEthernet0/2
 no switchport
 ip address 64.100.8.1 255.255.255.0
 duplex auto
 speed auto
```
</details>

<details>
<summary><b>Telnet attempt to hop 4</b> (screenshot 07) — PARTIAL</summary>

The screenshot ends here, so the outcome (login success or failure) is not shown.

```text
ISP-Tier3b#telnet 64.104.222.6
Trying 64.104.222.6 ...OpenWarning - Unauthorized Access Prohibited
```
</details>

<details>
<summary><b>Telnet session closure</b> (screenshot 15) — VERIFIED</summary>

This proves that the session to 64.104.222.2 (hop 3) ran on ISP-Tier3b.

```text
ISP-Tier3b#exit

[Connection to 64.104.222.2 closed by foreign host]
R4#
R4#
R4#exit

[Connection to 172.16.0.1 closed by foreign host]
C:\>
```
</details>

---

## 8. Network Addressing Scheme

> **Not complete.** Only devices on the traced path have been examined. Hops 2 and 4 are unidentified, and Central, Home Office, and the other Branch devices have not been inspected.

### 8.1 Verified Addressing

| Device | Interface | IP address | Prefix | Line/Protocol | Screenshot | Status |
|--------|-----------|------------|--------|---------------|------------|--------|
| Sales PC | FastEthernet0 | 172.16.0.5 | /24 (255.255.255.0) | — | 02 | VERIFIED |
| Sales PC | Default gateway | 172.16.0.1 | — | — | 02 | VERIFIED |
| R4 | Gi0/1 | unassigned | — | admin down / down | 05 | VERIFIED |
| R4 | S0/0/1 | unassigned | — | up / up | 05 | VERIFIED |
| ISP-Tier3b | Fa0/1 | 128.107.46.1 | /24 | up / up | 13, 14 | VERIFIED |
| ISP-Tier3b | Fa0/2 | 64.104.222.5 | /30 | up / up | 13, 14 | VERIFIED |
| ISP-Tier3b | Gi0/1 | 64.104.222.2 | /30 | up / up | 13, 14 | VERIFIED |
| ISP-Tier3b | Gi0/2 | 64.100.8.1 | /24 | up / up | 13, 14 | VERIFIED |
| b2server.pt.pka | — | 128.107.64.254 | — | — | 03 | VERIFIED |

> The ISP-Tier3b prefixes are verified through `show ip route connected` (14), which displays the hostname. Screenshots 10 and 11 show the same addresses and masks, but without a hostname, so they are supporting evidence only.

### 8.2 Partially Verified or Inferred Addressing

| Device | Interface | IP address | Prefix | Line/Protocol | Screenshot | Status |
|--------|-----------|------------|--------|---------------|------------|--------|
| R4 | Gi0/0 | 172.16.0.1 | /24 *(inferred from Sales PC mask)* | up / up | 05 | PARTIAL |
| R4 | S0/0/0 | 64.100.150.1 | /30 *(inferred from route 64.100.150.0/30 on ISP-Tier3b)* | up / up | 05, 07 | PARTIAL |
| R4 | S0/0/1.1 | 64.100.200.1 | /30 *(inferred from route 64.100.200.0/30 on ISP-Tier3b)* | up / up | 05, 07 | PARTIAL |
| DNS server (device not identified) | — | 172.16.0.3 | — | — | 03 | PARTIAL |
| b2server.pt.pka | — | 128.107.64.254 | /24 *(inferred from route 128.107.64.0/24)* | — | 09 | PARTIAL |

### 8.3 Pending Addressing

| Device | Known address | Notes | Status |
|--------|---------------|-------|--------|
| Hop 2 router | 64.100.150.2 (ingress interface) | *(inferred)* likely also 64.104.222.1 | PENDING |
| Hop 4 router | 64.104.222.6 (ingress interface) | /30 *(inferred from 64.104.222.4/30)* | PENDING |

### 8.4 Network Segments Identified

| Network | Between | Source | Status |
|---------|---------|--------|--------|
| 172.16.0.0/24 *(prefix inferred)* | Branch LAN: Sales PC ↔ R4 Gi0/0 | 02, 05 | PARTIAL |
| 64.100.150.0/30 | R4 S0/0/0 ↔ hop 2 | 07 (route), 04/05 (trace) | VERIFIED (network); far-end device PENDING |
| 64.104.222.0/30 | ISP-Tier3b Gi0/1 ↔ 64.104.222.1 | 14 | VERIFIED |
| 64.104.222.4/30 | ISP-Tier3b Fa0/2 ↔ hop 4 (64.104.222.6) | 14, 09 | VERIFIED (network); far-end device PENDING |
| 128.107.64.0/24 | Network of b2server, behind hop 4 | 09 | VERIFIED (route) |

---

## 9. Network Topology

### 9.1 Activity Topology

![Network topology overview](screenshots/01-network-topology-overview.png)

**Observed in screenshot 01 (visual only, not verified by commands):**

| Area | Device labels shown |
|------|---------------------|
| Branch | R4, S4, BranchServer, Laser, Smart Phone, Wireless AP, IP Phone0, IP Phone1, Sales, Accounting, Guest |
| Central | R2, S3, CentralServer, D1, D2, S1, S2, PC1–PC4 |
| Home Office | WRS, Modem, HomeDesktop, Home Laptop, Inkjet, Tablet |
| Clouds | Internet, Intranet |

Visible links: R4 and R2 both connect to the Internet and Intranet clouds, and the Home Office Modem connects to the Internet cloud. The routers at hops 2–4 are not shown as individual devices in this view.

### 9.2 Discovered Path (from traceroute and Telnet evidence)

```text
 Branch LAN                               ISP path (behind "Internet" cloud)
┌──────────┐      ┌──────────┐       ┌──────────┐       ┌────────────┐       ┌──────────┐      ┌────────────────┐
│ Sales PC │──────│    R4    │───────│  hop 2   │───────│ ISP-Tier3b │───────│  hop 4   │──────│ b2server       │
│172.16.0.5│ Gi0/0│          │S0/0/0 │    ?     │       │Gi0/1  Fa0/2│       │    ?     │      │ 128.107.64.254 │
└──────────┘      └──────────┘       └──────────┘       └────────────┘       └──────────┘      └────────────────┘
          172.16.0.1     64.100.150.1  64.100.150.2  64.104.222.1*  64.104.222.2  64.104.222.5  64.104.222.6
             (/24*)      ── 64.100.150.0/30 ──        ── 64.104.222.0/30 ──        ── 64.104.222.4/30 ──

  ? = device not yet identified (PENDING)    * = inferred
```

> **PENDING:** a full topology document of the discovered network, with hostnames for hops 2 and 4, has not been produced.

---

## 10. Evidence and Screenshots

Full image descriptions are in [`screenshots/README.md`](screenshots/README.md).

### 10.1 Captured Evidence

| No. | Screenshot | Shows | Device | Status |
|-----|-----------|-------|--------|--------|
| 01 | [network-topology-overview](screenshots/01-network-topology-overview.png) | Full logical topology | — | VERIFIED |
| 02 | [sales-pc-ipconfig](screenshots/02-sales-pc-ipconfig.png) | Sales PC addressing | Sales PC | VERIFIED |
| 03 | [sales-pc-nslookup-b2server](screenshots/03-sales-pc-nslookup-b2server.png) | DNS resolution of the server | Sales PC | VERIFIED |
| 04 | [sales-pc-tracert-b2server](screenshots/04-sales-pc-tracert-b2server.png) | 5-hop trace | Sales PC | VERIFIED |
| 05 | [r4-traceroute-and-show-ip-interface-brief](screenshots/05-r4-traceroute-and-show-ip-interface-brief.png) | Telnet to R4, trace, interfaces | R4 | VERIFIED |
| 06 | [r4-show-running-config-partial](screenshots/06-r4-show-running-config-partial.png) | First page of running-config (stops at `--More--`) | R4 | PARTIAL |
| 07 | [isp-tier3b-show-ip-route](screenshots/07-isp-tier3b-show-ip-route.png) | Routing table; start of hop 4 Telnet attempt | ISP-Tier3b | VERIFIED |
| 08 | [isp-tier3b-traceroute-and-show-ip-interface-brief](screenshots/08-isp-tier3b-traceroute-and-show-ip-interface-brief.png) | Trace, interfaces, routes | ISP-Tier3b | VERIFIED |
| 09 | [isp-tier3b-show-ip-route-128-107-64-254](screenshots/09-isp-tier3b-show-ip-route-128-107-64-254.png) | Route detail toward the server | ISP-Tier3b | VERIFIED |
| 10 | [router-running-config-fastethernet-interfaces](screenshots/10-router-running-config-fastethernet-interfaces.png) | Fa0/1 and Fa0/2 config | **Hostname not visible** | PARTIAL |
| 11 | [router-running-config-gigabitethernet-interfaces](screenshots/11-router-running-config-gigabitethernet-interfaces.png) | Gi0/1 and Gi0/2 config | **Hostname not visible** | PARTIAL |
| 12 | [isp-tier3b-show-ip-protocols](screenshots/12-isp-tier3b-show-ip-protocols.png) | EIGRP settings and neighbours | ISP-Tier3b | VERIFIED |
| 13 | [isp-tier3b-show-ip-interface-brief](screenshots/13-isp-tier3b-show-ip-interface-brief.png) | Interfaces (close-up) | ISP-Tier3b | VERIFIED |
| 14 | [isp-tier3b-show-ip-route-connected](screenshots/14-isp-tier3b-show-ip-route-connected.png) | Connected networks with prefixes | ISP-Tier3b | VERIFIED |
| 15 | [sales-pc-ipconfig-after-telnet-exit](screenshots/15-sales-pc-ipconfig-after-telnet-exit.png) | Telnet sessions closed (proves hop 3 = ISP-Tier3b) | Sales PC | VERIFIED |
| 16 | [sales-pc-nslookup-and-tracert-b2server-repeat](screenshots/16-sales-pc-nslookup-and-tracert-b2server-repeat.png) | Repeat trace, no timeouts | Sales PC | VERIFIED |

### 10.2 Evidence Still Required

Suggested filenames continue the existing numbering. Keep the **router prompt (hostname) visible** in every CLI capture.

| Suggested filename | What to capture | Must clearly show | Status |
|--------------------|-----------------|-------------------|--------|
| `17-activity-instructions.png` | Packet Tracer Instructions window | Scenario, objectives, questions | PENDING |
| `18-hop2-telnet-and-show-ip-interface-brief.png` | Telnet to 64.100.150.2 | Hostname prompt; interface list including 64.100.150.2 | PENDING |
| `19-hop4-telnet-and-show-ip-interface-brief.png` | Outcome of `telnet 64.104.222.6` | Login result; hostname prompt; interfaces | PENDING |
| `20-isp-tier3b-running-config-interfaces.png` | Interface config with prompt visible (resolves 10/11) | Hostname plus Fa0/1, Fa0/2, Gi0/1, Gi0/2 | PENDING |
| `21-discovered-topology.png` | Topology document of the discovered path | All hops, hostnames, interfaces, networks | PENDING |
| `22-check-results.png` | Check Results window, if available | Completion percentage | PENDING |

---

## 11. Activity Questions and Answers

> **PENDING:** the activity questions have not been captured from the Instructions window, so no answers are recorded here. Answers will be added only after the questions are copied exactly and each answer is checked against the evidence above.

| # | Question (from activity instructions) | Answer | Evidence | Status |
|---|---------------------------------------|--------|----------|--------|
| — | _Not yet captured_ | — | — | PENDING |

---

## 12. Pending Tasks

| # | Task | What is needed |
|---|------|----------------|
| P1 | Capture the official activity instructions | Screenshot 17; copy the scenario, objectives, and questions into Sections 2, 4, and 11 |
| P2 | Identify **hop 2** (64.100.150.2) | Telnet to 64.100.150.2; capture the prompt, `show ip interface brief`, and `show ip route` (screenshot 18) |
| P3 | Identify **hop 4** (64.104.222.6) | Capture the outcome of `telnet 64.104.222.6` and, if successful, the prompt plus `show ip interface brief` (screenshot 19) |
| P4 | Resolve the hostname for screenshots 10 and 11 | Re-capture the interface section of the running-config with the router prompt visible (screenshot 20) |
| P5 | Capture the complete R4 running-config | On R4: `enable`, `show running-config`, press Space through `--More--`. Capture it as screenshots, or add the full text to Section 7.3. Never type configurations by hand. |
| P6 | Complete the addressing scheme | Add all interfaces, with prefixes, for every device on the path (Section 8) |
| P7 | Produce the discovered-network topology document | Hostnames, interfaces, and networks for every hop (Section 9, screenshot 21) |
| P8 | Answer the activity questions | Record and check them in Section 11 |
| P9 | Final assessment | Check Results screenshot (22), if the activity provides one |

---

## 13. Completion Status

### Current Status: 🟡 IN PROGRESS

| Area | Status |
|------|--------|
| Source file preserved (hash verified) | VERIFIED |
| Source PC addressing and DNS resolution | VERIFIED |
| End-to-end trace (PC, R4, ISP-Tier3b) | VERIFIED |
| Hop identification | PARTIAL: 3 of 5 identified (R4, ISP-Tier3b, server) |
| Router configuration evidence | PARTIAL: R4 config truncated; 10/11 hostname not visible |
| Addressing scheme | PARTIAL |
| Topology document | PENDING |
| Activity questions answered | PENDING |
| Final assessment / Check Results | PENDING |

### Known Limitations

- The `.pka` file is encrypted and cannot be inspected outside Packet Tracer.
- The official scenario, objectives, and questions have not been captured, so Sections 2 and 4 are derived rather than quoted.
- Screenshots 10 and 11 show no hostname. Their attribution to ISP-Tier3b rests only on matching addresses.
- Screenshot 06 shows only the first page of the R4 running-config.
- Telnet passwords and encrypted password strings are intentionally not documented.

### Skills Demonstrated So Far

| Skill | Evidence |
|-------|----------|
| Path discovery with `tracert` and IOS `traceroute` | 04, 05, 08, 16 |
| DNS verification with `nslookup` | 03 |
| Remote device access with Telnet | 05, 07, 15 |
| Correlating traceroute hops with interfaces and routes | 07, 09, 13, 14 |
| Reading EIGRP routing tables and protocol settings | 07, 09, 12 |
| Evidence-based technical documentation | This README |

The lab will be marked **🟢 COMPLETED** only when tasks P1–P9 are resolved, or explicitly marked not applicable with a reason.
