# 10.2.3.5 – Configuring Syslog and NTP

**Lab ID:** 10.2.3.5\
**Course:** CCNA 2 – Routing and Switching Essentials\
**Category:** Network Management\
**Tool:** Cisco Packet Tracer\
**Status:** Completed

Evidence labels used in this document:

| Label | Meaning |
|---|---|
| **Verified** | Shown directly in a screenshot |
| **Inferred** | Concluded from verified output, not shown directly |
| **Not verified** | No evidence was captured |

## 1. Overview

In this activity, the NTP and Syslog server services are enabled. R1, S1, and S2 are then configured to send log messages to the Syslog server with timestamps, and R1 is configured as an NTP client.

Result: all three devices were configured with `logging 10.0.1.254` and `service timestamps log datetime msec`, and R1 was configured with `ntp server 64.103.224.2`. The Syslog server received at least one message. Packet Tracer reported the activity as complete with a score of **100/100** (9/9 items).

## 2. Objectives

The activity instructions were not captured. The objectives below come from the activity title and the graded assessment items (**Verified**, [07](screenshot/07-activity-results.jpg)):

1. Enable the NTP service on the NTP server.
2. Configure R1 as an NTP client.
3. Enable timestamped logging on R1, S1, and S2.
4. Configure R1, S1, and S2 to send log messages to the Syslog server.
5. Enable the Syslog service on the Syslog server.

## 3. Network Topology

Topology view (**Verified**): [`01-network-topology.png`](screenshot/01-network-topology.png)

```text
                        R1 ~~~~ [Internet] ──── NTP (64.103.224.2)
                      /    \
Syslog (10.0.1.254) ─ S1    S2
                     /  \   /  \
                   PC1  L1 PC2  L2
```

## 4. Addressing Table

| Device | IPv4 Address | Evidence |
|---|---|---|
| Syslog server | 10.0.1.254 | **Verified** topology label [01](screenshot/01-network-topology.png); used in `logging 10.0.1.254` [03](screenshot/03-r1-syslog-ntp-configuration.jpg)–[05](screenshot/05-s2-syslog-configuration.jpg) |
| NTP server | 64.103.224.2 | **Verified** topology label [01](screenshot/01-network-topology.png); used in `ntp server` on R1 [03](screenshot/03-r1-syslog-ntp-configuration.jpg) |
| R1 (LAN side) | 10.0.1.1 | **Inferred**: the Syslog server shows a message from host 10.0.1.1 ([06](screenshot/06-syslog-server-messages.jpg)), and R1 is the router on the Syslog server's LAN. Not shown on R1 itself. |

Subnet masks, interface names, and the addresses of S1, S2, PC1, PC2, L1, and L2 were not captured.

## 5. Configuration

### NTP server – service on (**Verified**, [02](screenshot/02-ntp-server-service-on.jpg))

Services → NTP: **Service On**, Authentication **Disable**.

### R1 – Syslog, NTP client, and timestamps (**Verified**, [03](screenshot/03-r1-syslog-ntp-configuration.jpg))

```text
R1#conf t
R1(config)#logging 10.0.1.254
R1(config)#int loopback 0
R1(config-if)#sh
R1(config-if)#ex
R1(config)#ntp server 64.103.224.2
R1(config)#service timestamps log datetime msec
R1(config)#interface loopback 0
R1(config-if)#no sh
*Mar 01, 00:11:11.1111: %LINK-3-UPDOWN: Interface Loopback0, changed state to down
*Mar 01, 00:11:11.1111: %LINEPROTO-5-UPDOWN: Line protocol on Interface Loopback0, changed state to up
R1(config-if)#sh
*Mar 01, 00:11:14.1111: %LINK-5-CHANGED: Interface Loopback0, changed state to administratively down
*Mar 01, 00:11:14.1111: %LINEPROTO-5-UPDOWN: Line protocol on Interface Loopback0, changed state to down
```

- Loopback0 was brought up and down to generate log messages.
- Before `service timestamps log datetime msec`, the log messages had no timestamp. After it, each message starts with a timestamp such as `*Mar 01, 00:11:11.1111`.
- The timestamps still show the default date, `Mar 01`. In Cisco IOS a leading `*` marks the clock as not authoritative (not synchronized), so R1 had **not yet** synchronized with NTP at that moment (**Inferred**).

### S1 – Syslog, clock, and timestamps (**Verified**, [04](screenshot/04-s1-syslog-configuration.jpg))

```text
S1(config)#logging 10.0.1.254
S1(config)#ex
%SYS-6-LOGGINGHOST_STARTSTOP: Logging to host 10.0.1.254 port 514 started - CLI initiated
S1#clock set 12:48:00 December 17 2026
S1(config)#service timestamps log datetime msec
```

### S2 – Syslog, clock, and timestamps (**Verified**, [05](screenshot/05-s2-syslog-configuration.jpg))

```text
S2(config)#logging 10.0.1.254
S2(config)#ex
%SYS-6-LOGGINGHOST_STARTSTOP: Logging to host 10.0.1.254 port 514 started - CLI initiated
S2#clock set 12:49:00 December 17 2026
S2(config)#service timestamps log datetime msec
```

S1 and S2 are not configured as NTP clients. Their clocks were set manually with `clock set`.

### Syslog server – service on (**Verified**, [06](screenshot/06-syslog-server-messages.jpg))

Services → SYSLOG: **Service On**.

## 6. Verification and Testing

| # | Test | Result | Evidence |
|---|---|---|---|
| 1 | S1 and S2 start logging to the Syslog server | `%SYS-6-LOGGINGHOST_STARTSTOP: Logging to host 10.0.1.254 port 514 started` on both switches | **Verified** [04](screenshot/04-s1-syslog-configuration.jpg), [05](screenshot/05-s2-syslog-configuration.jpg) |
| 2 | R1 log messages carry timestamps after `service timestamps log datetime msec` | Loopback0 messages show `*Mar 01, 00:11:11.1111` and `*Mar 01, 00:11:14.1111` | **Verified** [03](screenshot/03-r1-syslog-ntp-configuration.jpg) |
| 3 | Syslog server receives messages | Entry 1: time `03.01.1993 12:12:12.212 AM`, host `10.0.1.1`, message `: %SYS-6-...` (truncated) | **Verified** [06](screenshot/06-syslog-server-messages.jpg) |
| 4 | R1 clock synchronized with NTP (`show clock`, `show ntp status`) | Not captured | **Not verified** |
| 5 | Packet Tracer activity results | "Congratulations Guest! You completed the activity.", score 100/100, 9/9 items | **Verified** [07](screenshot/07-activity-results.jpg) |

**Activity results** ([07](screenshot/07-activity-results.jpg)), all marked `Correct`:

| Device | Item | Points | Component |
|---|---|---|---|
| NTP | NTP Server → Service | 15 | NTP Configuration |
| R1 | NTP Client → NTP Server Information → Address | 10 | NTP Configuration |
| R1 | Logging → Service timestamp log | 15 | NTP Configuration |
| R1 | SYSLOG Client → Server Addresses → Address | 10 | Syslog Configuration |
| S1 | Logging → Service timestamp log | 10 | Syslog Configuration |
| S1 | SYSLOG Client → Server Addresses → Address | 10 | Syslog Configuration |
| S2 | Logging → Service timestamp log | 10 | Syslog Configuration |
| S2 | SYSLOG Client → Server Addresses → Address | 10 | Syslog Configuration |
| Syslog | SYSLOG Server → Service | 10 | Syslog Configuration |

Component totals: NTP Configuration 3/3 (40/40), Syslog Configuration 6/6 (60/60).

## 7. Screenshots

![Network topology](screenshot/01-network-topology.png)

*01 – Topology: R1, S1, S2, PCs and laptops, Syslog server (10.0.1.254), and NTP server (64.103.224.2) across the Internet cloud.*

![NTP server service on](screenshot/02-ntp-server-service-on.jpg)

*02 – NTP server: NTP service On, authentication disabled.*

![R1 Syslog and NTP configuration](screenshot/03-r1-syslog-ntp-configuration.jpg)

*03 – R1: `logging 10.0.1.254`, `ntp server 64.103.224.2`, `service timestamps log datetime msec`; Loopback0 messages before and after timestamps were enabled.*

![S1 Syslog configuration](screenshot/04-s1-syslog-configuration.jpg)

*04 – S1: `logging 10.0.1.254`, `clock set`, `service timestamps log datetime msec`.*

![S2 Syslog configuration](screenshot/05-s2-syslog-configuration.jpg)

*05 – S2: `logging 10.0.1.254`, `clock set`, `service timestamps log datetime msec`.*

![Syslog server messages](screenshot/06-syslog-server-messages.jpg)

*06 – Syslog server: service On, one message received from 10.0.1.1.*

![Activity results](screenshot/07-activity-results.jpg)

*07 – Activity results: completed, score 100/100, 9/9 items (elapsed time 01:06:38).*

## 8. Completion Status

**Completed**

All 9 graded items are `Correct` (100/100). Configuration on every device and delivery of messages to the Syslog server are supported by screenshots. The limitations listed in section 10 do not affect any graded task.

## 9. Key Concepts Learned

- **Syslog centralizes log messages.** `logging <host>` sends a device's messages to a Syslog server on UDP port 514, as the `LOGGINGHOST_STARTSTOP` message confirms.
- **Timestamps make logs useful.** `service timestamps log datetime msec` adds the date and time, down to milliseconds, to each message. Without it, the R1 messages had no time information.
- **Accurate time depends on the clock source.** R1 relies on NTP, while S1 and S2 were set manually with `clock set`. Until NTP synchronizes, timestamps show the default date and are marked with `*`.
- **Server services must be enabled.** The NTP and Syslog services on the Packet Tracer servers were both graded.

## 10. Limitations / Missing Evidence

- No `show clock`, `show ntp status`, or `show ntp associations` on R1 after configuration, so NTP synchronization on R1 was not observed. The captured R1 timestamps still show the default date.
- No `show logging` output on R1, S1, or S2.
- The Syslog server screenshot is cropped. Only one entry (from 10.0.1.1) is visible, and its message text is truncated. Messages from S1 and S2 are not visible.
- The NTP server's date and time settings are unreadable in the screenshot.
- Interface addressing of the devices was not captured.
- The **Connectivity Tests** tab of the activity results was not captured.

## 11. References

- Cisco Networking Academy Packet Tracer activity 10.2.3.5 – Configuring Syslog and NTP

## 12. Lab Files

| Path | Contents |
|---|---|
| `source/` | Local copy of the Cisco activity file `10.2.3.5 Packet Tracer_Configuring Syslog and NTP.pka`. It is not published: `.pka` files are excluded by `.gitignore`. Obtain the activity through your Cisco Networking Academy course. |
| [`screenshot/`](screenshot/) | 7 Packet Tracer screenshots |
