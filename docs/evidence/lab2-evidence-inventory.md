# Lab 2 Evidence Inventory – 1.1.2.9 Documenting the Network

Inventory of the screenshots in
[`ccna2-routing-switching/01-network-fundamentals/4.1.2.9-documenting-the-network/screenshot/`](../../ccna2-routing-switching/01-network-fundamentals/4.1.2.9-documenting-the-network/screenshot/README.md).
Every entry was recorded by opening the image itself, not from its timestamp or filename.
File names follow `docs/documentation-standard.md` (`NN-<device>-<evidence-description>.png`, in capture order).

Verification status values:

- **Verified** – device prompt or window title visible, output readable.
- **Verified (device inferred)** – output readable, but no prompt or title is visible. The device is identified by a unique IP address that matches another verified screenshot. Per the standard, the filename uses `switch` instead of a hostname.
- **Sanitized** – credential values blacked out in the published copy. The original is kept locally (see [Original vs Sanitized Evidence](#original-vs-sanitized-evidence)).

## Inventory (published portfolio evidence)

| Filename | Device | Command / Subject | Evidence Description | Verification Status |
|---|---|---|---|---|
| `01-network-topology-overview.png` | Topology | Packet Tracer Logical view | Full activity topology: Central (R2, S3, CentralServer, D1, D2, S1, S2, PC1–PC4), Branch, Home Office, Internet, and Intranet clouds. Interface labels are not shown. | Verified |
| `02-r2-show-ip-interface-brief-redacted.png` | R2 | `show ip interface brief` | Gi0/0 `10.255.255.245`, Gi0/1 `10.255.255.249`, Gi0/2 `10.10.10.1`, S0/0/0 `64.100.100.1`, S0/0/1 unassigned, S0/0/1.1 `64.100.200.2`; all up/up. Vlan1 administratively down. | Verified, Sanitized |
| `03-r2-running-config-interfaces-ospf-redacted.png` | R2 | `show running-config` (interfaces, OSPF) | Interface masks (/30 on Gi0/0, Gi0/1, S0/0/0, S0/0/1.1; /24 on Gi0/2); S0/0/0 PPP with PAP; S0/0/1 Frame Relay with no IP; S0/0/1.1 point-to-point DLCI 202; OSPF 1 area 0 with `default-information originate`. | Verified, Sanitized |
| `04-r2-cdp-neighbors-detail.png` | R2 | `show cdp neighbors`, `show cdp neighbors detail` | Only neighbor: S3 (2960). R2 Gig0/2 connects to S3 Gig0/1, and S3's management IP is `10.10.10.254`. | Verified |
| `05-s3-show-ip-interface-brief.png` | S3 | `show ip interface brief` | Fa0/1 and Gi0/1 up/up; Vlan1 `10.10.10.254` up/up; all other ports down. | Verified |
| `06-s3-show-interfaces-status.png` | S3 | `show interfaces status` | Fa0/1 and Gig0/1 connected (VLAN 1, a-full, a-100); all others notconnect. | Verified |
| `07-s3-show-cdp-neighbors.png` | S3 | `show cdp neighbors` | Neighbor R2 (C2900) on local Gig0/1, remote port Gig0/2, holdtime 156. Also shows the end of the `show interfaces status` output. | Verified |
| `08-d1-show-ip-interface-brief.png` | D1 | `show ip interface brief` | Gi0/1 `10.255.255.246`, Gi0/2 `10.255.255.254`, Vlan2 `10.2.0.1` up/up. Fa0/23 and Fa0/24 up/up. Vlan1 administratively down. | Verified |
| `09-d1-show-interfaces-status.png` | D1 | `show interfaces status` | Fa0/23 connected (VLAN 1), Fa0/24 connected (trunk), Gig0/1 and Gig0/2 connected (routed). | Verified |
| `10-d1-cdp-not-enabled.png` | D1 | `show cdp neighbors` | `% CDP is not enabled`. | Verified |
| `11-d1-running-config-interfaces-ospf.png` | D1 | `show running-config` (interfaces, OSPF) | Fa0/24 trunk, native VLAN 2, dot1q. Gi0/1 and Gi0/2 are routed (`no switchport`) /30 ports. Vlan2 `10.2.0.1/24` with MAC `00d0.ba19.0601`. OSPF 1 area 0 with `redistribute connected`. | Verified |
| `12-d2-show-ip-interface-brief.png` | D2 | `show ip interface brief` | Fa0/24 `10.3.0.1`, Gi0/1 `10.255.255.250`, Gi0/2 `10.255.255.253` up/up. Fa0/23 up/up. Vlan1 administratively down. A bare `Password:` prompt is visible, with no value. | Verified |
| `13-d2-show-interfaces-status.png` | D2 | `show interfaces status` | Fa0/23 connected (VLAN 1). Fa0/24, Gig0/1, and Gig0/2 connected (routed). | Verified |
| `14-d2-running-config-interfaces-ospf.png` | D2 | `show running-config` (interfaces, OSPF) | Fa0/23 access with portfast (partial). Fa0/24 routed `10.3.0.1/24`. Gi0/1 and Gi0/2 routed /30. OSPF 1 area 0 with Fa0/24 passive. | Verified |
| `15-d2-show-mac-address-table.png` | D2 | `show mac address-table` | `0001.97ad.8c17` and `00d0.ba19.0601` (D1 Vlan2 MAC) on Fa0/23 (VLAN 1). | Verified |
| `16-s1-show-cdp-neighbors-empty.png` | S1 | `show cdp neighbors` | Header only, no neighbors listed. | Verified |
| `17-s1-show-ip-interface-brief.png` | S1 | `show ip interface brief` | Fa0/1, Fa0/5, Fa0/23, and Gi0/1 up/up. Vlan2 `10.2.0.2` up/up. Vlan1 administratively down. | Verified |
| `18-s1-show-interfaces-status.png` | S1 | `show interfaces status` | Fa0/1, Fa0/5, and Fa0/23 connected (VLAN 2). Gig0/1 connected (trunk). Fa0/2 and Gig0/2 configured as trunk but notconnect. | Verified |
| `19-switch-running-config-trunks-vlan2.png` | S1 (inferred) | `show running-config` excerpt | Gi0/1 and Gi0/2 trunk, native VLAN 2. Vlan1 shutdown. Vlan2 `10.2.0.2 255.255.255.0`. | Verified (device inferred) |
| `20-s1-show-mac-address-table.png` | S1 | `show mac address-table` | `000c.8530.5318` (VLAN 1 and 2) and `00d0.ba19.0601` (D1 Vlan2 MAC, VLAN 2) on Gig0/1. | Verified |
| `21-s2-show-ip-interface-brief.png` | S2 | `show ip interface brief` | Fa0/3, Fa0/4, Fa0/23, and Gi0/1 up/up. Vlan1 `10.3.0.2` up/up. | Verified |
| `22-s2-show-interfaces-status.png` | S2 | `show interfaces status` | Fa0/3, Fa0/4, Fa0/23, and Gig0/1 connected (VLAN 1); all others notconnect. | Verified |
| `23-switch-running-config-vlan1-and-lines-redacted.png` | S2 (inferred) | `show running-config` excerpt | Vlan1 `10.3.0.2 255.255.255.0`. VTY 0 uses `login local` with SSH only. | Verified (device inferred), Sanitized |
| `24-s2-show-mac-address-table.png` | S2 | `show mac address-table` | One entry: `000c.8530.5317` on Fa0/23 (VLAN 1). | Verified |
| `25-s2-show-cdp-neighbors-empty.png` | S2 | `show cdp neighbors` | Header only, no neighbors listed. | Verified |
| `26-s3-show-ip-interface-brief-repeat.png` | S3 | `show ip interface brief` | Same output as `05`, from a second capture session. | Verified – separate capture |
| `27-s3-show-interfaces-status-repeat.png` | S3 | `show interfaces status` | Same output as `06`, from a second capture session. | Verified – separate capture |
| `28-switch-running-config-vlan1-default-gateway.png` | S3 (inferred) | `show running-config` excerpt | `interface Vlan1` `10.10.10.254 255.255.255.0`; `ip default-gateway 10.10.10.1`. | Verified (device inferred) |
| `29-s3-show-mac-address-table.png` | S3 | `show mac address-table` | One dynamic entry: `0001.969a.1d03` on Gi0/1 (VLAN 1). | Verified |
| `30-s3-show-cdp-neighbors-repeat.png` | S3 | `show cdp neighbors` | Same neighbor as `07` (R2 on Gig0/1, remote Gig0/2), holdtime 144. | Verified – separate capture |
| `31-centralserver-ipconfig-all.png` | CentralServer | `ipconfig`, `ipconfig /all` | FastEthernet0 `10.10.10.2/24`, gateway `10.10.10.1`, DNS `64.100.8.8`, MAC `0060.4753.45E1`. | Verified |

## Original vs Sanitized Evidence

All 31 screenshots were checked for passwords, authentication secrets, PAP credentials, and credentials in MOTD banners. Three contained credential values.

| Published (sanitized) copy | Redacted values | Local original (not published) | Original SHA-256 |
|---|---|---|---|
| `screenshot/02-r2-show-ip-interface-brief-redacted.png` | MOTD banner `Password:` and `Enable:` values | `02-r2-show-ip-interface-brief-original.png` | `4e4f6de937959205e93aace2438c3cfde298e7f2d74ba483a01bef429e1e7c52` |
| `screenshot/03-r2-running-config-interfaces-ospf-redacted.png` | PAP password in `ppp pap sent-username R2 password 0 …` | `03-r2-running-config-interfaces-ospf-original.png` | `a588b480ef8044a730e148761728dde58a8881003090c11c2624a280e8f2aaea` |
| `screenshot/23-switch-running-config-vlan1-and-lines-redacted.png` | MOTD banner `Password:` and `Enable:` values | `23-switch-running-config-vlan1-and-lines-original.png` | `e1585d66db87df05b19d0a4a46ed89caa06cba2d1b618c3725452a2a029e7b4c` |

- **Original location:** a private local folder outside the Git repository. The originals cannot be staged or pushed, and their location is deliberately not published. Each copy was hash-verified against its source before the source was removed from `screenshot/`. The SHA-256 values above let the author confirm the private originals are intact.
- **What was redacted:** only the secret values were covered with solid black boxes. Field labels, the username, the `R2` PAP username (also the hostname), commands, interface names, and all addressing remain visible.
- **Other images:** `02` and `12` show a bare `Password:` prompt with no value. No other credentials were found.

## Summary

**Total images:** 31 published screenshots, plus 3 unredacted originals kept outside the repository.

| Device | Count |
|---|---|
| Topology | 1 |
| R2 | 3 |
| S3 | 8 (one inferred) |
| D1 | 4 |
| D2 | 4 |
| S1 | 5 (one inferred) |
| S2 | 5 (one inferred) |
| CentralServer | 1 |
| **Total** | **31** |

## Duplicate Comparison (SHA-256)

| Candidate | Compared with | SHA-256 (first 16) | Dimensions | Result |
|---|---|---|---|---|
| `26-s3-show-ip-interface-brief-repeat.png` | `05-s3-show-ip-interface-brief.png` | `363506dfbc2b6129` vs `fe59a1e5ec7f5236` | 683×447 vs 917×675 | Different – kept |
| `27-s3-show-interfaces-status-repeat.png` | `06-s3-show-interfaces-status.png` | `f7307c672118824a` vs `2ac8017c5616e189` | 768×452 vs 907×676 | Different – kept |
| `30-s3-show-cdp-neighbors-repeat.png` | `07-s3-show-cdp-neighbors.png` | `40496a7394380873` vs `78eb0f06f3e471d1` | 608×93 vs 900×318 | Different – kept |

None of the pairs is byte-identical. The `05`–`07` captures (2026-11-14) include the S3 window frame and title bar. The `26`, `27`, and `30` captures (2026-11-15) are cropped to the terminal text and show different CDP holdtimes (156 vs 144). The command output agrees, but these are separate captures, so all six are kept.

## Unreadable Images

None. All 31 images are legible.

## Screenshots Requiring User Confirmation

- `19-switch-running-config-trunks-vlan2.png` (S1), `23-switch-running-config-vlan1-and-lines-redacted.png` (S2), and `28-switch-running-config-vlan1-default-gateway.png` (S3): no prompt or window title is visible. Each device was identified by its unique management IP. Please confirm.

## Missing Evidence

- **PC1–PC4:** no `ipconfig` captures. PC addressing and gateways are not documented.
- **Switchport-to-device mapping:** Packet Tracer link or port labels were not captured. Only R2 Gi0/2 ↔ S3 Gi0/1 is confirmed by CDP.
- **R2 ↔ D1/D2 and D1 ↔ D2 links:** no CDP (disabled on D1, D2 not captured) and no LLDP or labelled topology. The links are supported only by matching /30 subnets.
- **D2 `show cdp neighbors`:** not captured.
- **D1 `show mac address-table`:** not captured. It would help resolve the D1 access-layer links.
- **Owner of MACs `000c.8530.5317`, `000c.8530.5318`, `0001.97ad.8c17`, and `0001.969a.1d03`:** not identified on any device.
- **Routing state:** no `show ip route` or `show ip ospf neighbor` captures on R2, D1, or D2.
- **Branch and Home Office:** not documented. They appear only in the topology screenshot.
- **Official activity instructions:** not captured, so the required table format is unconfirmed.
- **Source `.pka` hash:** the recorded and current SHA-256 values differ, and no independent reference copy exists. See the Lab 2 README, *Packet Tracer Activity File Availability* section.

## Redaction Verification (2026-11-15)

- Each redaction box was checked pixel by pixel and is solid black.
- No pixel outside the redaction boxes differs from the original, and image dimensions are unchanged.
- No public document links to an `-original` file or to the private evidence folder.
