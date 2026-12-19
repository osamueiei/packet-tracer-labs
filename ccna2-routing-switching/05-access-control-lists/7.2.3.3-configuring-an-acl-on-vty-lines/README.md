# 7.2.3.3 – Configuring an ACL on VTY Lines

**Lab ID:** 7.2.3.3\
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

A router (Cisco 2621XM, named `Router`) and a switch connect two hosts on the 10.0.0.0/8 network: `PC` (10.0.0.1) and `Computadora portátil` (laptop, 10.0.0.2). At the start, both hosts can Telnet to the router (password `cisco`).

As the network administrator, only **PC** should keep remote (Telnet) access to the router. The task is to create a standard numbered ACL that permits only host 10.0.0.1 and to apply it to the router's **VTY lines** with `access-class`, not to an interface. Both hosts must still be able to ping the router.

After the ACL was applied, PC still logged in by Telnet, the laptop's Telnet attempt was refused, and both hosts still pinged the router. The activity scored **100/100** ([09](screenshot/09-check-results-100-percent.png)).

The activity instructions in this `.pka` are in Spanish.

## 2. Objectives

From the activity instructions (**Verified**, [02](screenshot/02-activity-instructions.png); **Instructions**):

1. Part 1 – Configure and apply an ACL to the VTY lines.
2. Part 2 – Verify the ACL implementation.

![Activity instructions](screenshot/02-activity-instructions.png)

*02 – The activity instructions window (Spanish): title, addressing table and `Completion: 0/100` before any configuration.*

## 3. Network Topology

Topology view (**Verified**): [`01-network-topology.png`](screenshot/01-network-topology.png)

```text
                Router (2621XM)
                F0/0 10.0.0.254/8      VTY 0–15: access-class 99 in
                  │
                Switch (2960)  F0/1
               ╱              ╲
         F0/2 ╱                ╲ F0/3
           PC                  Computadora portátil
        10.0.0.1                 10.0.0.2
      (Telnet permitted)       (Telnet denied)
```

| Link | Endpoint A | Endpoint B | Evidence |
|---|---|---|---|
| Ethernet | Router F0/0 | Switch F0/1 | **Verified** [01](screenshot/01-network-topology.png); **Read** |
| Ethernet | PC | Switch F0/2 | **Verified** [01](screenshot/01-network-topology.png); **Read** |
| Ethernet | Computadora portátil | Switch F0/3 | **Verified** [01](screenshot/01-network-topology.png); **Read** |

![Network topology](screenshot/01-network-topology.png)

*01 – Topology: Router above the Switch, PC and Computadora portátil below.*

## 4. Addressing Table

From the activity instructions (**Verified**, [02](screenshot/02-activity-instructions.png)); matches the devices (**Read**).

| Device | Interface | IPv4 Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| Router | F0/0 | 10.0.0.254 | 255.0.0.0 | N/A |
| PC | NIC | 10.0.0.1 | 255.0.0.0 | 10.0.0.254 |
| Computadora portátil | NIC | 10.0.0.2 | 255.0.0.0 | 10.0.0.254 |

## 5. Policy → ACL Design

| Item | Value |
|---|---|
| Policy | Only PC (10.0.0.1) may open a Telnet (VTY) session to the router; all other sources are refused. Ping and traffic through the router are not restricted. |
| ACL type / number | Standard, numbered **99** |
| Entries | `permit host 10.0.0.1` (and the implicit `deny any`) |
| Applied to | **`line vty 0 15`** with **`access-class 99 in`** |
| Why there | The protected resource is the router's own remote-management service, not a network behind an interface. `access-class` on the VTY lines filters only incoming Telnet/SSH sessions; it does not affect ping or any traffic routed through the interfaces. |

- **No explicit `deny`.** The instructions point out that the implicit deny at the end of the ACL already blocks every other source, so a single `permit` line is enough (**Instructions**).
- **VTY range.** The Step 3 text says to apply the ACL to lines "0 to 4" but also "to all VTY lines", and the command it shows is `line vty 0 15`. The command was used. The router already had both `line vty 0 4` and `line vty 5 15` configured with `password cisco` and `login` ([05](screenshot/05-router-show-access-lists-and-vty.png)), so applying the ACL only to 0–4 would have left lines 5–15 open to any host.
- The Step 3 title says "named standard ACL", but the ACL in Step 2 and Step 3 is the **numbered** ACL 99. ACL 99 was used.

## 6. Implementation Steps

### Part 1, Step 1 – Verify Telnet access before the ACL

**From PC and Computadora portátil** (**Verified**, [03](screenshot/03-initial-telnet-both-hosts.png))

```text
C:\>telnet 10.0.0.254
Trying 10.0.0.254 ...Open

User Access Verification

Password:
Router>exit

[Connection to 10.0.0.254 closed by foreign host]
```

Both hosts reach the `Password:` prompt, log in with `cisco` (not echoed) to `Router>`, and close the session with `exit`.

![Initial Telnet from both hosts](screenshot/03-initial-telnet-both-hosts.png)

*03 – Composite of the PC (left) and Computadora portátil (right) Command Prompts: both log in to the router by Telnet before the ACL, then `exit`.*

### Part 1, Steps 2–3 – Configure the ACL and apply it to the VTY lines

**Router configuration** (**Verified**, [04](screenshot/04-router-config-acl-vty.png))

```cisco
Router> enable
Router# configure terminal
Router(config)# access-list 99 permit host 10.0.0.1
Router(config)# line vty 0 15
Router(config-line)# access-class 99 in
Router(config-line)# end
Router# copy running-config startup-config
```

- `access-list 99 permit host 10.0.0.1` permits exactly one source address.
- `line vty 0 15` enters line configuration mode for all 16 virtual terminal lines.
- `access-class 99 in` checks every incoming VTY connection against ACL 99.
- `copy running-config startup-config` returned `[OK]`.

![Router ACL and VTY configuration](screenshot/04-router-config-acl-vty.png)

*04 – Router: `access-list 99 permit host 10.0.0.1`, `line vty 0 15`, `access-class 99 in`, then `copy running-config startup-config` `[OK]`.*

## 7. Verification

### Part 2, Step 1 – ACL configuration and application to the VTY lines (**Verified**, [05](screenshot/05-router-show-access-lists-and-vty.png))

```text
Router#show running-config
...
access-list 99 permit host 10.0.0.1
...
line vty 0 4
 access-class 99 in
 password cisco
 login
line vty 5 15
 access-class 99 in
 password cisco
 login
!
end

Router#show access-lists
Standard IP access list 99
    10 permit host 10.0.0.1
```

- `line vty 0 15` is stored as two blocks, `0 4` and `5 15`, because they existed as separate blocks before. Both now carry `access-class 99 in`.
- The existing `password cisco` and `login` lines were not changed.
- No interface has an `ip access-group`: the ACL is used only by the VTY lines.

![Router show running-config and show access-lists](screenshot/05-router-show-access-lists-and-vty.png)

*05 – Router: end of `show running-config` with `access-class 99 in` on `line vty 0 4` and `line vty 5 15`, then `show access-lists` (ACL 99, no matches yet).*

### Part 2, Step 2 – Functional test

| From | `ping 10.0.0.254` | `telnet 10.0.0.254` | Evidence |
|---|---|---|---|
| PC (10.0.0.1) | ✅ 4/4, TTL 255 | ✅ `Password:` → `Router>` → `exit` | **Verified** [06](screenshot/06-permitted-telnet-pc.png) |
| Computadora portátil (10.0.0.2) | ✅ 4/4, TTL 255 | ❌ `% Connection refused by remote host` | **Verified** [07](screenshot/07-denied-telnet-laptop.png) |

- Both hosts still ping the router: `access-class` does not filter ICMP or any traffic to the interfaces.
- The laptop is refused before any password prompt appears. The router rejects the session because the source 10.0.0.2 does not match `permit host 10.0.0.1` and falls through to the implicit deny.

![Permitted Telnet from PC](screenshot/06-permitted-telnet-pc.png)

*06 – PC after the ACL: ping to 10.0.0.254 4/4, then Telnet opens, `Password:` → `Router>` → `exit`.*

![Denied Telnet from the laptop](screenshot/07-denied-telnet-laptop.png)

*07 – Computadora portátil: the Telnet login before the ACL at the top; after the ACL, ping 4/4 but Telnet ends with `% Connection refused by remote host`.*

### Match counters after testing (**Verified**, [08](screenshot/08-router-show-access-lists-counters.png))

```text
Router#show access-lists
Standard IP access list 99
    10 permit host 10.0.0.1 (2 match(es))
```

- The `permit host 10.0.0.1` line shows **2 matches** after PC's one Telnet session. Packet Tracer counted the session twice; the counter reflects checks against the line, not logins (**Read**: one session, two matches).
- The pings from both hosts did **not** add matches: `access-class` only evaluates connections to the VTY lines.
- The laptop's refused attempt is not shown, because it was dropped by the **implicit deny**, which has no line and therefore no counter.

![Router show access-lists with counters](screenshot/08-router-show-access-lists-counters.png)

*08 – Router `show access-lists` before testing (no counter) and after testing: `10 permit host 10.0.0.1 (2 match(es))`.*

### Activity results

| Check | Result | Evidence |
|---|---|---|
| Completion counter in the instructions window | **100/100** | **Read** |
| Check Results window | "Congratulations Guest! You completed the activity." **Score 100/100, Item Count 6/6** (component "IPv4 Standard ACL Implementation" 6/6) | **Verified** [09](screenshot/09-check-results-100-percent.png) |

All six assessment items are Correct: ACL 99 on the Router (70 points) and `Access Control In` on VTY lines 0, 1, 2, 3 and 4 (6 points each). The activity grades only lines 0–4, so applying the ACL to `line vty 0 15` passes and also protects lines 5–15.

![Check Results](screenshot/09-check-results-100-percent.png)

*09 – Activity Results, Assessment Items tab: Score 100/100, Item Count 6/6; ACL 99 and `Access Control In` on VTY lines 0–4 are correct.*

## 8. Activity Questions

The instructions contain no questions to answer. The expected results are stated in Part 1, Step 1 and Part 2, Step 2, and both are confirmed in sections 6 and 7.

## 9. Screenshots / Evidence

| # | File | Shows |
|---|---|---|
| 01 | [`01-network-topology.png`](screenshot/01-network-topology.png) | Topology: Router, Switch, PC, Computadora portátil |
| 02 | [`02-activity-instructions.png`](screenshot/02-activity-instructions.png) | Activity instructions, `Completion: 0/100` |
| 03 | [`03-initial-telnet-both-hosts.png`](screenshot/03-initial-telnet-both-hosts.png) | Composite: both hosts log in by Telnet before the ACL |
| 04 | [`04-router-config-acl-vty.png`](screenshot/04-router-config-acl-vty.png) | ACL 99, `line vty 0 15`, `access-class 99 in`, save |
| 05 | [`05-router-show-access-lists-and-vty.png`](screenshot/05-router-show-access-lists-and-vty.png) | `show running-config` VTY lines with `access-class 99 in`, `show access-lists` |
| 06 | [`06-permitted-telnet-pc.png`](screenshot/06-permitted-telnet-pc.png) | PC: ping OK, Telnet login OK |
| 07 | [`07-denied-telnet-laptop.png`](screenshot/07-denied-telnet-laptop.png) | Laptop: ping OK, Telnet refused |
| 08 | [`08-router-show-access-lists-counters.png`](screenshot/08-router-show-access-lists-counters.png) | `show access-lists` with match counter |
| 09 | [`09-check-results-100-percent.png`](screenshot/09-check-results-100-percent.png) | Check Results: Score 100/100, 6/6 items |

## 10. Key Concepts Learned

- **`access-class` vs `access-group`.** `ip access-group <acl> in|out` is configured on an **interface** and filters packets passing through (or into) that interface. `access-class <acl> in` is configured on **lines** (`line vty …`) and filters only incoming management sessions (Telnet/SSH) to the router itself. Applying the ACL with `access-class` leaves ping and all routed traffic untouched, which is why both hosts still pinged the router.
- **Why a standard ACL fits here.** The only question is *who* is connecting: the source address. The destination is always the router itself, and the service is already defined by the fact that the ACL is on the VTY lines. A standard ACL, which matches only the source, is enough. The usual "place a standard ACL close to the destination" rule is met automatically, because the destination is the router's own VTY lines.
- **Implicit deny on VTY access.** Every ACL ends with an invisible `deny any`. ACL 99 has a single `permit host 10.0.0.1`, so every other source, such as the laptop, is denied without an explicit `deny` line. The denied host gets "Connection refused" immediately, before any password prompt.
- **Apply to all VTY lines.** An incoming Telnet session can land on any free VTY line. The ACL must be on every line that accepts logins (here 0–15); otherwise a second session could use an unprotected line.
- **Match counters.** `show access-lists` counts matches per explicit statement. The `permit host` line counted the PC's Telnet session (2 matches). Pings are not counted because `access-class` does not evaluate them. Denied attempts are not visible because the implicit deny has no counter; an explicit `deny any` line would be needed to count them.
- **Host entries.** `permit host 10.0.0.1` is the same as `permit 10.0.0.1 0.0.0.0` and matches exactly one address.

## 11. Limitations

- The instructions are inconsistent about the VTY range (text "0 to 4", command `line vty 0 15`) and call ACL 99 a "named" ACL in the Step 3 title; the command and ACL number were used (section 5).
- Screenshot 03 is a composite of two Command Prompt windows placed side by side; each window is an unedited capture.
- Only Telnet was tested; SSH is not configured on this router. `access-class` would filter SSH sessions on the same lines in the same way (**Inferred**).

## 12. References

- Cisco Networking Academy Packet Tracer activity 7.2.3.3 – Configuring an ACL on VTY Lines

## 13. Lab Files

| Path | Contents |
|---|---|
| `source/` | Local copy of the Cisco activity file `7.2.3.3 Packet Tracer - Configuring an ACL on VTY Lines.pka`, saved with the configuration applied. It is not published: `.pka` files are excluded by `.gitignore`, and redistribution permission has not been established. Obtain the activity through your Cisco Networking Academy course. |
| [`screenshot/`](screenshot/) | 9 Packet Tracer screenshots |

SHA-256 of the local `.pka`, recorded 2026-12-19 after the lab was performed (it may differ from the originally distributed file):

```text
d3d485416374068803135a66076a5313b900cdcb480e810bfa0713a8df3c26a6
```
