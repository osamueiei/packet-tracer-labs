# 10.4.1.1 – Skills Integration Challenge

**Lab ID:** 10.4.1.1\
**Course:** CCNA 2 – Routing and Switching Essentials\
**Category:** Network Management\
**Tool:** Cisco Packet Tracer\
**Status:** Completed

> **Security note:** The local SSH user password configured on Admin-Sw is a default value from the Cisco Networking Academy activity, used only inside Packet Tracer. It is visible in screenshot [08](screenshot/08-admin-sw-ssh-and-default-gateway.jpg) but is not transcribed here.

Evidence labels used in this document:

| Label | Meaning |
|---|---|
| **Verified** | Shown directly in a screenshot |
| **Inferred** | Concluded from verified output, not shown directly |
| **Not verified** | No evidence was captured |

## 1. Overview

This challenge combines the CCNA 2 topics on one edge network. The Admin router and the Admin-Sw switch are configured with VLANs, router-on-a-stick inter-VLAN routing, DHCP, RIPv2, a default route, static NAT, dynamic NAT with overload (PAT), port security, and SSH.

Result:

- Admin-Sw got four named VLANs, access port assignments, port security on Fa0/1, and SSH-only VTY access.
- The Admin router got four 802.1Q subinterfaces, a DHCP pool for VLAN 30, RIPv2, a static default route, static NAT for the server, and PAT for the 172.16.0.0/16 range.
- The router was first addressed from the 10.10.10.0 plan and then re-addressed to the 172.16.15.0 plan. The 172.16.15.0 plan is the one the activity accepted.
- The ITsupport PC received an address from the DHCP pool.

Packet Tracer reported the activity as complete with a score of **70/70** (59/59 items) (**Verified**, [10](screenshot/10-activity-results.jpg)).

## 2. Objectives

The activity instructions were not captured. The objectives below come from the graded components in the activity results (**Verified**, [10](screenshot/10-activity-results.jpg)):

1. Basic device configuration
2. VLANs, trunking, and port security on Admin-Sw
3. Inter-VLAN routing with 802.1Q subinterfaces on Admin
4. DHCP for the PC VLAN
5. RIPv2 and a static default route
6. NAT: interface roles, static NAT, and dynamic NAT with a pool and ACL
7. SSH on Admin-Sw

## 3. Network Topology

Topology view (**Verified**): [`01-network-topology.png`](screenshot/01-network-topology.png)

```text
Outside Host ── Internet ── Web Server (64.100.150.10)
                   │
               (serial)
                   │
                 Admin ──(serial)── Site1 ── IntraNet1 ── PoS-2
                 │   └───(serial)── Site5 ── IntraNet2 ── PoS-5
                 │                    (Site1 ↔ Site5 serial)
              Admin-Sw
              │      │
     File Server    ITsupport
       VLAN 15       VLAN 30
```

**Addressing mismatch in the topology image.** The labels in the topology image use the 10.10.10.0 plan (for example, VLAN 15 = 10.10.10.160/27, File Server outside address 198.133.219.130, Internet link 209.165.202.136/30). The final configuration and the graded result use the 172.16.15.0 plan instead ([05](screenshot/05-admin-readdressing-dhcp-and-static-nat.jpg), [09](screenshot/09-itsupport-dhcp-ip-configuration.jpg), [10](screenshot/10-activity-results.jpg)). The topology image was captured at 20:46, after the results screen (16:32), and its source is not identified. Treat its address labels as **Not verified** for this activity.

## 4. Device and IP Addressing Information

### Admin router (final configuration)

| Interface | VLAN | IPv4 Address | Subnet Mask | NAT | Evidence |
|---|---|---|---|---|---|
| G0/0 | – | none | – | – | `no sh` **Verified** [03](screenshot/03-admin-dhcp-pool-and-subinterfaces-15-30.jpg) |
| G0/0.15 | 15 | 172.16.15.17 | 255.255.255.240 | inside | **Verified** [03](screenshot/03-admin-dhcp-pool-and-subinterfaces-15-30.jpg), [05](screenshot/05-admin-readdressing-dhcp-and-static-nat.jpg) |
| G0/0.30 | 30 | 172.16.15.33 | 255.255.255.224 | inside | **Verified** [03](screenshot/03-admin-dhcp-pool-and-subinterfaces-15-30.jpg), [05](screenshot/05-admin-readdressing-dhcp-and-static-nat.jpg) |
| G0/0.45 | 45 (native) | 172.16.15.1 | 255.255.255.248 | inside | **Verified** [04](screenshot/04-admin-subinterfaces-45-60-ripv2-and-nat-interfaces.jpg), [05](screenshot/05-admin-readdressing-dhcp-and-static-nat.jpg) |
| G0/0.60 | 60 | 172.16.15.9 | 255.255.255.248 | inside | **Verified** [04](screenshot/04-admin-subinterfaces-45-60-ripv2-and-nat-interfaces.jpg), [05](screenshot/05-admin-readdressing-dhcp-and-static-nat.jpg) |
| S0/0/0 | – | **Not verified** | – | inside | **Verified** [04](screenshot/04-admin-subinterfaces-45-60-ripv2-and-nat-interfaces.jpg), [06](screenshot/06-admin-dynamic-nat-ripv2-default-route-and-save.jpg) |
| S0/0/1 | – | **Not verified** | – | inside | **Verified** [04](screenshot/04-admin-subinterfaces-45-60-ripv2-and-nat-interfaces.jpg), [06](screenshot/06-admin-dynamic-nat-ripv2-default-route-and-save.jpg) |
| S0/1/0 | – | **Not verified** | – | outside | **Verified** [04](screenshot/04-admin-subinterfaces-45-60-ripv2-and-nat-interfaces.jpg), [05](screenshot/05-admin-readdressing-dhcp-and-static-nat.jpg) |

S0/1/0 faces the Internet (**Inferred**: it is the NAT outside interface and the exit interface of the default route). Which serial interface connects to Site1 and which to Site5 is **Not verified**.

### Admin-Sw

| Item | Value | Evidence |
|---|---|---|
| VLAN 60 SVI | 10.10.10.146 255.255.255.240 when first configured | **Verified** [02](screenshot/02-admin-sw-vlans-access-ports-and-port-security.jpg) |
| VLAN 60 SVI after re-addressing | **Not verified** – no screenshot shows it changed to the 172.16.15.8/29 subnet | – |
| Default gateway | 10.10.10.145, later changed to 172.16.15.9 | **Verified** [02](screenshot/02-admin-sw-vlans-access-ports-and-port-security.jpg), [08](screenshot/08-admin-sw-ssh-and-default-gateway.jpg) |

### VLANs

| VLAN | Name | Final subnet (Admin subinterface) | Admin-Sw ports | Evidence |
|---|---|---|---|---|
| 15 | Servers | 172.16.15.16/28 | Fa0/11–20 | **Verified** [02](screenshot/02-admin-sw-vlans-access-ports-and-port-security.jpg), [05](screenshot/05-admin-readdressing-dhcp-and-static-nat.jpg); subnet **Inferred** from G0/0.15 |
| 30 | PCs | 172.16.15.32/27 | Fa0/1–10 | **Verified** [02](screenshot/02-admin-sw-vlans-access-ports-and-port-security.jpg), [05](screenshot/05-admin-readdressing-dhcp-and-static-nat.jpg) |
| 45 | Native | 172.16.15.0/29 | trunk native | **Verified** [02](screenshot/02-admin-sw-vlans-access-ports-and-port-security.jpg), [04](screenshot/04-admin-subinterfaces-45-60-ripv2-and-nat-interfaces.jpg); subnet **Inferred** from G0/0.45 |
| 60 | Management | 172.16.15.8/29 | SVI | **Verified** [02](screenshot/02-admin-sw-vlans-access-ports-and-port-security.jpg); subnet **Inferred** from G0/0.60 |

### End devices

| Device | Address | Mask | Gateway | Evidence |
|---|---|---|---|---|
| ITsupport (Fa0, DHCP) | 172.16.15.34 | 255.255.255.224 | 172.16.15.33 | **Verified** [09](screenshot/09-itsupport-dhcp-ip-configuration.jpg) (DNS 0.0.0.0) |
| File Server | 172.16.15.18 (inside), 209.165.200.227 (outside) | – | – | **Inferred** from the static NAT entry [05](screenshot/05-admin-readdressing-dhcp-and-static-nat.jpg); the server's own IP settings were not captured |

## 5. Configuration Tasks

### Step 1 – Admin-Sw: management SVI, VLANs, access ports, and port security (**Verified**, [02](screenshot/02-admin-sw-vlans-access-ports-and-port-security.jpg))

```text
Admin-Sw(config)#int vlan 60
%LINK-5-CHANGED: Interface Vlan60, changed state to up
Admin-Sw(config-if)#ip add 10.10.10.146 255.255.255.240
Admin-Sw(config-if)#no sh
Admin-Sw(config-if)#ip default-gateway 10.10.10.145
Admin-Sw(config)#vlan 15
Admin-Sw(config-vlan)#name Servers
Admin-Sw(config)#vlan 30
Admin-Sw(config-vlan)#name PCs
Admin-Sw(config)#vlan 45
Admin-Sw(config-vlan)#name Native
Admin-Sw(config)#vlan 60
Admin-Sw(config-vlan)#name Management
Admin-Sw(config)#interface range fa0/1 - 10
Admin-Sw(config-if-range)#switchport mode access
Admin-Sw(config-if-range)#switchport access vlan 30
Admin-Sw(config)#int f0/1
Admin-Sw(config-if)#switchport port-security
Admin-Sw(config-if)#switchport port-security maximum 2
Admin-Sw(config-if)#switchport port-security mac-address sticky
Admin-Sw(config-if)#switchport port-security violation restrict
Admin-Sw(config)#interface range fa0/11 - 20
Admin-Sw(config-if-range)#switchport mode access
Admin-Sw(config-if-range)#switchport access vlan 15
```

`ip default-gateway` is a global command; IOS accepted it from interface mode and returned to global configuration. The trunk port configuration (native VLAN 45) is **Not verified**: it is graded (Trunking 2/2) but not in any screenshot.

### Step 2 – Admin: DHCP pool and subinterfaces, first address plan (**Verified**, [03](screenshot/03-admin-dhcp-pool-and-subinterfaces-15-30.jpg), [04](screenshot/04-admin-subinterfaces-45-60-ripv2-and-nat-interfaces.jpg))

```text
Admin(config)#ip dhcp pool LAN
Admin(dhcp-config)#network 10.10.10.192 255.255.255.192
Admin(dhcp-config)#default-router 10.10.10.193
Admin(dhcp-config)#int g0/0
Admin(config-if)#no sh
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0, changed state to up
Admin(config)#int g0/0.15
Admin(config-subif)#encapsulation dot1Q 15
Admin(config-subif)#ip address 10.10.10.161 255.255.255.224
Admin(config-subif)#ip nat inside
Admin(config)#int g0/0.30
Admin(config-subif)#encapsulation dot1Q 30
Admin(config-subif)#ip address 10.10.10.193 255.255.255.192
Admin(config-subif)#ip nat inside
Admin(config)#int g0/0.45
Admin(config-subif)#encapsulation dot1Q 45 native
Admin(config-subif)#ip address 10.10.10.129 255.255.255.240
Admin(config)#int g0/0.60
Admin(config-subif)#encapsulation dot1Q 60
Admin(config-subif)#ip address 10.10.10.145 255.255.255.240
Admin(config)#router rip
Admin(config-router)#version 2
Admin(config-router)#no auto-summary
Admin(config-router)#network 10.0.0.0
Admin(config)#int s0/0/0
Admin(config-if)#ip nat inside
Admin(config)#interface s0/0/1
Admin(config-if)#ip nat inside
Admin(config)#interface s0/1/0
Admin(config-if)#ip nat outside
```

These addresses follow the 10.10.10.0 plan shown in the topology image. They were replaced in Step 3.

### Step 3 – Admin: re-address to the 172.16.15.0 plan, DHCP, and static NAT (**Verified**, [05](screenshot/05-admin-readdressing-dhcp-and-static-nat.jpg))

```text
Admin(config-subif)#ip add 172.16.15.17 255.255.255.240
Admin(config)#int g0/0.30
Admin(config-subif)#ip add 172.16.15.33 255.255.255.224
Admin(config)#int g0/0.45
Admin(config-subif)#ip add 176.16.15.1 255.255.255.248
Admin(config)#int g0/0.60
Admin(config-subif)#ip add 172.16.15.9 255.255.255.248
Admin(config)#int g0/0.45
Admin(config-subif)#ip add 172.16.15.1 255.255.255.248
Admin(config)#ip dhcp excluded-address 172.16.15.33
Admin(config)#ip dhcp pool LAN
Admin(dhcp-config)#network 172.16.15.32 255.255.255.224
Admin(dhcp-config)#default-router 172.16.15.33
Admin(config)#ip nat inside source static 172.16.15.18 209.165.200.227
Admin(config)#int s0/1/0
Admin(config-if)#ip nat outside
```

The first line belongs to G0/0.15 (**Inferred**: the `int g0/0.15` command is above the top of the screenshot; the address matches VLAN 15's graded entry). The screenshot also shows `ip nat inside` re-applied to G0/0.15, .30, .45, .60, and S0/0/0; [06](screenshot/06-admin-dynamic-nat-ripv2-default-route-and-save.jpg) shows S0/0/0 and S0/0/1.

### Step 4 – Admin: dynamic NAT (PAT), RIPv2, default route, and save (**Verified**, [06](screenshot/06-admin-dynamic-nat-ripv2-default-route-and-save.jpg))

```text
Admin#wr
[OK]
Admin(config)#access-list 1 permit 172.16.0.0 0.0.255.255
Admin(config)#ip nat pool NATPOOL 209.165.200.225
% Incomplete command.
Admin(config)#ip nat pool NATPOOL 209.165.200.225 209.165.200.226 netmask 255.255.255.252
Admin(config)#ip nat inside source list 1 pool NATPOOL overload
Admin(config)#router rip
Admin(config-router)#version 2
Admin(config-router)#no auto-summary
Admin(config-router)#network 172.16.0.0
Admin(config-router)#default-information originate
Admin(config)#ip route 0.0.0.0 0.0.0.0 s0/1/0
Admin#copy running-config startup-config
[OK]
```

### Step 5 – Admin: ACL 1 re-entered (**Verified**, [07](screenshot/07-admin-acl-1-reentered.jpg))

```text
Admin(config)#no access-list 1
Admin(config)#access-list 1 permit 172.16.0.0 0.0.255.255
```

The same ACL statement was removed and entered again. The reason is not shown, and it is not shown whether the configuration was saved again afterwards.

### Step 6 – Admin-Sw: SSH and new default gateway (**Verified**, [08](screenshot/08-admin-sw-ssh-and-default-gateway.jpg))

```text
Admin-Sw(config)#ip domain-name cisco.com
Admin-Sw(config)#crypto key gen rsa
% You already have RSA keys defined named Admin-Sw.cisco.com .
% Do you really want to replace them? [yes/no]: yes
How many bits in the modulus [512]: 1024
% Generating 1024 bit RSA keys, keys will be non-exportable...[OK]
Admin-Sw(config)#user HQadmin pass <omitted>
%SSH-5-ENABLED: SSH 2 has been enabled
Admin-Sw(config)#service password-encryption
Admin-Sw(config)#ip ssh version 2
Admin-Sw(config)#ip ssh auth 2
Admin-Sw(config)#ip ssh time 60
Admin-Sw(config)#line vty 0 15
Admin-Sw(config-line)#login local
Admin-Sw(config-line)#transport input ssh
Admin-Sw(config-line)#exit
Admin-Sw(config)#ip default-gateway 172.16.15.9
```

`ip ssh auth 2` is the abbreviation of `ip ssh authentication-retries 2`, and `ip ssh time 60` of `ip ssh time-out 60`. RSA keys already existed, so this was not the first key generation on the switch.

## 6. Verification and Testing

| # | Test | Result | Evidence |
|---|---|---|---|
| 1 | G0/0 and subinterfaces come up | `%LINEPROTO-5-UPDOWN ... changed state to up` for G0/0, G0/0.15, .30, .45, .60 | **Verified** [03](screenshot/03-admin-dhcp-pool-and-subinterfaces-15-30.jpg), [04](screenshot/04-admin-subinterfaces-45-60-ripv2-and-nat-interfaces.jpg) |
| 2 | ITsupport DHCP lease | 172.16.15.34 / 255.255.255.224, gateway 172.16.15.33 | **Verified** [09](screenshot/09-itsupport-dhcp-ip-configuration.jpg) |
| 3 | RSA key generation | `[OK]`, `%SSH-5-ENABLED: SSH 2 has been enabled` | **Verified** [08](screenshot/08-admin-sw-ssh-and-default-gateway.jpg) |
| 4 | Admin configuration saved | `wr` and `copy running-config startup-config` both `[OK]` | **Verified** [06](screenshot/06-admin-dynamic-nat-ripv2-default-route-and-save.jpg) |
| 5 | Inter-VLAN routing between VLANs 15 and 30 | Graded 14/14; no ping captured | **Inferred** from [10](screenshot/10-activity-results.jpg) |
| 6 | NAT translations | Graded correct; no `show ip nat translations` captured | **Inferred** from [10](screenshot/10-activity-results.jpg) |
| 7 | RIPv2 routes and default route | Graded correct; no `show ip route` captured | **Inferred** from [10](screenshot/10-activity-results.jpg) |
| 8 | SSH login to Admin-Sw | No SSH session captured | **Not verified** |
| 9 | Packet Tracer activity results | "Congratulations Guest! You completed the activity.", score 70/70, 59/59 items, time elapsed 01:20:11 | **Verified** [10](screenshot/10-activity-results.jpg) |

**Activity results by component** ([10](screenshot/10-activity-results.jpg)):

| Component | Items | Score |
|---|---|---|
| Basic Device Configuration | 4/4 | 4/4 |
| DHCP Configuration | 5/5 | 7/7 |
| Dynamic NAT Configuration | 2/2 | 3/3 |
| Inter-VLAN Routing Configuration | 14/14 | 14/14 |
| NAT Interface Configuration | 5/5 | 5/5 |
| Port Security Configuration | 6/6 | 8/8 |
| RIPv2 Configuration | 3/3 | 3/3 |
| SSH Configuration | 8/8 | 11/11 |
| Static NAT Configuration | 1/1 | 2/2 |
| Static Routing Configuration | 1/1 | 2/2 |
| Trunking Configuration | 2/2 | 3/3 |
| VLAN Configuration | 8/8 | 8/8 |

The visible part of the assessment tree shows Admin items marked `Correct`: the DHCP pool LAN (default gateway, start IP, subnet mask; labelled "(deprecated)" by Packet Tracer), ACL 1, NAT Source Setting 1, Pool Name 1, G0/0 port status, and the VLAN ID, IP address, subnet mask, NAT mode, and native VLAN items of the four subinterfaces. The rest of the tree, including all Admin-Sw items, is scrolled out of view.

## 7. Troubleshooting Notes

- **Two address plans.** The router was first configured with the 10.10.10.0 plan from the topology image ([03](screenshot/03-admin-dhcp-pool-and-subinterfaces-15-30.jpg), [04](screenshot/04-admin-subinterfaces-45-60-ripv2-and-nat-interfaces.jpg)) and then re-addressed to 172.16.15.0 ([05](screenshot/05-admin-readdressing-dhcp-and-static-nat.jpg)). The DHCP pool `LAN` was redefined with the new network, and Admin-Sw's default gateway was changed to 172.16.15.9 ([08](screenshot/08-admin-sw-ssh-and-default-gateway.jpg)). That the activity expected the 172.16.15.0 plan is **Inferred** from the 70/70 result.
- **Typo on G0/0.45:** `ip add 176.16.15.1` was entered, then corrected to `172.16.15.1` ([05](screenshot/05-admin-readdressing-dhcp-and-static-nat.jpg)).
- **`% Incomplete command.` on the NAT pool:** `ip nat pool` needs a start address, an end address, and a `netmask` or `prefix-length`. The full command was accepted on the next line ([06](screenshot/06-admin-dynamic-nat-ripv2-default-route-and-save.jpg)).
- **`% Ambiguous command: "ex"` in line configuration mode:** in `config-line`, `ex` matches both `exit` and `exec-timeout`. `exit` worked ([08](screenshot/08-admin-sw-ssh-and-default-gateway.jpg)).
- **Leftover RIP network:** RIP still advertises `network 10.0.0.0` from Step 2 unless it was removed. No `no network 10.0.0.0` was captured, so the final RIP network list is **Not verified**.
- **Admin-Sw management address:** the VLAN 60 SVI was addressed 10.10.10.146/28, but the router's VLAN 60 gateway is now 172.16.15.9/29. No screenshot shows the SVI re-addressed, so remote SSH reachability of Admin-Sw is **Not verified**.

## 8. Evidence and Screenshots

![Network topology](screenshot/01-network-topology.png)

*01 – Topology: Admin, Admin-Sw, File Server (VLAN 15), ITsupport (VLAN 30), Site1, Site5, Internet. Address labels use the 10.10.10.0 plan (see Section 3).*

![Admin-Sw VLANs, access ports, and port security](screenshot/02-admin-sw-vlans-access-ports-and-port-security.jpg)

*02 – Admin-Sw: VLAN 60 SVI, VLANs 15/30/45/60 named, Fa0/1–10 in VLAN 30, Fa0/11–20 in VLAN 15, port security on Fa0/1.*

![Admin DHCP pool and subinterfaces 15 and 30](screenshot/03-admin-dhcp-pool-and-subinterfaces-15-30.jpg)

*03 – Admin: DHCP pool LAN (10.10.10.192/26), G0/0 enabled, G0/0.15 and G0/0.30 with dot1Q and NAT inside.*

![Admin subinterfaces 45 and 60, RIPv2, and NAT interfaces](screenshot/04-admin-subinterfaces-45-60-ripv2-and-nat-interfaces.jpg)

*04 – Admin: G0/0.45 (native) and G0/0.60, RIPv2 `network 10.0.0.0`, NAT inside on S0/0/0 and S0/0/1, NAT outside on S0/1/0.*

![Admin re-addressing, DHCP, and static NAT](screenshot/05-admin-readdressing-dhcp-and-static-nat.jpg)

*05 – Admin: subinterfaces re-addressed to 172.16.15.0, DHCP pool redefined, static NAT 172.16.15.18 → 209.165.200.227.*

![Admin dynamic NAT, RIPv2, default route, and save](screenshot/06-admin-dynamic-nat-ripv2-default-route-and-save.jpg)

*06 – Admin: `wr`, ACL 1, NATPOOL with overload, RIPv2 `network 172.16.0.0` with `default-information originate`, default route via S0/1/0, configuration saved.*

![Admin ACL 1 re-entered](screenshot/07-admin-acl-1-reentered.jpg)

*07 – Admin: `no access-list 1`, then `access-list 1 permit 172.16.0.0 0.0.255.255` again.*

![Admin-Sw SSH and default gateway](screenshot/08-admin-sw-ssh-and-default-gateway.jpg)

*08 – Admin-Sw: domain name, 1024-bit RSA keys, local user, SSH v2 settings, VTY SSH-only, default gateway 172.16.15.9.*

![ITsupport DHCP IP configuration](screenshot/09-itsupport-dhcp-ip-configuration.jpg)

*09 – ITsupport: DHCP lease 172.16.15.34/27, gateway 172.16.15.33.*

![Activity results](screenshot/10-activity-results.jpg)

*10 – Activity results: completed, score 70/70, 59/59 items, time elapsed 01:20:11.*

Screenshots 02–08 are in lab workflow order. The capture time of each is not recorded, so the exact order of the Admin-Sw SSH session (08) relative to the router steps is **Inferred**: its gateway change to 172.16.15.9 must follow the re-addressing in 05.

## 9. Completion Status

**Completed**

Packet Tracer reported the activity as completed with 70/70 points and 59/59 items (**Verified**, [10](screenshot/10-activity-results.jpg)). The router and switch configuration is captured in screenshots, and the ITsupport DHCP lease confirms the DHCP pool and VLAN 30 routing work. No connectivity tests (ping, SSH, NAT translations) were captured, and the Admin-Sw half of the assessment tree is not visible, so those parts are confirmed only by the overall score.

## 10. Limitations / Missing Evidence

- The activity instructions and the activity's official addressing table were not captured. The topology image shows a different address plan from the one configured and graded.
- No `show running-config`, `show ip interface brief`, `show ip route`, `show ip nat translations`, `show vlan brief`, `show interfaces trunk`, or `show port-security` output was captured.
- The Admin-Sw trunk port configuration (graded Trunking 2/2) was not captured.
- The Admin router's basic device configuration (graded 4/4) and its serial interface addresses were not captured.
- The Admin-Sw VLAN 60 SVI is only shown with 10.10.10.146/28. Its final address is **Not verified**.
- Whether `network 10.0.0.0` was removed from RIP is **Not verified**.
- No ping, SSH login, or NAT translation test was captured. The **Connectivity Tests** and **Overall Feedback** tabs of the activity results were not captured.
- The assessment tree is only partly visible ([10](screenshot/10-activity-results.jpg)). The Admin-Sw items and the Admin serial interface items are scrolled out of view.
- The File Server's own IP configuration was not captured. Its inside address 172.16.15.18 is inferred from the static NAT entry.

## 11. References

- Cisco Networking Academy Packet Tracer activity 10.4.1.1 – Skills Integration Challenge

## 12. Lab Files

| Path | Contents |
|---|---|
| `source/` | `10.4.1.1 Packet Tracer_Skills Integration Challenge (1).zip`, a ZIP archive that holds the Cisco activity file `10.4.1.1 Packet Tracer_Skills Integration Challenge (1).pka`. Obtain the activity through your Cisco Networking Academy course. |
| [`screenshot/`](screenshot/) | 10 Packet Tracer screenshots |
