# Screenshots – 4.1.1.8

Real screenshots captured from Cisco Packet Tracer on 2026-11-14 while working through the activity. Each file was renamed to describe what the image actually shows. The image contents were not changed (SHA-256 verified before and after renaming).

Only real screenshots captured from Packet Tracer belong in this folder.

## Status Key

| Status | Meaning |
|--------|---------|
| VERIFIED | The description and device are fully readable in the image |
| PARTIAL | Content is readable, but the output is truncated or the device hostname is not shown in the image |
| NEEDS REVIEW | Content could not be identified with confidence |

## Inventory

| No. | Filename | Evidence Description | Device | Status |
|---|---|---|---|---|
| 01 | [`01-network-topology-overview.png`](01-network-topology-overview.png) | Logical topology: Home Office, Central, Branch, Internet and Intranet areas with all device labels (routers R2, R4; switches S1–S4, D1, D2; PCs, servers, phones, wireless devices). Sales label reads 172.16.0.5. | Full topology | VERIFIED |
| 02 | [`02-sales-pc-ipconfig.png`](02-sales-pc-ipconfig.png) | `ipconfig`: FastEthernet0 IPv4 172.16.0.5, mask 255.255.255.0, default gateway 172.16.0.1 | Sales PC | VERIFIED |
| 03 | [`03-sales-pc-nslookup-b2server.png`](03-sales-pc-nslookup-b2server.png) | `nslookup b2server.pt.pka`: DNS server 172.16.0.3, resolves to 128.107.64.254 | Sales PC | VERIFIED |
| 04 | [`04-sales-pc-tracert-b2server.png`](04-sales-pc-tracert-b2server.png) | `tracert b2server.pt.pka`: 5 hops (172.16.0.1 → 64.100.150.2 → 64.104.222.2 → 64.104.222.6 → 128.107.64.254), "Trace complete." | Sales PC | VERIFIED |
| 05 | [`05-r4-traceroute-and-show-ip-interface-brief.png`](05-r4-traceroute-and-show-ip-interface-brief.png) | Telnet from Sales to 172.16.0.1 (R4); `traceroute 128.107.64.254` (4 hops); `show ip interface brief` on R4 | R4 | VERIFIED |
| 06 | [`06-r4-show-running-config-partial.png`](06-r4-show-running-config-partial.png) | Repeat of R4 traceroute / `show ip interface brief`, then the start of `show running-config` (hostname R4, `ip dhcp excluded-address` lines). Output stops at `--More--`. | R4 | PARTIAL |
| 07 | [`07-isp-tier3b-show-ip-route.png`](07-isp-tier3b-show-ip-route.png) | End of a running-config (line vty settings, hostname not shown in that part), then `show ip route` on ISP-Tier3b (EIGRP routes, gateway of last resort 64.104.222.1), then the start of a telnet attempt to 64.104.222.6 | ISP-Tier3b | VERIFIED |
| 08 | [`08-isp-tier3b-traceroute-and-show-ip-interface-brief.png`](08-isp-tier3b-traceroute-and-show-ip-interface-brief.png) | `traceroute 128.107.64.254` (2 hops: 64.104.222.6 → 128.107.64.254), `show ip interface brief`, and `sh ip route` | ISP-Tier3b | VERIFIED |
| 09 | [`09-isp-tier3b-show-ip-route-128-107-64-254.png`](09-isp-tier3b-show-ip-route-128-107-64-254.png) | `show ip route 128.107.64.254`: entry 128.107.64.0/24 via EIGRP 1 (distance 90, metric 28416), next hop 64.104.222.6 on FastEthernet0/2 | ISP-Tier3b | VERIFIED |
| 10 | [`10-router-running-config-fastethernet-interfaces.png`](10-router-running-config-fastethernet-interfaces.png) | Running-config excerpt: Fa0/1 128.107.46.1/24 and Fa0/2 64.104.222.5/30, `no switchport` | Not shown in image; addresses match ISP-Tier3b (see 13) | PARTIAL |
| 11 | [`11-router-running-config-gigabitethernet-interfaces.png`](11-router-running-config-gigabitethernet-interfaces.png) | Running-config excerpt: Gi0/1 64.104.222.2/30 and Gi0/2 64.100.8.1/24, `no switchport` | Not shown in image; addresses match ISP-Tier3b (see 13) | PARTIAL |
| 12 | [`12-isp-tier3b-show-ip-protocols.png`](12-isp-tier3b-show-ip-protocols.png) | `show ip protocols`: EIGRP 1, auto-summarisation in effect, routing for 64.104.222.0/30, 64.100.8.0/24, 128.107.0.0, 64.104.222.4/30; sources 64.104.222.1 and 64.104.222.6 | ISP-Tier3b | VERIFIED |
| 13 | [`13-isp-tier3b-show-ip-interface-brief.png`](13-isp-tier3b-show-ip-interface-brief.png) | `show ip interface brief` (cropped close-up): Fa0/1, Fa0/2, Gi0/1 and Gi0/2 up/up with the addresses above | ISP-Tier3b | VERIFIED |
| 14 | [`14-isp-tier3b-show-ip-route-connected.png`](14-isp-tier3b-show-ip-route-connected.png) | `show ip route connected`: 64.100.8.0/24, 64.104.222.0/30, 64.104.222.4/30, 128.107.46.0/24 | ISP-Tier3b | VERIFIED |
| 15 | [`15-sales-pc-ipconfig-after-telnet-exit.png`](15-sales-pc-ipconfig-after-telnet-exit.png) | Telnet sessions closed (64.104.222.2, then 172.16.0.1), then `ipconfig` again (same values as 02) | Sales PC | VERIFIED |
| 16 | [`16-sales-pc-nslookup-and-tracert-b2server-repeat.png`](16-sales-pc-nslookup-and-tracert-b2server-repeat.png) | Repeat `nslookup` and `tracert b2server.pt.pka`: same 5-hop path as 04, "Trace complete." | Sales PC | VERIFIED |

## Duplicate / Overlapping Evidence

All images are kept. These pairs show overlapping output, captured at different times or crop sizes:

| Files | Overlap |
|-------|---------|
| 02 and 15 | Same Sales PC `ipconfig` values |
| 03, 04 and 16 | Same `nslookup` result and `tracert` hop path (RTT values differ) |
| 05 and 06 | Same R4 traceroute and `show ip interface brief` output |
| 07 and 08 | ISP-Tier3b `show ip route` (captured at 00:19 and 00:23 uptime) |
| 08 and 13 | ISP-Tier3b `show ip interface brief` (full window vs. cropped close-up) |

## Open Items

- Files 10 and 11: the hostname is not visible in the images. The device is inferred as ISP-Tier3b only because the interface addresses match file 13.
- File 06: only the first page of the R4 running-config was captured.
