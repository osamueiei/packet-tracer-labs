# 10.1.1.4 – Map a Network Using CDP

**Lab ID:** 10.1.1.4\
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

In this activity, Cisco Discovery Protocol (CDP) is used to discover and document devices in a network. CDP is then disabled on an interface that faces an untrusted network and left enabled globally on the router.

Result: on the router `Branch-Edge`, CDP was disabled on Serial0/0/1 and enabled globally with `cdp run`. Packet Tracer reported the activity as complete with a score of **10/10** (2/2 items).

The network-mapping part of the activity is **Not verified**. No CDP neighbor output, remote access sessions, or discovered addressing were captured.

## 2. Objectives

The activity instructions were not captured. The objectives below come from the activity title and the graded assessment items:

1. Use CDP to discover and map the devices in the network (**Not verified**, no evidence captured).
2. Disable CDP on Serial0/0/1 of Branch-Edge (**Verified**, [02](screenshot/02-branch-edge-cdp-configuration.jpg), [03](screenshot/03-activity-results.jpg)).
3. Enable CDP globally on Branch-Edge (**Verified**, [02](screenshot/02-branch-edge-cdp-configuration.jpg), [03](screenshot/03-activity-results.jpg)).

## 3. Network Topology

Starting topology view (**Verified**): [`01-network-topology.png`](screenshot/01-network-topology.png)

```text
Admin-PC ──── S1 ─ ─ ─ ─ Edge1 ~~~~ [Remote Branch Office]
```

- The topology shows Admin-PC, switch S1, router Edge1, and a cloud labelled **Remote Branch Office**. Edge1 connects to the cloud over a serial (red) link.
- `Branch-Edge` does not appear by name in the topology view. It is presumably one of the devices inside the Remote Branch Office cloud (**Inferred** from the names only).
- The devices inside the cloud, and the topology map that the activity asks you to build, were not captured (**Not verified**).

## 4. Addressing Table

No IP addresses were captured in any screenshot. The addressing table that this activity asks you to build is **Not verified**.

| Device | Interface | IPv4 Address | Subnet Mask | Evidence |
|---|---|---|---|---|
| – | – | – | – | **Not verified**, not captured |

## 5. Configuration

### Branch-Edge – disable CDP on Serial0/0/1 and enable CDP globally (**Verified**, [02](screenshot/02-branch-edge-cdp-configuration.jpg))

```text
Branch-Edge#conf t
Branch-Edge(config)#interface s0/0/1
Branch-Edge(config-if)#no cdp enable
Branch-Edge(config-if)#ex
Branch-Edge(config)#cdp run
```

- `no cdp enable` stops CDP advertisements on Serial0/0/1 only.
- `cdp run` enables CDP globally on the router.
- How the Branch-Edge CLI was reached (console, Telnet, or SSH through the network) was not captured (**Not verified**).

## 6. Verification and Testing

| # | Test | Result | Evidence |
|---|---|---|---|
| 1 | `show cdp neighbors` / `show cdp neighbors detail` used to discover devices | Not captured | **Not verified** |
| 2 | Remote access to devices found through CDP | Not captured | **Not verified** |
| 3 | `show cdp interface` or a neighbor check after `no cdp enable` | Not captured | **Not verified** |
| 4 | Packet Tracer activity results | "Congratulations Guest! You completed the activity.", score 10/10, 2/2 items | **Verified** [03](screenshot/03-activity-results.jpg) |

**Activity results** ([03](screenshot/03-activity-results.jpg)):

- Branch-Edge → CDP → **CDP Enabled**: `Correct` (5 points)
- Branch-Edge → Ports → Serial0/0/1 → **CDP Enabled**: `Correct` (5 points)

These items confirm that the final CDP settings on Branch-Edge match the expected values. They do not show that the network-mapping tasks were done.

## 7. Screenshots

![Network topology](screenshot/01-network-topology.png)

*01 – Starting topology: Admin-PC, S1, Edge1, and the Remote Branch Office cloud.*

![Branch-Edge CDP configuration](screenshot/02-branch-edge-cdp-configuration.jpg)

*02 – Branch-Edge: `no cdp enable` on Serial0/0/1, then `cdp run`.*

![Activity results](screenshot/03-activity-results.jpg)

*03 – Activity results: completed, score 10/10, 2/2 items (elapsed time 01:01:46).*

## 8. Completion Status

**Partially Completed**

- **Configured and verified by the activity results:** CDP settings on Branch-Edge (2/2 graded items).
- **Not verified:** the CDP network discovery and mapping process, the discovered devices and addresses, and the completed topology documentation.

## 9. Key Concepts Learned

- **CDP is a Layer 2 Cisco protocol.** It advertises device ID, platform, capabilities, interface, and address information to directly connected Cisco neighbors.
- **CDP can be controlled at two levels.** `cdp run` / `no cdp run` works globally, while `cdp enable` / `no cdp enable` works per interface.
- **CDP should be disabled on interfaces that face untrusted networks.** It leaks device details that are useful for reconnaissance, while staying useful on internal links.

## 10. Limitations / Missing Evidence

- No `show cdp neighbors` or `show cdp neighbors detail` output was captured, so the network-mapping portion is not verified.
- No remote access sessions (Telnet/SSH) between devices were captured.
- The discovered topology diagram and addressing table were not recorded.
- The devices inside the Remote Branch Office cloud were not captured.
- No verification of CDP state after the change (for example `show cdp interface`) was captured.
- The **Connectivity Tests** tab of the activity results was not captured.

## 11. References

- Cisco Networking Academy Packet Tracer activity 10.1.1.4 – Map a Network Using CDP

## 12. Lab Files

| Path | Contents |
|---|---|
| `source/` | Local copy of the Cisco activity file `10.1.1.4 Packet Tracer_Map a Network Using CDP.pka`. It is not published: `.pka` files are excluded by `.gitignore`. Obtain the activity through your Cisco Networking Academy course. |
| [`screenshot/`](screenshot/) | 3 Packet Tracer screenshots |
