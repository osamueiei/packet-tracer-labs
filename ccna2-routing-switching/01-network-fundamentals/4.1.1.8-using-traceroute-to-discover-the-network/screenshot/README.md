# Screenshots

Unedited Cisco Packet Tracer screenshots for [Lab 4.1.1.8](../README.md), numbered in workflow order.

## Screenshot Index

| No. | Screenshot | Description |
|---|---|---|
| 01 | [`01-network-topology-overview.png`](01-network-topology-overview.png) | Logical topology: Branch, Central, Home Office, Internet, and Intranet |
| 02 | [`02-sales-pc-ipconfig.png`](02-sales-pc-ipconfig.png) | Sales PC `ipconfig`: `172.16.0.5/24`, gateway `172.16.0.1` |
| 03 | [`03-sales-pc-nslookup-b2server.png`](03-sales-pc-nslookup-b2server.png) | `nslookup b2server.pt.pka` resolves to `128.107.64.254` |
| 04 | [`04-sales-pc-tracert-b2server.png`](04-sales-pc-tracert-b2server.png) | `tracert b2server.pt.pka`: five-hop path |
| 05 | [`05-r4-traceroute-and-show-ip-interface-brief.png`](05-r4-traceroute-and-show-ip-interface-brief.png) | Telnet to R4, `traceroute`, and `show ip interface brief` |
| 06 | [`06-r4-show-running-config-partial.png`](06-r4-show-running-config-partial.png) | R4 `show running-config`, first page only |
| 07 | [`07-isp-tier3b-show-ip-route.png`](07-isp-tier3b-show-ip-route.png) | ISP-Tier3b `show ip route`; start of Telnet attempt to `64.104.222.6` |
| 08 | [`08-isp-tier3b-traceroute-and-show-ip-interface-brief.png`](08-isp-tier3b-traceroute-and-show-ip-interface-brief.png) | ISP-Tier3b `traceroute`, `show ip interface brief`, and `show ip route` |
| 09 | [`09-isp-tier3b-show-ip-route-128-107-64-254.png`](09-isp-tier3b-show-ip-route-128-107-64-254.png) | ISP-Tier3b route detail for `128.107.64.0/24` |
| 10 | [`10-router-running-config-fastethernet-interfaces.png`](10-router-running-config-fastethernet-interfaces.png) | Running-config Fa0/1 and Fa0/2; hostname not visible (addresses match ISP-Tier3b) |
| 11 | [`11-router-running-config-gigabitethernet-interfaces.png`](11-router-running-config-gigabitethernet-interfaces.png) | Running-config Gi0/1 and Gi0/2; hostname not visible (addresses match ISP-Tier3b) |
| 12 | [`12-isp-tier3b-show-ip-protocols.png`](12-isp-tier3b-show-ip-protocols.png) | ISP-Tier3b `show ip protocols`: EIGRP AS 1 settings and neighbours |
| 13 | [`13-isp-tier3b-show-ip-interface-brief.png`](13-isp-tier3b-show-ip-interface-brief.png) | ISP-Tier3b `show ip interface brief` (close-up) |
| 14 | [`14-isp-tier3b-show-ip-route-connected.png`](14-isp-tier3b-show-ip-route-connected.png) | ISP-Tier3b `show ip route connected` |
| 15 | [`15-sales-pc-ipconfig-after-telnet-exit.png`](15-sales-pc-ipconfig-after-telnet-exit.png) | Telnet sessions closed, then `ipconfig` repeated |
| 16 | [`16-sales-pc-nslookup-and-tracert-b2server-repeat.png`](16-sales-pc-nslookup-and-tracert-b2server-repeat.png) | Repeat `nslookup` and `tracert`: same path, no timeouts |
