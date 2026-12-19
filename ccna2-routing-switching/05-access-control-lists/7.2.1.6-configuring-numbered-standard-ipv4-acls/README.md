# 7.2.1.6 – Configuring Numbered Standard IPv4 ACLs

**Lab ID:** 7.2.1.6\
**Course:** CCNA 2 – Routing and Switching Essentials\
**Category:** Access Control Lists\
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

Three routers (R1, R2, R3) are connected in a triangle of serial links and already run EIGRP (AS 100). R1 serves two LANs: 192.168.10.0/24 (PC1) and 192.168.11.0/24 (PC2). R2 serves the web server LAN 192.168.20.0/24 (`Servidor Web`). R3 serves 192.168.30.0/24 (PC3). At the start, every device can reach every other device.

The task is to enforce two network policies, each with a **numbered standard ACL** placed **close to the destination**:

1. On **R2**: the 192.168.11.0/24 network may not reach the web server network 192.168.20.0/24.
2. On **R3**: the 192.168.10.0/24 network may not reach 192.168.30.0/24.

All other traffic must still be allowed. After both ACLs were applied, all six verification pings gave the expected result. The activity scored **100/100** ([11](screenshot/11-check-results-100-percent.png)).

The activity instructions in this `.pka` are in Spanish.

## 2. Objectives

From the activity instructions (**Verified**, [02](screenshot/02-activity-instructions.png); **Instructions**):

1. Part 1 – Plan an ACL implementation.
2. Part 2 – Configure, apply and verify a standard ACL.

![Activity instructions](screenshot/02-activity-instructions.png)

*02 – The activity instructions window (Spanish): title, start of the addressing table, and `Completion: 0/100` before any configuration.*

## 3. Network Topology

Topology view (**Verified**): [`01-network-topology.png`](screenshot/01-network-topology.png)

```text
                      R2 ── G0/0 ── Switch0 ── Servidor Web
                S0/0/0 ╱  ╲ S0/0/1        192.168.20.0/24
           10.1.1.0/30╱    ╲10.2.2.0/30
              S0/0/0 ╱      ╲ S0/0/1
                   R1 ────── R3
               S0/0/1  10.3.3.0/30  S0/0/0
            G0/0 │  │ G0/1          │ G0/0
                S1  S2              S3
                 │   │               │
               PC1  PC2             PC3
   192.168.10.0/24  192.168.11.0/24  192.168.30.0/24
```

| Link | Endpoint A | Endpoint B | Evidence |
|---|---|---|---|
| Serial | R1 S0/0/0 | R2 S0/0/0 | **Verified** [01](screenshot/01-network-topology.png); **Read** |
| Serial | R2 S0/0/1 | R3 S0/0/1 | **Verified** [01](screenshot/01-network-topology.png); **Read** |
| Serial | R1 S0/0/1 | R3 S0/0/0 | **Verified** [01](screenshot/01-network-topology.png); **Read** |
| Ethernet | R1 G0/0 | S1 F0/1 (PC1 on F0/2) | **Read** |
| Ethernet | R1 G0/1 | S2 F0/1 (PC2 on F0/2) | **Read** |
| Ethernet | R2 G0/0 | Switch0 F0/1 (Servidor Web on F0/2) | **Read** |
| Ethernet | R3 G0/0 | S3 F0/1 (PC3 on F0/2) | **Read** |

![Network topology](screenshot/01-network-topology.png)

*01 – Topology: R1, R2 and R3 in a serial triangle; PC1 and PC2 behind R1, Servidor Web behind R2, PC3 behind R3.*

## 4. Addressing Table

From the activity instructions (**Instructions**); host addresses also **Read** from the devices.

| Device | Interface | IPv4 Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| R1 | G0/0 | 192.168.10.1 | 255.255.255.0 | N/A |
| R1 | G0/1 | 192.168.11.1 | 255.255.255.0 | N/A |
| R1 | S0/0/0 | 10.1.1.1 | 255.255.255.252 | N/A |
| R1 | S0/0/1 | 10.3.3.1 | 255.255.255.252 | N/A |
| R2 | G0/0 | 192.168.20.1 | 255.255.255.0 | N/A |
| R2 | S0/0/0 | 10.1.1.2 | 255.255.255.252 | N/A |
| R2 | S0/0/1 | 10.2.2.1 | 255.255.255.252 | N/A |
| R3 | G0/0 | 192.168.30.1 | 255.255.255.0 | N/A |
| R3 | S0/0/0 | 10.3.3.2 | 255.255.255.252 | N/A |
| R3 | S0/0/1 | 10.2.2.2 | 255.255.255.252 | N/A |
| PC1 | NIC | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| PC2 | NIC | 192.168.11.10 | 255.255.255.0 | 192.168.11.1 |
| PC3 | NIC | 192.168.30.10 | 255.255.255.0 | 192.168.30.1 |
| Servidor Web | NIC | 192.168.20.254 | 255.255.255.0 | 192.168.20.1 |

## 5. Policies → ACL Design

| | Policy 1 | Policy 2 |
|---|---|---|
| Rule | 192.168.11.0/24 may not reach the web server (192.168.20.0/24) | 192.168.10.0/24 may not reach 192.168.30.0/24 |
| ACL type / number | Standard, **1** | Standard, **1** |
| Statements | `deny 192.168.11.0 0.0.0.255`<br>`permit any` | `deny 192.168.10.0 0.0.0.255`<br>`permit any` |
| Router | **R2** | **R3** |
| Interface / direction | **G0/0 out** (toward Servidor Web) | **G0/0 out** (toward PC3) |
| Why there | G0/0 is the last hop before the destination LAN. Only traffic **entering** 192.168.20.0/24 is checked, so PC2 can still reach every other network. | G0/0 is the last hop before the destination LAN. Only traffic **entering** 192.168.30.0/24 is checked, so PC1 can still reach PC2 and the web server. |

- Both routers use ACL number **1**. ACL numbers are local to each router, so the two lists do not conflict.
- A standard ACL sees only the **source** address. Placed near the source (for example inbound on R1 G0/1), the R2 rule would block PC2 from **every** destination, not just the web server. Placing it on the destination's outbound interface limits the effect to the one network the policy protects.
- `permit any` is required in both lists. Without it, the implicit `deny any` at the end of each ACL would block **all** traffic into the web server LAN and into PC3's LAN.

## 6. Implementation Steps

### Part 1, Step 1 – Verify full connectivity

**From PC1** (**Verified**, [03](screenshot/03-initial-connectivity-success.png))

| Test from PC1 (before ACLs) | Result |
|---|---|
| `ping 192.168.11.10` (PC2) | Sent 4, Received 4, TTL 127 |
| `ping 192.168.20.254` (Servidor Web) | Sent 4, Received 4, TTL 126 |
| `ping 192.168.30.10` (PC3) | Sent 4, Received 4, TTL 126 |

The first attempt to each destination lost one request while ARP was resolved (visible at the top of the window). The repeated pings all reached 4/4: the network has full connectivity before any ACL is applied.

![PC1 initial connectivity](screenshot/03-initial-connectivity-success.png)

*03 – PC1 reaches PC2, Servidor Web and PC3 (4/4 each) before any ACL is configured.*

### Part 1, Step 2 – Plan the ACLs

See section 5. The instructions place the R2 ACL on the outgoing interface toward the web server and the R3 ACL on the outgoing interface toward PC3, each with a second rule permitting all other traffic (**Instructions**).

### Part 2, Step 1 – Configure and apply ACL 1 on R2

**R2 configuration** (**Verified**, [04](screenshot/04-r2-config-acl.png))

```cisco
R2> enable
R2# configure terminal
R2(config)# access-list 1 deny 192.168.11.0 0.0.0.255
R2(config)# access-list 1 permit any
R2(config)# interface GigabitEthernet0/0
R2(config-if)# ip access-group 1 out
R2(config-if)# end
```

![R2 ACL configuration](screenshot/04-r2-config-acl.png)

*04 – R2: ACL 1 (deny 192.168.11.0/24, permit any) applied outbound on G0/0.*

### Part 2, Step 2 – Configure and apply ACL 1 on R3

**R3 configuration** (**Verified**, [05](screenshot/05-r3-config-acl.png))

```cisco
R3> enable
R3# configure terminal
R3(config)# access-list 1 deny 192.168.10.0 0.0.0.255
R3(config)# access-list 1 permit any
R3(config)# interface GigabitEthernet0/0
R3(config-if)# ip access-group 1 out
R3(config-if)# end
```

![R3 ACL configuration](screenshot/05-r3-config-acl.png)

*05 – R3: ACL 1 (deny 192.168.10.0/24, permit any) applied outbound on G0/0.*

### Save the configuration

```cisco
R2# copy running-config startup-config
R3# copy running-config startup-config
```

Both returned `[OK]` (**Read**). R1 was not changed.

## 7. Verification

### Part 2, Step 3a – ACL configuration and placement

**R2** (**Verified**, [06](screenshot/06-r2-show-access-lists-and-placement.png))

```text
R2#show access-lists
Standard IP access list 1
    10 deny 192.168.11.0 0.0.0.255
    20 permit any

R2#show running-config | include access
 ip access-group 1 out
access-list 1 deny 192.168.11.0 0.0.0.255
access-list 1 permit any

R2#show ip interface gigabitethernet 0/0
GigabitEthernet0/0 is up, line protocol is up (connected)
  Internet address is 192.168.20.1/24
  ...
  Outgoing access list is 1
  Inbound  access list is not set
```

![R2 show access-lists and placement](screenshot/06-r2-show-access-lists-and-placement.png)

*06 – R2: `show access-lists`, `show running-config | include access` and `show ip interface gigabitethernet 0/0` (outgoing access list 1).*

**R3** (**Verified**, [07](screenshot/07-r3-show-access-lists-and-placement.png))

```text
R3#show access-lists
Standard IP access list 1
    10 deny 192.168.10.0 0.0.0.255
    20 permit any

R3#show running-config | include access
 ip access-group 1 out
access-list 1 deny 192.168.10.0 0.0.0.255
access-list 1 permit any

R3#show ip interface gigabitethernet 0/0
GigabitEthernet0/0 is up, line protocol is up (connected)
  Internet address is 192.168.30.1/24
  ...
  Outgoing access list is 1
  Inbound  access list is not set
```

![R3 show access-lists and placement](screenshot/07-r3-show-access-lists-and-placement.png)

*07 – R3: `show access-lists`, `show running-config | include access` and `show ip interface gigabitethernet 0/0` (outgoing access list 1).*

### Part 2, Step 3b – Policy tests

| # | Test | Expected | Result | Evidence |
|---|---|---|---|---|
| 1 | PC1 (192.168.10.10) → PC2 (192.168.11.10) | Succeeds | 4/4, TTL 127 | **Verified** [08](screenshot/08-pc1-tests-pc3-denied.png) |
| 2 | PC1 → Servidor Web (192.168.20.254) | Succeeds | 4/4, TTL 126 | **Verified** [08](screenshot/08-pc1-tests-pc3-denied.png) |
| 3 | PC2 → Servidor Web | Fails | 0/4, "Destination host unreachable" from **10.1.1.2** (R2) | **Verified** [09](screenshot/09-pc2-tests-web-denied.png) |
| 4 | PC1 → PC3 (192.168.30.10) | Fails | 0/4, "Destination host unreachable" from **10.3.3.2** (R3) | **Verified** [08](screenshot/08-pc1-tests-pc3-denied.png) |
| 5 | PC2 → PC3 | Succeeds | 4/4, TTL 126 | **Verified** [09](screenshot/09-pc2-tests-web-denied.png) |
| 6 | PC3 → Servidor Web | Succeeds | 4/4, TTL 126 | **Verified** [10](screenshot/10-pc3-test-web-permitted.png) |

- The denied pings are answered by the router that holds the ACL: R2 (10.1.1.2, its S0/0/0 toward R1) for test 3, and R3 (10.3.3.2, its S0/0/0 toward R1) for test 4. The router drops the packet when it tries to send it out of G0/0 and returns ICMP "administratively prohibited", which the PC shows as "Destination host unreachable" (**Inferred**).
- PC1 is blocked only toward 192.168.30.0/24; it still reaches PC2 and the web server. PC2 is blocked only toward the web server; it still reaches PC3. Each ACL affects only the traffic named in its policy.

![PC1 tests](screenshot/08-pc1-tests-pc3-denied.png)

*08 – PC1 after the ACLs: PC2 4/4 and Servidor Web 4/4 (permitted); PC3 0/4, "Destination host unreachable" from R3 (denied by R3 ACL 1).*

![PC2 tests](screenshot/09-pc2-tests-web-denied.png)

*09 – PC2 after the ACLs: Servidor Web 0/4, "Destination host unreachable" from R2 (denied by R2 ACL 1); PC3 4/4 (permitted).*

![PC3 test](screenshot/10-pc3-test-web-permitted.png)

*10 – PC3 after the ACLs: Servidor Web 4/4 (permitted by R2's `permit any`).*

### ACL match counters after the tests (**Read**)

| Router | Statement | Matches | Traffic |
|---|---|---|---|
| R2 | `10 deny 192.168.11.0 0.0.0.255` | 4 | Test 3 (PC2 → web) |
| R2 | `20 permit any` | 8 | Test 2 (PC1 → web) + test 6 (PC3 → web) |
| R3 | `10 deny 192.168.10.0 0.0.0.255` | 4 | Test 4 (PC1 → PC3) |
| R3 | `20 permit any` | 8 | Test 5 (PC2 → PC3) + the web server's replies to PC3 in test 6 |

The counters match the tests exactly. Only packets that **leave** G0/0 are counted: the replies to PC1 and PC2 in tests 1, 2 and 5 leave through other interfaces and are not checked.

### Activity results

| Check | Result | Evidence |
|---|---|---|
| Completion counter in the instructions window | **100/100** | **Read** |
| Check Results window | "Congratulations Guest! You completed the activity." **Score 100/100, Item Count 4/4** (component "IPv4 Standard ACL Implementation" 4/4) | **Verified** [11](screenshot/11-check-results-100-percent.png) |

All four assessment items are Correct, 25 points each: R2 ACL 1, R2 G0/0 `Access-group Out`, R3 ACL 1, R3 G0/0 `Access-group Out`.

![Check Results](screenshot/11-check-results-100-percent.png)

*11 – Activity Results, Assessment Items tab: Score 100/100, Item Count 4/4; ACL 1 and the outbound access-group on G0/0 are correct on both R2 and R3.*

## 8. Activity Questions

The instructions contain no questions to answer. The expected result of every test is stated in Part 2, Step 3b, and each one is confirmed in section 7.

## 9. Screenshots / Evidence

| # | File | Shows |
|---|---|---|
| 01 | [`01-network-topology.png`](screenshot/01-network-topology.png) | Topology: R1–R2–R3 triangle, LANs and Servidor Web |
| 02 | [`02-activity-instructions.png`](screenshot/02-activity-instructions.png) | Activity instructions, `Completion: 0/100` |
| 03 | [`03-initial-connectivity-success.png`](screenshot/03-initial-connectivity-success.png) | PC1 reaches all devices before the ACLs |
| 04 | [`04-r2-config-acl.png`](screenshot/04-r2-config-acl.png) | R2 ACL 1 configuration and `ip access-group 1 out` |
| 05 | [`05-r3-config-acl.png`](screenshot/05-r3-config-acl.png) | R3 ACL 1 configuration and `ip access-group 1 out` |
| 06 | [`06-r2-show-access-lists-and-placement.png`](screenshot/06-r2-show-access-lists-and-placement.png) | R2 `show access-lists`, `show run \| include access`, `show ip interface g0/0` |
| 07 | [`07-r3-show-access-lists-and-placement.png`](screenshot/07-r3-show-access-lists-and-placement.png) | R3 `show access-lists`, `show run \| include access`, `show ip interface g0/0` |
| 08 | [`08-pc1-tests-pc3-denied.png`](screenshot/08-pc1-tests-pc3-denied.png) | Tests 1, 2 (permitted) and 4 (denied) from PC1 |
| 09 | [`09-pc2-tests-web-denied.png`](screenshot/09-pc2-tests-web-denied.png) | Tests 3 (denied) and 5 (permitted) from PC2 |
| 10 | [`10-pc3-test-web-permitted.png`](screenshot/10-pc3-test-web-permitted.png) | Test 6 (permitted) from PC3 |
| 11 | [`11-check-results-100-percent.png`](screenshot/11-check-results-100-percent.png) | Check Results: Score 100/100, 4/4 items |

## 10. Key Concepts Learned

- **Standard ACLs filter on the source address only.** A standard ACL (numbers 1–99 and 1300–1999) compares only the packet's source IP with each statement. It cannot tell the web server apart from any other destination behind the same interface, so *where* it is applied decides which destinations it protects.
- **Place standard ACLs close to the destination.** Applied outbound on the router interface facing the protected network (R2 G0/0, R3 G0/0), the ACL only filters traffic entering that network. Near the source, the same `deny` would cut the source network off from everything.
- **Direction matters.** `ip access-group 1 out` checks packets as they leave the interface. Here that means only traffic going *into* the destination LAN is filtered; traffic coming *from* that LAN enters on G0/0 and is not checked by these ACLs.
- **Wildcard masks.** `0.0.0.255` means "the first three octets must match, the last octet can be anything", so `192.168.11.0 0.0.0.255` matches every host in 192.168.11.0/24. A `0` bit means "must match", a `1` bit means "ignore".
- **Top-down, first match.** Statements are checked in order (10, 20, …). The first statement that matches decides; later statements are not checked.
- **Implicit deny.** Every ACL ends with an invisible `deny any`. A packet that matches no statement is dropped.
- **`permit any` is required.** With only the `deny` line, the implicit deny would block all other networks too, for example PC3 → web server or PC2 → PC3. `permit any` after the specific `deny` lets every other source through, which is what "all other access is permitted" in each policy requires.
- **ACL numbers are local to a router.** R2 and R3 both use ACL 1 without conflict.
- **Verification.** `show access-lists` shows the statements and their match counters, `show ip interface <if>` shows which ACL is applied in each direction, and `show running-config | include access` shows both the ACL and the `ip access-group` line.

## 11. Limitations

- The ACL match counters and `copy running-config startup-config` results were read from the CLI but not captured as screenshots.
- Only ICMP (ping) was used to test the policies, as the instructions specify. Because standard ACLs filter on the source network only, the same results apply to any other traffic, such as HTTP, from those networks (**Inferred**).

## 12. References

- Cisco Networking Academy Packet Tracer activity 7.2.1.6 – Configuring Numbered Standard IPv4 ACLs

## 13. Lab Files

| Path | Contents |
|---|---|
| `source/` | Local copy of the Cisco activity file `7.2.1.6 Packet Tracer Configuring Numbered Standard IPv4 ACLs.pka`, saved with the configuration applied. It is not published: `.pka` files are excluded by `.gitignore`, and redistribution permission has not been established. Obtain the activity through your Cisco Networking Academy course. |
| [`screenshot/`](screenshot/) | 11 Packet Tracer screenshots |

SHA-256 of the local `.pka`, recorded 2026-12-19 after the lab was performed (it may differ from the originally distributed file):

```text
86271ad4325a9bdccf74be3b8566c0fc42d78e13e4c401ed69cbe34cc54a8849
```
