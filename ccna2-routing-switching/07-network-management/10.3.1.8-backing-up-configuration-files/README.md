# 10.3.1.8 – Backing Up Configuration Files

**Lab ID:** 10.3.1.8\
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

In this activity, router RTA gets connectivity to a TFTP server, restores a saved configuration from it, and then backs up both its running configuration and its IOS image back to the server.

Result:

- G0/0 was addressed and enabled, and the TFTP server became reachable.
- The configuration file `RTA-confg` was restored from TFTP.
- The hostname was changed to RTA-1, and the running configuration and the IOS image were copied to the TFTP server.
- G0/1 was enabled and the configuration was saved to NVRAM.

Packet Tracer reported the activity as complete with a score of **100/100** (8/8 items).

## 2. Objectives

The activity instructions were not captured. The objectives below come from the activity title and the graded assessment items (**Verified**, [06](screenshot/06-activity-results.jpg)):

1. Establish connectivity to the TFTP server.
2. Transfer a configuration from the TFTP server.
3. Back up the configuration and the IOS image to the TFTP server.

## 3. Network Topology

Topology view (**Verified**): [`01-network-topology.png`](screenshot/01-network-topology.png)

```text
TFTP Server ──── SW1 ──── RTA ──── SW2
                           ┊
                          PCA  (console)
```

PCA connects to RTA with a light-blue cable, which is a console cable in Packet Tracer (**Inferred** from the cable colour). The configuration was entered from PCA's Desktop → Terminal ([02](screenshot/02-rta-g0-0-ip-and-ping.jpg)).

## 4. Addressing Table

| Device | Interface | IPv4 Address | Subnet Mask | Evidence |
|---|---|---|---|---|
| RTA | G0/0 | 172.16.1.1 | 255.255.255.0 | **Verified** [02](screenshot/02-rta-g0-0-ip-and-ping.jpg) |
| RTA | G0/1 | – | – | Address **Not verified**; interface enabled in [05](screenshot/05-g0-1-enable-and-save-config.jpg) |
| TFTP Server | – | 172.16.1.2 | – | **Inferred**: the TFTP remote host used in every transfer ([03](screenshot/03-restore-config-from-tftp.jpg), [04](screenshot/04-backup-config-and-ios-to-tftp.jpg)) |

## 5. Configuration

### Step 1 – Address and enable G0/0 (**Verified**, [02](screenshot/02-rta-g0-0-ip-and-ping.jpg))

```text
Router(config)#int g0/0
Router(config-if)#ip add 172.16.1.1 255.255.255.0
Router(config-if)#do ping 172.16.1.2
.....
Success rate is 0 percent (0/5)
Router(config-if)#no sh
%LINK-5-CHANGED: Interface GigabitEthernet0/0, changed state to up
Router(config-if)#do ping 172.16.1.2
.!!!!
Success rate is 80 percent (4/5), round-trip min/avg/max = 0/0/0 ms
```

The pings before `no sh` failed because the interface was still administratively down. A ping to the router's own address 172.16.1.1 also failed (0/5) before the interface was enabled.

### Step 2 – Restore the configuration from TFTP (**Verified**, [03](screenshot/03-restore-config-from-tftp.jpg))

```text
Router#copy tftp running-config
Address or name of remote host []? 172.16.1.2
Source filename []? RTA-confg
Destination filename [running-config]?
Accessing tftp://172.16.1.2/RTA-confg...
Loading RTA-confg from 172.16.1.2: !
[OK - 785 bytes]
785 bytes copied in 0 secs
RTA#
```

The prompt changed from `Router#` to `RTA#`, which shows that the downloaded configuration was merged into the running configuration.

### Step 3 – Change the hostname and back up the configuration and IOS image (**Verified**, [04](screenshot/04-backup-config-and-ios-to-tftp.jpg))

```text
RTA(config)#hostname RTA-1
RTA-1#copy running-config tftp:
Address or name of remote host []? 172.16.1.2
Destination filename [RTA-1-confg]?
Writing running-config...!!
[OK - 863 bytes]

RTA-1#copy flash tftp:
Source filename []? c1900-universalk9-mz.SPA.151-4.M4.bin
Address or name of remote host []? 172.16.1.2
Destination filename [c1900-universalk9-mz.SPA.151-4.M4.bin]?
Writing c1900-universalk9-mz.SPA.151-4.M4.bin...!!!!!!!!!!...
[OK - 33591768 bytes]
33591768 bytes copied in 0.299 secs (11795976 bytes/sec)
```

### Step 4 – Enable G0/1 and save the configuration (**Verified**, [05](screenshot/05-g0-1-enable-and-save-config.jpg))

```text
RTA-1(config)#int g0/1
RTA-1(config-if)#no sh
%LINK-5-CHANGED: Interface GigabitEthernet0/1, changed state to up
RTA-1(config-if)#do copy running-config startup-config
Destination filename [startup-config]?
Building configuration...
[OK]
```

## 6. Verification and Testing

| # | Test | Result | Evidence |
|---|---|---|---|
| 1 | RTA `ping 172.16.1.2` after enabling G0/0 | 4/5 (80%), first echo lost | **Verified** [02](screenshot/02-rta-g0-0-ip-and-ping.jpg) |
| 2 | `copy tftp running-config` (`RTA-confg`) | `[OK - 785 bytes]`; prompt changed to `RTA#` | **Verified** [03](screenshot/03-restore-config-from-tftp.jpg) |
| 3 | `copy running-config tftp:` (`RTA-1-confg`) | `[OK - 863 bytes]` | **Verified** [04](screenshot/04-backup-config-and-ios-to-tftp.jpg) |
| 4 | `copy flash tftp:` (`c1900-universalk9-mz.SPA.151-4.M4.bin`) | `[OK - 33591768 bytes]` | **Verified** [04](screenshot/04-backup-config-and-ios-to-tftp.jpg) |
| 5 | `copy running-config startup-config` | `[OK]` | **Verified** [05](screenshot/05-g0-1-enable-and-save-config.jpg) |
| 6 | Files present on the TFTP server | Both files marked `Correct` in the activity results; the server's file list was **not** captured | **Inferred** from [06](screenshot/06-activity-results.jpg) |
| 7 | Packet Tracer activity results | "Congratulations Guest! You completed the activity.", score 100/100, 8/8 items | **Verified** [06](screenshot/06-activity-results.jpg) |

**Activity results** ([06](screenshot/06-activity-results.jpg)), all marked `Correct`:

| Device | Item | Points |
|---|---|---|
| RTA | Host Name | 1 |
| RTA | GigabitEthernet0/0 → IP Address | 1 |
| RTA | GigabitEthernet0/0 → Port Status | 1 |
| RTA | GigabitEthernet0/0 → Subnet Mask | 1 |
| RTA | GigabitEthernet0/1 → Port Status | 1 |
| RTA | Startup Config | 25 |
| TFTP server ("Servidor TFTP") | ServerFiles → `c1900-universalk9-mz.SPA.151-4.M4.bin` | 20 |
| TFTP server ("Servidor TFTP") | ServerFiles → `RTA-1-confg` | 50 |

Component totals: Device Interface Configuration 4/4, Hostname Configuration 1/1, IOS Config File Management 3/3 (95/95).

The TFTP server is labelled `Servidor TFTP` (Spanish for "TFTP server") in the activity results.

## 7. Screenshots

![Network topology](screenshot/01-network-topology.png)

*01 – Topology: TFTP Server, SW1, RTA, SW2, and PCA on the RTA console.*

![RTA G0/0 IP and ping](screenshot/02-rta-g0-0-ip-and-ping.jpg)

*02 – RTA G0/0 set to 172.16.1.1/24; pings fail while the interface is down, then succeed (4/5) after `no sh`.*

![Restore configuration from TFTP](screenshot/03-restore-config-from-tftp.jpg)

*03 – `copy tftp running-config`: `RTA-confg` (785 bytes) loaded; prompt becomes `RTA#`.*

![Back up configuration and IOS to TFTP](screenshot/04-backup-config-and-ios-to-tftp.jpg)

*04 – Hostname set to RTA-1; `copy running-config tftp:` (863 bytes) and `copy flash tftp:` (33,591,768 bytes).*

![G0/1 enable and save configuration](screenshot/05-g0-1-enable-and-save-config.jpg)

*05 – G0/1 enabled; `copy running-config startup-config` [OK].*

![Activity results](screenshot/06-activity-results.jpg)

*06 – Activity results: completed, score 100/100, 8/8 items (elapsed time 01:56:52).*

## 8. Completion Status

**Completed**

All 8 graded items are `Correct` (100/100), and every TFTP transfer and the configuration save show `[OK]` in the screenshots. The presence of the backup files on the TFTP server is confirmed only by the activity results, not by a screenshot of the server's file list.

## 9. Key Concepts Learned

- **TFTP needs IP connectivity first.** The transfers only worked after G0/0 was addressed and enabled.
- **`copy tftp running-config` merges** the downloaded file into the running configuration. Here, it changed the hostname to RTA.
- **`copy running-config tftp:` and `copy flash tftp:`** back up the configuration and the IOS image. The default destination filename for the configuration is `<hostname>-confg`.
- **The running configuration is lost on reload unless saved.** `copy running-config startup-config` writes it to NVRAM.

## 10. Limitations / Missing Evidence

- The TFTP server's file list was not captured. The presence of `RTA-1-confg` and the IOS image on the server is confirmed only by the activity results.
- The G0/1 IP address, if any, was not captured.
- No `show running-config`, `show startup-config`, or `show flash` output was captured.
- The TFTP server's IP configuration was not captured. Its address, 172.16.1.2, is inferred from the transfers.
- The **Connectivity Tests** tab of the activity results was not captured.

## 11. References

- Cisco Networking Academy Packet Tracer activity 10.3.1.8 – Backing Up Configuration Files

## 12. Lab Files

| Path | Contents |
|---|---|
| `source/` | Local copy of the Cisco activity file `10.3.1.8 Packet Tracer_Backing Up Configuration Files.pka`. It is not published: `.pka` files are excluded by `.gitignore`. Obtain the activity through your Cisco Networking Academy course. |
| [`screenshot/`](screenshot/) | 6 Packet Tracer screenshots |
