# 7.3.2.4 – Troubleshooting Standard IPv4 ACLs

**Lab ID:** 7.3.2.4\
**Course:** CCNA 2 – Routing and Switching Essentials\
**Category:** Access Control Lists\
**Tool:** Cisco Packet Tracer\
**Status:** Completed

Evidence labels used in this document:

| Label | Meaning |
|---|---|
| **Verified** | Shown directly in a screenshot |
| **Instructions** | Stated in the activity instructions; not shown in a screenshot |
| **Read** | Read from the live device (CLI output, Web Browser page or device settings) while the lab was performed; not shown in a screenshot |
| **Inferred** | Concluded from verified output, not shown directly |

## 1. Overview

A single router, R1 (Cisco 2911), connects three LANs, each with one laptop and one server. Three named standard ACLs (`FROM_192`, `FROM_10`, `FROM_172`) are already configured on R1 to enforce the network's access policies, but they do not work. The task is to test each policy, find the ACL fault on R1, fix it and confirm the result.

The starting state was recorded before any change: all three policies failed. Three faults were found: one ACL was never applied, one denied the wrong host, and one denied a host that should have full access. Each was fixed with a one-line change and re-tested. All policies then behaved as required (section 9), and the Completion counter in the instructions window went from 15/30 to 30/30.

The activity instructions in this `.pka` are in Spanish.

## 2. Objectives

From the activity instructions (**Verified**, [02](screenshot/02-activity-instructions.png); **Instructions**):

1. Part 1 – Troubleshoot ACL issue 1.
2. Part 2 – Troubleshoot ACL issue 2.
3. Part 3 – Troubleshoot ACL issue 3.
4. Part 4 – Reflection (optional).

![Activity instructions](screenshot/02-activity-instructions.png)

*02 – The activity instructions window (Spanish): title, start of the addressing table, and `Completion: 15/30` in the starting state.*

## 3. Network Topology

Topology view (**Verified**): [`01-network-topology.png`](screenshot/01-network-topology.png)

```text
                  L3 ──┐        ┌── Server3
                       S3 (10.0.0.0/8)
                        │
                   G0/0 │ 10.0.0.1
                       R1 (2911)
          172.16.0.1 G0/1   G0/2 192.168.0.1
                     ╱          ╲
     S1 (172.16.0.0/16)        S2 (192.168.0.0/24)
       ╱        ╲                ╱        ╲
     L1      Servidor1      Servidor2      L2
```

| Link | Endpoint A | Endpoint B | Evidence |
|---|---|---|---|
| Ethernet | R1 G0/0 | S3 G0/1 (L3 on F0/1, Server3 on G0/2) | **Verified** [01](screenshot/01-network-topology.png); **Read** |
| Ethernet | R1 G0/1 | S1 G0/1 (L1 on F0/1, Servidor1 on G0/2) | **Verified** [01](screenshot/01-network-topology.png); **Read** |
| Ethernet | R1 G0/2 | S2 G0/1 (L2 on F0/1, Servidor2 on G0/2) | **Verified** [01](screenshot/01-network-topology.png); **Read** |

![Network topology](screenshot/01-network-topology.png)

*01 – Topology: R1 in the center; 10.0.0.0/8 (L3, Server3) above, 172.16.0.0/16 (L1, Servidor1) lower left, 192.168.0.0/24 (Servidor2, L2) lower right.*

## 4. Addressing Table

From the activity instructions (**Instructions**); matches the devices (**Read**).

| Device | Interface | IPv4 Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| R1 | G0/0 | 10.0.0.1 | 255.0.0.0 | N/A |
| R1 | G0/1 | 172.16.0.1 | 255.255.0.0 | N/A |
| R1 | G0/2 | 192.168.0.1 | 255.255.255.0 | N/A |
| Servidor1 | NIC | 172.16.255.254 | 255.255.0.0 | 172.16.0.1 |
| Servidor2 | NIC | 192.168.0.254 | 255.255.255.0 | 192.168.0.1 |
| Server3 | NIC | 10.255.255.254 | 255.0.0.0 | 10.0.0.1 |
| L1 | NIC | 172.16.0.2 | 255.255.0.0 | 172.16.0.1 |
| L2 | NIC | 192.168.0.2 | 255.255.255.0 | 192.168.0.1 |
| L3 | NIC | 10.0.0.2 | 255.0.0.0 | 10.0.0.1 |

The third server is named `Server3` on the device and in the instructions; the other two use the Spanish name `Servidor`. FTP username and password on all servers: `cisco` (**Instructions**).

## 5. Required Policies

From the scenario (**Instructions**). The text says "three policies" but lists four bullets; the two L3 bullets are treated together below.

| # | Policy | ACL in the instructions |
|---|---|---|
| P1 | Hosts in 192.168.0.0/24 must **not** reach the 10.0.0.0/8 network. | `FROM_192` |
| P2 | L3 (10.0.0.2) must **not** reach any device in 192.168.0.0/24, nor Servidor1 or Servidor2; L3 may reach **only Server3**. | `FROM_10` |
| P3 | Hosts in 172.16.0.0/16 have **full access** to Servidor1, Servidor2 and Server3. | `FROM_172` |
| — | "There must be no other restrictions." | — |

## 6. Starting State (before any fix)

### Tests (**Verified**, [03](screenshot/03-initial-tests-all-laptops.png); HTTP **Read**)

| From | → Servidor1 172.16.255.254 | → Servidor2 192.168.0.254 | → Server3 10.255.255.254 | Policy violated |
|---|---|---|---|---|
| L1 (172.16.0.2) | ✅ ping, HTTP | ❌ ping "unreachable" from 172.16.0.1, ❌ HTTP | ❌ ping "unreachable" from 172.16.0.1, ❌ FTP timed out | **P3** – L1 must reach all three |
| L2 (192.168.0.2) | ✅ ping, HTTP | ✅ ping, HTTP | ✅ ping, ✅ FTP login, ✅ HTTP | **P1** – Server3 must be denied |
| L3 (10.0.0.2) | ✅ ping, ✅ FTP login | ✅ ping, ✅ HTTP | ✅ ping, HTTP | **P2** – Servidor1/2 must be denied |

The first ping from L2 and L3 to some servers lost one request while ARP was resolved; the remaining replies show the path was open.

![Starting-state tests](screenshot/03-initial-tests-all-laptops.png)

*03 – Composite of L1, L2 and L3 (left to right) before any fix: L1 is refused by R1 toward Servidor2 and Server3 and its FTP to Server3 times out; L2 reaches all three servers and logs in to Server3 by FTP; L3 reaches all three servers and logs in to Servidor1 by FTP.*

### R1 ACLs and placement (**Verified**, [04](screenshot/04-r1-before-acls-and-placement.png))

```text
ip access-list standard FROM_192
 deny 192.168.0.0 0.0.0.255
 permit any
ip access-list standard FROM_10
 deny host 10.0.0.22
 permit any
ip access-list standard FROM_172
 deny host 172.16.0.2
 permit any

R1#show access-lists
Standard IP access list FROM_192
    10 deny 192.168.0.0 0.0.0.255
    20 permit any
Standard IP access list FROM_10
    10 deny host 10.0.0.22
    20 permit any (35 match(es))
Standard IP access list FROM_172
    10 deny host 172.16.0.2 (32 match(es))
    20 permit any (16 match(es))

R1#show ip interface gigabitethernet 0/0 | include access list
  Outgoing access list is not set
  Inbound  access list is FROM_10
R1#show ip interface gigabitethernet 0/1 | include access list
  Outgoing access list is not set
  Inbound  access list is FROM_172
R1#show ip interface gigabitethernet 0/2 | include access list
  Outgoing access list is not set
  Inbound  access list is not set
```

![R1 before any fix](screenshot/04-r1-before-acls-and-placement.png)

*04 – R1 starting state: the three ACL definitions from `show running-config`, `show access-lists` with counters, and the inbound/outgoing list of G0/0, G0/1 and G0/2. `FROM_192` is not applied anywhere.*

## 7. Problems Found and Fixes

| # | Router | Evidence | Problem | Fix | Why it broke the policy |
|---|---|---|---|---|---|
| 1 | R1 | [03](screenshot/03-initial-tests-all-laptops.png) L2 reaches Server3; [04](screenshot/04-r1-before-acls-and-placement.png) `FROM_192` has no matches and no interface lists it | `FROM_192` is correct but **not applied** to any interface | `interface G0/0` → `ip access-group FROM_192 out` ([05](screenshot/05-p1-fix-from-192.png)) | An ACL that is only defined filters nothing. Applied outbound on G0/0 (the interface toward 10.0.0.0/8, close to the destination), it drops packets from 192.168.0.0/24 before they enter the 10 network. |
| 2 | R1 | [03](screenshot/03-initial-tests-all-laptops.png) L3 reaches Servidor1/2; [04](screenshot/04-r1-before-acls-and-placement.png) `deny host 10.0.0.22` has no matches, `permit any` 35 | `FROM_10` denies the **wrong source address** (10.0.0.22 instead of L3's 10.0.0.2) | In `FROM_10`: `no deny host 10.0.0.22`, `10 deny host 10.0.0.2` ([07](screenshot/07-p2-fix-from-10.png)) | L3's packets never matched the deny line and fell through to `permit any`. With the right host on sequence 10 (before `permit any`), L3 is denied at G0/0 inbound, so it can only reach Server3 on its own LAN. |
| 3 | R1 | [03](screenshot/03-initial-tests-all-laptops.png) L1 "unreachable" from 172.16.0.1; [04](screenshot/04-r1-before-acls-and-placement.png) `deny host 172.16.0.2` 32 matches | `FROM_172` **denies L1** (172.16.0.2), inbound on G0/1 | In `FROM_172`: `no deny host 172.16.0.2` ([09](screenshot/09-p3-fix-from-172.png)) | P3 gives 172.16.0.0/16 full access, so no statement may deny L1. Inbound on G0/1 the deny line blocked every packet L1 sent through R1. Without it, only `permit any` remains. |

All three fixes are one-line changes on R1; nothing else was modified.

## 8. Configuration Corrections

All commands below are **Verified** in screenshots [05](screenshot/05-p1-fix-from-192.png), [07](screenshot/07-p2-fix-from-10.png) and [09](screenshot/09-p3-fix-from-172.png).

### Part 1 – Apply `FROM_192` (**Verified**, [05](screenshot/05-p1-fix-from-192.png))

```cisco
R1> enable
R1# configure terminal
R1(config)# interface GigabitEthernet0/0
R1(config-if)# ip access-group FROM_192 out
R1(config-if)# end
R1# show ip interface gigabitethernet 0/0 | include access list
  Outgoing access list is FROM_192
  Inbound  access list is FROM_10
```

An interface can carry one ACL per direction, so `FROM_192` out and `FROM_10` in coexist on G0/0.

![Part 1 fix](screenshot/05-p1-fix-from-192.png)

*05 – R1: the starting-state checks above, then `ip access-group FROM_192 out` on G0/0; G0/0 now has `FROM_192` outgoing and `FROM_10` inbound.*

### Part 2 – Correct the host in `FROM_10` (**Verified**, [07](screenshot/07-p2-fix-from-10.png))

```cisco
R1# configure terminal
R1(config)# ip access-list standard FROM_10
R1(config-std-nacl)# no deny host 10.0.0.22
R1(config-std-nacl)# 10 deny host 10.0.0.2
R1(config-std-nacl)# end
R1# show access-lists FROM_10
Standard IP access list FROM_10
    deny host 10.0.0.2
    permit any (35 match(es))
```

The new line is added with **sequence number 10** so that it sits above `permit any` (sequence 20). Without a sequence number it would be appended after `permit any` and never match.

![Part 2 fix](screenshot/07-p2-fix-from-10.png)

*07 – R1: in `FROM_10`, `no deny host 10.0.0.22` and `10 deny host 10.0.0.2`; the ACL now lists the deny for L3 before `permit any`.*

### Part 3 – Remove the wrong deny from `FROM_172` (**Verified**, [09](screenshot/09-p3-fix-from-172.png))

```cisco
R1# configure terminal
R1(config)# ip access-list standard FROM_172
R1(config-std-nacl)# no deny host 172.16.0.2
R1(config-std-nacl)# end
R1# show access-lists FROM_172
Standard IP access list FROM_172
    permit any (20 match(es))
```

![Part 3 fix](screenshot/09-p3-fix-from-172.png)

*09 – R1: in `FROM_172`, `no deny host 172.16.0.2`; only `permit any` remains.*

### Save the configuration

```cisco
R1# copy running-config startup-config
```

Returned `[OK]` (**Verified**, [11](screenshot/11-r1-after-acls-and-placement.png)).

## 9. Verification

### Part 1 – L2 after the fix (**Verified**, [06](screenshot/06-p1-after-l2-tests.png); HTTP **Read**)

| From L2 | Result |
|---|---|
| → Server3 10.255.255.254 | ❌ ping "Destination host unreachable" from 192.168.0.1; ❌ FTP timed out; ❌ HTTP no answer |
| → Servidor1 172.16.255.254 | ✅ ping 4/4 |
| → Servidor2 192.168.0.254 | ✅ ping 4/4 |
| → L3 10.0.0.2 | ❌ ping "unreachable" from 192.168.0.1 (**Read**) – the whole 10.0.0.0/8 network is denied |

![Part 1 after the fix](screenshot/06-p1-after-l2-tests.png)

*06 – L2 after Fix 1: the earlier FTP login to Server3 at the top, then ping to Server3 refused by R1 and FTP timed out, while Servidor1 and Servidor2 reply 4/4.*

### Part 2 – L3 after the fix (**Verified**, [08](screenshot/08-p2-after-l3-tests.png); HTTP **Read**)

| From L3 | Result |
|---|---|
| → Servidor1 172.16.255.254 | ❌ ping "unreachable" from 10.0.0.1; ❌ FTP timed out |
| → Servidor2 192.168.0.254 | ❌ ping "unreachable" from 10.0.0.1; ❌ HTTP no answer |
| → Server3 10.255.255.254 | ✅ ping 4/4; ✅ HTTP |
| → L2 192.168.0.2 | ❌ ping "unreachable" from 10.0.0.1 (**Read**) – no device in 192.168.0.0/24 is reachable |

![Part 2 after the fix](screenshot/08-p2-after-l3-tests.png)

*08 – L3 after Fix 2: the earlier FTP login to Servidor1 at the top, then Servidor1 and Servidor2 refused by R1 and FTP to Servidor1 timed out, while Server3 replies 4/4.*

### Part 3 – L1 after the fix (**Verified**, [10](screenshot/10-p3-after-l1-tests.png); HTTP **Read**)

| From L1 | Result |
|---|---|
| → Servidor1 172.16.255.254 | ✅ ping 4/4 |
| → Servidor2 192.168.0.254 | ✅ ping 4/4; ✅ HTTP |
| → Server3 10.255.255.254 | ✅ ping 4/4; ✅ FTP login; ✅ HTTP |

![Part 3 after the fix](screenshot/10-p3-after-l1-tests.png)

*10 – L1 after Fix 3: Servidor2 and Server3 now reply 4/4, FTP login to Server3 succeeds, Servidor1 replies 4/4.*

### Final ACLs, counters and placement (**Verified**, [11](screenshot/11-r1-after-acls-and-placement.png))

```text
R1#show access-lists
Standard IP access list FROM_192
    10 deny 192.168.0.0 0.0.0.255 (32 match(es))
    20 permit any (19 match(es))
Standard IP access list FROM_10
    10 deny host 10.0.0.2 (36 match(es))
    20 permit any (48 match(es))
Standard IP access list FROM_172
    20 permit any (48 match(es))

G0/0: Outgoing FROM_192, Inbound FROM_10
G0/1: Outgoing not set, Inbound FROM_172
G0/2: Outgoing not set, Inbound not set
```

- `FROM_192` line 10 and `FROM_10` line 10 now have matches: the denials in the tests above.
- `FROM_172` keeps only sequence 20 (`permit any`), so it no longer blocks anything.

![R1 after all fixes](screenshot/11-r1-after-acls-and-placement.png)

*11 – R1 after all fixes: the three configuration blocks, `copy running-config startup-config` `[OK]`, `show access-lists` with counters, and the final placement on G0/0, G0/1 and G0/2.*

### Activity results

| Check | Result | Evidence |
|---|---|---|
| Completion counter in the instructions window | 15/30 at the start, **30/30** after Fix 1, unchanged after Fixes 2 and 3 | **Verified** [02](screenshot/02-activity-instructions.png) (start); **Read** (after) |

No Check Results screenshot was taken for this lab. The verification evidence is the policy tests above: screenshots [06](screenshot/06-p1-after-l2-tests.png), [08](screenshot/08-p2-after-l3-tests.png) and [10](screenshot/10-p3-after-l1-tests.png), the extra L2 → L3 and L3 → L2 checks, and the final ACL state in [11](screenshot/11-r1-after-acls-and-placement.png).

## 10. Activity Questions

The questions in Step 1c of each part, answered for the starting configuration:

| Part | Is the ACL on the right interface and in the right direction? | Does any statement permit or deny the wrong traffic? | Are the statements in the right order? |
|---|---|---|---|
| 1 – `FROM_192` | **No** – it was not applied anywhere. It belongs outbound on G0/0, toward 10.0.0.0/8. | No – `deny 192.168.0.0 0.0.0.255` and `permit any` match the policy. | Yes – the deny comes before `permit any`. |
| 2 – `FROM_10` | Yes – inbound on G0/0 stops L3 at the edge of its LAN, which is what "L3 may only reach Server3" requires. | **Yes** – `deny host 10.0.0.22` names a host that does not exist instead of L3 (10.0.0.2). | Yes – and the corrected line was re-added with sequence 10 to keep it above `permit any`. |
| 3 – `FROM_172` | Inbound on G0/1; harmless once it contains only `permit any`. | **Yes** – `deny host 172.16.0.2` denies L1, which the policy gives full access. | Yes. |

**Part 4 – Reflection (optional).** Other rule sets that give the same result:

- **Remove `FROM_172` completely** (`no ip access-group FROM_172 in` on G0/1 and `no ip access-list standard FROM_172`): P3 needs no filtering at all.
- **Filter L3 close to the destinations** instead of at its source: apply a standard ACL with `deny host 10.0.0.2` and `permit any` outbound on **G0/1** and **G0/2**. This follows the "standard ACL near the destination" rule, but needs the ACL on two interfaces.
- **Use an extended ACL near the source** for P1: inbound on G0/2, `deny ip 192.168.0.0 0.0.0.255 10.0.0.0 0.255.255.255` then `permit ip any any`. Extended ACLs can match the destination, so they can sit close to the source without blocking other traffic.

## 11. Screenshots / Evidence

| # | File | Shows |
|---|---|---|
| 01 | [`01-network-topology.png`](screenshot/01-network-topology.png) | Topology: R1 with three LANs |
| 02 | [`02-activity-instructions.png`](screenshot/02-activity-instructions.png) | Activity instructions, `Completion: 15/30` |
| 03 | [`03-initial-tests-all-laptops.png`](screenshot/03-initial-tests-all-laptops.png) | Composite: starting-state tests from L1, L2, L3 |
| 04 | [`04-r1-before-acls-and-placement.png`](screenshot/04-r1-before-acls-and-placement.png) | R1 ACLs, counters and placement before any fix |
| 05 | [`05-p1-fix-from-192.png`](screenshot/05-p1-fix-from-192.png) | Fix 1: `FROM_192` applied out on G0/0 |
| 06 | [`06-p1-after-l2-tests.png`](screenshot/06-p1-after-l2-tests.png) | L2 after Fix 1: Server3 denied |
| 07 | [`07-p2-fix-from-10.png`](screenshot/07-p2-fix-from-10.png) | Fix 2: `FROM_10` host corrected |
| 08 | [`08-p2-after-l3-tests.png`](screenshot/08-p2-after-l3-tests.png) | L3 after Fix 2: only Server3 reachable |
| 09 | [`09-p3-fix-from-172.png`](screenshot/09-p3-fix-from-172.png) | Fix 3: deny for L1 removed from `FROM_172` |
| 10 | [`10-p3-after-l1-tests.png`](screenshot/10-p3-after-l1-tests.png) | L1 after Fix 3: all servers reachable |
| 11 | [`11-r1-after-acls-and-placement.png`](screenshot/11-r1-after-acls-and-placement.png) | R1 final ACLs, counters, placement, save |

## 12. Key Concepts Learned

- **Top-down processing, first match wins.** The router compares a packet with the ACL statements in sequence order and stops at the first match. In `FROM_10`, a deny added *after* `permit any` would never be reached; that is why the corrected line was entered with sequence number 10.
- **Sequence numbers in named ACLs.** Named ACLs let a single line be removed (`no deny host …`) or inserted at a chosen position (`10 deny …`) without retyping the whole list – the smallest possible fix.
- **Wildcard masks and `host`.** `deny 192.168.0.0 0.0.0.255` matches the whole /24 (0 bits must match, 1 bits are ignored); `deny host 10.0.0.2` matches one address (wildcard 0.0.0.0). A wrong address in a host entry (10.0.0.22) silently matches nothing – the zero counter on that line was the clue.
- **Implicit deny.** Every ACL ends with an invisible `deny any`. All three ACLs here end with `permit any`, so only the listed sources are blocked; removing `permit any` would block every other source on that interface.
- **An ACL must be applied to filter anything.** `FROM_192` was correct but not bound to an interface, so it had no effect. `show ip interface <if>` (Outgoing/Inbound access list) is the quickest way to check placement.
- **Placement and direction.** A standard ACL matches the source only, so it is normally placed close to the destination and applied **out** (`FROM_192` out on G0/0 protects only the 10 network). Applied **in** near the source, a standard ACL blocks the source from *every* destination – correct for `FROM_10` (L3 may reach nothing beyond its own LAN), wrong for `FROM_172` (L1 must reach everything).
- **One ACL per interface, per direction, per protocol.** G0/0 carries `FROM_10` in and `FROM_192` out at the same time.
- **Counters guide troubleshooting.** A deny line with 0 matches while the "should be blocked" traffic passes points to a wrong address or wrong placement; a deny line with many matches on traffic that should pass points to a statement that should not be there.

## 13. Limitations

- The instructions announce "three policies" but list four bullets; the two L3 bullets were treated as one policy (P2).
- HTTP results were read from each laptop's Web Browser and are not in the screenshots; ping and FTP are.
- Screenshot 03 is a composite of three Command Prompt windows placed side by side; each window is an unedited capture.
- No Check Results screenshot was taken; the policy tests are the verification evidence. The Completion counter (15/30 → 30/30) was read from the instructions window. It reached 30/30 after Fix 1 alone; Fixes 2 and 3 were still required by the stated policies and did not change it.

## 14. References

- Cisco Networking Academy Packet Tracer activity 7.3.2.4 – Troubleshooting Standard IPv4 ACLs

## 15. Lab Files

| Path | Contents |
|---|---|
| `source/` | Local copy of the Cisco activity file `7.3.2.4 Packet Tracer - Troubleshooting Standard IPv4 ACLs.pka`, saved with the fixes applied. It is not published: `.pka` files are excluded by `.gitignore`, and redistribution permission has not been established. Obtain the activity through your Cisco Networking Academy course. |
| [`screenshot/`](screenshot/) | 11 Packet Tracer screenshots |

SHA-256 of the local `.pka`, recorded 2026-12-19 after the lab was performed (it may differ from the originally distributed file):

```text
3090c5f80b227525d9c8dc502ede99593c0f0cfe3ca884398cba04b151a7d8d3
```
