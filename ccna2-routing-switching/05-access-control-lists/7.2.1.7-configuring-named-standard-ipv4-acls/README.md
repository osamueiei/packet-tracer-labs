# 7.2.1.7 – Configuring Named Standard IPv4 ACLs

**Lab ID:** 7.2.1.7\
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

A single router, R1 (Cisco 1841), connects four LANs: PC2 on 192.168.10.0/24, PC0 and PC1 on 192.168.20.0/24, the web server (`Servidor web`) on 192.168.100.0/24 and the file server (`Servidor de archivos`) on 192.168.200.0/24.

The network administrator wants a **named standard ACL** that blocks access to the file server for **every client of one network** (192.168.10.0/24, PC2) and for **one specific workstation of another network** (PC0, 192.168.20.3). Only PC1 (192.168.20.4) keeps access to the file server. Access to the web server is not restricted.

The ACL `File_Server_Restrictions` was created on R1 and applied outbound on FastEthernet0/1, the interface toward the file server. After that, all three PCs still reached the web server, and only PC1 reached the file server. The activity scored **100/100** ([09](screenshot/09-check-results-100-percent.png)).

The activity instructions in this `.pka` are in Spanish.

## 2. Objectives

From the activity instructions (**Verified**, [02](screenshot/02-activity-instructions.png); **Instructions**):

1. Part 1 – Configure and apply a named standard ACL.
2. Part 2 – Verify the ACL implementation.

![Activity instructions](screenshot/02-activity-instructions.png)

*02 – The activity instructions window (Spanish): title, start of the addressing table (including the mislabeled R1 rows, see section 4), and `Completion: 0/100` before any configuration.*

## 3. Network Topology

Topology view (**Verified**): [`01-network-topology.png`](screenshot/01-network-topology.png)

```text
   PC2 ── Switch0 ── E0/0/0                    F0/0 ── Switch2 ── Servidor web
   192.168.10.0/24          ╲                ╱        192.168.100.0/24
                              R1 (1841)
   PC0 ─┐                   ╱                ╲        192.168.200.0/24
   PC1 ─┴─ Switch1 ── E0/1/0                    F0/1 ── Switch3 ── Servidor de archivos
   192.168.20.0/24                    [File_Server_Restrictions out]
```

| Link | Endpoint A | Endpoint B | Evidence |
|---|---|---|---|
| Ethernet | R1 E0/0/0 | Switch0 F0/2 (PC2 on F0/1) | **Verified** [01](screenshot/01-network-topology.png); **Read** |
| Ethernet | R1 E0/1/0 | Switch1 F0/3 (PC0 on F0/1, PC1 on F0/2) | **Verified** [01](screenshot/01-network-topology.png); **Read** |
| Ethernet | R1 F0/0 | Switch2 F0/1 (Servidor web on F0/2) | **Verified** [01](screenshot/01-network-topology.png); **Read** |
| Ethernet | R1 F0/1 | Switch3 F0/1 (Servidor de archivos on F0/2) | **Verified** [01](screenshot/01-network-topology.png); **Read** |

![Network topology](screenshot/01-network-topology.png)

*01 – Topology: R1 in the center; PC2 (Switch0) and PC0/PC1 (Switch1) on the left, Servidor web (Switch2) and Servidor de archivos (Switch3) on the right.*

## 4. Addressing Table

Addresses as configured on the devices (**Read**; R1 F0/1 also **Verified** in [05](screenshot/05-r1-show-access-lists-and-interface.png)):

| Device | Interface | IPv4 Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| R1 | F0/0 | 192.168.100.1 | 255.255.255.0 | N/A |
| R1 | F0/1 | 192.168.200.1 | 255.255.255.0 | N/A |
| R1 | E0/0/0 | 192.168.10.1 | 255.255.255.0 | N/A |
| R1 | E0/1/0 | 192.168.20.1 | 255.255.255.0 | N/A |
| Servidor de archivos | NIC | 192.168.200.100 | 255.255.255.0 | 192.168.200.1 |
| Servidor web | NIC | 192.168.100.100 | 255.255.255.0 | 192.168.100.1 |
| PC0 | NIC | 192.168.20.3 | 255.255.255.0 | 192.168.20.1 |
| PC1 | NIC | 192.168.20.4 | 255.255.255.0 | 192.168.20.1 |
| PC2 | NIC | 192.168.10.3 | 255.255.255.0 | 192.168.10.1 |

The addressing table in the instructions lists R1's interface addresses in a different order (F0/0 192.168.10.1, F0/1 192.168.20.1, E0/0/0 192.168.100.1, E0/1/0 192.168.200.1). On the device, F0/0 and F0/1 face the servers and the Ethernet interfaces face the PCs, as shown above. The host addresses in the instructions match the devices. Because **F0/1 is the interface toward the file server** on the device, the instruction to apply the ACL outbound on Fast Ethernet 0/1 is correct.

## 5. Policy → ACL Design

| Item | Value |
|---|---|
| Policy | Deny the file server (192.168.200.0/24) to all of 192.168.10.0/24 and to host 192.168.20.3; allow only 192.168.20.4 |
| ACL type | Standard, **named** |
| ACL name | **`File_Server_Restrictions`** (case-sensitive for grading, **Instructions**) |
| Entries | `10 permit host 192.168.20.4`<br>`20 deny any` |
| Router | **R1** |
| Interface / direction | **FastEthernet0/1 out** (toward Servidor de archivos) |
| Why there | F0/1 is the last hop before the file server LAN, i.e. as close to the destination as possible. Only traffic **entering** 192.168.200.0/24 is checked, so every PC can still reach the web server (out F0/0) and the other LANs. |

- **Permit list, not deny list.** Instead of denying 192.168.10.0/24 and host 192.168.20.3 one by one, the ACL permits the single allowed host and denies everything else. The result is the same for the three PCs in this lab, and any new host added later is denied by default.
- **No `permit any`.** Unlike lab 7.2.1.6, this ACL must *not* end with `permit any`: the policy is that only PC1 may reach the file server. `deny any` is written out explicitly. It does what the implicit deny would do anyway, but makes the intent visible and gives the statement its own match counter.

## 6. Implementation Steps

### Part 1, Step 1 – Verify connectivity before the ACL

**From PC0, PC1 and PC2** (**Verified**, [03](screenshot/03-initial-connectivity-all-pcs.png))

| From | → Servidor web (192.168.100.100) | → Servidor de archivos (192.168.200.100) |
|---|---|---|
| PC0 (192.168.20.3) | 4/4, TTL 127 | 4/4, TTL 127 |
| PC1 (192.168.20.4) | 4/4, TTL 127 | 4/4, TTL 127 |
| PC2 (192.168.10.3) | 4/4, TTL 127 | 4/4, TTL 127 |

PC0's first ping to each server lost one request while ARP was resolved; the repeated pings reached 4/4. All three workstations reach both servers, as the instructions require.

![Initial connectivity from all PCs](screenshot/03-initial-connectivity-all-pcs.png)

*03 – Composite of the three Command Prompt windows (PC0, PC1, PC2, left to right): every PC reaches Servidor web and Servidor de archivos before the ACL.*

### Part 1, Steps 2–3 – Configure, apply and save the named ACL

**R1 configuration** (**Verified**, [04](screenshot/04-r1-config-named-acl.png))

```cisco
R1> enable
R1# configure terminal
R1(config)# ip access-list standard File_Server_Restrictions
R1(config-std-nacl)# permit host 192.168.20.4
R1(config-std-nacl)# deny any
R1(config-std-nacl)# exit
R1(config)# interface FastEthernet0/1
R1(config-if)# ip access-group File_Server_Restrictions out
R1(config-if)# end
R1# copy running-config startup-config
```

- `ip access-list standard <name>` creates the named ACL and enters named-ACL configuration mode (`config-std-nacl`). The entries are typed without the `access-list` keyword.
- `ip access-group File_Server_Restrictions out` applies it to F0/1 in the outbound direction, using the name instead of a number.
- `copy running-config startup-config` (Step 3b, save the configuration) returned `[OK]`.

![R1 named ACL configuration](screenshot/04-r1-config-named-acl.png)

*04 – R1: `ip access-list standard File_Server_Restrictions` with `permit host 192.168.20.4` and `deny any`, applied outbound on FastEthernet0/1, then saved with `copy running-config startup-config`.*

## 7. Verification

### Part 2, Step 1 – ACL configuration and placement (**Verified**, [05](screenshot/05-r1-show-access-lists-and-interface.png))

```text
R1#show ip interface fastethernet 0/1
FastEthernet0/1 is up, line protocol is up (connected)
  Internet address is 192.168.200.1/24
  ...
  Outgoing access list is File_Server_Restrictions
  Inbound  access list is not set

R1#show running-config | include access
 ip access-group File_Server_Restrictions out
ip access-list standard File_Server_Restrictions

R1#show access-lists
Standard IP access list File_Server_Restrictions
    10 permit host 192.168.20.4
    20 deny any
```

- IOS numbers the entries 10 and 20 automatically.
- F0/1 (192.168.200.1, the file server LAN) has the ACL as its **outgoing** list; no inbound list is set.

![R1 show access-lists and interface](screenshot/05-r1-show-access-lists-and-interface.png)

*05 – R1 before testing: `show ip interface fastethernet 0/1` (outgoing access list File_Server_Restrictions), `show running-config | include access` and `show access-lists`.*

### Part 2, Step 2 – Functional test

The Spanish instructions say "all three workstations should be able to ping the web server, but only PC1 should be able to ping the *web server*". The second "web server" is a translation error for the **file server**, which is what the scenario and the ACL protect. The tests below follow the scenario.

| From | → Servidor web | → Servidor de archivos | Evidence |
|---|---|---|---|
| PC0 (192.168.20.3) | ✅ 4/4 | ❌ 0/4, "Destination host unreachable" from 192.168.20.1 | **Verified** [06](screenshot/06-denied-file-server-pc0-pc2.png) |
| PC1 (192.168.20.4) | ✅ 4/4 | ✅ 4/4 | **Verified** [07](screenshot/07-permitted-file-server-pc1.png) |
| PC2 (192.168.10.3) | ✅ 4/4 | ❌ 0/4, "Destination host unreachable" from 192.168.10.1 | **Verified** [06](screenshot/06-denied-file-server-pc0-pc2.png) |

- The "unreachable" replies come from each PC's gateway on R1. R1 drops the packet when it tries to send it out of F0/1 and answers with ICMP "administratively prohibited", which the PC shows as "Destination host unreachable" (**Inferred**).
- PC0 and PC1 are in the same network, but only PC1 matches `permit host 192.168.20.4`; PC0 falls through to `deny any`.
- Web traffic leaves R1 through F0/0, which has no ACL, so all three PCs keep reaching the web server.

![Denied: PC0 and PC2 to the file server](screenshot/06-denied-file-server-pc0-pc2.png)

*06 – Composite of PC0 (left) and PC2 (right): earlier successful pings above; after the ACL, Servidor web still 4/4 and Servidor de archivos 0/4 with "Destination host unreachable" from the gateway.*

![Permitted: PC1 to the file server](screenshot/07-permitted-file-server-pc1.png)

*07 – PC1: before and after the ACL, both Servidor web and Servidor de archivos reply 4/4; PC1 is the host permitted by `permit host 192.168.20.4`.*

### Match counters after testing (**Verified**, [08](screenshot/08-r1-show-access-lists-counters.png))

```text
R1#show access-lists
Standard IP access list File_Server_Restrictions
    10 permit host 192.168.20.4 (4 match(es))
    20 deny any (8 match(es))
```

| Entry | Matches | Traffic |
|---|---|---|
| `10 permit host 192.168.20.4` | 4 | PC1 → file server |
| `20 deny any` | 8 | PC0 → file server (4) + PC2 → file server (4) |

The counters match the tests exactly. Only packets leaving F0/1 are counted: the web server pings and the file server's replies to PC1 leave through other interfaces.

![R1 show access-lists with counters](screenshot/08-r1-show-access-lists-counters.png)

*08 – R1 `show access-lists` after the tests: 4 matches on `permit host 192.168.20.4`, 8 matches on `deny any`.*

### Activity results

| Check | Result | Evidence |
|---|---|---|
| Completion counter in the instructions window | **100/100** | **Read** |
| Check Results window | "Congratulations Guest! You completed the activity." **Score 100/100, Item Count 2/2** (component "IPv4 Standard ACL Implementation" 2/2) | **Verified** [09](screenshot/09-check-results-100-percent.png) |

Both assessment items are Correct: the ACL `File_Server_Restrictions` on R1 (80 points) and `Access-group Out` on FastEthernet0/1 (20 points).

![Check Results](screenshot/09-check-results-100-percent.png)

*09 – Activity Results, Assessment Items tab: Score 100/100, Item Count 2/2; `File_Server_Restrictions` and the outbound access-group on FastEthernet0/1 are correct.*

## 8. Activity Questions

The instructions contain no questions to answer. The expected test results are stated in Part 1, Step 1 and Part 2, Step 2, and both are confirmed in sections 6 and 7.

## 9. Screenshots / Evidence

| # | File | Shows |
|---|---|---|
| 01 | [`01-network-topology.png`](screenshot/01-network-topology.png) | Topology: R1 with two PC LANs and two server LANs |
| 02 | [`02-activity-instructions.png`](screenshot/02-activity-instructions.png) | Activity instructions, `Completion: 0/100` |
| 03 | [`03-initial-connectivity-all-pcs.png`](screenshot/03-initial-connectivity-all-pcs.png) | Composite: PC0, PC1, PC2 reach both servers before the ACL |
| 04 | [`04-r1-config-named-acl.png`](screenshot/04-r1-config-named-acl.png) | R1 named ACL configuration, application on F0/1 out, save |
| 05 | [`05-r1-show-access-lists-and-interface.png`](screenshot/05-r1-show-access-lists-and-interface.png) | R1 `show ip interface fa0/1`, `show run \| include access`, `show access-lists` |
| 06 | [`06-denied-file-server-pc0-pc2.png`](screenshot/06-denied-file-server-pc0-pc2.png) | Composite: PC0 and PC2 denied to the file server, web server still OK |
| 07 | [`07-permitted-file-server-pc1.png`](screenshot/07-permitted-file-server-pc1.png) | PC1 permitted to the file server and web server |
| 08 | [`08-r1-show-access-lists-counters.png`](screenshot/08-r1-show-access-lists-counters.png) | R1 `show access-lists` with match counters |
| 09 | [`09-check-results-100-percent.png`](screenshot/09-check-results-100-percent.png) | Check Results: Score 100/100, 2/2 items |

## 10. Key Concepts Learned

- **Named vs numbered ACLs.** A numbered standard ACL (1–99, 1300–1999) is created with global `access-list <n> ...` lines. A named ACL is created with `ip access-list standard <name>`, which opens a sub-mode (`config-std-nacl`) where entries are entered without the `access-list` keyword. Names describe the purpose (`File_Server_Restrictions`), entries get sequence numbers (10, 20, …) that can be used to insert or delete single lines, and the name is applied the same way as a number: `ip access-group <name> in|out`. Names are case-sensitive.
- **Host vs wildcard entries.** `permit host 192.168.20.4` matches exactly one address; it is the same as `permit 192.168.20.4 0.0.0.0`. A wildcard entry such as `deny 192.168.10.0 0.0.0.255` matches a whole range (0 bits must match, 1 bits are ignored). `any` is the same as `0.0.0.0 255.255.255.255`.
- **Standard ACLs filter on the source only.** The router compares only the source address of each packet with the entries, top-down, and the first match decides. That is why PC0 and PC1, on the same network, can be treated differently: the ACL tests their individual source addresses.
- **Implicit deny – and whether this ACL needs a permit.** Every ACL ends with an invisible `deny any`. In lab 7.2.1.6 a `permit any` was required to let all other traffic through. Here the policy is the opposite: only one host may reach the file server, so the ACL needs exactly one `permit` (for 192.168.20.4) and **no** `permit any`. The explicit `deny any` duplicates the implicit deny, but makes it visible and countable in `show access-lists`.
- **Placement.** A standard ACL goes as close to the destination as possible. Applied outbound on F0/1, it filters only traffic entering the file server LAN. Applied inbound on the PC interfaces instead, it would also block PC0 and PC2 from the web server.
- **Verification.** `show access-lists` shows each entry with its match counter, `show ip interface <if>` shows the outgoing and inbound lists of an interface, and `show running-config | include access` shows the `ip access-group` and `ip access-list` lines together.

## 11. Limitations

- The addressing table in the instructions lists R1's interface addresses in a different order from the device (section 4). The device addressing was used, and it matches the instructed placement on F0/1.
- The Spanish text of Part 2, Step 2 names the web server twice; the test was done against the file server, as the scenario describes (section 7).
- Screenshots 03 and 06 are composites of several Command Prompt windows placed side by side; each window is an unedited capture.
- Only ICMP (ping) was used to test the ACL, as the instructions specify. Because a standard ACL filters on the source address only, the same result applies to any other traffic to the file server (**Inferred**).

## 12. References

- Cisco Networking Academy Packet Tracer activity 7.2.1.7 – Configuring Named Standard IPv4 ACLs

## 13. Lab Files

| Path | Contents |
|---|---|
| `source/` | Local copy of the Cisco activity file `7.2.1.7 Packet Tracer - Configuring Named Standard IPv4 ACLs.pka`, saved with the configuration applied. It is not published: `.pka` files are excluded by `.gitignore`, and redistribution permission has not been established. Obtain the activity through your Cisco Networking Academy course. |
| [`screenshot/`](screenshot/) | 9 Packet Tracer screenshots |

SHA-256 of the local `.pka`, recorded 2026-12-19 after the lab was performed (it may differ from the originally distributed file):

```text
4cbc47221ce9e53f8402b3004f9fec469e608bd8179b53e814e6c3abc647eebf
```
