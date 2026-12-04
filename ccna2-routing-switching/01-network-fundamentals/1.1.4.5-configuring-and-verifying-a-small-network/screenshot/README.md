Packet Tracer screenshots for lab 1.1.4.5 – Configuring and Verifying a Small Network, in lab workflow order (the `-redacted` file has the line passwords and enable secret blacked out).

| No. | Screenshot | Description |
|---|---|---|
| 01 | [`01-network-topology-overview.png`](01-network-topology-overview.png) | Activity topology with network and host address labels |
| 02 | [`02-rta-basic-settings-and-interface-configuration-redacted.png`](02-rta-basic-settings-and-interface-configuration-redacted.png) | RTA login, basic settings, G0/0 and G0/1 configuration, and configuration save |
| 03 | [`03-rta-show-ip-interface-brief.png`](03-rta-show-ip-interface-brief.png) | RTA `show ip interface brief` |
| 04 | [`04-pc1-ipv4-configuration.png`](04-pc1-ipv4-configuration.png) | PC1 static IPv4 settings |
| 05 | [`05-pc2-ipv4-configuration.png`](05-pc2-ipv4-configuration.png) | PC2 static IPv4 settings |
| 06 | [`06-pc1-connectivity-test.png`](06-pc1-connectivity-test.png) | PC1 pings to RTA G0/1 and PC2 |
| 07 | [`07-sw1-management-interface-configuration.png`](07-sw1-management-interface-configuration.png) | SW1 VLAN 1 address, default gateway, and configuration save |
| 08 | [`08-sw1-show-ip-interface-brief.png`](08-sw1-show-ip-interface-brief.png) | SW1 `show ip interface brief` |
| 09 | [`09-sw1-default-gateway-verification.png`](09-sw1-default-gateway-verification.png) | SW1 default gateway in the running configuration |
| 10 | [`10-pc2-ping-sw1-management-address.png`](10-pc2-ping-sw1-management-address.png) | PC2 pings to SW1 `10.10.10.2`, first attempt and retry |
| 11 | [`11-rta-show-interfaces-g0-0.png`](11-rta-show-interfaces-g0-0.png) | RTA `show interfaces gigabitEthernet 0/0` |
| 12 | [`12-rta-show-ip-interface-g0-0.png`](12-rta-show-ip-interface-g0-0.png) | RTA `show ip interface gigabitEthernet 0/0` |
| 13 | [`13-rta-show-ip-route-and-connected.png`](13-rta-show-ip-route-and-connected.png) | RTA `show ip route` and `show ip route connected` |
| 14 | [`14-rta-g0-0-shutdown-routing-table.png`](14-rta-g0-0-shutdown-routing-table.png) | RTA G0/0 shut down and the resulting routing table |
| 15 | [`15-rta-ping-pc1-failed-and-interface-brief.png`](15-rta-ping-pc1-failed-and-interface-brief.png) | RTA failed ping to PC1 and `show ip interface brief` with G0/0 down |
| 16 | [`16-rta-g0-0-no-shutdown-routing-table.png`](16-rta-g0-0-no-shutdown-routing-table.png) | RTA G0/0 re-enabled and the restored routing table |
