# 5.2.2.7 – Configuring Switch Port Security

**Lab ID:** 5.2.2.7\
**Course:** CCNA 2 – Routing and Switching Essentials\
**Category:** Network Security\
**Tool:** Cisco Packet Tracer\
**Status:** Completed

Evidence labels used in this document:

| Label | Meaning |
|---|---|
| **Verified** | Shown directly in a screenshot |
| **Instructions** | Stated in the activity instructions; not shown in a screenshot |
| **Inferred** | Concluded from verified output, not shown directly |
| **Not verified** | No evidence was captured |

## 1. Overview

In this activity, port security is configured on the switch ports used by PC1 and PC2. Each port learns its PC's MAC address as a sticky secure address, and a frame from any other device is treated as a violation. A rogue laptop is then used to test the configuration.

Result: when the rogue laptop was connected to PC2's port Fa0/2, its ping to PC1 failed and S1 logged four port security violations. After PC2 was reconnected, PC2 could ping PC1 again. Packet Tracer reported the activity as complete with a score of **100/100** (34/34 items).

In the topology view the rogue laptop is labelled `Computadora portátil maliciosa` (Spanish for "malicious laptop").

## 2. Objectives

From the activity instructions (**Instructions**):

1. Configure Port Security.
2. Verify Port Security.

## 3. Network Topology

Topology view (**Verified**): [`01-network-topology.jpg`](screenshot/01-network-topology.jpg)

```text
                    Fa0/1 ──── Fa0 PC1 (10.10.10.10)
S1 (10.10.10.2) ──┤
                    Fa0/2 ──── Fa0 PC2 (10.10.10.11)

Rogue laptop (10.10.10.12) – not connected at the start
```

## 4. Addressing Table

| Device | Interface | IPv4 Address | Subnet Mask | MAC Address | Evidence |
|---|---|---|---|---|---|
| S1 | VLAN 1 | 10.10.10.2 | – | – | **Verified** topology label [01](screenshot/01-network-topology.jpg); mask not captured |
| PC1 | Fa0 | 10.10.10.10 | 255.255.255.0 | 00E0.B027.2245 | **Verified** `ipconfig /all` in [03](screenshot/03-s1-port-security-running-config.jpg) |
| PC2 | Fa0 | 10.10.10.11 | – | 0001.647C.697E | IP **Verified** topology label [01](screenshot/01-network-topology.jpg); MAC **Inferred** from the sticky address on Fa0/2 in [03](screenshot/03-s1-port-security-running-config.jpg) |
| Rogue laptop | Fa0 | 10.10.10.12 | – | 0002.4A42.C51C | IP **Verified** topology label [01](screenshot/01-network-topology.jpg); MAC **Inferred** from the violation messages in [07](screenshot/07-s1-port-security-violation.jpg) |

The `ipconfig /all` window in [03](screenshot/03-s1-port-security-running-config.jpg) has no title bar. It is identified as PC1 because its address `10.10.10.10` and MAC `00E0.B027.2245` match PC1's topology label and the Fa0/1 sticky address (**Inferred**).

## 5. Implementation Steps

### Step 1 – Generate traffic so the switch learns the PC MAC addresses (**Verified**, [02](screenshot/02-pc1-to-pc2-ping.jpg))

PC1 pinged PC2 (`ping 10.10.10.11`): 4 sent, 4 received, 0% loss.

### Step 2 – Configure port security on Fa0/1 and Fa0/2 (**Verified** in `show running-config`, [03](screenshot/03-s1-port-security-running-config.jpg))

The configuration commands were not captured as they were typed. The resulting running configuration is:

```text
interface FastEthernet0/1
 switchport mode access
 switchport port-security
 switchport port-security mac-address sticky
 switchport port-security violation restrict
 switchport port-security mac-address sticky 00E0.B027.2245
!
interface FastEthernet0/2
 switchport mode access
 switchport port-security
 switchport port-security mac-address sticky
 switchport port-security violation restrict
 switchport port-security mac-address sticky 0001.647C.697E
!
interface FastEthernet0/3
 shutdown
!
interface FastEthernet0/4
 shutdown
```

- `switchport port-security maximum 1` does not appear because 1 is the default value. The maximum of 1 is **Verified** by `show port-security interface fa0/2` in [07](screenshot/07-s1-port-security-violation.jpg).
- The sticky MAC addresses were learned automatically from the PC traffic and added to the running configuration.

### Step 3 – Shut down the unused ports (**Verified** in part)

Fa0/3 and Fa0/4 are `shutdown` in the running configuration ([03](screenshot/03-s1-port-security-running-config.jpg)). The rest of the list is cut off in the screenshot. The activity results ([09](screenshot/09-activity-results.jpg)) mark **Port Status** as `Correct` for Fa0/10 to Fa0/19, which are the items visible in the screenshot.

## 6. Verification and Testing

| # | Test | Result | Evidence |
|---|---|---|---|
| 1 | Rogue laptop connected to unused port Fa0/3 | Link indicator red: the port is shut down | **Verified** [04](screenshot/04-rogue-laptop-on-shutdown-port.jpg) |
| 2 | Rogue laptop on Fa0/3 with the port enabled: `ping 10.10.10.10` and `ping 10.10.10.11` | Both 4/4, 0% loss | **Verified** [05](screenshot/05-rogue-laptop-ping-from-fa0-3.jpg) |
| 3 | PC2 disconnected, rogue laptop connected to Fa0/2: `ping 10.10.10.10` | Sent 4, Received 0, Lost 4 (100% loss) | **Verified** [06](screenshot/06-rogue-laptop-on-fa0-2-ping-blocked.jpg) |
| 4 | S1 log and `show port-security interface fa0/2` | Four `%PORT_SECURITY-2-PSECURE_VIOLATION` messages for MAC `0002.4A42.C51C` on Fa0/2; violation count 4 | **Verified** [07](screenshot/07-s1-port-security-violation.jpg) |
| 5 | PC2 reconnected to Fa0/2: `ping 10.10.10.10` | 4/4, 0% loss | **Verified** [08](screenshot/08-pc2-reconnected-ping-to-pc1.jpg) |
| 6 | Packet Tracer activity results | "Congratulations Guest! You completed the activity.", score 100/100, 34/34 items | **Verified** [09](screenshot/09-activity-results.jpg) |

Notes on the tests:

- **Test 2:** Fa0/3 has no port security, so the rogue laptop could reach both PCs once the port was enabled. The command used to enable Fa0/3, and whether Fa0/3 was shut down again afterwards, were not captured (**Not verified**).
- **Test 3:** the same command prompt also shows the earlier successful pings from test 2 above the failed ping. Only the last ping (`10.10.10.10`, 0/4) was run with the laptop on Fa0/2. In the topology the laptop is on Fa0/2 and PC2 is disconnected.

**`show port-security interface fa0/2`** (**Verified**, [07](screenshot/07-s1-port-security-violation.jpg))

```text
Port Security              : Enabled
Port Status                : Secure-up
Violation Mode             : Restrict
Aging Time                 : 0 mins
Aging Type                 : Absolute
SecureStatic Address Aging : Disabled
Maximum MAC Addresses      : 1
Total MAC Addresses        : 1
Configured MAC Addresses   : 0
Sticky MAC Addresses       : 1
Last Source Address:Vlan   : 0002.4A42.C51C:1
Security Violation Count   : 4
```

- **Restrict mode in practice:** the port stays `Secure-up` and is not err-disabled, but frames from the unknown MAC address are dropped, a log message is generated, and the violation counter increases. That is why PC2 could use Fa0/2 again as soon as it was reconnected, without the port being re-enabled.
- **Activity results** ([09](screenshot/09-activity-results.jpg)): on both Fa0/1 and Fa0/2, Enabled, Maximum Static MACs, Port Security Violation, and Sticky Enabled are marked `Correct`, and the sticky MACs `00E0.B027.2245` (Fa0/1) and `0001.647C.697E` (Fa0/2) are both `Correct`.

## 7. Screenshots / Evidence

### Topology and Configuration

![Network topology](screenshot/01-network-topology.jpg)

*01 – Topology: S1 (10.10.10.2) with PC1 on Fa0/1 and PC2 on Fa0/2; the rogue laptop (10.10.10.12) is not connected.*

![PC1 ping to PC2](screenshot/02-pc1-to-pc2-ping.jpg)

*02 – PC1 `ping 10.10.10.11`: 4/4 replies.*

![S1 port security running configuration](screenshot/03-s1-port-security-running-config.jpg)

*03 – S1 `show running-config` with port security and sticky MACs on Fa0/1 and Fa0/2, Fa0/3 and Fa0/4 shut down; PC1 `ipconfig /all` (10.10.10.10, MAC 00E0.B027.2245).*

### Verification

![Rogue laptop on a shut-down port](screenshot/04-rogue-laptop-on-shutdown-port.jpg)

*04 – Rogue laptop connected to Fa0/3: red link, port shut down.*

![Rogue laptop ping from Fa0/3](screenshot/05-rogue-laptop-ping-from-fa0-3.jpg)

*05 – Fa0/3 enabled: rogue laptop pings PC1 and PC2 successfully (4/4 each).*

![Rogue laptop on Fa0/2 ping blocked](screenshot/06-rogue-laptop-on-fa0-2-ping-blocked.jpg)

*06 – Rogue laptop moved to Fa0/2 in place of PC2: `ping 10.10.10.10` fails (0/4).*

![S1 port security violation](screenshot/07-s1-port-security-violation.jpg)

*07 – S1 violation log messages for MAC 0002.4A42.C51C and `show port-security interface fa0/2` (Restrict, violation count 4).*

![PC2 reconnected ping to PC1](screenshot/08-pc2-reconnected-ping-to-pc1.jpg)

*08 – PC2 reconnected to Fa0/2: `ping 10.10.10.10` 4/4.*

![Activity results](screenshot/09-activity-results.jpg)

*09 – Activity results: completed, score 100/100, 34/34 items.*

The order follows the activity steps. Judging by the Packet Tracer timers, the activity results (09, elapsed time 00:23:29) were opened shortly before the PC2 ping (08, simulation time 00:24:15).

## 8. Key Concepts Learned

- **Sticky MAC addresses** are learned dynamically from the first frames on a port and saved in the running configuration, so they do not have to be typed by hand.
- **Violation modes differ in impact.** `protect` drops silently, `restrict` drops and logs/counts, and `shutdown` (the default) err-disables the port. With `restrict`, the legitimate device can use the port again as soon as it is reconnected.
- **Shutting down unused ports** is the simplest port protection. The rogue laptop had no link on Fa0/3 until the port was enabled.
- **Port security only protects ports where it is configured.** On Fa0/3, which has no port security, the rogue laptop reached both PCs once the port was up.

## 9. Limitations / Missing Evidence

- The configuration commands were not captured as typed; only the resulting `show running-config` is shown.
- The `show running-config` screenshot is cut off after Fa0/5, so the shutdown state of Fa0/5 to Fa0/24 and the Gigabit ports is not shown. The activity results confirm Port Status only for Fa0/10 to Fa0/19, the items visible in the screenshot.
- The command that enabled Fa0/3 for test 2, and whether Fa0/3 was shut down again afterwards, were not captured.
- `show port-security` (all interfaces) and `show port-security address` were not captured; only Fa0/2 was checked.
- The IP settings of PC2 and the rogue laptop, and the S1 VLAN 1 subnet mask, were not captured.
- No `copy running-config startup-config` was captured on S1.
- The **Connectivity Tests** tab of the activity results was not captured.

## 10. References

- Cisco Networking Academy Packet Tracer activity 5.2.2.7 – Configuring Switch Port Security

## 11. Lab Files

| Path | Contents |
|---|---|
| `source/` | Local copy of the Cisco activity file `5.2.2.7 Packet Tracer - Configuring Switch Port Security.pka`. It is not published: `.pka` files are excluded by `.gitignore`, and redistribution permission has not been established. Obtain the activity through your Cisco Networking Academy course. |
| [`screenshot/`](screenshot/) | 9 Packet Tracer screenshots |

SHA-256 of the local `.pka`, recorded 2026-12-09 (it may differ from the originally distributed file):

```text
105c1ddffcc0e7e188ac54012ddf9fe5608e6aec34b54a84d83bd53bb9825083
```
