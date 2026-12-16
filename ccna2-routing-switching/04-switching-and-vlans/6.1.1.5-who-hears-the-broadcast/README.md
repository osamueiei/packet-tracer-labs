# 6.1.1.5 – Who Hears the Broadcast

**Lab ID:** 6.1.1.5\
**Course:** CCNA 2 – Routing and Switching Essentials\
**Category:** Switching and VLANs\
**Tool:** Cisco Packet Tracer\
**Status:** Partially documented – the switch VLAN configuration and the activity results were not captured

Evidence labels used in this document:

| Label | Meaning |
|---|---|
| **Verified** | Shown directly in a screenshot |
| **Inferred** | Concluded from verified output, not shown directly |
| **Not verified** | No evidence was captured |

## 1. Overview

This activity uses one switch, S1, with 24 PCs (PC0–PC23) divided into three groups that the topology labels as VLAN 10, VLAN 20, and VLAN 30. Packet Tracer simulation mode is used to follow broadcast frames and see which PCs receive them.

Result: a broadcast sent by PC0 was forwarded by S1 only to PC1–PC7, the other PCs in the group labelled VLAN 30. A ping from PC0 to `192.168.1.8` (VLAN 30 range) succeeded, while a ping to `192.168.1.40` (VLAN 10 range) timed out.

## 2. Objectives

The activity instructions are not stored in this repository, so the objectives are not recorded here (**Not verified**).

## 3. Network Topology

Topology view (**Verified**): [`01-network-topology-vlans.png`](screenshot/01-network-topology-vlans.png)

```text
                        ┌── PC8–PC15   label: 192.168.1.33-40/27, VLAN 10
S1 (central switch) ────┼── PC16–PC23  label: 192.168.1.17-24/27, VLAN 20
                        └── PC0–PC7    label: 192.168.1.1-8/27,   VLAN 30
```

- The group membership is read from where the text labels sit next to each group of PCs in the topology view (**Inferred**). The VLAN assignment of each switch port was not captured (`show vlan` is **Not verified**).
- The topology view shows no interface labels; which S1 port each PC uses is **Not verified**.

## 4. Addressing Table

| Group | Label in topology | PCs | Evidence |
|---|---|---|---|
| VLAN 10 | 192.168.1.33-40/27 | PC8–PC15 | **Verified** label [01](screenshot/01-network-topology-vlans.png); membership **Inferred** |
| VLAN 20 | 192.168.1.17-24/27 | PC16–PC23 | **Verified** label [01](screenshot/01-network-topology-vlans.png); membership **Inferred** |
| VLAN 30 | 192.168.1.1-8/27 | PC0–PC7 | **Verified** label [01](screenshot/01-network-topology-vlans.png); membership **Inferred** |

The address of each individual PC (including PC0) was not captured (**Not verified**).

## 5. Implementation Steps

### Step 1 – Test connectivity from PC0 (**Verified**, [02](screenshot/02-pc0-ping-same-and-different-vlan.png))

```text
C:\>ping 192.168.1.8
Request timed out.
Reply from 192.168.1.8: bytes=32 time<1ms TTL=128
Reply from 192.168.1.8: bytes=32 time<1ms TTL=128
Reply from 192.168.1.8: bytes=32 time<1ms TTL=128
    Packets: Sent = 4, Received = 3, Lost = 1 (25% loss),

C:\>ping 192.168.1.40
Request timed out.
Request timed out.
```

The second ping output is cut off after two timeouts; its final statistics are not shown.

### Step 2 – Set the simulation filter to ICMP (**Verified**, [03](screenshot/03-simulation-icmp-filter.png))

In simulation mode, the event list filter has only **ICMP** selected under IPv4. The Simulation Panel shows `Event List Filters - Visible Events: ICMP`.

### Step 3 – Send a broadcast from PC0 (**Verified**, [04](screenshot/04-pc0-broadcast-pdu-created.png) to [06](screenshot/06-pc0-broadcast-completed.png))

A PDU was created with source PC0, type ICMP, and a destination shown truncated as `255.255.2…`. The first event is at PC0 at 0.000 s.

### Step 4 – Send broadcasts from PC8 and PC16 (**Verified**, [07](screenshot/07-pc0-and-pc8-broadcasts.png), [08](screenshot/08-pc16-broadcast.png))

Further PDUs were created with source PC8 and source PC16, both with a destination shown truncated as `255.255.2…`.

## 6. Verification and Testing

| # | Test | Result | Evidence |
|---|---|---|---|
| 1 | PC0 `ping 192.168.1.8` | Sent 4, Received 3, Lost 1 (25% loss) | **Verified** [02](screenshot/02-pc0-ping-same-and-different-vlan.png) |
| 2 | PC0 `ping 192.168.1.40` | First two requests timed out; rest of output not shown | **Verified** [02](screenshot/02-pc0-ping-same-and-different-vlan.png) |
| 3 | PC0 broadcast, event list to 0.003 s | PC0 → S1 at 0.001 s; S1 → PC1, PC2, PC3, PC4, PC5, PC6, PC7 at 0.002 s; PC7 → S1 at 0.003 s | **Verified** [05](screenshot/05-pc0-broadcast-forwarded-pc1-to-pc7.png) |
| 4 | PC0 broadcast completed | PDU status `Successful`; replies from PC1–PC6 returned through S1 to PC0 | **Verified** [06](screenshot/06-pc0-broadcast-completed.png) |
| 5 | PC0 and PC8 broadcasts | Both PDUs `Successful`; visible events end with S1 → PC0 and S1 → PC8 | **Verified** [07](screenshot/07-pc0-and-pc8-broadcasts.png) |
| 6 | PC16 broadcast | Events at PC16–PC23 and S1; PDU status `In Progress` | **Verified** [08](screenshot/08-pc16-broadcast.png) |
| 7 | Packet Tracer activity results | – | **Not verified** |

- **Test 2:** `192.168.1.40` lies in the range labelled VLAN 10, and PC0 is in the group labelled VLAN 30. The timeouts are consistent with VLANs separating the groups, with no router between them (**Inferred**).
- **Test 3:** S1 forwarded PC0's broadcast to PC1–PC7 only; no PC from the VLAN 10 or VLAN 20 groups appears in the event list. This shows the broadcast staying inside PC0's VLAN (**Inferred** from the group labels).
- **Test 5:** the event list is scrolled, so the PCs that received PC8's broadcast are not visible (**Not verified**).
- **Test 6:** the visible events involve only S1 and PC16–PC23. Earlier events are scrolled out of view, and the PDUs from PC0 and PC8 are also listed as `In Progress` in the same screenshot (**Verified**).
- The full destination address of the PDUs is truncated in every screenshot; a broadcast address is **Inferred** from `255.255.2…` and from the S1 flooding seen in test 3.

## 7. Screenshots / Evidence

### Topology and Connectivity

![Network topology with VLAN labels](screenshot/01-network-topology-vlans.png)

*01 – Topology: S1 with PC0–PC23 in three groups labelled VLAN 10 (192.168.1.33-40/27), VLAN 20 (192.168.1.17-24/27), and VLAN 30 (192.168.1.1-8/27).*

![PC0 ping to same and different VLAN](screenshot/02-pc0-ping-same-and-different-vlan.png)

*02 – PC0: `ping 192.168.1.8` 3/4 replies; `ping 192.168.1.40` timing out.*

### Broadcast Simulation

![Simulation ICMP filter](screenshot/03-simulation-icmp-filter.png)

*03 – Simulation mode with the event list filter set to ICMP only.*

![PC0 broadcast PDU created](screenshot/04-pc0-broadcast-pdu-created.png)

*04 – PDU from PC0 (destination `255.255.2…`, truncated) at PC0, status In Progress.*

![PC0 broadcast forwarded to PC1–PC7](screenshot/05-pc0-broadcast-forwarded-pc1-to-pc7.png)

*05 – Event list: S1 forwards PC0's frame to PC1–PC7.*

![PC0 broadcast completed](screenshot/06-pc0-broadcast-completed.png)

*06 – PC0 PDU status Successful; replies returned to PC0 through S1.*

![PC0 and PC8 broadcasts](screenshot/07-pc0-and-pc8-broadcasts.png)

*07 – PDUs from PC0 and PC8, both Successful.*

![PC16 broadcast](screenshot/08-pc16-broadcast.png)

*08 – PDU from PC16 in progress; events at PC16–PC23.*

The order follows the Windows screenshot timestamps (2026-12-16, 16:47:37 to 17:00:54). The full-window screenshots (03–08) also show the Windows taskbar.

## 8. Key Concepts Learned

- **A switch floods a broadcast** out of every port in the same VLAN as the port it arrived on, except the incoming port.
- **VLANs divide a switch into separate broadcast domains.** PC0's broadcast reached only the PCs in its own group.
- **Hosts in different VLANs cannot communicate** without a Layer 3 device; PC0 received no reply from `192.168.1.40` in the captured output.

## 9. Limitations / Missing Evidence

- No S1 configuration was captured (`show vlan brief`, `show running-config`), so the VLAN of each port is taken from the topology labels only.
- The IP address of each PC, including PC0, was not captured. Which PCs own `192.168.1.8` and `192.168.1.40` is not shown.
- The full destination address of the simulation PDUs is truncated (`255.255.2…`).
- The `ping 192.168.1.40` output is cut off after two timeouts.
- The recipients of PC8's broadcast are not visible, and the start of the PC16 event list is scrolled out of view.
- No Packet Tracer activity results (score) were captured.

## 10. References

- Cisco Networking Academy Packet Tracer activity 6.1.1.5 – Who Hears the Broadcast

## 11. Lab Files

| Path | Contents |
|---|---|
| `source/` | Local copy of the Cisco activity file `6.1.1.5 Packet Tracer - Who Hears the Broadcast.pka`. It is not published: `.pka` files are excluded by `.gitignore`, and redistribution permission has not been established. Obtain the activity through your Cisco Networking Academy course. |
| [`screenshot/`](screenshot/) | 8 Packet Tracer screenshots |

SHA-256 of the local `.pka`, recorded 2026-12-16 (it may differ from the originally distributed file):

```text
de14008f01695a990d452edfe71c3243cd7e16bd8c6568a94dee04a60c3a33d5
```
