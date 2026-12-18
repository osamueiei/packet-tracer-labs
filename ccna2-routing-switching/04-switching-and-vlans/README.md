# Cisco Packet Tracer – VLAN Configuration and Troubleshooting Labs

## Overview

This folder contains Cisco Packet Tracer practical exercises from CCNA 2 – Routing and Switching Essentials, focused on VLAN implementation, VLAN configuration, trunk configuration, and VLAN troubleshooting. This page covers four of the labs in the folder. Each lab keeps its own README, its screenshots in `screenshot/`, and the original activity file in `source/` (excluded from Git).

## Lab Contents

| No. | Lab | Folder | Screenshots |
|---|---|---|---|
| 1 | Investigating a VLAN Implementation | [`6.1.2.7-investigating-a-vlan-implementation/`](6.1.2.7-investigating-a-vlan-implementation/) | 7 |
| 2 | Configuring VLANs | [`6.2.1.7-configuring-vlans/`](6.2.1.7-configuring-vlans/) | 11 |
| 3 | Configuring Trunks | [`6.2.2.4-configuring-trunks/`](6.2.2.4-configuring-trunks/) | 4 |
| 4 | Troubleshooting a VLAN Implementation – Scenario 1 | [`6.2.3.7-troubleshooting-a-vlan-implementation-scenario-1/`](6.2.3.7-troubleshooting-a-vlan-implementation-scenario-1/) | 9 |

### 1. Investigating a VLAN Implementation

Folder or screenshot prefix: `6.1.2.7-investigating-a-vlan-implementation`

Investigates how VLANs affect traffic in a three-switch network (S1, S2, S3) with nine PCs labelled VLAN 10, VLAN 20, and VLAN 30. Packet Tracer simulation mode is used to follow ICMP and broadcast traffic between the switches. The captured work includes:

- A PC1 to PC6 ICMP PDU in simulation mode, which ends with the status `Failed`.
- Broadcast frames forwarded from S1 towards PC7, PC8, and PC9 in the event list.
- `show vlan brief` and `show startup-config` on S1, S2, and S3. All ports are in VLAN 1, and no startup configuration is present.
- `erase startup-config` on all three switches, followed by `show vlan brief` after the reload.

### 2. Configuring VLANs

Folder or screenshot prefix: `6.2.1.7-configuring-vlans`

Covers VLAN creation, VLAN naming, access-port assignment, and verification on S1, S2, and S3. The captured work includes:

- Connectivity tests from PC1, PC2, and PC3 before configuration.
- Creating and naming VLAN 10 `Faculty/Staff`, VLAN 20 `Students`, VLAN 30 `Guest(Default)`, VLAN 99 `Management&Native`, and VLAN 150 `VOICE` on all three switches.
- Assigning access ports on S2 and S3: `Fa0/11` to VLAN 10, `Fa0/18` to VLAN 20, and `Fa0/6` to VLAN 30.
- Configuring `mls qos trust cos` and `switchport voice vlan 150` on S3 `Fa0/11`.
- Verification with `show vlan brief` and `ping`. The Activity Results window shows a score of 90/90 (18/18 items).

### 3. Configuring Trunks

Folder or screenshot prefix: `6.2.2.4-configuring-trunks`

Covers 802.1Q trunk links between S1 and the access switches, native VLAN configuration, and trunk verification. The captured work includes:

- The starting VLAN database: VLANs 10, 20, 30, 88 `Management`, and 99 `Native`, with access ports already assigned on S2 and S3.
- `switchport trunk native vlan 99` on S1, followed by `%CDP-4-NATIVE_VLAN_MISMATCH` messages on S1, S2, and S3 while the access switches still used native VLAN 1.
- `show interfaces trunk` on S2 `Gig0/1` and S3 `Gig0/2`: first with native VLAN 1, then trunking with `n-802.1q` encapsulation and native VLAN 99.
- `show interfaces gigabitEthernet 0/1 switchport` on S2 and S3.

The activity results for this lab were not captured.

### 4. Troubleshooting a VLAN Implementation – Scenario 1

Folder or screenshot prefix: `6.2.3.7-troubleshooting-a-vlan-implementation-scenario-1`

Covers identifying and correcting VLAN assignment, trunk, and connectivity problems. The captured work includes:

- Failed pings from PC1, PC2, and PC3 to their same-VLAN peers on S3, and `ipconfig` output for the three PCs.
- `show vlan brief` on S1, S2, and S3, showing S2 `Fa0/11` in VLAN 30 and S3 `Fa0/6` and `Fa0/18` in VLANs 20 and 30.
- `show interfaces status` and `show interfaces trunk` on S1. `Gig0/2` is trunking with native VLAN 99, while `Gig0/1` is listed in VLAN 1.
- Reassigning S2 `Fa0/11` to VLAN 10 and verifying with `show vlan brief`.
- `show cdp neighbors`, `show interfaces status`, `show vlan brief`, and `show interfaces trunk` on S2 and S3.

The screenshots do not show a final successful ping or the activity results. The last S3 `show vlan brief` still lists `Fa0/6` in VLAN 20 and `Fa0/18` in VLAN 30.

## Evidence and Screenshots

Screenshots are stored in each lab's `screenshot/` folder and named `<lab-id>-<lab-slug>-NN.png`. `NN` is a two-digit sequence number that follows the lab workflow. For example, `6.2.1.7-configuring-vlans-04.png` is the fourth step captured in lab 6.2.1.7. The screenshots are the evidence for the work described above. They record the topology, the commands entered on each device, the verification output, and the test results.

### 6.1.2.7 – Investigating a VLAN Implementation

| No. | Screenshot | Shows |
|---|---|---|
| 01 | [6.1.2.7-investigating-a-vlan-implementation-01.png](6.1.2.7-investigating-a-vlan-implementation/screenshot/6.1.2.7-investigating-a-vlan-implementation-01.png) | Simulation mode, PC1 to PC6 ICMP PDU in progress |
| 02 | [6.1.2.7-investigating-a-vlan-implementation-02.png](6.1.2.7-investigating-a-vlan-implementation/screenshot/6.1.2.7-investigating-a-vlan-implementation-02.png) | PC1 to PC6 PDU status `Failed` |
| 03 | [6.1.2.7-investigating-a-vlan-implementation-03.png](6.1.2.7-investigating-a-vlan-implementation/screenshot/6.1.2.7-investigating-a-vlan-implementation-03.png) | Topology with VLAN labels |
| 04 | [6.1.2.7-investigating-a-vlan-implementation-04.png](6.1.2.7-investigating-a-vlan-implementation/screenshot/6.1.2.7-investigating-a-vlan-implementation-04.png) | Event list with frames forwarded from S1 to PC7, PC8, and PC9 |
| 05 | [6.1.2.7-investigating-a-vlan-implementation-05.png](6.1.2.7-investigating-a-vlan-implementation/screenshot/6.1.2.7-investigating-a-vlan-implementation-05.png) | S1, S2, S3 `show vlan brief` and `show startup-config` |
| 06 | [6.1.2.7-investigating-a-vlan-implementation-06.png](6.1.2.7-investigating-a-vlan-implementation/screenshot/6.1.2.7-investigating-a-vlan-implementation-06.png) | S1, S2, S3 `erase startup-config` |
| 07 | [6.1.2.7-investigating-a-vlan-implementation-07.png](6.1.2.7-investigating-a-vlan-implementation/screenshot/6.1.2.7-investigating-a-vlan-implementation-07.png) | S1, S2, S3 `show vlan brief` after reload |

### 6.2.1.7 – Configuring VLANs

| No. | Screenshot | Shows |
|---|---|---|
| 01 | [6.2.1.7-configuring-vlans-01.png](6.2.1.7-configuring-vlans/screenshot/6.2.1.7-configuring-vlans-01.png) | Topology with PC addresses and VLAN labels |
| 02 | [6.2.1.7-configuring-vlans-02.png](6.2.1.7-configuring-vlans/screenshot/6.2.1.7-configuring-vlans-02.png) | S1 `show vlan brief`; PC1 ping `172.17.10.24` |
| 03 | [6.2.1.7-configuring-vlans-03.png](6.2.1.7-configuring-vlans/screenshot/6.2.1.7-configuring-vlans-03.png) | PC1, PC2, PC3 pings, 4/4 replies each |
| 04 | [6.2.1.7-configuring-vlans-04.png](6.2.1.7-configuring-vlans/screenshot/6.2.1.7-configuring-vlans-04.png) | S1 VLAN creation and naming |
| 05 | [6.2.1.7-configuring-vlans-05.png](6.2.1.7-configuring-vlans/screenshot/6.2.1.7-configuring-vlans-05.png) | S2 VLAN creation and naming |
| 06 | [6.2.1.7-configuring-vlans-06.png](6.2.1.7-configuring-vlans/screenshot/6.2.1.7-configuring-vlans-06.png) | S3 VLAN creation and naming |
| 07 | [6.2.1.7-configuring-vlans-07.png](6.2.1.7-configuring-vlans/screenshot/6.2.1.7-configuring-vlans-07.png) | S2 access-port assignment and `show vlan brief` |
| 08 | [6.2.1.7-configuring-vlans-08.png](6.2.1.7-configuring-vlans/screenshot/6.2.1.7-configuring-vlans-08.png) | S3 access-port assignment and `show vlan brief` |
| 09 | [6.2.1.7-configuring-vlans-09.png](6.2.1.7-configuring-vlans/screenshot/6.2.1.7-configuring-vlans-09.png) | S3 `Fa0/11` voice VLAN 150 configuration |
| 10 | [6.2.1.7-configuring-vlans-10.png](6.2.1.7-configuring-vlans/screenshot/6.2.1.7-configuring-vlans-10.png) | PC1 ping `172.17.10.24`: 4/4 replies, then 0/3 |
| 11 | [6.2.1.7-configuring-vlans-11.png](6.2.1.7-configuring-vlans/screenshot/6.2.1.7-configuring-vlans-11.png) | Activity Results, score 90/90 |

### 6.2.2.4 – Configuring Trunks

| No. | Screenshot | Shows |
|---|---|---|
| 01 | [6.2.2.4-configuring-trunks-01.png](6.2.2.4-configuring-trunks/screenshot/6.2.2.4-configuring-trunks-01.png) | S1, S2, S3 `show vlan brief` (starting VLANs, including 88 and 99) |
| 02 | [6.2.2.4-configuring-trunks-02.png](6.2.2.4-configuring-trunks/screenshot/6.2.2.4-configuring-trunks-02.png) | S1 native VLAN 99; native VLAN mismatch messages; S2/S3 `show interfaces trunk` |
| 03 | [6.2.2.4-configuring-trunks-03.png](6.2.2.4-configuring-trunks/screenshot/6.2.2.4-configuring-trunks-03.png) | S2 and S3 `show vlan brief` |
| 04 | [6.2.2.4-configuring-trunks-04.png](6.2.2.4-configuring-trunks/screenshot/6.2.2.4-configuring-trunks-04.png) | S2 and S3 trunks with native VLAN 99; `show interfaces ... switchport` |

### 6.2.3.7 – Troubleshooting a VLAN Implementation – Scenario 1

| No. | Screenshot | Shows |
|---|---|---|
| 01 | [6.2.3.7-troubleshooting-a-vlan-implementation-scenario-1-01.png](6.2.3.7-troubleshooting-a-vlan-implementation-scenario-1/screenshot/6.2.3.7-troubleshooting-a-vlan-implementation-scenario-1-01.png) | PC1, PC2, PC3 pings, 0/4 replies each |
| 02 | [6.2.3.7-troubleshooting-a-vlan-implementation-scenario-1-02.png](6.2.3.7-troubleshooting-a-vlan-implementation-scenario-1/screenshot/6.2.3.7-troubleshooting-a-vlan-implementation-scenario-1-02.png) | Failed pings and `ipconfig` on PC1, PC2, PC3 |
| 03 | [6.2.3.7-troubleshooting-a-vlan-implementation-scenario-1-03.png](6.2.3.7-troubleshooting-a-vlan-implementation-scenario-1/screenshot/6.2.3.7-troubleshooting-a-vlan-implementation-scenario-1-03.png) | S1, S2, S3 `show vlan brief` |
| 04 | [6.2.3.7-troubleshooting-a-vlan-implementation-scenario-1-04.png](6.2.3.7-troubleshooting-a-vlan-implementation-scenario-1/screenshot/6.2.3.7-troubleshooting-a-vlan-implementation-scenario-1-04.png) | S1 `show interfaces status` and `show interfaces trunk` |
| 05 | [6.2.3.7-troubleshooting-a-vlan-implementation-scenario-1-05.png](6.2.3.7-troubleshooting-a-vlan-implementation-scenario-1/screenshot/6.2.3.7-troubleshooting-a-vlan-implementation-scenario-1-05.png) | S2 `Fa0/11` reassigned to VLAN 10 |
| 06 | [6.2.3.7-troubleshooting-a-vlan-implementation-scenario-1-06.png](6.2.3.7-troubleshooting-a-vlan-implementation-scenario-1/screenshot/6.2.3.7-troubleshooting-a-vlan-implementation-scenario-1-06.png) | S2 `show interfaces trunk` |
| 07 | [6.2.3.7-troubleshooting-a-vlan-implementation-scenario-1-07.png](6.2.3.7-troubleshooting-a-vlan-implementation-scenario-1/screenshot/6.2.3.7-troubleshooting-a-vlan-implementation-scenario-1-07.png) | S3 `show cdp neighbors`, `show interfaces status`, `show vlan brief` |
| 08 | [6.2.3.7-troubleshooting-a-vlan-implementation-scenario-1-08.png](6.2.3.7-troubleshooting-a-vlan-implementation-scenario-1/screenshot/6.2.3.7-troubleshooting-a-vlan-implementation-scenario-1-08.png) | S3 `show interfaces trunk` |
| 09 | [6.2.3.7-troubleshooting-a-vlan-implementation-scenario-1-09.png](6.2.3.7-troubleshooting-a-vlan-implementation-scenario-1/screenshot/6.2.3.7-troubleshooting-a-vlan-implementation-scenario-1-09.png) | S3 interface status, VLAN, and trunk verification |

Three further screenshots in the 6.2.3.7 `screenshot/` folder keep their original names. Their lab could not be confirmed from the image content, so they are not cited here.

## Skills Demonstrated

- VLAN creation and naming
- Access-port configuration
- Voice VLAN configuration
- Trunk configuration with 802.1Q encapsulation
- Native VLAN configuration and recognising native VLAN mismatches
- Switch verification commands: `show vlan brief`, `show interfaces trunk`, `show interfaces status`, `show interfaces switchport`, `show cdp neighbors`
- Packet Tracer simulation mode for following ICMP and broadcast traffic
- Basic network troubleshooting of VLAN assignments and trunk links
- Connectivity testing with `ping` and host checks with `ipconfig`

## Tools

- Cisco Packet Tracer

## Notes

These are educational lab exercises completed in Cisco Packet Tracer as part of the Cisco Networking Academy CCNA 2 course. They do not represent a professional certification or a production network deployment. Lab completion status is tracked in each lab's own README and in the [repository README](../../README.md).
