# 10.2.1.4 – Configure and Verify NTP

**Lab ID:** 10.2.1.4\
**Course:** CCNA 2 – Routing and Switching Essentials\
**Category:** Network Management\
**Tool:** Cisco Packet Tracer\
**Status:** Partially Completed

Evidence labels used in this document:

| Label | Meaning |
|---|---|
| **Verified** | Shown directly in a screenshot |
| **Inferred** | Concluded from verified output, not shown directly |
| **Not verified** | No evidence was captured |

## 1. Overview

In this activity, routers R1 and R2 are configured as NTP clients of server N1, and the clocks are then checked to confirm that they synchronize.

Result: both routers were configured with `ntp server 209.165.200.225`. Packet Tracer reported the activity as complete with a score of **20/20** (2/2 items).

Synchronization is **Not verified**. In every `show clock` output captured, the clock still showed the default date `Mon Mar 1 1993`, and no `show ntp status` or `show ntp associations` output was captured.

## 2. Objectives

The activity instructions were not captured. The objectives below come from the activity title and the graded assessment items:

1. Configure R1 and R2 as NTP clients (**Verified**, [02](screenshot/02-r1-ntp-server-configuration.jpg), [03](screenshot/03-r2-ping-and-ntp-configuration.jpg), [04](screenshot/04-activity-results.jpg)).
2. Verify that R1 and R2 synchronize their clocks with the NTP server (**Not verified**).

## 3. Network Topology

Topology view (**Verified**): [`01-network-topology.png`](screenshot/01-network-topology.png)

```text
                              ┌──── R2 (1941)
N1 (Server-PT) ──── Switch0 ──┤
                   (2950-24)  └──── R1 (1941)
```

## 4. Addressing Table

| Device | Interface | IPv4 Address | Evidence |
|---|---|---|---|
| N1 (NTP server) | – | 209.165.200.225 | **Inferred**: the address used in `ntp server` on R1 and R2, which R2 could ping ([03](screenshot/03-r2-ping-and-ntp-configuration.jpg)). N1 is the only server in the topology. |
| R1 | – | – | **Not verified**, not captured |
| R2 | – | – | **Not verified**, not captured |

Subnet masks and router interface names were not captured.

## 5. Configuration

### R1 – NTP client (**Verified**, [02](screenshot/02-r1-ntp-server-configuration.jpg))

```text
R1(config)#ntp server 209.165.200.225
R1(config)#do show clock
0:10:5.684 UTC Mon Mar 1 1993
```

### R2 – connectivity check and NTP client (**Verified**, [03](screenshot/03-r2-ping-and-ntp-configuration.jpg))

```text
R2#ping 209.165.200.225
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 0/0/0 ms

R2#conf t
R2(config)#ntp server 206.165.200.225
R2(config)#ntp server 209.165.200.225
R2(config)#do sh clock
0:10:44.769 UTC Mon Mar 1 1993
R2(config)#no ntp server 206.165.200.225
R2(config)#do sh clock
0:11:4.265 UTC Mon Mar 1 1993
```

- An earlier ping to 209.165.200.225, partly visible at the top of the screenshot, succeeded at 80% (4/5) with the first echo lost. The second ping succeeded at 100% (5/5).
- `206.165.200.225` was entered by mistake and then removed with `no ntp server 206.165.200.225`. After that, the only NTP server left on R2 should be 209.165.200.225 (**Inferred** from the commands and from the `Correct` assessment item; `show running-config` was not captured).
- No ping from R1 to the NTP server was captured.

## 6. Verification and Testing

| # | Test | Result | Evidence |
|---|---|---|---|
| 1 | R2 `ping 209.165.200.225` | 4/5 on the first attempt, 5/5 on the second | **Verified** [03](screenshot/03-r2-ping-and-ntp-configuration.jpg) |
| 2 | R1 `show clock` after the NTP configuration | `0:10:5.684 UTC Mon Mar 1 1993`, still the default date | **Verified** [02](screenshot/02-r1-ntp-server-configuration.jpg) |
| 3 | R2 `show clock` after the NTP configuration | `0:11:4.265 UTC Mon Mar 1 1993`, still the default date | **Verified** [03](screenshot/03-r2-ping-and-ntp-configuration.jpg) |
| 4 | `show ntp status` / `show ntp associations` on R1 and R2 | Not captured | **Not verified** |
| 5 | Packet Tracer activity results | "Congratulations Guest! You completed the activity.", score 20/20, 2/2 items | **Verified** [04](screenshot/04-activity-results.jpg) |

- **Tests 2 and 3** were run immediately after the `ntp server` command. NTP synchronization can take some time to complete, so these outputs show only that the clocks had **not yet** synchronized when they were captured. Whether they synchronized later is **Not verified**.
- **Activity results** ([04](screenshot/04-activity-results.jpg)): R1 and R2 → NTP Client → NTP Server Information → **Address** are both `Correct` (10 points each). These items check the configured server address, not clock synchronization.

## 7. Screenshots

![Network topology](screenshot/01-network-topology.png)

*01 – Topology: N1 (Server-PT), Switch0 (2950-24), R1 and R2 (1941).*

![R1 NTP server configuration](screenshot/02-r1-ntp-server-configuration.jpg)

*02 – R1: `ntp server 209.165.200.225`; `show clock` still shows 1993.*

![R2 ping and NTP configuration](screenshot/03-r2-ping-and-ntp-configuration.jpg)

*03 – R2: successful pings to 209.165.200.225; NTP server configured (mistyped entry removed); `show clock` still shows 1993.*

![Activity results](screenshot/04-activity-results.jpg)

*04 – Activity results: completed, score 20/20, 2/2 items (elapsed time 00:11:11).*

## 8. Completion Status

**Partially Completed**

- **Configured:** NTP server address on R1 and R2, confirmed by the activity results.
- **Not verified:** clock synchronization. Every captured `show clock` shows the 1993 default date, and no NTP status or association output was captured.

## 9. Key Concepts Learned

- **NTP keeps device clocks consistent**, which is essential for correlating log messages and for time-based features such as certificates.
- **`ntp server <address>`** makes a router an NTP client of that server.
- **Configuration is not the same as verification.** `show ntp status` and `show ntp associations` show whether a router has actually synchronized. A matching `show clock` time is the end result.
- **Synchronization is not instant.** A `show clock` taken right after configuration may still show the old time.

## 10. Limitations / Missing Evidence

- No evidence of successful NTP synchronization: every captured `show clock` shows `Mon Mar 1 1993`.
- No `show ntp status` or `show ntp associations` output on R1 or R2.
- No `show running-config` on R2 confirming that only 209.165.200.225 remained configured.
- No ping from R1 to the NTP server.
- Router interface addressing and the N1 server settings were not captured.
- The **Connectivity Tests** tab of the activity results was not captured.

## 11. References

- Cisco Networking Academy Packet Tracer activity 10.2.1.4 – Configure and Verify NTP

## 12. Lab Files

| Path | Contents |
|---|---|
| `source/` | Local copy of the Cisco activity file `10.2.1.4 Packet Tracer_Configure and Verify NTP.pka`. It is not published: `.pka` files are excluded by `.gitignore`. Obtain the activity through your Cisco Networking Academy course. |
| [`screenshot/`](screenshot/) | 4 Packet Tracer screenshots |
