# 5.2.2.8 – Troubleshooting Switch Port Security

**Lab ID:** 5.2.2.8\
**Course:** CCNA 2 – Routing and Switching Essentials\
**Category:** Network Security\
**Tool:** Cisco Packet Tracer\
**Status:** Partially documented – the corrective configuration commands and the activity results were not captured

Evidence labels used in this document:

| Label | Meaning |
|---|---|
| **Verified** | Shown directly in a screenshot |
| **Inferred** | Concluded from verified output, not shown directly |
| **Not verified** | No evidence was captured |

## 1. Overview

This activity is a troubleshooting exercise on switch S1. The scenario text from the activity instructions is not stored in this repository.

The screenshots show the starting state of S1 interface Fa0/1 (`administratively down`, with `shutdown` in the running configuration), the same interface later `up/up (connected)`, a successful ping to `10.10.10.11`, and the configuration being saved. The commands used to correct the port, and any port security settings, were **not captured**. See [Section 9](#9-limitations--missing-evidence).

In the topology view a laptop is labelled `PC portátil doméstica` (Spanish for "home laptop").

## 2. Objectives

The activity instructions are not stored in this repository, so the objectives are not recorded here (**Not verified**).

## 3. Network Topology

Topology view (**Verified**): [`01-network-topology.png`](screenshot/01-network-topology.png)

```text
S1 ──── (red link indicators) ──── PC portátil doméstica (laptop)
S1 ──── (green link indicators) ── PC2

PC1 – no link visible in the topology view
```

- The interface names at each end of the links are not shown in the topology view (**Not verified**).
- The link to the laptop has red indicators at both ends (no link). The link to PC2 has green indicators (link up) (**Verified**).

## 4. Addressing Table

| Device | Interface | IPv4 Address | Subnet Mask | Evidence |
|---|---|---|---|---|
| S1 | – | – | – | **Not verified**: no management address was captured |
| PC1 | – | – | – | **Not verified** |
| PC2 | – | – | – | **Not verified** |
| Laptop | – | – | – | **Not verified** |

A host answered at `10.10.10.11` ([05](screenshot/05-ping-to-10-10-10-11.png)), but the screenshot does not show which device sent the ping or which device owns that address (**Not verified**).

## 5. Implementation Steps

### Step 1 – Check the state of Fa0/1 (**Verified**, [02](screenshot/02-s1-fa0-1-administratively-down.png))

```text
S1>en
S1#show interface fa0/1
FastEthernet0/1 is administratively down, line protocol is down (disabled)
  Hardware is Lance, address is 00d0.bc57.1001 (bia 00d0.bc57.1001)
```

### Step 2 – Check the running configuration (**Verified**, [03](screenshot/03-s1-running-config-fa0-1-shutdown.png))

```text
S1#show running-config
...
hostname S1
...
interface FastEthernet0/1
 shutdown
```

The screenshot is cut off after the Fa0/1 section, so the configuration of the other interfaces is not shown.

### Step 3 – Correct the port (**Not verified**)

The commands used to bring Fa0/1 back up were not captured. Screenshot [04](screenshot/04-s1-fa0-1-up-connected.png) shows Fa0/1 `up/up (connected)` afterwards, so the port was re-enabled between screenshots 03 and 04 (**Inferred**). Whether port security was configured or changed is not shown.

### Step 4 – Save the configuration (**Verified**, [06](screenshot/06-s1-save-running-config.png))

```text
S1#enable
S1#copy running-config startup-config
Destination filename [startup-config]?
Building configuration...
[OK]
```

## 6. Verification and Testing

| # | Test | Result | Evidence |
|---|---|---|---|
| 1 | `show interface fa0/1` before the fix | `administratively down, line protocol is down (disabled)` | **Verified** [02](screenshot/02-s1-fa0-1-administratively-down.png) |
| 2 | `show interface fa0/1` after the fix | `up, line protocol is up (connected)` | **Verified** [04](screenshot/04-s1-fa0-1-up-connected.png) |
| 3 | `ping 10.10.10.11` from a PC command prompt | Sent 4, Received 3, Lost 1 (25% loss); the first request timed out | **Verified** [05](screenshot/05-ping-to-10-10-10-11.png) |
| 4 | `copy running-config startup-config` on S1 | `[OK]` | **Verified** [06](screenshot/06-s1-save-running-config.png) |
| 5 | `show port-security` / `show port-security interface fa0/1` | – | **Not verified** |
| 6 | Packet Tracer activity results | – | **Not verified** |

- **Test 3:** the first request timing out followed by three replies is consistent with ARP resolution on the first packet (**Inferred**). The source device and the owner of `10.10.10.11` are not identified in the screenshot.

## 7. Screenshots / Evidence

![Network topology](screenshot/01-network-topology.png)

*01 – Topology: S1 with a red (down) link to the laptop `PC portátil doméstica`, a green (up) link to PC2, and PC1 with no visible link.*

![S1 Fa0/1 administratively down](screenshot/02-s1-fa0-1-administratively-down.png)

*02 – S1 `show interface fa0/1`: administratively down, line protocol down (disabled).*

![S1 running configuration with Fa0/1 shut down](screenshot/03-s1-running-config-fa0-1-shutdown.png)

*03 – S1 `show running-config`: `interface FastEthernet0/1` with `shutdown` (output cut off after Fa0/1).*

![S1 Fa0/1 up and connected](screenshot/04-s1-fa0-1-up-connected.png)

*04 – S1 `show interface fa0/1`: up, line protocol up (connected).*

![Ping to 10.10.10.11](screenshot/05-ping-to-10-10-10-11.png)

*05 – `ping 10.10.10.11`: 3 of 4 replies (first request timed out). Source device not shown.*

![S1 save running configuration](screenshot/06-s1-save-running-config.png)

*06 – S1 `copy running-config startup-config`: `[OK]`.*

The order follows the Windows screenshot timestamps (2026-12-11, 20:25:12 to 20:29:38).

## 8. Key Concepts Learned

- **`show interface` reports why a port is down.** `administratively down` means the port has been shut down in the configuration, not that a cable or device is at fault.
- **Check the running configuration** to confirm the cause: here Fa0/1 carried a `shutdown` command.
- **Save working changes** with `copy running-config startup-config` so they survive a reload.

## 9. Limitations / Missing Evidence

- The commands used to re-enable Fa0/1 (and any port security commands) were not captured.
- `show port-security`, `show port-security interface`, and `show port-security address` were not captured, so the port security state of S1 is not documented.
- The `show running-config` screenshot is cut off after Fa0/1.
- The device that ran `ping 10.10.10.11`, and the owner of that address, are not identified.
- No IP settings for S1, PC1, PC2, or the laptop were captured.
- The topology shows no interface labels; which S1 ports connect to PC2 and the laptop is not shown.
- Whether the laptop was disconnected or PC1 was reconnected during the activity is not shown.
- No Packet Tracer activity results (score) were captured.

## 10. References

- Cisco Networking Academy Packet Tracer activity 5.2.2.8 – Troubleshooting Switch Port Security

## 11. Lab Files

| Path | Contents |
|---|---|
| `source/` | Local copy of the Cisco activity file `5.2.2.8 Packet Tracer - Troubleshooting Switch Port Security.pka`. It is not published: `.pka` files are excluded by `.gitignore`, and redistribution permission has not been established. Obtain the activity through your Cisco Networking Academy course. |
| [`screenshot/`](screenshot/) | 6 Packet Tracer screenshots |

SHA-256 of the local `.pka`, recorded 2026-12-16 (it may differ from the originally distributed file):

```text
03fe20ea5e4e7338a66668fd0f91c5b21c048b2e3b6dac7e1c2da89b3db8c5e1
```
