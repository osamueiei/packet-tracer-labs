# 7.1.1.4 – ACL Demonstration

**Lab ID:** 7.1.1.4\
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

Three routers (R1 – R2 – R3) are joined by serial links and run OSPF. R1 has two LANs: 192.168.10.0/24 (PC1, PC2) and 192.168.11.0/24 (PC3). R3 has two LANs: 192.168.30.0/24 (PC4) and 192.168.31.0/24 (the DNS server, `Servidor DNS`). R1 already has a **standard ACL 11** that denies the 192.168.10.0/24 network, applied **outbound on Serial0/0/0**.

The activity demonstrates the effect of that ACL. PC1 can reach hosts on its own router (PC2, PC3) but not the hosts behind R3. Simulation mode shows that R1 drops the packets. After the ACL is removed from the interface and from the configuration, PC1 reaches PC4 and the DNS server.

The activity instructions in this `.pka` are in Spanish.

## 2. Objectives

From the activity instructions (**Instructions**):

1. Part 1 – Verify local connectivity and test the access control list.
2. Part 2 – Remove the access control list and repeat the test.

## 3. Network Topology

Topology view (**Verified**): [`01-network-topology.png`](screenshot/01-network-topology.png)

```text
                         R2 (1941)
               S0/0/0 ╱           ╲ S0/0/1
          10.10.1.0/30             10.10.1.4/30
             S0/0/0 ╱               ╲ S0/0/1
         R1 (1941)                    R3 (1941)
   [ACL 11 out on S0/0/0]
       G0/0 │      │ G0/1           G0/0 │      │ G0/1
           S1      S2                   S3      S4
         ╱    ╲     │                    │       │
       PC1   PC2   PC3                  PC4   Servidor DNS
   192.168.10.0/24  192.168.11.0/24  192.168.30.0/24  192.168.31.0/24
```

| Link | Endpoint A | Endpoint B | Evidence |
|---|---|---|---|
| Serial | R1 S0/0/0 | R2 S0/0/0 | **Verified** [01](screenshot/01-network-topology.png); **Read** |
| Serial | R2 S0/0/1 | R3 S0/0/1 | **Verified** [01](screenshot/01-network-topology.png); **Read** |
| Ethernet | R1 G0/0 | S1 G0/1 | **Read** |
| Ethernet | R1 G0/1 | S2 G0/1 | **Read** |
| Ethernet | R3 G0/0 | S3 G0/1 | **Read** |
| Ethernet | R3 G0/1 | S4 G0/1 | **Read** |
| Access | S1 F0/1 / F0/2 | PC1 / PC2 | **Read** |
| Access | S2 F0/1 | PC3 | **Read** |
| Access | S3 F0/1 | PC4 | **Read** |
| Access | S4 F0/1 | Servidor DNS | **Read** |

## 4. Addressing Table

| Device | Interface | IPv4 Address | Subnet Mask | Default Gateway | Evidence |
|---|---|---|---|---|---|
| R1 | G0/0 | 192.168.10.1 | 255.255.255.0 | N/A | **Verified** [06](screenshot/06-r1-show-access-lists.png) |
| R1 | G0/1 | 192.168.11.1 | 255.255.255.0 | N/A | **Verified** [06](screenshot/06-r1-show-access-lists.png) |
| R1 | S0/0/0 | 10.10.1.1 | 255.255.255.252 | N/A | **Verified** [06](screenshot/06-r1-show-access-lists.png), [07](screenshot/07-r1-show-run-acl-applied.png) |
| R2 | S0/0/0 | 10.10.1.2 | 255.255.255.252 | N/A | **Read** |
| R2 | S0/0/1 | 10.10.1.5 | 255.255.255.252 | N/A | **Read** |
| R3 | G0/0 | 192.168.30.1 | 255.255.255.0 | N/A | **Read** |
| R3 | G0/1 | 192.168.31.1 | 255.255.255.0 | N/A | **Read** |
| R3 | S0/0/1 | 10.10.1.6 | 255.255.255.252 | N/A | **Read** |
| PC1 | NIC | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 | **Read**; gateway shown in [04](screenshot/04-ping-blocked-by-acl.png) |
| PC2 | NIC | 192.168.10.11 | 255.255.255.0 | 192.168.10.1 | **Read**; ping target in [03](screenshot/03-pc1-ping-local-success.png) |
| PC3 | NIC | 192.168.11.10 | 255.255.255.0 | 192.168.11.1 | **Read**; ping target in [03](screenshot/03-pc1-ping-local-success.png) |
| PC4 | NIC | 192.168.30.12 | 255.255.255.0 | 192.168.30.1 | **Read**; ping target in [04](screenshot/04-ping-blocked-by-acl.png), [09](screenshot/09-ping-success-after-removing-acl.png) |
| Servidor DNS | NIC | 192.168.31.12 | 255.255.255.0 | 192.168.31.1 | **Read**; ping target in [04](screenshot/04-ping-blocked-by-acl.png), [09](screenshot/09-ping-success-after-removing-acl.png) |

The activity has no addressing table. The addresses were read from the devices. The host gateways are the R1/R3 LAN interface addresses (**Inferred**; PC1's gateway is confirmed by the replies from 192.168.10.1 in [04](screenshot/04-ping-blocked-by-acl.png)).

## 5. Implementation Steps

### Part 1, Step 1 – Ping the local network devices

**From PC1** (**Verified**, [03](screenshot/03-pc1-ping-local-success.png))

```text
C:\>ping 192.168.10.11
Reply from 192.168.10.11: bytes=32 time<1ms TTL=128
...
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),

C:\>ping 192.168.11.10
Reply from 192.168.11.10: bytes=32 time<1ms TTL=127
...
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
```

- PC2 (TTL 128) is in PC1's own network: the frames are switched by S1 and never reach a router.
- PC3 (TTL 127) is in another network, but on the same router: R1 routes it from G0/0 to G0/1. The ACL is not on either interface.

![PC1 pings PC2 and PC3](screenshot/03-pc1-ping-local-success.png)

*03 – PC1 → PC2 (192.168.10.11) and PC1 → PC3 (192.168.11.10): 4/4 replies each. Earlier test pings to PC3 are visible above.*

### Part 1, Step 2 – Ping the remote networks to test the ACL

**From PC1** (**Verified**, [04](screenshot/04-ping-blocked-by-acl.png))

```text
C:\>ping 192.168.30.12
Reply from 192.168.10.1: Destination host unreachable.
...
    Packets: Sent = 4, Received = 0, Lost = 4 (100% loss),

C:\>ping 192.168.31.12
Reply from 192.168.10.1: Destination host unreachable.
...
    Packets: Sent = 4, Received = 0, Lost = 4 (100% loss),
```

The "unreachable" replies come from **192.168.10.1**, R1's G0/0. The packets are not lost on the way: R1 itself rejects them and tells PC1.

![PC1 pings to PC4 and the DNS server fail](screenshot/04-ping-blocked-by-acl.png)

*04 – PC1 → PC4 (192.168.30.12) and PC1 → Servidor DNS (192.168.31.12): 0/4 replies, "Destination host unreachable" from R1 (192.168.10.1).*

**Simulation mode** (**Verified**, [05](screenshot/05-simulation-packet-dropped.png))

The activity's scenario PDUs (PC1 → PC3, PC1 → PC4) were fired in Simulation mode. The PC1 → PC4 envelope stops at R1 with a red **X**. The PDU list shows PC1 → PC3 **Successful** and PC1 → PC4 **Failed**.

PT's explanation of the drop at R1 (**Read**, from the PDU details of the same event):

```text
The routing table finds a routing entry to the destination IP address.
The destination network can be reached via 10.10.1.2.
The device decrements the TTL on the packet.
The outgoing port has an outbound traffic access-list with an ID of 11.
  The device checks the packet against the access-list.
The packet matches the criteria of the following statement:
  deny 192.168.10.0 0.0.0.255. The packet is denied and dropped.
...
The device sends back an ICMP Administratively Prohibited Unreachable message.
```

Routing works: R1 has a route through R2 (10.10.1.2). The packet is only dropped when it is checked against ACL 11 on the way **out** of S0/0/0.

![Simulation: packet dropped at R1](screenshot/05-simulation-packet-dropped.png)

*05 – Simulation mode: the ICMP envelope is dropped (red X) at R1. PDU list: PC1 → PC3 Successful, PC1 → PC4 Failed.*

### Part 2, Step 1 – Investigate the ACL with show commands

**`show running-config` and `show access-lists`** (**Verified**, [06](screenshot/06-r1-show-access-lists.png))

```text
interface Serial0/0/0
 ip address 10.10.1.1 255.255.255.252
 ip access-group 11 out
!
access-list 11 deny 192.168.10.0 0.0.0.255
access-list 11 permit any

R1#show access-lists
Standard IP access list 11
    10 deny 192.168.10.0 0.0.0.255 (10 match(es))
    20 permit any
```

- Line 10 denies every packet whose **source** is in 192.168.10.0/24 (PC1 and PC2), including ICMP echo requests.
- Line 20 permits all other IP traffic.
- The **10 matches** counter on line 10 counts the PC1 packets dropped by the pings and the simulation above.

![R1 show access-lists](screenshot/06-r1-show-access-lists.png)

*06 – R1: the end of `show running-config` (`ip access-group 11 out` on Serial0/0/0, the two `access-list 11` lines) and `show access-lists` with 10 matches on the deny statement.*

**`show ip interface` and `show run | include access`** (**Verified**, [07](screenshot/07-r1-show-run-acl-applied.png))

```text
R1#show ip interface serial0/0/0
Serial0/0/0 is up, line protocol is up (connected)
  Internet address is 10.10.1.1/30
  ...
  Outgoing access list is 11
  Inbound  access list is not set

R1#show running-config | include access
 ip access-group 11 out
access-list 11 deny 192.168.10.0 0.0.0.255
access-list 11 permit any
```

![R1 show ip interface and show run include access](screenshot/07-r1-show-run-acl-applied.png)

*07 – R1: `show ip interface serial0/0/0` (outgoing access list 11, no inbound list) and `show running-config | include access`.*

### Part 2, Step 2 – Remove access list 11

**R1 configuration** (**Verified**, [08](screenshot/08-r1-remove-acl.png))

```cisco
R1# configure terminal
R1(config)# interface serial0/0/0
R1(config-if)# no ip access-group 11 out
R1(config-if)# exit
R1(config)# no access-list 11
R1(config)# end
R1# show access-lists
R1# show running-config | include access
```

- `no ip access-group 11 out` removes the ACL from the interface (Step 2a).
- `no access-list 11` deletes the ACL itself (Step 2b). The instructions' prose writes it as `no access list`, without the hyphen. The valid IOS command is `no access-list`.
- Both `show` commands return nothing, so no ACL is left on R1.

![R1 removes ACL 11](screenshot/08-r1-remove-acl.png)

*08 – R1: `no ip access-group 11 out` on Serial0/0/0, `no access-list 11`, then empty `show access-lists` and `show running-config | include access`.*

### Save the configuration

```cisco
R1# copy running-config startup-config
```

Returned `[OK]` (**Read**).

## 6. Verification

### Part 2, Step 2c – PC1 to PC4 and the DNS server (**Verified**, [09](screenshot/09-ping-success-after-removing-acl.png))

| Test from PC1 | Result |
|---|---|
| `ping 192.168.31.12` (Servidor DNS), first attempt after removing the ACL | Sent 4, Received 3, Lost 1 (25% loss), TTL 125 |
| `ping 192.168.30.12` (PC4), first attempt after removing the ACL | Sent 4, Received 3, Lost 1 (25% loss), TTL 125 |
| `ping 192.168.30.12` (PC4), repeated | Sent 4, Received 4, Lost 0 (0% loss), TTL 125 |
| `ping 192.168.31.12` (Servidor DNS), repeated | Sent 4, Received 4, Lost 0 (0% loss), TTL 125 |

- The first request of each first ping timed out while ARP was being resolved along the new path. All later requests succeeded.
- TTL 125 = 128 − 3: the replies cross R3, R2 and R1 (**Inferred**).

![PC1 pings succeed after removing the ACL](screenshot/09-ping-success-after-removing-acl.png)

*09 – PC1: the earlier "Destination host unreachable" results at the top, then replies from 192.168.31.12 and 192.168.30.12 after ACL 11 is removed, ending with 4/4 to both.*

### ACL read-back

After the removal, the ACL table of R1 read through the Packet Tracer API was empty: "No ACLs configured" (**Read**).

### Activity results

The activity's "suggested scoring table" (Parte 1 paso 1b: 50, Parte 1 paso 2b: 40, Parte 2 paso 2b: 10) is for the instructor to grade the answers (**Instructions**).

| Check | Result | Evidence |
|---|---|---|
| Check Results window | "Congratulations Guest! You completed the activity." No automatic scoring: **Score 0/0, Item Count 0/0**. The only assessment node, `Network`, shows Correct with 0 points. | **Verified** [10](screenshot/10-check-results-no-scoring.png) |

This is a demonstration activity. PT does not grade the configuration, and the 100 points in the suggested scoring table are for the written answers in section 7.

![Check Results: no scoring](screenshot/10-check-results-no-scoring.png)

*10 – Activity Results, Assessment Items tab: activity completed, Score 0/0, Item Count 0/0.*

## 7. Activity Questions

| Step | Question | Answer |
|---|---|---|
| Part 1, Step 1b | Why did the pings succeed? | PC2 is in PC1's own network (192.168.10.0/24), so S1 delivers the traffic and no router is involved. PC3 is in 192.168.11.0/24, which is also directly connected to R1, so R1 routes the packet from G0/0 to G0/1. ACL 11 is applied only to **Serial0/0/0 outbound**, and neither path goes out of that interface. |
| Part 1, Step 2b | Why did the pings fail? | To reach PC4 and the DNS server, R1 must send PC1's packets out of **Serial0/0/0**. That interface has **ACL 11 outbound**, whose first statement `deny 192.168.10.0 0.0.0.255` matches PC1's source address 192.168.10.10. R1 drops the packets and returns ICMP "administratively prohibited", which PC1 shows as "Destination host unreachable" from 192.168.10.1 ([04](screenshot/04-ping-blocked-by-acl.png), [05](screenshot/05-simulation-packet-dropped.png)). |
| Part 2, Step 1b | Which interface and direction is the ACL applied to? | **Serial0/0/0, outbound** (`ip access-group 11 out`; `Outgoing access list is 11`) ([06](screenshot/06-r1-show-access-lists.png), [07](screenshot/07-r1-show-run-acl-applied.png)). |

## 8. Screenshots / Evidence

| # | File | Shows |
|---|---|---|
| 01 | [`01-network-topology.png`](screenshot/01-network-topology.png) | Topology: R1 – R2 – R3, LANs 192.168.10/11.0 on R1 and 192.168.30/31.0 on R3 |
| 03 | [`03-pc1-ping-local-success.png`](screenshot/03-pc1-ping-local-success.png) | PC1 → PC2 and PC1 → PC3 pings succeed |
| 04 | [`04-ping-blocked-by-acl.png`](screenshot/04-ping-blocked-by-acl.png) | PC1 → PC4 and PC1 → DNS server fail (unreachable from R1) |
| 05 | [`05-simulation-packet-dropped.png`](screenshot/05-simulation-packet-dropped.png) | Simulation mode: packet dropped at R1 |
| 06 | [`06-r1-show-access-lists.png`](screenshot/06-r1-show-access-lists.png) | R1 `show running-config` (end) and `show access-lists` |
| 07 | [`07-r1-show-run-acl-applied.png`](screenshot/07-r1-show-run-acl-applied.png) | R1 `show ip interface serial0/0/0` and `show run \| include access` |
| 08 | [`08-r1-remove-acl.png`](screenshot/08-r1-remove-acl.png) | R1 removes ACL 11 from S0/0/0 and from the configuration |
| 09 | [`09-ping-success-after-removing-acl.png`](screenshot/09-ping-success-after-removing-acl.png) | PC1 → PC4 and PC1 → DNS server succeed |
| 10 | [`10-check-results-no-scoring.png`](screenshot/10-check-results-no-scoring.png) | Check Results: completed, Score 0/0 (no scoring) |

There is no screenshot 02: the activity instructions window was not available to capture. The instructions were read from the activity through the Packet Tracer API.

![Network topology](screenshot/01-network-topology.png)

*01 – Topology: R1 and R3 connected through R2 by serial links. PC1/PC2 on 192.168.10.0/24 and PC3 on 192.168.11.0/24 behind R1; PC4 on 192.168.30.0/24 and Servidor DNS on 192.168.31.0/24 behind R3.*

## 9. Key Concepts Learned

- **How a standard ACL works.** A standard ACL (numbers 1–99, 1300–1999) filters on the **source IP address only**. The router compares the packet with the statements **top-down** and acts on the **first match**: `permit` forwards the packet, `deny` drops it. The wildcard mask `0.0.0.255` means "match the first three octets", so `deny 192.168.10.0 0.0.0.255` matches every host in 192.168.10.0/24.
- **Implicit deny.** Every ACL ends with an invisible `deny any`. A packet that matches no statement is dropped. ACL 11 needs `permit any` as line 20. Without it, ACL 11 would block **all** traffic out of S0/0/0, not only 192.168.10.0/24, including traffic from PC3's network.
- **An ACL does nothing until it is applied.** `access-list 11 ...` only defines the list. `ip access-group 11 in|out` on an interface activates it, and only for that interface and direction. Here it is on **S0/0/0 out**, so only packets **leaving** R1 toward R2 are checked. Traffic from G0/0 to G0/1 (PC1 → PC3) is never checked, which is why local pings work.
- **Where to place a standard ACL.** Because it sees only the source address, a standard ACL is placed **as close to the destination as possible**. If ACL 11 were applied inbound on G0/0, it would also block PC1 from PC3.
- **What a drop looks like.** R1 drops the packet *after* the routing lookup, and answers with ICMP "administratively prohibited". The PC shows this as "Destination host unreachable" from its gateway, unlike a plain timeout. The match counters in `show access-lists` show how many packets hit each statement.
- **Effect of removing the ACL.** `no ip access-group 11 out` stops filtering on the interface at once. `no access-list 11` deletes the list from the configuration. After both, R1 forwards PC1's traffic normally, and PC4 and the DNS server reply. `no access-list` without a number would remove **every** ACL on the router (**Instructions**). Deleting a list that is still applied leaves an `ip access-group` that points to nothing, so remove it from the interface first, as this lab does.
- **Verifying an ACL.** `show access-lists` shows the statements and match counts. `show ip interface <if>` shows the inbound and outgoing list for one interface. `show running-config | include access` shows both the definitions and the `ip access-group` lines in one view.

## 10. Limitations

- The `show access-lists ?` help output from Part 2, Step 1a was not captured. The command options are taken from the instructions (**Instructions**).
- The PDU Details text for the drop at R1 was read through the Packet Tracer API (**Read**). Screenshot [05](screenshot/05-simulation-packet-dropped.png) shows the drop on the canvas and in the PDU list.
- `copy running-config startup-config` on R1 was read from the CLI but not captured as a screenshot.
- There is no screenshot 02: the activity instructions window was not available to capture. The instructions were read from the activity through the Packet Tracer API (**Instructions**).
- The activity has no automatic scoring (Check Results: Score 0/0, [10](screenshot/10-check-results-no-scoring.png)). The suggested scoring table applies to the written answers in section 7.

## 11. References

- Cisco Networking Academy Packet Tracer activity 7.1.1.4 – ACL Demonstration

## 12. Lab Files

| Path | Contents |
|---|---|
| `source/` | Local copy of the Cisco activity file `7.1.1.4 Packet Tracer - ACL Demonstration.pka`, saved with ACL 11 removed. It is not published: `.pka` files are excluded by `.gitignore`, and redistribution permission has not been established. Obtain the activity through your Cisco Networking Academy course. |
| [`screenshot/`](screenshot/) | 9 Packet Tracer screenshots (01, 03–10) |

SHA-256 of the local `.pka`, recorded 2026-12-19 after the lab was performed (it may differ from the originally distributed file):

```text
b8a412f37d31bacbe15267819b8275076e11acb1fe438b08108b232420b85117
```
